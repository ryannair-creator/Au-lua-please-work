-- =====================================================================
-- ALL TOOLS: 15 scripts in one menu with vertical tabs
-- The code of each script below is unchanged.
-- =====================================================================
if ALL_TOOLS_LOADED then
    return "All Tools already loaded"
end

-- =====================================================================
-- SCRIPT: Anti Rejoin
-- =====================================================================
local function load_AntiRejoin()
-- anti_rejoin_spam.lua : host-only defense against join-spam bots that
-- prevent a lobby from starting. ClientId is NOT a stable identifier across
-- reconnects -- the server assigns a new one each time any client connects,
-- even if it's the same account rejoining. What IS stable per-account is
-- NetworkedPlayerInfo.Puid (offset 0x48), so tracking is keyed on that
-- instead. The current ClientId (looked up fresh each check) is still what
-- gets passed to KickPlayer, since that call needs the live connection id.
-- Limitation: if the bots use a fresh disposable account each reconnect
-- rather than the same account rejoining, Puid differs every time too and
-- this can't catch it -- there's no deeper signal (IP, device) available
-- from inside the client.
do
    local ARS = { enabled = true, maxRejoins = 3, status = "idle", log = {} }
    local seen = {}      -- [puid] = true (currently in the lobby)
    local joinCount = {} -- [puid] = how many times this account has joined this session
    local banned = {}    -- [puid] = true (already banned, don't re-trigger)

    local function logLine(text)
        table.insert(ARS.log, text)
        while #ARS.log > 14 do table.remove(ARS.log, 1) end
    end

    local PlayerControl = BOMBA.Class("", "PlayerControl")
    local NetworkedPlayerInfo = BOMBA.Class("", "NetworkedPlayerInfo")
    local AmongUsClientCls = BOMBA.Class("", "AmongUsClient")
    local InnerNetClient = BOMBA.Class("InnerNet", "InnerNetClient")

    local ARS_AllPlayersField = PlayerControl:GetField("AllPlayerControls"):cast("ptr")
    local ARS_clientField = AmongUsClientCls:GetField("Instance"):cast("ptr")
    local ARS_GetData = PlayerControl:GetMethod("get_Data", 0)
        :cast({ ret = "ptr", args = { "ptr" } })
    local ARS_GetName = NetworkedPlayerInfo:GetMethod("get_PlayerName", 0)
        :cast({ ret = "string", args = { "ptr" } })
    local ARS_AmHost = InnerNetClient:GetMethod("get_AmHost", 0)
        :cast({ ret = "bool", args = { "ptr" } })
    local ARS_KickPlayer = AmongUsClientCls:GetMethod("KickPlayer", 2)
        :cast({ ret = "void", args = { "ptr", "int", "bool" } })

    local OFF_CLIENT_ID = 0x38 -- NetworkedPlayerInfo.ClientId
    local OFF_PUID = 0x48      -- NetworkedPlayerInfo.Puid (stable per account)

    local function isNull(p)
        if p == nil or p == 0 or p == false then return true end
        return tostring(p):match("0x0+$") ~= nil
    end

    local function alive(obj)
        if isNull(obj) then return false end
        return not isNull(BOMBA.read_ptr(obj, 0x10))
    end

    local function amHost()
        local client = ARS_clientField:GetStatic()
        if isNull(client) then return false end
        local ok, r = pcall(ARS_AmHost.Call, ARS_AmHost, client)
        return ok and r == true
    end

    local function player_count()
        local list = ARS_AllPlayersField:GetStatic()
        if isNull(list) then return 0 end
        return BOMBA.read_int(list, 0x18)
    end

    local function player_at(i)
        local list = ARS_AllPlayersField:GetStatic()
        if isNull(list) then return nil end
        if i >= BOMBA.read_int(list, 0x18) then return nil end
        local items = BOMBA.read_ptr(list, 0x10)
        if isNull(items) then return nil end
        local p = BOMBA.read_ptr(items, 0x20 + i * 8)
        return alive(p) and p or nil
    end

    local function check_tick(instance, mine)
        if not mine or not ARS.enabled then return end
        if not amHost() then return end

        local client = ARS_clientField:GetStatic()
        if isNull(client) then return end
        local hostId = BOMBA.read_int(client, 0x4C)

        local present = {}
        for i = 0, player_count() - 1 do
            local pc = player_at(i)
            if pc then
                local data = ARS_GetData:Call(pc)
                if not isNull(data) then
                    local clientId = BOMBA.read_int(data, OFF_CLIENT_ID)
                    local puidPtr = BOMBA.read_ptr(data, OFF_PUID)
                    local okPuid, puid = pcall(BOMBA.MonoStringToString, puidPtr)
                    if not okPuid or puid == nil or puid == "" then
                        puid = "clientid:" .. tostring(clientId)  -- fallback if Puid unreadable
                    end
                    present[puid] = true

                    if not seen[puid] then
                        -- newly present under this account: either first join, or a rejoin
                        joinCount[puid] = (joinCount[puid] or 0) + 1
                        seen[puid] = true

                        if joinCount[puid] > 1 then
                            local name = ARS_GetName:Call(data) or "?"
                            logLine(tostring(name) .. " rejoined (" .. joinCount[puid] .. "x)")

                            if clientId ~= hostId and not banned[puid]
                                and joinCount[puid] > ARS.maxRejoins then
                                banned[puid] = true
                                local ok = pcall(ARS_KickPlayer.Call, ARS_KickPlayer, client, clientId, true)
                                ARS.status = ok and ("banned: " .. tostring(name))
                                    or ("ban failed for: " .. tostring(name))
                                logLine(ARS.status)
                            end
                        end
                    end
                end
            end
        end

        -- anyone no longer present has left; clear their "currently here" flag
        -- so the next time that account shows up it counts as a rejoin again
        for puid in pairs(seen) do
            if not present[puid] then seen[puid] = nil end
        end
    end

    local PlayerPhysics = BOMBA.Class("", "PlayerPhysics")
    local get_AmOwnerARS = BOMBA.Class("InnerNet", "InnerNetObject"):GetMethod("get_AmOwner", 0)
        :cast({ ret = "bool", args = { "ptr" } })

    local ticks = 0
    BOMBA.HOOK(PlayerPhysics:GetMethod("FixedUpdate", 0), { ret = "void", args = { "ptr" } },
        function(instance)
            local mine = get_AmOwnerARS:Call(instance)
            ticks = ticks + 1
            if ticks >= 25 then  -- check twice a second, no need for every tick
                ticks = 0
                pcall(check_tick, instance, mine)
            end
            return BOMBA.call_original(instance)
        end)

    function DrawImGui(width, height)
        ImGui.SetNextWindowSize({ 420, 420 }, ImGui.Cond_Once)
        if ImGui.Begin("Anti Rejoin Spam", ImGui.WindowFlags_AlwaysAutoResize) then
            ARS.enabled = ImGui.Checkbox("Enabled##arsenabled", ARS.enabled)

            ImGui.Spacing()
            ImGui.PushItemWidth(240)
            ARS.maxRejoins = ImGui.SliderInt("Max rejoins before ban##arsmax", ARS.maxRejoins, 1, 10)
            ImGui.PopItemWidth()

            ImGui.Spacing()
            ImGui.Text("host right now: " .. tostring(amHost()))
            ImGui.TextWrapped("status: " .. tostring(ARS.status))

            ImGui.Spacing()
            ImGui.Text("Log:")
            for _, line in ipairs(ARS.log) do
                ImGui.TextWrapped(line)
            end

            ImGui.Spacing()
            ImGui.TextWrapped("Host only. Counts joins per account (Puid, not client id) for THIS lobby session only; bans once an account exceeds the slider. The host account itself is never banned.")
        end
        ImGui.TouchRectCurrentWindow()
        ImGui.End()
    end
end

return "anti_rejoin_spam loaded"
end

-- =====================================================================
-- SCRIPT: Platform Spoofer
-- =====================================================================
local function load_Spoofer()
-- Platform Spoofer by @oclrue
LOGD("Platform spoofer loaded - by @oclrue")

---------------------------------------------------------------------
-- Settings
---------------------------------------------------------------------
local ENABLED       = true
local PLATFORM      = 10
local XBOX_NAME     = "CosmicVoid7"
local XBOX_ID       = 2584878536129841
local PSN_NAME      = "PlayerOne"
local PSN_ID        = 1234567890123456
local SWITCH_NAME   = "StargazerS"
local GENERIC_NAME  = "TESTNAME"
local ENDLESS_GAME  = false
local CUSTOM_NAME   = "StargazerS"
local AUTO_COLOR    = true
local ACCENT        = {0.0, 0.45, 1.0, 1.0}

---------------------------------------------------------------------
-- Guard
---------------------------------------------------------------------
if PSPOOF_LOADED then
    return "Platform spoofer already loaded"
end

---------------------------------------------------------------------
-- State
---------------------------------------------------------------------
PSPOOF = {
    enabled    = ENABLED,
    platform   = PLATFORM,
    xboxName   = XBOX_NAME,
    xboxId     = XBOX_ID,
    xboxIdText = tostring(XBOX_ID),
    psnName    = PSN_NAME,
    psnId      = PSN_ID,
    psnIdText  = tostring(PSN_ID),
    switchName = SWITCH_NAME,
    endless    = ENDLESS_GAME,
    hidden     = false,
    nameOn     = false,
    customName = CUSTOM_NAME,
    allOn      = false,
    localData  = false,
    localName  = false,
    localType  = false,
    installed  = {},
    autoColor  = AUTO_COLOR,
    accent     = ACCENT,
    prev       = nil,
    mine       = nil
}

local PLATFORMS = {
    "StandaloneEpicPC",
    "StandaloneSteamPC",
    "StandaloneMac",
    "StandaloneWin10",
    "StandaloneItch",
    "IPhone",
    "Android",
    "Switch",
    "Xbox",
    "Playstation"
}

local P_WIN10       = 4
local P_SWITCH      = 8
local P_XBOX        = 9
local P_PLAYSTATION = 10

local OFF = { platform = 0x10, name = 0x18, xbox = 0x20, psn = 0x28 }

---------------------------------------------------------------------
-- Resolve
---------------------------------------------------------------------
local PSD = BOMBA.Class("", "PlatformSpecificData")
local SerializeRaw = PSD:GetMethod("Serialize", 1)

local XboxField = nil
local PsnField  = nil

local okX, fx = pcall(function() return PSD:GetField("XboxPlatformId"):cast("ulong") end)
if okX then XboxField = fx end
local okP, fp = pcall(function() return PSD:GetField("PsnPlatformId"):cast("ulong") end)
if okP then PsnField = fp end

---------------------------------------------------------------------
-- Spoof logic
---------------------------------------------------------------------
local function writeU64(field, instance, offset, value)
    local done = false
    if field ~= nil then
        done = pcall(function() field:Set(instance, value) end)
    end
    if not done then
        local low = value % 4294967296
        local high = math.floor(value / 4294967296)
        if low >= 2147483648 then
            low = low - 4294967296
        end
        BOMBA.write_int(instance, offset, low)
        BOMBA.write_int(instance, offset + 4, high)
    end
end

local function setName(instance, text)
    BOMBA.write_ptr(instance, OFF.name, BOMBA.CreateMonoString(text))
end

local function profileName()
    local p = PSPOOF.platform
    if PSPOOF.nameOn and PSPOOF.customName ~= "" then
        return PSPOOF.customName
    end
    if p == P_XBOX then
        return PSPOOF.xboxName
    elseif p == P_PLAYSTATION then
        return PSPOOF.psnName
    elseif p == P_SWITCH then
        return PSPOOF.switchName
    end
    return GENERIC_NAME
end

local function applyProfile(instance)
    local p = PSPOOF.platform
    BOMBA.write_int(instance, OFF.platform, p)

    if p == P_WIN10 then
        setName(instance, GENERIC_NAME)
        writeU64(XboxField, instance, OFF.xbox, PSPOOF.xboxId)
        writeU64(PsnField, instance, OFF.psn, 0)
    elseif p == P_XBOX then
        setName(instance, PSPOOF.xboxName)
        writeU64(XboxField, instance, OFF.xbox, PSPOOF.xboxId)
        writeU64(PsnField, instance, OFF.psn, 0)
    elseif p == P_PLAYSTATION then
        setName(instance, PSPOOF.psnName)
        writeU64(XboxField, instance, OFF.xbox, 0)
        writeU64(PsnField, instance, OFF.psn, PSPOOF.psnId)
    elseif p == P_SWITCH then
        setName(instance, PSPOOF.switchName)
        writeU64(XboxField, instance, OFF.xbox, 0)
        writeU64(PsnField, instance, OFF.psn, 0)
    else
        setName(instance, GENERIC_NAME)
        writeU64(XboxField, instance, OFF.xbox, 0)
        writeU64(PsnField, instance, OFF.psn, 0)
    end

    if PSPOOF.nameOn and PSPOOF.customName ~= "" then
        setName(instance, PSPOOF.customName)
    end
end

function PSPOOF_Serialize(instance, writer)
    if PSPOOF.enabled and instance ~= nil and instance ~= 0 then
        pcall(applyProfile, instance)
    end
    return BOMBA.call_original(instance, writer)
end

if SerializeRaw ~= nil then
    BOMBA.HOOK(SerializeRaw, {
        ret = "void",
        args = {"ptr", "ptr"}
    }, PSPOOF_Serialize)
end

---------------------------------------------------------------------
-- All players
---------------------------------------------------------------------
function PSPOOF_Deserialize(instance, reader)
    BOMBA.call_original(instance, reader)
    if PSPOOF.allOn and PSPOOF.enabled and instance ~= nil and instance ~= 0 then
        pcall(applyProfile, instance)
    end
end

local function installAll()
    if PSPOOF.installed.all then
        return
    end
    PSPOOF.installed.all = true
    local m = PSD:GetMethod("Deserialize", 1)
    if m ~= nil then
        pcall(BOMBA.HOOK, m, {
            ret = "void",
            args = {"ptr", "ptr"}
        }, PSPOOF_Deserialize)
    end
end

---------------------------------------------------------------------
-- Local client
---------------------------------------------------------------------
local Constants = BOMBA.Class("", "Constants")

function PSPOOF_GetPlatformData()
    local result = BOMBA.call_original()
    if PSPOOF.localData and PSPOOF.enabled and result ~= nil and result ~= 0 then
        pcall(applyProfile, result)
    end
    return result
end

function PSPOOF_GetPlatformName()
    local original = BOMBA.call_original()
    if PSPOOF.localName and PSPOOF.enabled then
        return BOMBA.CreateMonoString(profileName())
    end
    return original
end

function PSPOOF_GetPlatformType()
    local original = BOMBA.call_original()
    if PSPOOF.localType and PSPOOF.enabled then
        return PSPOOF.platform
    end
    return original
end

local LOCAL_HOOKS = {
    data = {
        {"GetPlatformData", "ptr", PSPOOF_GetPlatformData}
    },
    name = {
        {"GetPlatformName", "ptr", PSPOOF_GetPlatformName},
        {"GetCurrentPlatformName", "ptr", PSPOOF_GetPlatformName}
    },
    type = {
        {"GetPlatformType", "int", PSPOOF_GetPlatformType}
    }
}

local function installLocal(key)
    if PSPOOF.installed[key] then
        return
    end
    PSPOOF.installed[key] = true
    for _, h in ipairs(LOCAL_HOOKS[key]) do
        local m = Constants:GetMethod(h[1], 0)
        if m ~= nil then
            pcall(BOMBA.HOOK, m, { ret = h[2], args = {} }, h[3])
        end
    end
end

local function localToggle(label, key, field)
    local v = ImGui.Checkbox(label, PSPOOF[field])
    if v and not PSPOOF[field] then
        installLocal(key)
    end
    PSPOOF[field] = v
end

---------------------------------------------------------------------
-- Endless game
---------------------------------------------------------------------
function PSPOOF_CheckEndCriteria(instance)
    if PSPOOF.endless then
        return
    end
    return BOMBA.call_original(instance)
end

local function hookEndless(className)
    local cls = BOMBA.Class("", className)
    local m = cls and cls:GetMethod("CheckEndCriteria", 0)
    if m == nil then
        return
    end
    BOMBA.HOOK(m, {
        ret = "void",
        args = {"ptr"}
    }, PSPOOF_CheckEndCriteria)
end

hookEndless("LogicGameFlowNormal")
hookEndless("LogicGameFlowHnS")

---------------------------------------------------------------------
-- Menu
---------------------------------------------------------------------
local SHORT = {"Epic", "Steam", "Mac", "Win10", "Itch", "iOS", "Android", "Switch", "Xbox", "PS"}

local PLAT_COLORS = {
    {0.45, 0.45, 0.55, 1.0},
    {0.12, 0.42, 0.65, 1.0},
    {0.65, 0.65, 0.72, 1.0},
    {0.00, 0.47, 0.84, 1.0},
    {0.92, 0.25, 0.35, 1.0},
    {0.45, 0.50, 0.95, 1.0},
    {0.20, 0.78, 0.38, 1.0},
    {0.92, 0.12, 0.18, 1.0},
    {0.10, 0.62, 0.16, 1.0},
    {0.00, 0.35, 0.90, 1.0}
}

local DIM   = {0.60, 0.65, 0.75, 1.0}
local GREEN = {0.25, 0.90, 0.45, 1.0}
local RED   = {1.00, 0.30, 0.30, 1.0}

local function shade(c, k)
    return {math.min(c[1] * k, 1.0), math.min(c[2] * k, 1.0), math.min(c[3] * k, 1.0), c[4]}
end

local function themeColor()
    if PSPOOF.autoColor then
        return PLAT_COLORS[PSPOOF.platform]
    end
    return PSPOOF.accent
end

local function styledButton(label, color, size)
    ImGui.PushStyleColor(ImGui.Col_Button, color)
    ImGui.PushStyleColor(ImGui.Col_ButtonHovered, shade(color, 1.25))
    ImGui.PushStyleColor(ImGui.Col_ButtonActive, shade(color, 0.8))
    local clicked = ImGui.Button(label, size)
    ImGui.PopStyleColor(3)
    return clicked
end

local function coloredText(text, color)
    ImGui.PushStyleColor(ImGui.Col_Text, color)
    ImGui.Text(text)
    ImGui.PopStyleColor()
end

local function parseId(text)
    local n = tonumber(text)
    if n == nil then
        return nil
    end
    return math.floor(n)
end

local function drawHeader(color)
    coloredText("PLATFORM SPOOFER", color)
    ImGui.SameLine()
    if PSPOOF.enabled then
        coloredText("[ ACTIVE ]", GREEN)
    else
        coloredText("[ OFF ]", RED)
    end
    coloredText("as  " .. tostring(PLATFORMS[PSPOOF.platform]), DIM)
    ImGui.SameLine()
    if styledButton("Hide##hide", {0.16, 0.18, 0.24, 1.0}, {60, 22}) then
        PSPOOF.hidden = true
    end
    ImGui.Separator()
end

local function drawPlatform(color)
    PSPOOF.enabled = ImGui.Checkbox("Spoof platform##en", PSPOOF.enabled)

    ImGui.Spacing()
    local allNew = ImGui.Checkbox("Show all players as this platform (host)##al", PSPOOF.allOn)
    if allNew and not PSPOOF.allOn then
        installAll()
    end
    PSPOOF.allOn = allNew

    ImGui.Spacing()
    coloredText("Local client (off by default)", DIM)
    localToggle("Platform data##ld", "data", "localData")
    localToggle("Platform name##ln", "name", "localName")
    localToggle("Platform type (risky)##lt", "type", "localType")

    ImGui.Spacing()

    ImGui.PushItemWidth(220)
    local newIndex, changed = ImGui.Combo("Platform##pl", PSPOOF.platform, PLATFORMS)
    if changed then
        PSPOOF.platform = newIndex
    end
    ImGui.PopItemWidth()

    ImGui.Spacing()
    local p = PSPOOF.platform

    ImGui.PushItemWidth(220)
    if p == P_XBOX then
        PSPOOF.xboxName = ImGui.InputText("Gamertag##xn", PSPOOF.xboxName, 32)
    elseif p == P_PLAYSTATION then
        PSPOOF.psnName = ImGui.InputText("PSN name##pn", PSPOOF.psnName, 32)
    elseif p == P_SWITCH then
        PSPOOF.switchName = ImGui.InputText("Switch name##sn", PSPOOF.switchName, 32)
    end

    if p == P_XBOX or p == P_WIN10 then
        local text, idChanged = ImGui.InputText("Xbox ID##xi", PSPOOF.xboxIdText, 24)
        if idChanged then
            PSPOOF.xboxIdText = text
            local id = parseId(text)
            if id ~= nil and id > 0 then
                PSPOOF.xboxId = id
            end
        end
    end

    if p == P_PLAYSTATION then
        local ptext, pChanged = ImGui.InputText("PSN ID##pi", PSPOOF.psnIdText, 24)
        if pChanged then
            PSPOOF.psnIdText = ptext
            local pid = parseId(ptext)
            if pid ~= nil and pid > 0 then
                PSPOOF.psnId = pid
            end
        end
    end
    PSPOOF.nameOn = ImGui.Checkbox("Custom platform name##cn", PSPOOF.nameOn)
    if PSPOOF.nameOn then
        PSPOOF.customName = ImGui.InputText("Name##cnv", PSPOOF.customName, 32)
    end
    ImGui.PopItemWidth()

    ImGui.Separator()
    ImGui.PushStyleColor(ImGui.Col_Text, DIM)
    ImGui.TextWrapped("Applies when you create or join a lobby. Rejoin after changing.")
    ImGui.PopStyleColor()
end

local function drawGame(color)
    coloredText("Endless game", DIM)
    ImGui.Spacing()

    local label = "ENABLE##eg"
    local btnColor = {0.16, 0.18, 0.24, 1.0}
    if PSPOOF.endless then
        label = "ENABLED##eg"
        btnColor = GREEN
    end

    if styledButton(label, btnColor, {160, 40}) then
        PSPOOF.endless = not PSPOOF.endless
    end

    ImGui.Spacing()
    if PSPOOF.endless then
        coloredText("ON - the game never ends", GREEN)
    else
        coloredText("OFF", RED)
    end
end

local function drawTheme(color)
    coloredText("Colors", DIM)
    ImGui.Spacing()

    PSPOOF.autoColor = ImGui.Checkbox("Match the platform color##ac", PSPOOF.autoColor)

    if not PSPOOF.autoColor then
        ImGui.PushItemWidth(240)
        PSPOOF.accent = ImGui.ColorEdit4("Accent##ac4", PSPOOF.accent)
        ImGui.PopItemWidth()
    end
end

function PSPOOF_Draw(width, height)
    local color = themeColor()

    if PSPOOF.hidden then
        ImGui.SetNextWindowPos({20, 20}, ImGui.Cond_FirstUseEver)
        if ImGui.Begin("PS##restore", ImGui.WindowFlags_AlwaysAutoResize) then
            if styledButton("Show menu##show", color, {90, 28}) then
                PSPOOF.hidden = false
            end
        end
        ImGui.TouchRectCurrentWindow()
        ImGui.End()
        return
    end

    ImGui.SetNextWindowSize({400, 350}, ImGui.Cond_Once)
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)

    ImGui.PushStyleColor(ImGui.Col_WindowBg, {0.06, 0.07, 0.10, 0.96})
    ImGui.PushStyleColor(ImGui.Col_Text, {0.92, 0.94, 1.0, 1.0})

    if ImGui.Begin("Platform Spoofer", ImGui.WindowFlags_NoCollapse) then
        drawHeader(color)

        if ImGui.BeginTabBar("pspoof_tabs") then
            if ImGui.BeginTabItem("Platform") then
                drawPlatform(color)
                ImGui.EndTabItem()
            end
            if ImGui.BeginTabItem("Game") then
                drawGame(color)
                ImGui.EndTabItem()
            end
            if ImGui.BeginTabItem("Theme") then
                drawTheme(color)
                ImGui.EndTabItem()
            end
            ImGui.EndTabBar()
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
    ImGui.PopStyleColor(2)
end

function PSPOOF_Chain(width, height)
    if PSPOOF.prev ~= nil then
        pcall(PSPOOF.prev, width, height)
    end
    pcall(PSPOOF_Draw, width, height)
end

if DrawImGui ~= PSPOOF.mine then
    PSPOOF.prev = DrawImGui
end

PSPOOF.mine = PSPOOF_Chain
DrawImGui = PSPOOF_Chain

PSPOOF_LOADED = true
return "Platform spoofer + endless game loaded - by @oclrue"
end

-- =====================================================================
-- SCRIPT: Disable Kill
-- =====================================================================
local function load_DisableKill()
---------------------------------------------------------------------
-- disable_kill_host.lua
-- Host-side kill blocker. Hooks PlayerControl.MurderPlayer and
-- swallows the call when disabled, so the original never runs and
-- no death is processed for anyone in the match.
--
-- Pattern (hook signature, BOMBA.Class/GetMethod/cast/HOOK) copied
-- directly from example6.lua's confirmed-working MurderPlayer hook.
---------------------------------------------------------------------
LOGD("disable_kill_host loading")
if DKH_LOADED then return "disable_kill_host already loaded" end
DKH_LOADED = true

local function isNull(p) return p == nil or p == 0 end
local function validPtr(p) return not isNull(p) end

local function try(fn, ...)
    local ok, r = pcall(fn, ...)
    if ok then return r end
    return nil
end

local function method(c, name, argc, sig)
    if not c then return nil end
    local m = try(function() return c:GetMethod(name, argc) end)
    if m and sig then m = try(function() return m:cast(sig) end) end
    return m
end

local function field(c, name)
    if not c then return nil end
    local f = try(function() return c:GetField(name) end)
    if f then f = try(function() return f:cast("ptr") end) end
    return f
end

local function cls(name) return try(BOMBA.Class, "", name) end

---------------------------------------------------------------------
-- Resolve
---------------------------------------------------------------------
local PC  = cls("PlayerControl")
local AUC = cls("AmongUsClient")

local MurderM    = method(PC,  "MurderPlayer", 2, { ret = "void", args = {"ptr", "ptr", "int"} })
local LocalField = field(PC, "LocalPlayer")
local AmHostM    = method(AUC, "get_AmHost", 0, { ret = "bool", args = {"ptr"} })
local ClientField= field(AUC, "Instance")

local resolvedOK = (MurderM ~= nil)
if not resolvedOK then
    LOGD("disable_kill_host: MurderPlayer did not resolve")
end

---------------------------------------------------------------------
-- State
---------------------------------------------------------------------
local DKH = {
    blocking = true,     -- kills OFF by default once loaded
    hidden   = false,
    host     = false,
    blocked  = 0,
    status   = resolvedOK and "ready" or "FAIL: MurderPlayer not resolved",
    accent   = {0.95, 0.30, 0.25, 1.0},
    prev     = nil,
    mine     = nil,
}

local function isHost()
    local client = ClientField and ClientField:GetStatic()
    if isNull(client) or AmHostM == nil then return false end
    local ok, r = pcall(AmHostM.Call, AmHostM, client)
    return ok and (r == true or r == 1)
end

---------------------------------------------------------------------
-- Hook — swallow the kill when blocking is on
---------------------------------------------------------------------
function DKH_Murder(instance, target, flags)
    if DKH.blocking then
        DKH.blocked = DKH.blocked + 1
        DKH.status = "blocked a kill (" .. tostring(DKH.blocked) .. " total)"
        -- do NOT call BOMBA.call_original — the murder never executes,
        -- no RpcMurderPlayer broadcast goes out, nobody dies.
        return
    end
    return BOMBA.call_original(instance, target, flags)
end

if resolvedOK then
    local ok, err = pcall(BOMBA.HOOK, MurderM, { ret = "void", args = {"ptr","ptr","int"} }, DKH_Murder)
    if not ok then
        DKH.status = "FAIL hook: " .. tostring(err)
        LOGD("disable_kill_host hook failed: " .. tostring(err))
    end
end

---------------------------------------------------------------------
-- Menu
---------------------------------------------------------------------
local DIM   = {0.60, 0.65, 0.75, 1.0}
local GREEN = {0.25, 0.90, 0.45, 1.0}
local RED   = {1.00, 0.30, 0.30, 1.0}

local function shade(c, k)
    return {math.min(c[1]*k,1), math.min(c[2]*k,1), math.min(c[3]*k,1), 1}
end

local function btn(label, color, size)
    ImGui.PushStyleColor(ImGui.Col_Button,        color)
    ImGui.PushStyleColor(ImGui.Col_ButtonHovered, shade(color, 1.25))
    ImGui.PushStyleColor(ImGui.Col_ButtonActive,  shade(color, 0.80))
    local clicked = ImGui.Button(label, size)
    ImGui.PopStyleColor(3)
    return clicked
end

local function dim(text)
    ImGui.PushStyleColor(ImGui.Col_Text, DIM)
    ImGui.Text(text)
    ImGui.PopStyleColor()
end

function DKH_Draw(w, h)
    DKH.host = isHost()
    local color = DKH.accent

    if DKH.hidden then
        ImGui.SetNextWindowPos({20, 20}, ImGui.Cond_FirstUseEver)
        if ImGui.Begin("DKH##hide", ImGui.WindowFlags_AlwaysAutoResize) then
            if btn("Show##dkhs", color, {90, 28}) then DKH.hidden = false end
        end
        ImGui.TouchRectCurrentWindow()
        ImGui.End()
        return
    end

    ImGui.SetNextWindowSize({360, 260}, ImGui.Cond_Once)
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)
    ImGui.PushStyleColor(ImGui.Col_WindowBg, {0.06, 0.07, 0.10, 0.96})
    ImGui.PushStyleColor(ImGui.Col_Text,     {0.92, 0.94, 1.00, 1.00})

    if ImGui.Begin("Disable Kill (Host)", ImGui.WindowFlags_NoCollapse) then

        ImGui.Text("Kill Blocker")
        ImGui.SameLine()
        if DKH.host then
            ImGui.PushStyleColor(ImGui.Col_Text, GREEN); ImGui.Text("[ HOST ]"); ImGui.PopStyleColor()
        else
            ImGui.PushStyleColor(ImGui.Col_Text, RED);   ImGui.Text("[ NOT HOST ]"); ImGui.PopStyleColor()
        end
        ImGui.SameLine()
        if btn("Hide##dkhh", {0.16,0.18,0.24,1}, {55, 20}) then DKH.hidden = true end
        ImGui.Separator()

        if not DKH.host then
            dim("You must be host for this to block kills for")
            dim("everyone. On a client, blocking only prevents")
            dim("YOU from murdering — others still can.")
            ImGui.Separator()
        end

        DKH.blocking = ImGui.Checkbox("Block all kills##dkhb", DKH.blocking)
        ImGui.Spacing()

        if DKH.blocking then
            ImGui.PushStyleColor(ImGui.Col_Text, GREEN)
            ImGui.Text("Kills are DISABLED")
            ImGui.PopStyleColor()
        else
            ImGui.PushStyleColor(ImGui.Col_Text, RED)
            ImGui.Text("Kills are ALLOWED")
            ImGui.PopStyleColor()
        end

        ImGui.Separator()
        dim(DKH.status)
        ImGui.Text("blocked total: " .. tostring(DKH.blocked))

        ImGui.Spacing()
        if btn("Reset counter##dkhrc", {0.16,0.18,0.24,1}, {140, 26}) then
            DKH.blocked = 0
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
    ImGui.PopStyleColor(2)
end

function DKH_Chain(w, h)
    if DKH.prev ~= nil then pcall(DKH.prev, w, h) end
    pcall(DKH_Draw, w, h)
end

if DrawImGui ~= DKH.mine then DKH.prev = DrawImGui end
DKH.mine  = DKH_Chain
DrawImGui = DKH_Chain

LOGD("disable_kill_host loaded OK")
return "disable_kill_host loaded"
end

-- =====================================================================
-- SCRIPT: Pet Player
-- =====================================================================
local function load_PetPlayer()
-- pet_player.lua  (v20, pet speed slider goes down to 0.01)
-- Repeatedly sends the game's real Pet RPC aimed at the chosen player, so
-- everyone else sees your character petting them.
--
-- This is the version confirmed working: RpcPet and RpcCancelPet, the only
-- two calls that tested crash-free. Everything added after that point,
-- zeroing velocity, pinning NetTransform.lastPosition, was an attempt to
-- hold your character perfectly still while petting, matching Hydra's own
-- behavior. Each attempt introduced a new, different problem (drift, then
-- snapping to spawn, then the pet flickering in and out), which points at
-- those position/velocity writes fighting other engine systems I cannot see
-- running on your device, not at a single offset being wrong. Rather than
-- keep guessing and risking new instability, this version drops all of that
-- and keeps only what is confirmed solid: the real network call.
--
-- Trade-off: your character CAN walk around while petting is on, unlike
-- Hydra, which holds the local player still. The pet animation itself, sent
-- to the target and every other player, is unaffected either way.
--
-- From dump.text:
--   PlayerControl.NetTransform (via BOMBA Field API) -> CustomNetworkTransform,
--       lastPosition read at 0x64/0x68 (read-only here, never written)
--   PlayerPhysics.RpcPet(Vector2 pos, Vector2 petPos)   confirmed safe
--   PlayerPhysics.RpcCancelPet()                        confirmed safe

local state = {
    enabled = false,
    petDelay = 0.60,   -- seconds between each pet send, Hydra's own default, lower = faster
    xOffset = 0.0,         -- manual left/right offset from the target
    heightOffset = 0.3,    -- manual up/down offset from the target
    mode = "manual",        -- "manual", "sweep", "circle", "square"
    sweepRange = 0.5,       -- how far the auto sweep/circle/square travels
    sweepSpeed = 1.0,       -- motion speed, roughly cycles per second
    sweepTime = 0.0,
    target = 0,
    count = 0,
    names = {},
    wantRefresh = false,   -- player list only reloads when this button is pressed
    timer = 0.0,
    status = "idle",
}

local PlayerControl = BOMBA.Class("", "PlayerControl")
local PlayerPhysics = BOMBA.Class("", "PlayerPhysics")
local InnerNetObject = BOMBA.Class("InnerNet", "InnerNetObject")
local NPI = BOMBA.Class("", "NetworkedPlayerInfo")

local all_players = PlayerControl:GetField("AllPlayerControls"):cast("ptr")
local f_netTransform = PlayerControl:GetField("NetTransform"):cast("ptr")

local get_AmOwner = InnerNetObject:GetMethod("get_AmOwner", 0)
    :cast({ ret = "bool", args = { "ptr" } })

local get_Data = PlayerControl:GetMethod("get_Data", 0)
    :cast({ ret = "ptr", args = { "ptr" } })

local get_PlayerName = NPI:GetMethod("get_PlayerName", 0)
    :cast({ ret = "string", args = { "ptr" } })

local RpcPet = PlayerPhysics:GetMethod("RpcPet", 2)
    :cast({ ret = "void", args = { "ptr", "float", "float", "float", "float" } })

local RpcCancelPet = PlayerPhysics:GetMethod("RpcCancelPet", 0)
    :cast({ ret = "void", args = { "ptr" } })

local function alive(obj)
    if obj == nil or obj == 0 then
        return false
    end
    local native = BOMBA.read_ptr(obj, 0x10)
    return native ~= nil and native ~= 0
end

local function true_position(netTransform)
    return BOMBA.read_float(netTransform, 0x64), BOMBA.read_float(netTransform, 0x68)
end

local function player_count()
    local list = all_players:GetStatic()
    if list == nil or list == 0 then
        return 0
    end
    return BOMBA.read_int(list, 0x18)
end

local function player_at(index)
    local list = all_players:GetStatic()
    if list == nil or list == 0 or index < 0 then
        return nil
    end
    if index >= BOMBA.read_int(list, 0x18) then
        return nil
    end
    local items = BOMBA.read_ptr(list, 0x10)
    if items == nil or items == 0 then
        return nil
    end
    local p = BOMBA.read_ptr(items, 0x20 + index * 8)
    if not alive(p) then
        return nil
    end
    return p
end

local function name_of(pc)
    if not alive(pc) then
        return "?"
    end
    local data = get_Data:Call(pc)
    if data == nil or data == 0 then
        return "?"
    end
    return get_PlayerName:Call(data) or "?"
end

local prev_enabled = false

local function on_toggle(physics, now)
    if now == prev_enabled then
        return
    end
    prev_enabled = now
    state.status = now and "petting on" or "petting off"
    if not now then
        RpcCancelPet:Call(physics)
    end
end

function PlayerPhysics_FixedUpdate(instance)
    local result = BOMBA.call_original(instance)

    -- The player list used to refresh every tick, including during a lobby
    -- transition, when the old list and its players are being destroyed.
    -- That is what crashed the game. It now only refreshes when the
    -- "Refresh players" button is pressed, which you do once you are
    -- actually in a lobby.
    if state.wantRefresh then
        state.wantRefresh = false
        state.count = player_count()
        local names = {}
        for i = 0, state.count - 1 do
            names[i] = name_of(player_at(i))
        end
        state.names = names
    end

    if not get_AmOwner:Call(instance) then
        return result
    end

    on_toggle(instance, state.enabled)

    if not state.enabled then
        return result
    end

    local me = BOMBA.read_ptr(instance, 0x68)   -- PlayerPhysics.myPlayer
    local target = player_at(state.target)
    if not alive(me) or target == nil then
        state.status = "no player at index " .. state.target
        return result
    end

    state.timer = state.timer + (1.0 / 50.0)
    if state.timer < state.petDelay then
        return result
    end
    state.timer = 0.0

    local targetNet = f_netTransform:Get(target)
    local myNet = f_netTransform:Get(me)
    if not alive(targetNet) or not alive(myNet) then
        return result
    end

    local tx, ty = true_position(targetNet)
    local mx, my = true_position(myNet)

    local xOff, yOff

    if state.mode == "manual" then
        xOff = state.xOffset
        yOff = state.heightOffset

    elseif state.mode == "sweep" then
        state.sweepTime = state.sweepTime + (1.0 / 50.0) * state.sweepSpeed
        xOff = math.sin(state.sweepTime) * state.sweepRange
        yOff = state.heightOffset

    elseif state.mode == "circle" then
        state.sweepTime = state.sweepTime + (1.0 / 50.0) * state.sweepSpeed
        xOff = math.cos(state.sweepTime) * state.sweepRange
        yOff = state.heightOffset + math.sin(state.sweepTime) * state.sweepRange

    elseif state.mode == "square" then
        -- trace the 4 sides in order, 0..1 progress per side, 4 sides total
        state.sweepTime = state.sweepTime + (1.0 / 50.0) * state.sweepSpeed
        local t = state.sweepTime % 4.0
        local side = math.floor(t)
        local p = t - side          -- 0..1 along the current side
        local r = state.sweepRange
        if side == 0 then
            xOff, yOff = -r + 2 * r * p, -r              -- bottom: left -> right
        elseif side == 1 then
            xOff, yOff = r, -r + 2 * r * p                -- right: bottom -> top
        elseif side == 2 then
            xOff, yOff = r - 2 * r * p, r                 -- top: right -> left
        else
            xOff, yOff = -r, r - 2 * r * p                -- left: top -> bottom
        end
        yOff = yOff + state.heightOffset

    else
        xOff = state.xOffset
        yOff = state.heightOffset
    end

    local petX = tx + xOff
    local petY = ty + yOff

    RpcPet:Call(instance, mx, my, petX, petY)
    state.status = "petting " .. (state.names[state.target] or "?") .. " (visible to others, not your own screen)"

    return result
end

BOMBA.HOOK(PlayerPhysics:GetMethod("FixedUpdate", 0), {
    ret = "void",
    args = { "ptr" }
}, PlayerPhysics_FixedUpdate)

function DrawImGui(width, height)
    ImGui.SetNextWindowSize({ 420, 300 }, ImGui.Cond_Once)

    if ImGui.Begin("Pet player", ImGui.WindowFlags_NoCollapse) then
        if ImGui.Button("Refresh players", { 400, 40 }) then
            state.wantRefresh = true
        end
        ImGui.Text("players: " .. tostring(state.count))

        local top = math.max(state.count - 1, 0)
        state.target = ImGui.SliderInt("Player", state.target, 0, top)
        ImGui.Text("selected: " .. tostring(state.names[state.target] or "?"))

        state.petDelay = ImGui.SliderFloat("Pet speed (lower = faster)", state.petDelay, 0.01, 2.0, "%.3f")
        state.petDelay = ImGui.InputFloat("Pet speed value", state.petDelay)

        state.heightOffset = ImGui.SliderFloat("Hand height (Y)", state.heightOffset, -50.0, 50.0, "%.2f")
        state.heightOffset = ImGui.InputFloat("Y value", state.heightOffset)

        ImGui.Text("-- motion --")
        local manualOn = ImGui.Checkbox("Manual X/Y", state.mode == "manual")
        if manualOn then state.mode = "manual" end
        local sweepOn = ImGui.Checkbox("Auto left/right", state.mode == "sweep")
        if sweepOn then state.mode = "sweep" end
        local circleOn = ImGui.Checkbox("Auto circle", state.mode == "circle")
        if circleOn then state.mode = "circle" end
        local squareOn = ImGui.Checkbox("Auto square", state.mode == "square")
        if squareOn then state.mode = "square" end

        if state.mode == "manual" then
            state.xOffset = ImGui.SliderFloat("Hand left/right (X)", state.xOffset, -50.0, 50.0, "%.2f")
            state.xOffset = ImGui.InputFloat("X value", state.xOffset)
        else
            state.sweepRange = ImGui.SliderFloat("Motion size", state.sweepRange, 0.0, 50.0, "%.2f")
            state.sweepRange = ImGui.InputFloat("Motion size value", state.sweepRange)
            state.sweepSpeed = ImGui.SliderFloat("Motion speed", state.sweepSpeed, 0.1, 50.0, "%.2f")
            state.sweepSpeed = ImGui.InputFloat("Motion speed value", state.sweepSpeed)
        end

        state.enabled = ImGui.Checkbox("Pet them", state.enabled)

        ImGui.Text("status: " .. state.status)
        ImGui.TextWrapped("Your character can still walk while this is on. Position-locking was removed, it caused worse problems than free movement.")
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

return "pet_player.lua v20 loaded"
end

-- =====================================================================
-- SCRIPT: Lobby Extender
-- =====================================================================
local function load_LobbyExtender()
-- Among Us (Unity IL2CPP, Android) | BOMBA Lua API | Lobby Settings Extender (keypad)
--
-- CHANGE FROM THE ORIGINAL: the "Max multiplier" SLIDER is replaced with a
-- number keypad (0-9, ., backspace, Clear, OK), the same control used in
-- the Role Editor script. Tap the "Max multiplier" field, type the number,
-- press OK. Everything else -- the hook, the range math, the other two
-- checkboxes, the warnings -- is unchanged.
--
-- Widens the number settings in the host lobby settings screen, so a slider that
-- normally stops at its maximum can go several times higher, and can go down to zero. The maximum multiplier slider goes up to 1,000,000x.
--
-- Host tool: only the host gets the editable settings screen, so it only matters when
-- you host. Everything stays in your own lobby, and the other players simply get
-- whatever values you save.
--
-- How it works (names checked in your dump.cs)
--   Every number setting in the screen is a NumberOption. NumberOption.SetUpFromData is
--   hooked. After the game has set the option up, the script edits its ValidRange (a
--   FloatRange object at 0x70: min at 0x10, max at 0x14):
--       new max = original max x "Max multiplier"
--       new min = 0 when "Lower the minimum to 0" is on
--   and, when "Scale the step size" is on, Increment (float at 0x68) is multiplied by the
--   same number, so the plus and minus buttons do not take forever.
--   The original range is remembered, so opening the screen again never makes the range
--   grow twice. Setting the multiplier back to 1 and turning the minimum switch off
--   gives you the normal ranges the next time the screen is built.
--
-- To apply a change: close the lobby settings screen and open it again. The screen is
-- built when it opens, and that is when the hook runs.
--
-- Limits and honest warnings
--   * Settings that are not a NumberOption (for example the player limit picker) are not
--     touched here.
--   * Very large values can make a match unplayable, and some values (speed, vision)
--     can bother other clients. They are your lobby settings, so check them.
--   * Official servers decide for themselves what settings they accept. If a server
--     refuses an out-of-range value the screen may snap back, and nobody can promise it
--     never counts as a violation there. Private and modded lobbies do not care.
--
-- Style note: written for Polar Patcher. No statement after then on the same line,
-- no inline functions, no bit operators, no length operator.
-- ImGui: Auto resize checkbox (AlwaysAutoResize) and Item width slider
-- (PushItemWidth / PopItemWidth). Nothing is written to files.

EXT = EXT or {
    enabled = true,
    mult = 4.0,
    zeroMin = true,
    scaleStep = true,
    recs = {},
    incSet = {},
    widened = 0,
    status = "idle",
    sel = false,
    buf = "",
    fresh = false,
    autoResize = true,
    itemW = 240,
    installed = false,
    ready = false,
    broken = "",
    prev = nil,
    mine = nil
}

if EXT.autoResize == nil then
    EXT.autoResize = true
end
if EXT.itemW == nil then
    EXT.itemW = 240
end
if EXT.scaleStep == nil then
    EXT.scaleStep = true
end

local SetUpRaw = nil

function EXT_InitBody()
    local NumberOption = BOMBA.Class("", "NumberOption")
    SetUpRaw = NumberOption:GetMethod("SetUpFromData", 2)
end

local EXT_KEYROWS = {
    { "7", "8", "9" },
    { "4", "5", "6" },
    { "1", "2", "3" },
    { ".", "0", "<-" }
}

function EXT_FmtMult(v)
    local s = string.format("%.2f", v)
    s = string.gsub(s, "0+$", "")
    s = string.gsub(s, "%.$", "")
    if s == "" or s == "-" then
        s = "0"
    end
    return s
end

function EXT_CommitBuffer()
    local n = tonumber(EXT.buf)
    if n == nil then
        EXT.status = "Invalid number: " .. tostring(EXT.buf)
        return
    end
    if n < 1.0 then
        n = 1.0
    end
    if n > 1000000.0 then
        n = 1000000.0
    end
    EXT.mult = n
    EXT.buf = EXT_FmtMult(n)
    EXT.status = "Max multiplier = " .. EXT.buf .. "x"
end

function EXT_SelectField()
    EXT.sel = true
    EXT.buf = EXT_FmtMult(EXT.mult)
    EXT.fresh = true
end

function EXT_KeyPress(k)
    if not EXT.sel then
        EXT.status = "Tap the Max multiplier field first, then type."
        return
    end
    if k == "OK" then
        EXT_CommitBuffer()
        EXT.sel = false
        EXT.fresh = false
        return
    end
    if k == "Clear" then
        EXT.buf = ""
        EXT.fresh = false
        return
    end
    if k == "<-" then
        EXT.buf = string.sub(EXT.buf, 1, string.len(EXT.buf) - 1)
        EXT.fresh = false
        return
    end
    if EXT.fresh then
        EXT.buf = ""
        EXT.fresh = false
    end
    if k == "." then
        if string.find(EXT.buf, ".", 1, true) ~= nil then
            return
        end
        if EXT.buf == "" then
            EXT.buf = "0"
        end
    end
    if string.len(EXT.buf) < 9 then
        EXT.buf = EXT.buf .. k
    end
end

function EXT_DrawKeypad()
    if EXT.sel then
        ImGui.Text("Typing: Max multiplier = " .. EXT.buf .. "_")
    else
        ImGui.Text("Tap the field below, then type here")
    end
    local r = 1
    while r <= 4 do
        local c = 1
        while c <= 3 do
            if ImGui.Button(EXT_KEYROWS[r][c], {70, 44}) then
                EXT_KeyPress(EXT_KEYROWS[r][c])
            end
            if c < 3 then
                ImGui.SameLine()
            end
            c = c + 1
        end
        r = r + 1
    end
    if ImGui.Button("Clear", {70, 44}) then
        EXT_KeyPress("Clear")
    end
    ImGui.SameLine()
    if ImGui.Button("OK", {150, 44}) then
        EXT_KeyPress("OK")
    end
end

local function near(a, b)
    local d = a - b
    if d < 0 then
        d = -d
    end
    return d < 0.0001
end

function EXT_Extend(inst)
    local range = BOMBA.read_ptr(inst, 0x70)
    if range == nil or range == 0 then
        return
    end

    local curMin = BOMBA.read_float(range, 0x10)
    local curMax = BOMBA.read_float(range, 0x14)
    if curMin == nil or curMax == nil then
        return
    end

    -- use the remembered original when this range is one we already changed
    local origMin = curMin
    local origMax = curMax
    local rec = EXT.recs[range]
    if rec ~= nil then
        if near(curMin, rec.newMin) and near(curMax, rec.newMax) then
            origMin = rec.origMin
            origMax = rec.origMax
        end
    end

    if origMax <= origMin or origMax > 100000 then
        return
    end

    local newMin = origMin
    if EXT.zeroMin and origMin > 0 then
        newMin = 0.0
    end
    local newMax = origMax * EXT.mult
    if newMax < origMax then
        newMax = origMax
    end

    BOMBA.write_float(range, 0x10, newMin)
    BOMBA.write_float(range, 0x14, newMax)
    EXT.recs[range] = {
        origMin = origMin,
        origMax = origMax,
        newMin = newMin,
        newMax = newMax
    }

    if EXT.scaleStep and EXT.mult > 1.0 then
        local curInc = BOMBA.read_float(inst, 0x68)
        local done = EXT.incSet[inst]
        local skip = false
        if done ~= nil and curInc ~= nil then
            if near(curInc, done) then
                skip = true
            end
        end
        if curInc ~= nil and curInc > 0 and not skip then
            local newInc = curInc * EXT.mult
            BOMBA.write_float(inst, 0x68, newInc)
            EXT.incSet[inst] = newInc
        end
    end

    EXT.widened = EXT.widened + 1
end

function EXT_OnSetUp(instance, data, maskLayer)
    local result = BOMBA.call_original(instance, data, maskLayer)
    if EXT.enabled then
        local ok, err = pcall(EXT_Extend, instance)
        if not ok then
            EXT.status = "error: " .. tostring(err)
        end
    end
    return result
end

local okInit, errInit = pcall(EXT_InitBody)
if okInit then
    EXT.ready = true
    EXT.broken = ""
else
    EXT.ready = false
    EXT.broken = tostring(errInit)
end

if EXT.ready and not EXT.installed then
    BOMBA.HOOK(SetUpRaw, {
        ret = "void",
        args = {"ptr", "ptr", "int"}
    }, EXT_OnSetUp)
    EXT.installed = true
end



function EXT_Draw(width, height)
    if not EXT.autoResize then
        ImGui.SetNextWindowSize({360, 300}, ImGui.Cond_Once)
    end
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)

    local flags = ImGui.WindowFlags_NoCollapse
    if EXT.autoResize then
        flags = flags + ImGui.WindowFlags_AlwaysAutoResize
    end

    if ImGui.Begin("Lobby Settings Extender", flags) then
        EXT.enabled = ImGui.Checkbox("Extend settings ranges##en", EXT.enabled)

        local multLabel = "Max multiplier: " .. EXT_FmtMult(EXT.mult) .. "x"
        if EXT.sel then
            multLabel = "Max multiplier: " .. EXT.buf .. "_"
        end
        if ImGui.Button(multLabel, {EXT.itemW, 44}) then
            EXT_SelectField()
        end
        ImGui.Separator()
        EXT_DrawKeypad()

        EXT.zeroMin = ImGui.Checkbox("Lower the minimum to 0##zm", EXT.zeroMin)
        EXT.scaleStep = ImGui.Checkbox("Scale the step size too##ss", EXT.scaleStep)

        ImGui.Separator()
        ImGui.TextWrapped("To apply a change: close the lobby settings screen and open it again. Multiplier 1 with the minimum switch off gives the normal ranges back.")
        ImGui.Text("settings widened so far: " .. tostring(EXT.widened))
        ImGui.TextWrapped("status: " .. tostring(EXT.status))

        if not EXT.ready then
            ImGui.PushStyleColor(ImGui.Col_Text, {1.0, 0.5, 0.0, 1.0})
            ImGui.TextWrapped("init FAILED: " .. tostring(EXT.broken))
            ImGui.PopStyleColor()
        end

        ImGui.Separator()
        EXT.autoResize = ImGui.Checkbox("Auto resize window##ar", EXT.autoResize)
        ImGui.PushItemWidth(160)
        EXT.itemW = ImGui.SliderInt("Item width##iw", EXT.itemW, 120, 340)
        ImGui.PopItemWidth()
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

function EXT_Chain(width, height)
    if EXT.prev ~= nil then
        pcall(EXT.prev, width, height)
    end
    pcall(EXT_Draw, width, height)
end

if DrawImGui ~= EXT.mine then
    EXT.prev = DrawImGui
end

EXT.mine = EXT_Chain
DrawImGui = EXT_Chain

return "lobby settings extender (keypad) loaded"
end

-- =====================================================================
-- SCRIPT: Jail Player
-- =====================================================================
local function load_JailPlayer()
do
    local JP = { sel = 1, names = {}, status = "idle", ventId = 12, ticks = 0 }
    local targets = {}  -- [tostring(pc)] = pc

    local PlayerControl = BOMBA.Class("", "PlayerControl")
    local PlayerPhysics  = BOMBA.Class("", "PlayerPhysics")
    local NetworkedPlayerInfo = BOMBA.Class("", "NetworkedPlayerInfo")
    local InnerNetClient = BOMBA.Class("InnerNet", "InnerNetClient")
    local AmongUsClientCls = BOMBA.Class("", "AmongUsClient")

    local JP_AllPlayersField = PlayerControl:GetField("AllPlayerControls"):cast("ptr")
    local JP_clientField = AmongUsClientCls:GetField("Instance"):cast("ptr")
    local JP_GetData = PlayerControl:GetMethod("get_Data", 0)
        :cast({ ret = "ptr", args = { "ptr" } })
    local JP_GetName = NetworkedPlayerInfo:GetMethod("get_PlayerName", 0)
        :cast({ ret = "string", args = { "ptr" } })
    local JP_RpcBootFromVent = PlayerPhysics:GetMethod("RpcBootFromVent", 1)
        :cast({ ret = "void", args = { "ptr", "int" } })
    local JP_AmHost = InnerNetClient:GetMethod("get_AmHost", 0)
        :cast({ ret = "bool", args = { "ptr" } })

    local OFF_MY_PHYSICS = 0xD0  -- PlayerControl.MyPhysics
    local JAIL_INTERVAL_TICKS = 30  -- ~0.5s, matches Hydra's own DELAY

    local function isNull(p)
        if p == nil or p == 0 or p == false then return true end
        return tostring(p):match("0x0+$") ~= nil
    end

    local function alive(obj)
        if isNull(obj) then return false end
        return not isNull(BOMBA.read_ptr(obj, 0x10))
    end

    local function amHost()
        local client = JP_clientField:GetStatic()
        if isNull(client) then return false end
        local ok, r = pcall(JP_AmHost.Call, JP_AmHost, client)
        return ok and r == true
    end

    local function player_count()
        local list = JP_AllPlayersField:GetStatic()
        if isNull(list) then return 0 end
        return BOMBA.read_int(list, 0x18)
    end

    local function player_at(i)
        local list = JP_AllPlayersField:GetStatic()
        if isNull(list) then return nil end
        if i >= BOMBA.read_int(list, 0x18) then return nil end
        local items = BOMBA.read_ptr(list, 0x10)
        if isNull(items) then return nil end
        local p = BOMBA.read_ptr(items, 0x20 + i * 8)
        return alive(p) and p or nil
    end

    local function refreshNames()
        JP.names = {}
        for i = 0, player_count() - 1 do
            local pc = player_at(i)
            if pc then
                local data = JP_GetData:Call(pc)
                JP.names[#JP.names + 1] = (not isNull(data)) and JP_GetName:Call(data) or "?"
            end
        end
        if JP.sel > #JP.names then JP.sel = math.max(1, #JP.names) end
    end
    refreshNames()

    local function jailSelected()
        local pc = player_at(JP.sel - 1)
        if pc == nil then JP.status = "no player selected"; return end
        targets[tostring(pc)] = pc
        JP.status = "jailed: " .. tostring(JP.names[JP.sel] or "?")
    end

    local function releaseSelected()
        local pc = player_at(JP.sel - 1)
        if pc == nil then JP.status = "no player selected"; return end
        targets[tostring(pc)] = nil
        JP.status = "released: " .. tostring(JP.names[JP.sel] or "?")
    end

    local function releaseAll()
        targets = {}
        JP.status = "all released"
    end

    local function jail_tick(instance, mine)
        if not mine then return end
        local count = 0
        for _ in pairs(targets) do count = count + 1 end
        if count == 0 then return end

        JP.ticks = JP.ticks + 1
        if JP.ticks < JAIL_INTERVAL_TICKS then return end
        JP.ticks = 0

        if not amHost() then
            JP.status = "NOT HOST -- jailing needs host (RpcBootFromVent)"
            return
        end

        local booted = 0
        for key, pc in pairs(targets) do
            if alive(pc) then
                local physics = BOMBA.read_ptr(pc, OFF_MY_PHYSICS)
                if not isNull(physics) then
                    pcall(JP_RpcBootFromVent.Call, JP_RpcBootFromVent, physics, JP.ventId)
                    booted = booted + 1
                end
            else
                targets[key] = nil  -- player left/died, drop them
            end
        end
        JP.status = "re-booted " .. tostring(booted) .. " jailed player(s) toward vent " .. tostring(JP.ventId)
    end
    local PlayerPhysicsHook = BOMBA.Class("", "PlayerPhysics")
    local get_AmOwnerJP = BOMBA.Class("InnerNet", "InnerNetObject"):GetMethod("get_AmOwner", 0)
        :cast({ ret = "bool", args = { "ptr" } })
    BOMBA.HOOK(PlayerPhysicsHook:GetMethod("FixedUpdate", 0), { ret = "void", args = { "ptr" } },
        function(instance)
            local mine = get_AmOwnerJP:Call(instance)
            jail_tick(instance, mine)
            return BOMBA.call_original(instance)
        end)

    draw_jailplayer = function()
        if ImGui.Button("Refresh Players##jprp", { 260, 34 }) then
            refreshNames()
        end
        ImGui.Spacing()
        if #JP.names > 0 then
            JP.sel = ImGui.Combo("Player##jpsel", JP.sel, JP.names)
        else
            ImGui.TextColored({ 0.5, 0.5, 0.5, 1 }, "No players - press Refresh")
        end

        ImGui.Spacing()
        ImGui.PushItemWidth(240)
        JP.ventId = ImGui.SliderInt("Jail vent id (Skeld: Nav = 12)##jpvid", JP.ventId, 0, 13)
        ImGui.PopItemWidth()

        ImGui.Spacing()
        if ImGui.Button("Jail Selected##jpon", { 165, 40 }) then jailSelected() end
        ImGui.SameLine()
        if ImGui.Button("Release Selected##jpoff", { 165, 40 }) then releaseSelected() end
        ImGui.Spacing()
        if ImGui.Button("Release All##jpoffall", { 260, 36 }) then releaseAll() end

        local count = 0
        for _ in pairs(targets) do count = count + 1 end
        ImGui.Spacing()
        ImGui.Text("currently jailed: " .. tostring(count))
        ImGui.Text("host right now: " .. tostring(amHost()))
        ImGui.TextWrapped("status: " .. tostring(JP.status))
        ImGui.TextWrapped("Host only. Aura+9999).")
    end
end


function DrawImGui(width, height)
    ImGui.SetNextWindowSize({ 420, 360 }, ImGui.Cond_Once)
    if ImGui.Begin("Jail Player", ImGui.WindowFlags_AlwaysAutoResize) then
        draw_jailplayer()
    end
    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

return "jail_player loaded"
end

-- =====================================================================
-- SCRIPT: Door Tracker
-- =====================================================================
local function load_DoorTracker()
-- door_tracker.lua  (v12, four layers for doors-never-close)
-- Tracks one player's position, shows which room they are in, and closes the
-- doors of that room. Works on Skeld, Polus, Airship and Mira HQ (Mira has no
-- sabotage doors, so closing does nothing there, but the room still shows).
-- Made for a private game with a friend.
--
-- From dump.text:
--   ShipStatus.Instance (static), ShipStatus.AllRooms (array, field 0x118)
--   PlainShipRoom.RoomId (byte, 0x20), PlainShipRoom.roomArea (0x30)
--   ShipStatus.RpcCloseDoorsOfType(SystemTypes type)   RVA 0x2253578
--
-- Doors can only be closed by the HOST (or an impostor with the sabotage
-- right). If you are neither, the close is ignored.
--
-- v3: no positions are read any more. The remote players' position fields are
-- not kept up to date, so instead we ask the game itself whether the
-- player's own collider touches each room's area:
--   PlayerControl.Collider (0xC8) -> Collider2D
--   Collider2D.IsTouching(Collider2D other) -> bool
-- Both arguments are plain object pointers, so there is no struct passing.

-- SystemTypes values from dump.text. The same ids are used on every map, the
-- ship only contains the rooms that belong to it, so one table covers all
-- maps: Skeld, Mira HQ, Polus, Airship (and Fungle names for display).
local ROOM_NAMES = {
    [0] = "Hallway", [1] = "Storage", [2] = "Cafeteria", [3] = "Reactor",
    [4] = "Upper Engine", [5] = "Navigation", [6] = "Admin", [7] = "Electrical",
    [8] = "O2", [9] = "Shields", [10] = "MedBay", [11] = "Security",
    [12] = "Weapons", [13] = "Lower Engine", [14] = "Comms",
    [18] = "Decontamination", [19] = "Launchpad", [20] = "Locker Room",
    [21] = "Laboratory", [22] = "Balcony", [23] = "Office",
    [24] = "Greenhouse", [25] = "Dropship", [26] = "Decontamination",
    [27] = "Outside", [28] = "Specimens", [29] = "Boiler Room",
    [30] = "Vault", [31] = "Cockpit", [32] = "Armory", [33] = "Kitchen",
    [34] = "Viewing Deck", [35] = "Hall of Portraits", [36] = "Cargo Bay",
    [37] = "Ventilation", [38] = "Showers", [39] = "Engine", [40] = "Brig",
}

-- Rooms we never try to close doors in. Everything else is attempted, the
-- game ignores the request when a room has no doors (Mira HQ has none).
local NO_DOOR_TRY = {
    [0] = true,    -- Hallway
    [15] = true, [16] = true, [17] = true,   -- ShipTasks, Doors, Sabotage
    [18] = true, [26] = true,                -- Decontamination
    [27] = true,                             -- Outside
}

local REOPEN_AFTER_FRAMES = 6     -- frames to let the close start, then reopen
local CHECK_EVERY = 10   -- fixed ticks between room checks, about 0.2 s

local state = {
    target = 0,
    count = 0,
    active = false,      -- master switch, off by default so joining lobbies is safe
    instantOpen = false, -- doors reopen with no delay (host)
    instantSeen = 0,
    pendingOpen = {},    -- [RoomId] = frames to wait before reopening
    openAll = false,     -- button: reopen every door now
    reopened = 0,
    names = {},          -- [index] = player name, refreshed while tracking is on
    doorsSystem = nil,   -- DoorsSystemType instance, captured from the hooks
    closeCalls = 0,
    blockedCloses = 0,
    blockedShip = 0,
    blockedSet = 0,
    blockedUpdate = 0,
    auto = false,
    wantClose = false,
    ticks = 0,
    room = -1,
    lastClosed = -1,
    x = 0.0,
    y = 0.0,
    rooms = 0,           -- how many rooms the ship reports
    variant = "none yet",-- set once a room matched
    dbg = "no tick yet",
    raw = -99,           -- last raw RoomId read from the game
    status = "idle",
}

local PlayerControl = BOMBA.Class("", "PlayerControl")
local PlayerPhysics = BOMBA.Class("", "PlayerPhysics")
local InnerNetObject = BOMBA.Class("InnerNet", "InnerNetObject")
local ShipStatus = BOMBA.Class("", "ShipStatus")
local Collider2D = BOMBA.Class("UnityEngine", "Collider2D")

local all_players = PlayerControl:GetField("AllPlayerControls"):cast("ptr")
local ship_instance = ShipStatus:GetField("Instance"):cast("ptr")

local get_AmOwner = InnerNetObject:GetMethod("get_AmOwner", 0)
    :cast({ ret = "bool", args = { "ptr" } })

local NPI = BOMBA.Class("", "NetworkedPlayerInfo")
local get_Data = PlayerControl:GetMethod("get_Data", 0)
    :cast({ ret = "ptr", args = { "ptr" } })
local get_PlayerName = NPI:GetMethod("get_PlayerName", 0)
    :cast({ ret = "string", args = { "ptr" } })

local DoorsSystemType = BOMBA.Class("", "DoorsSystemType")
local PlainDoor = BOMBA.Class("", "PlainDoor")

-- The game's own per-room door timers (what the other players' devices follow)
-- are drained by DoorsSystemType.Deteriorate(float). Calling it with a huge
-- time step finishes the timers, opens the doors the game's own way and marks
-- the system dirty.
local DeteriorateNow = BOMBA.Class("", "DoorsSystemType"):GetMethod("Deteriorate", 1)
    :cast({ ret = "void", args = { "ptr", "float" } })

-- PlainDoor.SetDoorway(bool open): what the game itself calls to move a door
local SetDoorway = PlainDoor:GetMethod("SetDoorway", 1)
    :cast({ ret = "void", args = { "ptr", "bool" } })

local IsTouching = Collider2D:GetMethod("IsTouching", 1)
    :cast({ ret = "bool", args = { "ptr", "ptr" } })

local RpcCloseDoorsOfType = ShipStatus:GetMethod("RpcCloseDoorsOfType", 1)
    :cast({ ret = "void", args = { "ptr", "byte" } })

-- A Unity object that was destroyed (old ship, old players after leaving a
-- lobby) still has a managed wrapper, but its native pointer m_CachedPtr at
-- 0x10 is zero. Calling Unity methods on it crashes the game, so every
-- Unity object is checked first.
local function alive(obj)
    if obj == nil or obj == 0 then
        return false
    end
    local native = BOMBA.read_ptr(obj, 0x10)
    return native ~= nil and native ~= 0
end

local function name_of(pc)
    if not alive(pc) then
        return "?"
    end
    local data = get_Data:Call(pc)
    if data == nil or data == 0 then
        return "?"
    end
    return get_PlayerName:Call(data) or "?"
end

local function player_count()
    local list = all_players:GetStatic()
    if list == nil or list == 0 then
        return 0
    end
    return BOMBA.read_int(list, 0x18)
end

local function player_at(index)
    local list = all_players:GetStatic()
    if list == nil or list == 0 or index < 0 then
        return nil
    end
    if index >= BOMBA.read_int(list, 0x18) then
        return nil
    end
    local items = BOMBA.read_ptr(list, 0x10)
    if items == nil or items == 0 then
        return nil
    end
    local p = BOMBA.read_ptr(items, 0x20 + index * 8)
    if not alive(p) then
        return nil
    end
    return p
end

-- returns the RoomId whose area the player's collider touches, or -1
local function room_of(ship, player)
    local collider = BOMBA.read_ptr(player, 0xC8)         -- PlayerControl.Collider
    local rooms = BOMBA.read_ptr(ship, 0x118)             -- ShipStatus.AllRooms

    if not alive(collider) then
        state.dbg = "FAIL: player collider is null or destroyed"
        return -1
    end
    if rooms == nil or rooms == 0 then
        state.dbg = "FAIL: ship AllRooms is null"
        return -1
    end

    local n = BOMBA.read_int(rooms, 0x18)                 -- array length
    state.rooms = n

    local with_area = 0
    for i = 0, n - 1 do
        local room = BOMBA.read_ptr(rooms, 0x20 + i * 8)
        if room ~= nil and room ~= 0 then
            local area = BOMBA.read_ptr(room, 0x30)       -- roomArea
            if alive(room) and alive(area) then
                with_area = with_area + 1
                if IsTouching:Call(area, collider) then
                    -- RoomId is a 1 byte enum. Read 4 bytes and keep the low byte,
                    -- read_byte may not exist in every Bomba build.
                    local id = BOMBA.read_int(room, 0x20) % 256       -- RoomId
                    state.variant = "IsTouching"
                    state.raw = id
                    state.dbg = string.format("ok: room entry %d, raw RoomId %s", i, tostring(id))
                    return id
                end
            end
        end
    end

    state.dbg = string.format("no touch: %d rooms, %d with an area, collider ok", n, with_area)
    return -1
end

local function close_room(ship, room)
    -- With "Doors never close" on, do not send the close at all. The game's
    -- RpcCloseDoorsOfType also messages the other players, and their own
    -- devices close the doors themselves, which is how doors ended up open on
    -- the host but closed for everyone else.
    if state.instantOpen then
        state.status = "skipped: 'Doors never close' is on, untick it to close"
        return
    end

    RpcCloseDoorsOfType:Call(ship, room)
    if state.instantOpen then
        state.pendingOpen[room] = REOPEN_AFTER_FRAMES
    end
    state.lastClosed = room
    state.status = "closed doors of " .. (ROOM_NAMES[room] or tostring(room))
end

-- Doors reopen with no delay (host).
-- Two parts, both inside DoorsSystemType.Deteriorate (RVA 0x2249678), which
-- the host calls every frame and which gives us the DoorsSystemType instance:
--   1. a huge deltaTime, so the game's own 10 s timers run out at once
--   2. a direct reopen: for every door of a room we just closed (or all doors
--      on the button) call PlainDoor.SetDoorway(true), then set the system's
--      IsDirty flag (bool at 0x1C) so the new door states are sent to everyone
--      (DoorsSystemType.Serialize writes each door's IsOpen).
-- ShipStatus.AllDoors is the OpenableDoor[] at 0xE0, Room is at 0x24.
local BIG_DELTA = 1000.0

local function reopen_doors(system, only_rooms)
    local ship = ship_instance:GetStatic()
    if not alive(ship) then
        return
    end

    local doors = BOMBA.read_ptr(ship, 0xE0)      -- AllDoors
    if doors == nil or doors == 0 then
        return
    end

    local n = BOMBA.read_int(doors, 0x18)
    local changed = false

    for i = 0, n - 1 do
        local door = BOMBA.read_ptr(doors, 0x20 + i * 8)
        if alive(door) then
            local room = BOMBA.read_int(door, 0x24) % 256
            if only_rooms == nil or only_rooms[room] then
                SetDoorway:Call(door, true)
                state.reopened = state.reopened + 1
                changed = true
            end
        end
    end

    if system ~= nil and system ~= 0 then
        DeteriorateNow:Call(system, 1000.0)       -- run the timers out
        BOMBA.write_bool(system, 0x1C, true)      -- IsDirty, send to everyone
    end
end

function DoorsSystemType_Deteriorate(instance, deltaTime)
    state.doorsSystem = instance

    -- no time skipping any more, the reopen is done by our own tick, see
    -- DoorsSystemType_CloseDoorsOfType. This hook only captures the instance.
    return BOMBA.call_original(instance, deltaTime)
end

BOMBA.HOOK(DoorsSystemType:GetMethod("Deteriorate", 1), {
    ret = "void",
    args = { "ptr", "float" }
}, DoorsSystemType_Deteriorate)

-- Same-instant reopen. DoorsSystemType.CloseDoorsOfType(SystemTypes room),
-- RVA 0x2249D50, is what actually shuts a room's doors on the host, whether
-- the request came from our button or from an impostor's sabotage. We let it
-- run, then at once reopen that room's doors and mark the system dirty, so
-- clients receive "open" and the doors are never closed for any real time.
function DoorsSystemType_CloseDoorsOfType(instance, room)
    state.doorsSystem = instance
    state.closeCalls = state.closeCalls + 1

    -- "Doors never stay closed": the host simply refuses to close them.
    -- This is the only door state that exists, the other players' devices
    -- just follow it, so there is nothing to push to them afterwards, which
    -- is why every attempt to reopen doors AFTER closing them only showed on
    -- the host. It covers impostor door sabotages and our own Close button,
    -- both end up in this function on the host.
    if state.instantOpen then
        state.blockedCloses = state.blockedCloses + 1
        return
    end

    return BOMBA.call_original(instance, room)
end

BOMBA.HOOK(DoorsSystemType:GetMethod("CloseDoorsOfType", 1), {
    ret = "void",
    args = { "ptr", "byte" }
}, DoorsSystemType_CloseDoorsOfType)

-- More ways the game closes doors. We hold the line on every one of them
-- while "Doors never close" is on, so it no longer matters which path the
-- impostor's sabotage (or anything else) takes on the host:
--   ShipStatus.CloseDoorsOfType(room)          RVA 0x2251C44
--   DoorsSystemType.UpdateSystem(player, rdr)  RVA 0x22497E0, the door message
--   PlainDoor.SetDoorway(bool open)            RVA 0x2248978, every door move
local ShipStatusClass = BOMBA.Class("", "ShipStatus")

function ShipStatus_CloseDoorsOfType(instance, room)
    if state.instantOpen then
        state.blockedShip = state.blockedShip + 1
        return
    end
    return BOMBA.call_original(instance, room)
end

BOMBA.HOOK(ShipStatusClass:GetMethod("CloseDoorsOfType", 1), {
    ret = "void",
    args = { "ptr", "byte" }
}, ShipStatus_CloseDoorsOfType)

function DoorsSystemType_UpdateSystem(instance, player, reader)
    state.doorsSystem = instance
    if state.instantOpen then
        state.blockedUpdate = state.blockedUpdate + 1
        return
    end
    return BOMBA.call_original(instance, player, reader)
end

BOMBA.HOOK(DoorsSystemType:GetMethod("UpdateSystem", 2), {
    ret = "void",
    args = { "ptr", "ptr", "ptr" }
}, DoorsSystemType_UpdateSystem)

-- Last line of defence: no door may be moved to "closed".
function PlainDoor_SetDoorway(instance, open)
    if state.instantOpen and not open then
        state.blockedSet = state.blockedSet + 1
        return BOMBA.call_original(instance, true)
    end
    return BOMBA.call_original(instance, open)
end

BOMBA.HOOK(PlainDoor:GetMethod("SetDoorway", 1), {
    ret = "void",
    args = { "ptr", "bool" }
}, PlainDoor_SetDoorway)

local function tracker_tick()
    state.count = player_count()

    -- names for the menu, index 0 .. count - 1
    local names = {}
    for i = 0, state.count - 1 do
        names[i] = name_of(player_at(i))
    end
    state.names = names

    local ship = ship_instance:GetStatic()
    local target = player_at(state.target)

    if not alive(ship) then
        state.room = -1
        state.dbg = "idle: not in a match"
        state.wantClose = false
        return
    end

    if target == nil then
        state.room = -1
        state.dbg = "FAIL: no live player at index " .. state.target
        state.wantClose = false
        return
    end

    state.room = room_of(ship, target)

    local has_doors = state.room >= 0 and not NO_DOOR_TRY[state.room]
    local entered_new = state.room ~= state.lastClosed

    if state.wantClose and has_doors then
        close_room(ship, state.room)
    elseif state.auto and has_doors and entered_new then
        close_room(ship, state.room)
    elseif state.room ~= state.lastClosed and not has_doors then
        state.lastClosed = -1   -- left the room, allow it again
    end

    if state.wantClose and not has_doors then
        state.status = "not a room I try to close"
    end

    state.wantClose = false
end

-- Unity and network calls run on the main thread: the ImGui button only sets
-- a flag and everything real happens inside the game's own FixedUpdate.
function PlayerPhysics_FixedUpdate(instance)
    -- This hook runs once per PlayerPhysics, i.e. once per player per tick.
    -- Count only OUR OWN calls, otherwise the "every N ticks" check can
    -- line up with other players' calls and almost never fire.
    local mine = get_AmOwner:Call(instance)
    if mine then
        state.ticks = state.ticks + 1
    end

    -- "Open all doors now" runs here, on the main thread, and does not depend
    -- on the tracker being switched on
    if mine and state.instantOpen then
        local due = nil
        for room, frames in pairs(state.pendingOpen) do
            if frames <= 0 then
                due = due or {}
                due[room] = true
                state.pendingOpen[room] = nil
            else
                state.pendingOpen[room] = frames - 1
            end
        end
        if due ~= nil then
            reopen_doors(state.doorsSystem, due)
        end
    end

    if mine and state.openAll then
        state.openAll = false
        reopen_doors(state.doorsSystem, nil)
        state.status = "opened all doors (" .. tostring(state.reopened) .. " total)"
    end

    if mine and state.active and state.ticks % CHECK_EVERY == 0 then
        -- pcall: a Lua error here must never take the game down with it
        local ok, err = pcall(tracker_tick)
        if not ok then
            state.dbg = "error: " .. tostring(err)
            state.active = false     -- stop by itself instead of repeating it
        end
    end

    return BOMBA.call_original(instance)
end

BOMBA.HOOK(PlayerPhysics:GetMethod("FixedUpdate", 0), {
    ret = "void",
    args = { "ptr" }
}, PlayerPhysics_FixedUpdate)

function DrawImGui(width, height)
    ImGui.SetNextWindowSize({ 360, 430 }, ImGui.Cond_Once)

    if ImGui.Begin("Door tracker", ImGui.WindowFlags_NoCollapse) then
        local top = math.max(state.count - 1, 0)
        state.target = ImGui.SliderInt("Player", state.target, 0, top)

        -- one wrapped line instead of one row per player
        local line = ""
        for i = 0, state.count - 1 do
            local mark = (i == state.target) and "[" or ""
            local endm = (i == state.target) and "]" or ""
            line = line .. mark .. i .. " " .. tostring(state.names[i] or "?") .. endm .. "   "
        end
        ImGui.TextWrapped(line ~= "" and line or "no players read yet")

        local name = ROOM_NAMES[state.room]
        if name == nil then
            if state.room == nil or state.room < 0 then
                name = "not in a room"
            else
                name = "room id " .. tostring(state.room)
            end
        end
        ImGui.Text(tostring(state.names[state.target] or "?") .. " is in: " .. name)

        state.active = ImGui.Checkbox("Tracking on", state.active)
        state.auto = ImGui.Checkbox("Auto close on room change", state.auto)
        state.instantOpen = ImGui.Checkbox("Doors never close (host)", state.instantOpen)

        if ImGui.Button("Close room", { 160, 40 }) then
            state.wantClose = true
        end
        ImGui.SameLine()
        if ImGui.Button("Open all", { 160, 40 }) then
            state.openAll = true
        end

        ImGui.Text("close calls " .. tostring(state.closeCalls) .. "  blocked: sys "
            .. tostring(state.blockedCloses) .. " ship " .. tostring(state.blockedShip)
            .. " upd " .. tostring(state.blockedUpdate) .. " door " .. tostring(state.blockedSet))
        ImGui.TextWrapped("debug: " .. state.dbg)
        ImGui.TextWrapped(state.status)
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

return "door_tracker.lua loaded"
end

-- =====================================================================
-- SCRIPT: Host Options
-- =====================================================================
local function load_HostOptions()
local HOST_ONLY    = true
local ENDLESS_GAME = false
local END_TYPE     = 6
local REFRESH_TICK = 90
local ACCENT       = {0.95, 0.30, 0.28, 1.0}
local CREDIT       = "@oclrue"

LOGD("Host Options loaded - by " .. CREDIT)

if PQA_LOADED then
    return "Host Options already loaded"
end

PQA = {
    hostOnly    = HOST_ONLY,
    endless     = ENDLESS_GAME,
    endSel      = math.max(1, math.min(END_TYPE, 7)),
    accent      = ACCENT,
    hidden      = false,
    host        = false,
    inMatch     = false,
    ready       = false,
    broken      = "",
    status      = "idle",
    pending     = "",
    watch       = 0,
    fallback    = 0,
    gsm         = 0,
    gsmSeen     = -1000,
    frame       = 0,
    sel         = 1,
    selPc       = 0,
    players     = {},
    count       = 0,
    names       = {"None"},
    installed   = false,
    prev        = nil,
    mine        = nil
}

local END_LABELS = {
    "Crewmates win (tasks)",
    "Crewmates win (vote)",
    "Impostors win (kills)",
    "Impostors win (vote)",
    "Impostors win (sabotage)",
    "Impostor disconnected",
    "Crewmate disconnected"
}

local END_VALUES = {1, 0, 3, 2, 4, 5, 6}

local LocalField = nil
local ShipField = nil
local AucField = nil
local GetAmHost = nil
local MurderM = nil
local MurderArgs = 0
local StartM = nil
local ReallyBeginM = nil
local MinPlayersField = nil
local CountdownField = nil
local GsmUpdateRaw = nil
local GmInstanceM = nil
local GmInstanceField = nil
local RpcEndGameM = nil
local GD_InstanceField = nil
local GD_AllPlayersField = nil
local GD_GetCount = nil
local NameMethod = nil
local IsDeadField = nil
local HudUpdateRaw = nil
local ListGetItem = nil

local function resolveMurder(PC)
    local m = PC:GetMethod("RpcMurderPlayer", 2)
    if m ~= nil then
        MurderM = m:cast({ ret = "void", args = {"ptr", "ptr", "bool"} })
        MurderArgs = 2
        return
    end
    local m1 = PC:GetMethod("RpcMurderPlayer", 1)
    if m1 ~= nil then
        MurderM = m1:cast({ ret = "void", args = {"ptr", "ptr"} })
        MurderArgs = 1
    end
end

local function gmBackingField(GM)
    return GM:GetField("<Instance>k__BackingField"):cast("ptr")
end

local function resolveGameManager(GM)
    local m = GM:GetMethod("get_Instance", 0)
    if m ~= nil then
        GmInstanceM = m:cast({ ret = "ptr", args = {} })
    end
    local okF, f = pcall(gmBackingField, GM)
    if okF then
        GmInstanceField = f
    end
    local e = GM:GetMethod("RpcEndGame", 2)
    if e ~= nil then
        RpcEndGameM = e:cast({ ret = "void", args = {"ptr", "int", "bool"} })
    end
end

local function resolveStart(AUC, GSM)
    local s = AUC:GetMethod("StartGame", 0)
    if s ~= nil then
        StartM = s:cast({ ret = "void", args = {"ptr"} })
    end
    local r = GSM:GetMethod("ReallyBegin", 1)
    if r ~= nil then
        ReallyBeginM = r:cast({ ret = "void", args = {"ptr", "bool"} })
    end
    MinPlayersField = GSM:GetField("MinPlayers"):cast("int")
    CountdownField = GSM:GetField("countDownTimer"):cast("float")
    GsmUpdateRaw = GSM:GetMethod("Update", 0)
end

local function resolveAll()
    local PC   = BOMBA.Class("", "PlayerControl")
    local Ship = BOMBA.Class("", "ShipStatus")
    local Hud  = BOMBA.Class("", "HudManager")
    local GD   = BOMBA.Class("", "GameData")
    local NPI  = BOMBA.Class("", "NetworkedPlayerInfo")
    local AUC  = BOMBA.Class("", "AmongUsClient")
    local GM   = BOMBA.Class("", "GameManager")
    local GSM  = BOMBA.Class("", "GameStartManager")

    LocalField = PC:GetField("LocalPlayer"):cast("ptr")
    ShipField = Ship:GetField("Instance"):cast("ptr")
    HudUpdateRaw = Hud:GetMethod("Update", 0)

    GD_InstanceField = GD:GetField("Instance"):cast("ptr")
    GD_AllPlayersField = GD:GetField("AllPlayers"):cast("ptr")
    GD_GetCount = GD:GetMethod("get_PlayerCount", 0):cast({ ret = "int", args = {"ptr"} })
    NameMethod = NPI:GetMethod("get_PlayerName", 0):cast({ ret = "string", args = {"ptr"} })
    IsDeadField = NPI:GetField("IsDead"):cast("bool")

    AucField = AUC:GetField("Instance"):cast("ptr")
    GetAmHost = AUC:GetMethod("get_AmHost", 0):cast({ ret = "bool", args = {"ptr"} })

    pcall(resolveMurder, PC)
    pcall(resolveGameManager, GM)
    pcall(resolveStart, AUC, GSM)
end

local function truthy(v)
    return v == true or v == 1
end

local function updateState()
    local client = AucField:GetStatic()
    if client == nil or client == 0 then
        PQA.host = false
        PQA.inMatch = false
        return
    end
    PQA.host = truthy(GetAmHost:Call(client))
    local ship = ShipField:GetStatic()
    PQA.inMatch = ship ~= nil and ship ~= 0
end

local function gate()
    if PQA.hostOnly and not PQA.host then
        PQA.status = "host only"
        return false
    end
    return true
end

local function canAct()
    if PQA.hostOnly and not PQA.host then
        return false
    end
    return true
end

local function gmFromMethod()
    return GmInstanceM:CallStatic()
end

local function gmFromField()
    return GmInstanceField:GetStatic()
end

local function gameManager()
    if GmInstanceM ~= nil then
        local okM, gm = pcall(gmFromMethod)
        if okM and gm ~= nil and gm ~= 0 then
            return gm
        end
    end
    if GmInstanceField ~= nil then
        local okF, gm2 = pcall(gmFromField)
        if okF and gm2 ~= nil and gm2 ~= 0 then
            return gm2
        end
    end
    return nil
end

local function refreshPlayers()
    local data = GD_InstanceField:GetStatic()
    if data == nil or data == 0 then
        PQA.count = 0
        PQA.names = {"None"}
        PQA.sel = 1
        PQA.selPc = 0
        return
    end
    local list = GD_AllPlayersField:Get(data)
    if list == nil or list == 0 then
        PQA.count = 0
        PQA.names = {"None"}
        PQA.sel = 1
        PQA.selPc = 0
        return
    end
    if ListGetItem == nil then
        local m = BOMBA.Class(list):GetMethod("get_Item", 1)
        if m == nil then
            PQA.status = "player list: get_Item failed"
            return
        end
        ListGetItem = m:cast({ ret = "ptr", args = {"ptr", "int"} })
    end
    local total = tonumber(GD_GetCount:Call(data)) or 0
    local me = LocalField:GetStatic()
    local arr = {}
    local names = {"None"}
    local n = 0
    local found = 1
    for i = 0, total - 1 do
        local info = ListGetItem:Call(list, i)
        if info ~= nil and info ~= 0 then
            local pc = BOMBA.read_ptr(info, 0x80)
            local dead = truthy(IsDeadField:Get(info))
            local name = tostring(NameMethod:Call(info) or "?")
            local label = name
            if pc == me then
                label = label .. " (you)"
            end
            if dead then
                label = label .. " [dead]"
            end
            n = n + 1
            arr[n] = { name = name, info = info, pc = pc, dead = dead }
            names[n + 1] = label
            if PQA.selPc ~= 0 and pc == PQA.selPc then
                found = n + 1
            end
        end
    end
    PQA.players = arr
    PQA.count = n
    PQA.names = names
    PQA.sel = found
    if found == 1 then
        PQA.selPc = 0
    end
end

local function callMurder(pc)
    if MurderArgs == 2 then
        MurderM:Call(pc, pc, true)
    else
        MurderM:Call(pc, pc)
    end
end

local function doKill()
    if not gate() then
        return
    end
    if PQA.sel <= 1 then
        PQA.status = "kill: select a target first"
        return
    end
    local p = PQA.players[PQA.sel - 1]
    if p == nil then
        PQA.status = "kill: target is gone, refresh the list"
        return
    end
    if not PQA.inMatch then
        PQA.status = "kill: no match running"
        return
    end
    if p.dead then
        PQA.status = "kill: " .. p.name .. " is already dead"
        return
    end
    if p.pc == nil or p.pc == 0 then
        PQA.status = "kill: no player object for " .. p.name
        return
    end
    if MurderM == nil then
        PQA.status = "kill: RpcMurderPlayer not found"
        return
    end
    local ok, err = pcall(callMurder, p.pc)
    if ok then
        p.dead = true
        PQA.status = "killed " .. p.name
    else
        PQA.status = "kill failed: " .. tostring(err)
    end
end

local function callEnd(gm)
    RpcEndGameM:Call(gm, END_VALUES[PQA.endSel], false)
end

local function doEnd()
    if not gate() then
        return
    end
    if not PQA.inMatch then
        PQA.status = "end game: no match running"
        return
    end
    if RpcEndGameM == nil then
        PQA.status = "end game: RpcEndGame not found"
        return
    end
    local gm = gameManager()
    if gm == nil then
        PQA.status = "end game: GameManager not found"
        return
    end
    local ok, err = pcall(callEnd, gm)
    if ok then
        PQA.status = "game ended: " .. END_LABELS[PQA.endSel]
    else
        PQA.status = "end game failed: " .. tostring(err)
    end
end

local function callStart(client)
    StartM:Call(client)
end

local function gsmLive()
    if PQA.gsm == 0 then
        return false
    end
    return PQA.frame - PQA.gsmSeen <= 60
end

local function forceViaManager()
    local g = PQA.gsm
    MinPlayersField:Set(g, 1)
    ReallyBeginM:Call(g, false)
    if CountdownField ~= nil then
        CountdownField:Set(g, 0.0)
    end
end

local function doStart()
    if not gate() then
        return
    end
    local client = AucField:GetStatic()
    if client == nil or client == 0 then
        PQA.status = "start game: not in a lobby"
        return
    end

    if gsmLive() and ReallyBeginM ~= nil and MinPlayersField ~= nil then
        local okM, errM = pcall(forceViaManager)
        if okM then
            PQA.status = "force start sent, waiting for the match"
            PQA.watch = 420
            PQA.fallback = 240
            return
        end
        PQA.status = "manager start failed: " .. tostring(errM)
    end

    if StartM == nil then
        PQA.status = "start game: StartGame not found"
        return
    end
    local ok, err = pcall(callStart, client)
    if ok then
        PQA.status = "start sent, waiting for the match"
        PQA.watch = 300
    else
        PQA.status = "start failed: " .. tostring(err)
    end
end

local function runFallback()
    if StartM == nil then
        return
    end
    local client = AucField:GetStatic()
    if client == nil or client == 0 then
        return
    end
    local ok, err = pcall(callStart, client)
    if ok then
        PQA.status = "countdown stalled, direct start sent"
    else
        PQA.status = "direct start failed: " .. tostring(err)
    end
end

function PQA_Tick()
    PQA.frame = PQA.frame + 1
    if PQA.frame % 30 == 1 then
        pcall(updateState)
    end
    if PQA.frame % REFRESH_TICK == 1 then
        pcall(refreshPlayers)
    end

    if PQA.fallback > 0 then
        PQA.fallback = PQA.fallback - 1
        if PQA.inMatch then
            PQA.fallback = 0
        elseif PQA.fallback == 0 then
            runFallback()
        end
    end

    if PQA.watch > 0 then
        PQA.watch = PQA.watch - 1
        if PQA.inMatch then
            PQA.watch = 0
            PQA.status = "game started"
        elseif PQA.watch == 0 then
            PQA.status = "start sent but no match began, stay in the lobby as host and tap again"
        end
    end

    local action = PQA.pending
    if action == "" then
        return
    end
    PQA.pending = ""
    pcall(updateState)
    if action == "refresh" then
        pcall(refreshPlayers)
        PQA.status = "list refreshed"
    end
    if action == "kill" then
        doKill()
    end
    if action == "end" then
        doEnd()
    end
    if action == "start" then
        doStart()
    end
end

function PQA_SafeTick()
    local ok, err = pcall(PQA_Tick)
    if not ok then
        PQA.status = "error: " .. tostring(err)
    end
end

function PQA_HudUpdate(instance)
    local result = BOMBA.call_original(instance)
    PQA_SafeTick()
    return result
end

function PQA_GsmUpdate(instance)
    PQA.gsm = instance
    PQA.gsmSeen = PQA.frame
    return BOMBA.call_original(instance)
end

function PQA_ChainTick()
    if PQA.prevTick ~= nil then
        pcall(PQA.prevTick)
    end
    PQA_SafeTick()
end

function PQA_CheckEndCriteria(instance)
    if PQA.endless then
        return
    end
    return BOMBA.call_original(instance)
end

local function hookEndless(className)
    local cls = BOMBA.Class("", className)
    local m = cls and cls:GetMethod("CheckEndCriteria", 0)
    if m == nil then
        return
    end
    BOMBA.HOOK(m, {
        ret = "void",
        args = {"ptr"}
    }, PQA_CheckEndCriteria)
end

local okInit, errInit = pcall(resolveAll)
if okInit then
    PQA.ready = true
else
    PQA.broken = tostring(errInit)
end

if PQA.ready and not PQA.installed then
    if TOOL ~= nil and TOOL.installed and TOOL_Tick ~= nil then
        PQA.prevTick = TOOL_Tick
        TOOL_Tick = PQA_ChainTick
    else
        if HudUpdateRaw ~= nil then
            BOMBA.HOOK(HudUpdateRaw, {
                ret = "void",
                args = {"ptr"}
            }, PQA_HudUpdate)
        end
    end
    if GsmUpdateRaw ~= nil then
        pcall(BOMBA.HOOK, GsmUpdateRaw, {
            ret = "void",
            args = {"ptr"}
        }, PQA_GsmUpdate)
    end
    pcall(hookEndless, "LogicGameFlowNormal")
    pcall(hookEndless, "LogicGameFlowHnS")
    PQA.installed = true
end

local DIM   = {0.60, 0.65, 0.75, 1.0}
local GREEN = {0.25, 0.90, 0.45, 1.0}
local RED   = {1.00, 0.30, 0.30, 1.0}
local GREY  = {0.16, 0.18, 0.24, 1.0}

local function shade(c, k)
    return {math.min(c[1] * k, 1.0), math.min(c[2] * k, 1.0), math.min(c[3] * k, 1.0), c[4]}
end

local function styledButton(label, color)
    ImGui.PushStyleColor(ImGui.Col_Button, color)
    ImGui.PushStyleColor(ImGui.Col_ButtonHovered, shade(color, 1.25))
    ImGui.PushStyleColor(ImGui.Col_ButtonActive, shade(color, 0.8))
    local clicked = ImGui.Button(label, {0, 0})
    ImGui.PopStyleColor(3)
    return clicked
end

local function coloredText(text, color)
    ImGui.PushStyleColor(ImGui.Col_Text, color)
    ImGui.Text(text)
    ImGui.PopStyleColor()
end

local function actionColor(base)
    if canAct() then
        return base
    end
    return GREY
end

local function drawHeader(color)
    coloredText("HOST OPTIONS", color)
    ImGui.SameLine()
    coloredText("by " .. CREDIT, DIM)
    if PQA.host then
        coloredText("[ HOST ]", GREEN)
    else
        coloredText("[ NOT HOST ]", RED)
    end
    ImGui.SameLine()
    if styledButton("Hide##hide", GREY) then
        PQA.hidden = true
    end
    ImGui.Separator()
end

local function drawActions(color)
    coloredText("COMBAT CONTROLS", color)
    ImGui.Spacing()
    coloredText("Select target", DIM)

    local newIndex, changed = ImGui.Combo("Player##target", PQA.sel, PQA.names)
    if changed then
        PQA.sel = newIndex
        if newIndex > 1 and PQA.players[newIndex - 1] ~= nil then
            PQA.selPc = PQA.players[newIndex - 1].pc
        else
            PQA.selPc = 0
        end
    end

    ImGui.Spacing()
    if styledButton("KILL##kill", actionColor(RED)) then
        PQA.pending = "kill"
    end

    ImGui.Spacing()
    ImGui.Separator()
    ImGui.Spacing()
    coloredText("End game type", DIM)
    local endIndex, endChanged = ImGui.Combo("Result##endtype", PQA.endSel, END_LABELS)
    if endChanged then
        PQA.endSel = endIndex
    end
    ImGui.Spacing()
    if styledButton("END GAME QUICK##end", actionColor(shade(color, 0.9))) then
        PQA.pending = "end"
    end
    ImGui.Spacing()
    if styledButton("START GAME QUICK##start", actionColor(GREEN)) then
        PQA.pending = "start"
    end

    ImGui.Spacing()
    if styledButton("Refresh list##refresh", GREY) then
        PQA.pending = "refresh"
    end

    ImGui.Separator()
    ImGui.TextWrapped("status: " .. tostring(PQA.status))
    if not PQA.ready then
        ImGui.TextWrapped("init failed: " .. PQA.broken)
    end
end

local function drawGame(color)
    coloredText("Endless game", DIM)
    ImGui.Spacing()

    local label = "ENABLE##eg"
    local btnColor = GREY
    if PQA.endless then
        label = "ENABLED##eg"
        btnColor = GREEN
    end

    if styledButton(label, btnColor) then
        PQA.endless = not PQA.endless
    end

    ImGui.Spacing()
    if PQA.endless then
        coloredText("ON - the game never ends", GREEN)
    else
        coloredText("OFF", RED)
    end
end

local function drawCredits(color)
    coloredText("HOST OPTIONS", color)
    ImGui.Spacing()
    coloredText("Made by " .. CREDIT, GREEN)
    ImGui.Spacing()
    ImGui.Separator()
    ImGui.Spacing()
    coloredText("Menu style and Endless game", DIM)
    ImGui.TextWrapped("From Platform Spoofer by " .. CREDIT)
    ImGui.Spacing()
    coloredText("Built on", DIM)
    ImGui.TextWrapped("BOMBA Lua API")
end

local function drawTheme(color)
    coloredText("Colors", DIM)
    ImGui.Spacing()
    PQA.accent = ImGui.ColorEdit4("Accent##ac4", PQA.accent)
end

function PQA_Draw(width, height)
    local color = PQA.accent

    if PQA.hidden then
        ImGui.SetNextWindowPos({20, 20}, ImGui.Cond_FirstUseEver)
        if ImGui.Begin("Host Options##restore", ImGui.WindowFlags_AlwaysAutoResize) then
            if styledButton("Show menu##show", color) then
                PQA.hidden = false
            end
        end
        ImGui.TouchRectCurrentWindow()
        ImGui.End()
        return
    end

    ImGui.SetNextWindowSize({360, 500}, ImGui.Cond_Once)
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)

    ImGui.PushStyleColor(ImGui.Col_WindowBg, {0.06, 0.07, 0.10, 0.96})
    ImGui.PushStyleColor(ImGui.Col_Text, {0.92, 0.94, 1.0, 1.0})

    if ImGui.Begin("Host Options", ImGui.WindowFlags_NoCollapse) then
        drawHeader(color)

        if ImGui.BeginTabBar("pqa_tabs") then
            if ImGui.BeginTabItem("Actions") then
                drawActions(color)
                ImGui.EndTabItem()
            end
            if ImGui.BeginTabItem("Game") then
                drawGame(color)
                ImGui.EndTabItem()
            end
            if ImGui.BeginTabItem("Theme") then
                drawTheme(color)
                ImGui.EndTabItem()
            end
            if ImGui.BeginTabItem("Credits") then
                drawCredits(color)
                ImGui.EndTabItem()
            end
            ImGui.EndTabBar()
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
    ImGui.PopStyleColor(2)
end

function PQA_Chain(width, height)
    if PQA.prev ~= nil then
        pcall(PQA.prev, width, height)
    end
    pcall(PQA_Draw, width, height)
end

if DrawImGui ~= PQA.mine then
    PQA.prev = DrawImGui
end

PQA.mine = PQA_Chain
DrawImGui = PQA_Chain

PQA_LOADED = true
return "Host Options loaded - by " .. CREDIT
end

-- =====================================================================
-- SCRIPT: Host Kit
-- =====================================================================
local function load_HostKit()
-- Among Us (Unity IL2CPP, Android) | BOMBA Lua API | Host Kit
--
-- HOST ONLY. Every action checks AmongUsClient.get_AmHost first and does
-- nothing if you are not the host.
--
--   1. UNFIXABLE LIGHTS
--        Checkbox on : lights sabotage starts at once and is sent again
--        every "Re-sabotage gap" frames, so any switches the crew fixes
--        are scrambled again. Checkbox off: crew can fix normally.
--        Live readout of the switches comes from your own ElectricTask
--        (same read your Sabotage Toolkit uses: task + 0x58, bytes 0x1C/0x1D).
--   2. PLAYER LIST (alive / dead) with a KILL button and a RESPAWN button
--        on the right of every name.
--        Kill    : PlayerControl.RpcMurderPlayer(victim, victim, true)
--        Respawn : PlayerControl.Revive + IsDead=false + dirty sync
--
-- Style (same rules as your Sabotage Toolkit): no statement after then on
-- the same line, no inline functions, no bit operators, no length operator.
-- Game calls run only from the HudManager.Update tick (main thread). Buttons
-- only set flags. If the Sabotage Toolkit is loaded, this script chains into
-- its tick instead of hooking Update a second time.

HK = HK or {}

if HK.status == nil then
    HK.status = "idle"
end
if HK.pending == nil then
    HK.pending = ""
end
if HK.pendIdx == nil then
    HK.pendIdx = 0
end
if HK.lights == nil then
    HK.lights = false
end
if HK.gap == nil then
    HK.gap = 40
end
if HK.cool == nil then
    HK.cool = 0
end
if HK.frame == nil then
    HK.frame = 0
end
if HK.pl == nil then
    HK.pl = {}
end
if HK.plN == nil then
    HK.plN = 0
end
if HK.host == nil then
    HK.host = false
end
if HK.lightsWrong == nil then
    HK.lightsWrong = -1
end
if HK.sent == nil then
    HK.sent = 0
end
if HK.installed == nil then
    HK.installed = false
end
if HK.ready == nil then
    HK.ready = false
end
if HK.broken == nil then
    HK.broken = ""
end
if HK.diag == nil then
    HK.diag = {}
end
if HK.diagN == nil then
    HK.diagN = 0
end

local RpcUpdateSystem = nil
local ShipField = nil
local LocalPlayerField = nil
local MyTasksField = nil
local HudUpdateRaw = nil
local GD_InstanceField = nil
local GD_AllPlayersField = nil
local GD_GetCount = nil
local NameMethod = nil
local IsDeadField = nil
local AucField = nil
local GetAmHost = nil
local ListGetItem = nil
local MurderM = nil
local MurderArgs = 0
local ReviveM = nil
local GDDirty = nil
local NPIDirty = nil

local function diagAdd(text)
    HK.diagN = HK.diagN + 1
    HK.diag[HK.diagN] = text
end

local function hasName(name, part)
    if name == nil then
        return false
    end
    local s = string.find(name, part, 1, true)
    return s ~= nil
end

-- ------------------------------------------------------------------
-- Init
-- ------------------------------------------------------------------

function HK_OptMurder(PC)
    local m = PC:GetMethod("RpcMurderPlayer", 2)
    if m ~= nil then
        MurderM = m:cast({
            ret = "void",
            args = {"ptr", "ptr", "bool"}
        })
        MurderArgs = 2
        return
    end
    local m1 = PC:GetMethod("RpcMurderPlayer", 1)
    if m1 ~= nil then
        MurderM = m1:cast({
            ret = "void",
            args = {"ptr", "ptr"}
        })
        MurderArgs = 1
    end
end

function HK_OptRevive(PC)
    local m = PC:GetMethod("Revive", 0)
    if m ~= nil then
        ReviveM = m:cast({
            ret = "void",
            args = {"ptr"}
        })
    end
end

function HK_OptDirty(GD, NPI)
    local a = GD:GetMethod("SetDirty", 0)
    if a ~= nil then
        GDDirty = a:cast({
            ret = "void",
            args = {"ptr"}
        })
    end
    local b = NPI:GetMethod("MarkDirty", 0)
    if b ~= nil then
        NPIDirty = b:cast({
            ret = "void",
            args = {"ptr"}
        })
    end
end

function HK_InitBody()
    local PlayerControl = BOMBA.Class("", "PlayerControl")
    local ShipStatus = BOMBA.Class("", "ShipStatus")
    local HudManager = BOMBA.Class("", "HudManager")
    local GameData = BOMBA.Class("", "GameData")
    local NPI = BOMBA.Class("", "NetworkedPlayerInfo")
    local AUC = BOMBA.Class("", "AmongUsClient")

    RpcUpdateSystem = ShipStatus:GetMethod("RpcUpdateSystem", 2):cast({
        ret = "void",
        args = {"ptr", "int", "byte"}
    })
    ShipField = ShipStatus:GetField("Instance"):cast("ptr")
    LocalPlayerField = PlayerControl:GetField("LocalPlayer"):cast("ptr")
    MyTasksField = PlayerControl:GetField("myTasks"):cast("ptr")
    HudUpdateRaw = HudManager:GetMethod("Update", 0)

    GD_InstanceField = GameData:GetField("Instance"):cast("ptr")
    GD_AllPlayersField = GameData:GetField("AllPlayers"):cast("ptr")
    GD_GetCount = GameData:GetMethod("get_PlayerCount", 0):cast({
        ret = "int",
        args = {"ptr"}
    })
    NameMethod = NPI:GetMethod("get_PlayerName", 0):cast({
        ret = "string",
        args = {"ptr"}
    })
    IsDeadField = NPI:GetField("IsDead"):cast("bool")

    AucField = AUC:GetField("Instance"):cast("ptr")
    GetAmHost = AUC:GetMethod("get_AmHost", 0):cast({
        ret = "bool",
        args = {"ptr"}
    })

    -- optional parts: a missing one only disables that button
    pcall(HK_OptMurder, PlayerControl)
    pcall(HK_OptRevive, PlayerControl)
    pcall(HK_OptDirty, GameData, NPI)

    if MurderM ~= nil then
        diagAdd("Kill: RpcMurderPlayer found (" .. tostring(MurderArgs) .. " args)")
    else
        diagAdd("Kill: RpcMurderPlayer MISSING")
    end
    if ReviveM ~= nil then
        diagAdd("Respawn: PlayerControl.Revive found")
    else
        diagAdd("Respawn: PlayerControl.Revive MISSING")
    end
    if GDDirty ~= nil then
        diagAdd("Sync: GameData.SetDirty found")
    else
        diagAdd("Sync: GameData.SetDirty missing")
    end
    if NPIDirty ~= nil then
        diagAdd("Sync: NetworkedPlayerInfo.MarkDirty found")
    else
        diagAdd("Sync: NetworkedPlayerInfo.MarkDirty missing")
    end
end

-- ------------------------------------------------------------------
-- Helpers
-- ------------------------------------------------------------------

local function sendRpc(ship, systemId, amount)
    RpcUpdateSystem:Call(ship, systemId, amount)
end

local function updateHost()
    local client = AucField:GetStatic()
    if client == nil or client == 0 then
        HK.host = false
        return
    end
    local r = GetAmHost:Call(client)
    HK.host = (r == true or r == 1)
end

-- Switch bytes: expected at 0x1C, actual at 0x1D. Returns how many are wrong.
local function lightsWrong(obj)
    local v = BOMBA.read_int(obj, 0x1C)
    local expected = v % 256
    local actual = math.floor(v / 256) % 256
    local wrong = 0
    for i = 0, 4 do
        local p = 2 ^ i
        local e = math.floor(expected / p) % 2
        local a = math.floor(actual / p) % 2
        if e ~= a then
            wrong = wrong + 1
        end
    end
    return wrong
end

-- Looks for your own ElectricTask (only present while lights are sabotaged).
local function readLights()
    HK.lightsWrong = -1
    local lp = LocalPlayerField:GetStatic()
    if lp == nil or lp == 0 then
        return
    end
    local list = MyTasksField:Get(lp)
    if list == nil or list == 0 then
        return
    end
    local items = BOMBA.read_ptr(list, 0x10)
    local size = BOMBA.read_int(list, 0x18)
    if items == nil or items == 0 or size == nil then
        return
    end
    for i = 0, size - 1 do
        local task = BOMBA.read_ptr(items, 0x20 + i * 8)
        if task ~= nil and task ~= 0 then
            local name = BOMBA.ClassName(task)
            if hasName(name, "ElectricTask") then
                local obj = BOMBA.read_ptr(task, 0x58)
                if obj ~= nil and obj ~= 0 then
                    HK.lightsWrong = lightsWrong(obj)
                end
            end
        end
    end
end

local function refreshPlayers()
    local data = GD_InstanceField:GetStatic()
    if data == nil or data == 0 then
        HK.plN = 0
        return
    end
    local list = GD_AllPlayersField:Get(data)
    if list == nil or list == 0 then
        HK.plN = 0
        return
    end
    if ListGetItem == nil then
        local m = BOMBA.Class(list):GetMethod("get_Item", 1)
        if m == nil then
            HK.status = "player list: get_Item failed"
            return
        end
        ListGetItem = m:cast({
            ret = "ptr",
            args = {"ptr", "int"}
        })
    end
    local count = tonumber(GD_GetCount:Call(data)) or 0
    local me = LocalPlayerField:GetStatic()
    local arr = {}
    local n = 0
    for i = 0, count - 1 do
        local info = ListGetItem:Call(list, i)
        if info ~= nil and info ~= 0 then
            local pc = BOMBA.read_ptr(info, 0x80)
            local dead = IsDeadField:Get(info)
            local name = NameMethod:Call(info)
            n = n + 1
            arr[n] = {
                name = tostring(name or "?"),
                info = info,
                pc = pc,
                dead = (dead == true or dead == 1),
                me = (pc == me)
            }
        end
    end
    HK.pl = arr
    HK.plN = n
end

-- ------------------------------------------------------------------
-- Actions (all host only)
-- ------------------------------------------------------------------

local function callMurder(pc)
    if MurderArgs == 2 then
        MurderM:Call(pc, pc, true)
    else
        MurderM:Call(pc, pc)
    end
end

local function doKill(idx)
    if not HK.host then
        HK.status = "kill: host only"
        return
    end
    local p = HK.pl[idx]
    if p == nil then
        HK.status = "kill: pick a player from the list (refresh first)"
        return
    end
    if p.dead then
        HK.status = "kill: " .. p.name .. " is already dead"
        return
    end
    if p.pc == nil or p.pc == 0 then
        HK.status = "kill: no player object for " .. p.name
        return
    end
    if MurderM == nil then
        HK.status = "kill: RpcMurderPlayer not found (see Diagnostics)"
        return
    end
    local ok, err = pcall(callMurder, p.pc)
    if ok then
        p.dead = true
        HK.status = "killed " .. p.name
    else
        HK.status = "kill failed: " .. tostring(err)
    end
end

local function callRevive(pc)
    ReviveM:Call(pc)
end

local function setAlive(info)
    IsDeadField:Set(info, false)
end

local function callGDDirty()
    local data = GD_InstanceField:GetStatic()
    GDDirty:Call(data)
end

local function callNPIDirty(info)
    NPIDirty:Call(info)
end

local function doRevive(idx)
    if not HK.host then
        HK.status = "respawn: host only"
        return
    end
    local p = HK.pl[idx]
    if p == nil then
        HK.status = "respawn: pick a player from the list (refresh first)"
        return
    end
    if not p.dead then
        HK.status = "respawn: " .. p.name .. " is already alive"
        return
    end
    if p.pc == nil or p.pc == 0 then
        HK.status = "respawn: no player object for " .. p.name
        return
    end

    local steps = ""
    if ReviveM ~= nil then
        local ok = pcall(callRevive, p.pc)
        steps = steps .. "Revive=" .. tostring(ok) .. " "
    else
        steps = steps .. "Revive=missing "
    end

    local ok2 = pcall(setAlive, p.info)
    steps = steps .. "IsDead=false:" .. tostring(ok2) .. " "

    if NPIDirty ~= nil then
        local ok3 = pcall(callNPIDirty, p.info)
        steps = steps .. "SyncPlayer=" .. tostring(ok3) .. " "
    end
    if GDDirty ~= nil then
        local ok4 = pcall(callGDDirty)
        steps = steps .. "SyncGame=" .. tostring(ok4) .. " "
    end

    p.dead = false
    HK.status = "respawn " .. p.name .. ": " .. steps
end

-- Starts the lights sabotage once: normal sabotage path + direct path.
local function sendLights()
    local ship = ShipField:GetStatic()
    if ship == nil or ship == 0 then
        HK.status = "lights: no ShipStatus, join a match first"
        return false
    end
    local r = math.random(0, 31)
    local ok1 = pcall(sendRpc, ship, 17, 7)
    local ok2 = pcall(sendRpc, ship, 7, 128 + r)
    HK.sent = HK.sent + 1
    HK.status = "lights sabotage #" .. tostring(HK.sent) .. " sent (path1=" .. tostring(ok1) .. " path2=" .. tostring(ok2) .. ")"
    return true
end

local function lightsTick()
    if not HK.lights then
        return
    end
    if not HK.host then
        HK.lights = false
        HK.status = "lights: host only, switched off"
        return
    end
    -- lights already fixed (or not started): do not wait for the gap
    if HK.lightsWrong == 0 and HK.cool > 3 then
        HK.cool = 3
    end
    if HK.cool > 0 then
        return
    end
    HK.cool = HK.gap
    sendLights()
end

-- ------------------------------------------------------------------
-- Tick and hook
-- ------------------------------------------------------------------

function HK_Tick()
    HK.frame = HK.frame + 1
    if HK.cool > 0 then
        HK.cool = HK.cool - 1
    end

    if HK.frame % 30 == 1 then
        pcall(updateHost)
    end
    if HK.frame % 10 == 0 then
        pcall(readLights)
    end
    if HK.frame % 90 == 1 then
        pcall(refreshPlayers)
    end

    local action = HK.pending
    if action ~= "" then
        HK.pending = ""
        if action == "refresh" then
            pcall(refreshPlayers)
            HK.status = "list refreshed"
        end
        if action == "kill" then
            doKill(HK.pendIdx)
        end
        if action == "revive" then
            doRevive(HK.pendIdx)
        end
        if action == "lightsonce" then
            if HK.host then
                sendLights()
            else
                HK.status = "lights: host only"
            end
        end
    end

    lightsTick()
end

function HK_SafeTick()
    local ok, err = pcall(HK_Tick)
    if not ok then
        HK.status = "error: " .. tostring(err)
        HK.lights = false
    end
end

function HK_HudUpdate(instance)
    local result = BOMBA.call_original(instance)
    HK_SafeTick()
    return result
end

-- Used when the Sabotage Toolkit already hooks HudManager.Update
function HK_ChainTick()
    if HK.prevTick ~= nil then
        pcall(HK.prevTick)
    end
    HK_SafeTick()
end

local okInit, errInit = pcall(HK_InitBody)
if okInit then
    HK.ready = true
    HK.broken = ""
else
    HK.ready = false
    HK.broken = tostring(errInit)
end

if HK.ready and not HK.installed then
    if TOOL ~= nil and TOOL.installed and TOOL_Tick ~= nil then
        HK.prevTick = TOOL_Tick
        TOOL_Tick = HK_ChainTick
        HK.chained = true
    else
        BOMBA.HOOK(HudUpdateRaw, {
            ret = "void",
            args = {"ptr"}
        }, HK_HudUpdate)
        HK.chained = false
    end
    HK.installed = true
end

-- ------------------------------------------------------------------
-- Menu
-- ------------------------------------------------------------------

function HK_Draw(width, height)
    ImGui.SetNextWindowSize({440, 700}, ImGui.Cond_Once)
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)

    if ImGui.Begin("Host Kit", ImGui.WindowFlags_NoCollapse) then
        if HK.host then
            ImGui.Text("Host: YES")
        else
            ImGui.Text("Host: NO  (all buttons do nothing)")
        end

        ImGui.Separator()
        ImGui.Text("Unfixable lights")
        HK.lights = ImGui.Checkbox("UNFIXABLE LIGHTS", HK.lights)
        HK.gap = ImGui.SliderInt("Re-sabotage gap (frames)", HK.gap, 5, 180)
        if ImGui.Button("Sabotage lights once", {400, 44}) then
            HK.pending = "lightsonce"
        end
        if HK.lightsWrong < 0 then
            ImGui.Text("Lights now: no sabotage seen")
        else
            if HK.lightsWrong == 0 then
                ImGui.Text("Lights now: fixed / normal")
            else
                ImGui.Text("Lights now: OFF, switches wrong: " .. tostring(HK.lightsWrong))
            end
        end

        ImGui.Separator()
        ImGui.Text("Players (name, alive or dead)")
        if ImGui.Button("Refresh list", {400, 40}) then
            HK.pending = "refresh"
        end

        if HK.plN == 0 then
            ImGui.TextWrapped("No players yet. Join a lobby or match, then tap Refresh.")
        end

        for i = 1, HK.plN do
            local p = HK.pl[i]
            local state = "ALIVE"
            if p.dead then
                state = "DEAD"
            end
            local label = tostring(i) .. ". " .. p.name .. " [" .. state .. "]"
            if p.me then
                label = label .. " (you)"
            end
            ImGui.Text(label)
            if ImGui.SameLine ~= nil then
                ImGui.SameLine()
            end
            if ImGui.Button("Kill " .. tostring(i), {80, 40}) then
                HK.pending = "kill"
                HK.pendIdx = i
            end
            if ImGui.SameLine ~= nil then
                ImGui.SameLine()
            end
            if ImGui.Button("Respawn " .. tostring(i), {110, 40}) then
                HK.pending = "revive"
                HK.pendIdx = i
            end
        end

        ImGui.Separator()
        ImGui.TextWrapped("status: " .. tostring(HK.status))

        ImGui.Separator()
        if HK.ready then
            ImGui.TextWrapped("init: ok")
        else
            ImGui.TextWrapped("init FAILED: " .. tostring(HK.broken))
        end
        for i = 1, HK.diagN do
            ImGui.TextWrapped(HK.diag[i])
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

function HK_Chain(width, height)
    if HK.prev ~= nil then
        pcall(HK.prev, width, height)
    end
    pcall(HK_Draw, width, height)
end

if DrawImGui ~= HK.mine then
    HK.prev = DrawImGui
end

HK.mine = HK_Chain
DrawImGui = HK_Chain

return "host kit loaded"
end

-- =====================================================================
-- SCRIPT: Sabotage Toolkit
-- =====================================================================
local function load_Sabotage()
-- Among Us (Unity IL2CPP, Android) | BOMBA Lua API | Sabotage Toolkit
--
-- One script with two tools:
--   1. FIX SABOTAGE  (the one that already worked for you, now with zero delay)
--   2. OPEN DOORS    (The Skeld)
--
-- Run it INSTEAD of among_us_fix_sabotage_once.lua. Close and reopen the game first
-- so the old fixer hook is not still loaded.
--
-- Style note: written for Polar Patcher. No statement after then on the same line,
-- no inline functions, no bit operators, no length operator.
--
-- ============================ 1. FIX SABOTAGE ============================
-- Unchanged way of working: it reads your own task list (PlayerControl.myTasks, 0xF8)
-- for ReactorTask, NoOxyTask, ElectricTask, HudOverrideTask, HqHudOverrideTask and
-- HeliCharlesTask (each holds its system object at 0x58) and sends the console
-- messages once through RpcUpdateSystem. About 1.5 s later it checks IsActive and
-- shows cleared or still active.
--
-- Zero delay in this version
--   * Auto fix looks at your task list EVERY FRAME (before: 4 times a second).
--   * The first fix goes out on the very first frame a sabotage task appears
--     (before: up to 0.25 s later).
--   * No wait after a successful fix.
--   Kept on purpose: if the sabotage is still there after a fix, the next try waits
--   "Retry gap" frames (default 20, slider goes down to 0 = every frame) so the host
--   has time to answer, and after 3 tries in a row the script pauses 5 seconds.
--   Without that, a host that ignores the messages would get a flood of them.
--   Task classification is cached per task pointer so scanning every frame stays cheap.
--
-- ============================== 2. OPEN DOORS ==============================
-- From your door findings file (all names confirmed in dump.cs):
--   ShipStatus.AllDoors (OpenableDoor array at 0xE0), Skeld doors are AutoOpenDoor,
--   PlainDoor.Open (bool at 0x25), AutoOpenDoor.SetDoorway(bool) opens or closes one.
--   The Skeld door sabotage uses AutoDoorsSystemType; you do not need the per-door ids
--   because the script walks the whole AllDoors array and opens every closed one.
--
--   Open all doors now : opens every closed AutoOpenDoor.
--   Keep doors open    : every frame, any door that closes is opened again.
--
-- This is a local change. It opens the doors on YOUR client so you can walk through
-- (movement is decided by your own client). The host and the other players still see
-- the door state the host sent, so to them the doors stay closed until the 10 second
-- timer ends. Nothing is sent over the network for doors.
--
-- Game calls run from a HudManager.Update hook (main thread). Buttons only set flags.
-- Nothing is written to files.

TOOL = TOOL or {
    pending = "",
    status = "idle",
    doorStatus = "idle",
    verifyIn = 0,
    count = 0,
    targets = {},
    lines = {},
    installed = false,
    ready = false,
    broken = "",
    prev = nil,
    mine = nil,
    auto = false,
    cool = 0,
    tries = 0,
    retry = 20,
    sabCache = {},
    cacheAge = 0,
    lastSize = -1,
    doorsAuto = false,
    doorList = {},
    doorCount = 0,
    doorArr = 0
}

if TOOL.retry == nil then
    TOOL.retry = 20
end

local RpcUpdateSystem = nil
local ShipField = nil
local LocalPlayerField = nil
local MyTasksField = nil
local HudUpdateRaw = nil
local DoorSetDoorway = nil
local ActiveFns = {}

local SYSTEM_CLASSES = {
    "ReactorSystemType",
    "LifeSuppSystemType",
    "HudOverrideSystemType",
    "HqHudSystemType",
    "HeliSabotageSystem"
}

function TOOL_InitBody()
    local PlayerControl = BOMBA.Class("", "PlayerControl")
    local ShipStatus = BOMBA.Class("", "ShipStatus")
    local HudManager = BOMBA.Class("", "HudManager")
    local AutoOpenDoor = BOMBA.Class("", "AutoOpenDoor")

    RpcUpdateSystem = ShipStatus:GetMethod("RpcUpdateSystem", 2):cast({
        ret = "void",
        args = {"ptr", "int", "byte"}
    })
    ShipField = ShipStatus:GetField("Instance"):cast("ptr")
    LocalPlayerField = PlayerControl:GetField("LocalPlayer"):cast("ptr")
    MyTasksField = PlayerControl:GetField("myTasks"):cast("ptr")
    HudUpdateRaw = HudManager:GetMethod("Update", 0)
    DoorSetDoorway = AutoOpenDoor:GetMethod("SetDoorway", 1):cast({
        ret = "void",
        args = {"ptr", "bool"}
    })

    for _, name in ipairs(SYSTEM_CLASSES) do
        local cls = BOMBA.Class("", name)
        if cls ~= nil then
            local m = cls:GetMethod("get_IsActive", 0)
            if m ~= nil then
                ActiveFns[name] = m:cast({
                    ret = "bool",
                    args = {"ptr"}
                })
            end
        end
    end
end

local function hasName(name, part)
    if name == nil then
        return false
    end
    local s = string.find(name, part, 1, true)
    return s ~= nil
end

local function send(ship, systemId, amount)
    RpcUpdateSystem:Call(ship, systemId, amount)
end

local function addTarget(label, className, obj, kind)
    TOOL.count = TOOL.count + 1
    TOOL.targets[TOOL.count] = {
        label = label,
        cls = className,
        obj = obj,
        kind = kind
    }
end

-- ------------------------------------------------------------------
-- Fix sabotage
-- ------------------------------------------------------------------

-- Switch bytes: expected at 0x1C, actual at 0x1D. Returns how many switches are wrong.
local function lightsWrong(obj)
    local v = BOMBA.read_int(obj, 0x1C)
    local expected = v % 256
    local actual = math.floor(v / 256) % 256
    local wrong = 0
    for i = 0, 4 do
        local p = 2 ^ i
        local e = math.floor(expected / p) % 2
        local a = math.floor(actual / p) % 2
        if e ~= a then
            wrong = wrong + 1
        end
    end
    return wrong
end

local function fixLights(ship, obj)
    local v = BOMBA.read_int(obj, 0x1C)
    local expected = v % 256
    local actual = math.floor(v / 256) % 256
    for i = 0, 4 do
        local p = 2 ^ i
        local e = math.floor(expected / p) % 2
        local a = math.floor(actual / p) % 2
        if e ~= a then
            send(ship, 7, i)
        end
    end
end

-- Returns true when the task is a sabotage task that was handled.
local function handleTask(name, obj, ship)
    if hasName(name, "ElectricTask") then
        if obj == nil or obj == 0 then
            return false
        end
        fixLights(ship, obj)
        addTarget("Lights", "SwitchSystem", obj, "lights")
        return true
    end

    if hasName(name, "ReactorTask") then
        if obj == nil or obj == 0 then
            return false
        end
        local id = BOMBA.read_int(obj, 0x28) % 256
        if id ~= 3 and id ~= 21 then
            return false
        end
        send(ship, id, 0x40)
        send(ship, id, 0x41)
        send(ship, id, 0x10)
        addTarget("Reactor", "ReactorSystemType", obj, "reactor")
        return true
    end

    if hasName(name, "NoOxyTask") then
        if obj == nil or obj == 0 then
            return false
        end
        send(ship, 8, 0)
        send(ship, 8, 1)
        send(ship, 8, 0x10)
        addTarget("Oxygen", "LifeSuppSystemType", obj, "o2")
        return true
    end

    if hasName(name, "HqHudOverrideTask") then
        if obj == nil or obj == 0 then
            return false
        end
        send(ship, 14, 0x40)
        send(ship, 14, 0x41)
        send(ship, 14, 0x10)
        send(ship, 14, 0x11)
        addTarget("Mira comms", "HqHudSystemType", obj, "hqcomms")
        return true
    end

    if hasName(name, "HudOverrideTask") then
        if obj == nil or obj == 0 then
            return false
        end
        send(ship, 14, 0)
        send(ship, 14, 0x10)
        addTarget("Comms", "HudOverrideSystemType", obj, "comms")
        return true
    end

    if hasName(name, "HeliCharlesTask") then
        if obj == nil or obj == 0 then
            return false
        end
        send(ship, 58, 0x40)
        send(ship, 58, 0x41)
        send(ship, 58, 0x10)
        send(ship, 58, 0x11)
        addTarget("Airship crash course", "HeliSabotageSystem", obj, "heli")
        return true
    end

    return false
end

function TOOL_DoFix()
    TOOL.targets = {}
    TOOL.count = 0
    TOOL.lines = {}

    local lp = LocalPlayerField:GetStatic()
    if lp == nil or lp == 0 then
        TOOL.status = "no local player, join a match first"
        return
    end

    local ship = ShipField:GetStatic()
    if ship == nil or ship == 0 then
        TOOL.status = "no ShipStatus, join a match first"
        return
    end

    local list = MyTasksField:Get(lp)
    if list == nil or list == 0 then
        TOOL.status = "no task list"
        return
    end

    local items = BOMBA.read_ptr(list, 0x10)
    local size = BOMBA.read_int(list, 0x18)
    if items == nil or items == 0 or size == nil then
        TOOL.status = "task list is empty"
        return
    end

    local handled = 0
    for i = 0, size - 1 do
        local task = BOMBA.read_ptr(items, 0x20 + i * 8)
        if task ~= nil and task ~= 0 then
            local name = BOMBA.ClassName(task)
            local obj = BOMBA.read_ptr(task, 0x58)
            if handleTask(name, obj, ship) then
                handled = handled + 1
            end
        end
    end

    if handled == 0 then
        TOOL.status = "no running sabotage found in your task list"
        return
    end

    TOOL.status = "sent fixes for " .. tostring(handled) .. " sabotage(s), checking in 1.5 s"
    TOOL.verifyIn = 90
end

function TOOL_Verify()
    local lines = {}
    local cleared = 0
    for i = 1, TOOL.count do
        local t = TOOL.targets[i]
        local active = true
        if t.kind == "lights" then
            active = (lightsWrong(t.obj) > 0)
        else
            local fn = ActiveFns[t.cls]
            if fn ~= nil then
                local r = fn:Call(t.obj)
                active = (r == true or r == 1)
            end
        end
        if active then
            lines[i] = t.label .. ": still active"
        else
            lines[i] = t.label .. ": cleared"
            cleared = cleared + 1
        end
    end
    TOOL.lines = lines
    TOOL.status = tostring(cleared) .. " of " .. tostring(TOOL.count) .. " cleared"
end

local function isSabotageName(name)
    if hasName(name, "ElectricTask") then
        return true
    end
    if hasName(name, "ReactorTask") then
        return true
    end
    if hasName(name, "NoOxyTask") then
        return true
    end
    if hasName(name, "HudOverrideTask") then
        return true
    end
    if hasName(name, "HeliCharlesTask") then
        return true
    end
    return false
end

-- Counts the sabotage tasks in your task list. Reads only, sends nothing.
-- The class name of each task pointer is cached so this is cheap every frame.
function TOOL_Scan()
    local lp = LocalPlayerField:GetStatic()
    if lp == nil or lp == 0 then
        return 0
    end
    local ship = ShipField:GetStatic()
    if ship == nil or ship == 0 then
        return 0
    end
    local list = MyTasksField:Get(lp)
    if list == nil or list == 0 then
        return 0
    end
    local items = BOMBA.read_ptr(list, 0x10)
    local size = BOMBA.read_int(list, 0x18)
    if items == nil or items == 0 or size == nil then
        return 0
    end

    TOOL.cacheAge = TOOL.cacheAge + 1
    if size ~= TOOL.lastSize or TOOL.cacheAge > 120 then
        TOOL.sabCache = {}
        TOOL.cacheAge = 0
        TOOL.lastSize = size
    end

    local found = 0
    for i = 0, size - 1 do
        local task = BOMBA.read_ptr(items, 0x20 + i * 8)
        if task ~= nil and task ~= 0 then
            local flag = TOOL.sabCache[task]
            if flag == nil then
                flag = isSabotageName(BOMBA.ClassName(task))
                TOOL.sabCache[task] = flag
            end
            if flag then
                found = found + 1
            end
        end
    end
    return found
end

-- Runs every frame while the checkbox is on. First fix has zero delay.
function TOOL_AutoCheck()
    local found = TOOL_Scan()
    if found == 0 then
        TOOL.tries = 0
        return
    end
    if TOOL.cool > 0 then
        return
    end
    if TOOL.tries >= 3 then
        TOOL.tries = 0
        TOOL.cool = 300
        TOOL.status = "auto: sabotage keeps coming back, pausing 5 seconds"
        return
    end

    TOOL.tries = TOOL.tries + 1
    TOOL.cool = TOOL.retry
    TOOL_DoFix()
    TOOL.status = "auto: " .. tostring(TOOL.status)
end

-- ------------------------------------------------------------------
-- Open doors (The Skeld)
-- ------------------------------------------------------------------

-- Reads ShipStatus.AllDoors and keeps the AutoOpenDoor objects. Cached per array.
local function loadDoors()
    local ship = ShipField:GetStatic()
    if ship == nil or ship == 0 then
        TOOL.doorCount = 0
        TOOL.doorArr = 0
        return false
    end
    local arr = BOMBA.read_ptr(ship, 0xE0)
    if arr == nil or arr == 0 then
        TOOL.doorCount = 0
        TOOL.doorArr = 0
        return false
    end
    if arr == TOOL.doorArr and TOOL.doorCount > 0 then
        return true
    end

    local n = BOMBA.read_int(arr, 0x18)
    TOOL.doorList = {}
    TOOL.doorCount = 0
    if n ~= nil and n > 0 and n < 100 then
        for i = 0, n - 1 do
            local door = BOMBA.read_ptr(arr, 0x20 + i * 8)
            if door ~= nil and door ~= 0 then
                local name = BOMBA.ClassName(door)
                if hasName(name, "AutoOpenDoor") then
                    TOOL.doorCount = TOOL.doorCount + 1
                    TOOL.doorList[TOOL.doorCount] = door
                end
            end
        end
    end
    TOOL.doorArr = arr
    return TOOL.doorCount > 0
end

-- Opens every closed Skeld door on your client. Returns how many it opened.
function TOOL_OpenDoors()
    if not loadDoors() then
        return -1
    end
    local opened = 0
    for i = 1, TOOL.doorCount do
        local door = TOOL.doorList[i]
        local isOpen = BOMBA.read_bool(door, 0x25)
        if not isOpen then
            DoorSetDoorway:Call(door, true)
            opened = opened + 1
        end
    end
    return opened
end

local function doorsNow()
    local n = TOOL_OpenDoors()
    if n < 0 then
        TOOL.doorStatus = "no Skeld doors found (join a Skeld game first)"
        return
    end
    if n == 0 then
        TOOL.doorStatus = "all " .. tostring(TOOL.doorCount) .. " doors were already open"
        return
    end
    TOOL.doorStatus = "opened " .. tostring(n) .. " of " .. tostring(TOOL.doorCount) .. " doors"
end

-- ------------------------------------------------------------------
-- Tick and hook
-- ------------------------------------------------------------------

function TOOL_Tick()
    local action = TOOL.pending
    if action ~= "" then
        TOOL.pending = ""
        if action == "fix" then
            TOOL_DoFix()
        end
        if action == "doors" then
            doorsNow()
        end
    end

    if TOOL.verifyIn > 0 then
        TOOL.verifyIn = TOOL.verifyIn - 1
        if TOOL.verifyIn == 0 then
            TOOL_Verify()
        end
    end

    if TOOL.cool > 0 then
        TOOL.cool = TOOL.cool - 1
    end

    if TOOL.auto then
        TOOL_AutoCheck()
    end

    if TOOL.doorsAuto then
        local n = TOOL_OpenDoors()
        if n > 0 then
            TOOL.doorStatus = "kept doors open, reopened " .. tostring(n)
        end
    end
end

function TOOL_HudUpdate(instance)
    local result = BOMBA.call_original(instance)
    local ok, err = pcall(TOOL_Tick)
    if not ok then
        TOOL.status = "error: " .. tostring(err)
        TOOL.verifyIn = 0
        TOOL.auto = false
        TOOL.doorsAuto = false
    end
    return result
end

local okInit, errInit = pcall(TOOL_InitBody)
if okInit then
    TOOL.ready = true
    TOOL.broken = ""
else
    TOOL.ready = false
    TOOL.broken = tostring(errInit)
end

if TOOL.ready and not TOOL.installed then
    BOMBA.HOOK(HudUpdateRaw, {
        ret = "void",
        args = {"ptr"}
    }, TOOL_HudUpdate)
    TOOL.installed = true
end

-- ------------------------------------------------------------------
-- Menu
-- ------------------------------------------------------------------

function TOOL_Draw(width, height)
    ImGui.SetNextWindowSize({380, 520}, ImGui.Cond_Once)
    ImGui.SetNextWindowPos({20, 60}, ImGui.Cond_FirstUseEver)

    if ImGui.Begin("Sabotage Toolkit", ImGui.WindowFlags_NoCollapse) then
        ImGui.Text("Fix sabotage")
        if ImGui.Button("Fix sabotage now", {340, 52}) then
            TOOL.pending = "fix"
            TOOL.status = "queued"
        end
        TOOL.auto = ImGui.Checkbox("Auto fix (instant, checks every frame)", TOOL.auto)
        TOOL.retry = ImGui.SliderInt("Retry gap (frames)", TOOL.retry, 0, 120)

        ImGui.TextWrapped("status: " .. tostring(TOOL.status))
        for i = 1, TOOL.count do
            local line = TOOL.lines[i]
            if line ~= nil then
                ImGui.TextWrapped(line)
            end
        end

        ImGui.Separator()
        ImGui.Text("Skeld doors (local)")
        if ImGui.Button("Open all doors now", {340, 46}) then
            TOOL.pending = "doors"
            TOOL.doorStatus = "queued"
        end
        TOOL.doorsAuto = ImGui.Checkbox("Keep doors open", TOOL.doorsAuto)
        ImGui.TextWrapped("doors: " .. tostring(TOOL.doorStatus))

        ImGui.Separator()
        if TOOL.ready then
            ImGui.TextWrapped("init: ok")
        else
            ImGui.TextWrapped("init FAILED: " .. tostring(TOOL.broken))
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

function TOOL_Chain(width, height)
    if TOOL.prev ~= nil then
        pcall(TOOL.prev, width, height)
    end
    pcall(TOOL_Draw, width, height)
end

if DrawImGui ~= TOOL.mine then
    TOOL.prev = DrawImGui
end

TOOL.mine = TOOL_Chain
DrawImGui = TOOL_Chain

return "sabotage toolkit loaded"
end

-- =====================================================================
-- SCRIPT: Door Closer
-- =====================================================================
local function load_DoorCloser()
-- Door Closer v2 (floating menu, multi-method + diagnostics)
-- Methods tried to close a room's doors:
--   M1: ShipStatus.RpcCloseDoorsOfType(room)
--   M2: ShipStatus.RpcUpdateSystem(Doors, room | 64)
--   M3: ShipStatus.RpcUpdateSystem(Doors, room | 128)
-- "Auto" sends all of them (closing already-closed doors is harmless).
-- Everyone sees it if you are host (or the host accepts your RPC).

-- Same RVA your Fake Cameras script uses for RpcUpdateSystem(ptr, int, uint8)
local RVA_RPC_UPDATE_SYSTEM = 0x224E4F4
local SYS_DOORS = 16
local STATE_ENDED = 3

local MAPS = {
  {
    name = "Skeld",
    rooms = {
      {"Cafeteria", 2}, {"Storage", 1},
      {"Electrical", 7}, {"MedBay", 10},
      {"Upper Engine", 4}, {"Lower Engine", 13},
      {"Security", 11},
    },
  },
  {
    -- Best guess; rooms without doors on the current map do nothing.
    name = "Polus",
    rooms = {
      {"Electrical", 7}, {"O2", 8},
      {"Comms", 14}, {"Specimens", 28},
      {"Office", 23}, {"Admin", 6},
      {"Laboratory", 21},
    },
  },
}

local MODE_NAMES = {
  [0] = "Auto (try all)",
  [1] = "M1 RpcCloseDoorsOfType",
  [2] = "M2 UpdateSystem |64",
  [3] = "M3 UpdateSystem |128",
}

local mode = 0
local customId = 7
local status = "Ready"
local diag = {}
local lastClick = 0
local lastTry = 0
local attempts = 0
local MAX_ATTEMPTS = 20
local ready = false

local ShipInstance, ShipSystems, CloseMethod, RpcUpdate
local ClientInstance, GameState, GetAmHost, CachedPtr

local function log(text)
  pcall(function() LOGD("[DoorCloser] " .. tostring(text)) end)
end

local function clickSafe()
  local now = os.clock()
  if now - lastClick < 0.35 then return false end
  lastClick = now
  return true
end

local function try(label, fn)
  local ok, res = pcall(fn)
  if ok and res ~= nil then
    diag[#diag + 1] = label .. ": OK"
    return res
  end
  diag[#diag + 1] = label .. ": missing" .. ((not ok) and (" (" .. tostring(res) .. ")") or "")
  return nil
end

local function init()
  diag = {}
  local ShipStatus = try("ShipStatus class", function()
    return BOMBA.Class("", "ShipStatus")
  end)
  if ShipStatus then
    ShipInstance = try("ShipStatus.Instance", function()
      return ShipStatus:GetField("Instance"):cast("ptr")
    end)
    ShipSystems = try("ShipStatus.Systems", function()
      return ShipStatus:GetField("Systems"):cast("ptr")
    end)
    CloseMethod = try("M1 RpcCloseDoorsOfType", function()
      return ShipStatus:GetMethod("RpcCloseDoorsOfType", 1):cast({
        ret = "void", args = {"ptr", "int"}
      })
    end)
  end

  RpcUpdate = try("M2/M3 RpcUpdateSystem (RVA)", function()
    return BOMBA.Function("libil2cpp.so", RVA_RPC_UPDATE_SYSTEM, {
      ret = "void", args = {"ptr", "int", "uint8"}
    })
  end)

  local AUC = try("AmongUsClient class", function()
    return BOMBA.Class("", "AmongUsClient")
  end)
  if AUC then
    ClientInstance = try("AmongUsClient.Instance", function()
      return AUC:GetField("Instance"):cast("ptr")
    end)
    GetAmHost = try("get_AmHost", function()
      return AUC:GetMethod("get_AmHost", 0):cast({ret = "bool", args = {"ptr"}})
    end)
  end
  GameState = try("InnerNetClient.GameState", function()
    return BOMBA.Class("", "InnerNetClient"):GetField("GameState"):cast("int")
  end)
  CachedPtr = try("m_CachedPtr", function()
    return BOMBA.Class("UnityEngine", "Object"):GetField("m_CachedPtr"):cast("ptr")
  end)

  ready = (ShipInstance ~= nil) and (CloseMethod ~= nil or RpcUpdate ~= nil)
  if ready then log("Init OK") else log("Init incomplete") end
end

local function amHost()
  local ok, res = pcall(function()
    local c = ClientInstance:GetStatic()
    if not c or c == 0 then return false end
    return GetAmHost:Call(c) == true
  end)
  return ok and res or false
end

local function getShip()
  if ClientInstance and GameState then
    local ok, ended = pcall(function()
      local c = ClientInstance:GetStatic()
      if c and c ~= 0 then return GameState:Get(c) == STATE_ENDED end
      return false
    end)
    if ok and ended then return nil, "Match ended" end
  end

  local ok, ship = pcall(function() return ShipInstance:GetStatic() end)
  if not ok or not ship or ship == 0 then
    return nil, "No map loaded (start the game first)"
  end

  if CachedPtr then
    local ok2, native = pcall(function() return CachedPtr:Get(ship) end)
    if ok2 and (not native or native == 0) then
      return nil, "Map is closing, try again"
    end
  end
  return ship, nil
end

local function closeRoom(id, name)
  if not ready then
    status = "Not ready: see Diagnostics tab"
    return
  end
  local ship, why = getShip()
  if not ship then
    status = why
    return
  end

  local results = {}
  local function run(tag, fn)
    local ok, err = pcall(fn)
    results[#results + 1] = tag .. (ok and " sent" or (" FAIL " .. tostring(err)))
  end

  local useAll = (mode == 0)
  if (useAll or mode == 1) and CloseMethod then
    run("M1", function() CloseMethod:Call(ship, id) end)
  end
  if (useAll or mode == 2) and RpcUpdate then
    run("M2", function() RpcUpdate(ship, SYS_DOORS, (id | 64) & 255) end)
  end
  if (useAll or mode == 3) and RpcUpdate then
    run("M3", function() RpcUpdate(ship, SYS_DOORS, (id | 128) & 255) end)
  end

  if #results == 0 then
    status = "Selected method is unavailable (check Diagnostics)"
  else
    status = name .. ": " .. table.concat(results, ", ")
  end
  log(status)
end

local function closeAll(map)
  for _, room in ipairs(map.rooms) do
    closeRoom(room[2], room[1])
  end
  status = "Sent close for all " .. map.name .. " rooms (mode: " .. MODE_NAMES[mode] .. ")"
end

init()

local sizeSet = false

function DrawImGui(width, height)
  if not ready and attempts < MAX_ATTEMPTS and os.clock() - lastTry > 3 then
    lastTry = os.clock()
    attempts = attempts + 1
    init()
  end

  if not sizeSet then
    sizeSet = true
    ImGui.SetNextWindowSize({math.max(width * 0.55, 540), math.max(height * 0.65, 560)}, ImGui.Cond_Once)
  end

  if ImGui.Begin("Door Closer v2", ImGui.WindowFlags_NoCollapse) then
    ImGui.Text("Host: " .. tostring(amHost()) .. "   Ready: " .. tostring(ready))

    if ImGui.Button("Mode: " .. MODE_NAMES[mode], {500, 55}) and clickSafe() then
      mode = (mode + 1) % 4
    end

    if ImGui.BeginTabBar("DoorTabs") then
      for _, map in ipairs(MAPS) do
        if ImGui.BeginTabItem(map.name) then
          for i, room in ipairs(map.rooms) do
            if ImGui.Button(room[1], {245, 70}) and clickSafe() then
              closeRoom(room[2], room[1])
            end
            if i % 2 == 1 and i < #map.rooms then ImGui.SameLine() end
          end
          ImGui.Separator()
          if ImGui.Button("CLOSE ALL (" .. map.name .. ")", {500, 70}) and clickSafe() then
            closeAll(map)
          end
          ImGui.EndTabItem()
        end
      end

      if ImGui.BeginTabItem("Custom") then
        ImGui.TextWrapped("Any room id (Cafeteria=2, Electrical=7, MedBay=10 ...)")
        customId = ImGui.SliderInt("Room id", customId, 0, 60)
        if ImGui.Button("Close room " .. customId, {500, 70}) and clickSafe() then
          closeRoom(customId, "id " .. customId)
        end
        ImGui.EndTabItem()
      end

      if ImGui.BeginTabItem("Diagnostics") then
        if ImGui.Button("Re-run setup", {250, 55}) and clickSafe() then
          init()
        end
        for _, line in ipairs(diag) do
          ImGui.TextWrapped(line)
        end
        ImGui.EndTabItem()
      end
      ImGui.EndTabBar()
    end

    ImGui.Separator()
    ImGui.TextWrapped("Status: " .. status)
  end
  ImGui.TouchRectCurrentWindow()
  ImGui.End()
end

return "Door Closer v2 loaded"
end

-- =====================================================================
-- SCRIPT: Level Guard
-- =====================================================================
local function load_LevelGuard()
-- Level Guard
-- based on Level Scanner by reina
-- Auto kick/ban players outside level requirements (host-only)

local GameData = BOMBA.Class("", "GameData")
local NetworkedPlayerInfo = BOMBA.Class("", "NetworkedPlayerInfo")
local AmongUsClient = BOMBA.Class("", "AmongUsClient")

local Guard = {
    enabled = false,
    players = {},
    status = "Waiting",
    successfulReads = 0,
    failedReads = 0,
    scanCount = 0,
    nextScan = 0,
    interval = 1,
    initialized = false,
    processed = {}   -- clientId -> true, avoids re-kicking the same id repeatedly
}

local GUI = {
    minimumLevel = 10,
    maximumLevel = 300,
    banInsteadOfKick = false,
    lastClick = 0
}

-- GameData
local GD_InstanceField
local GD_AllPlayersField
local GD_GetPlayerCount

-- NetworkedPlayerInfo
local ListGetItem
local PlayerLevelField
local PlayerNameMethod
local ClientIdField

-- AmongUsClient
local AUC_InstanceField
local AUC_GetAmHostMethod
local AUC_KickPlayerMethod

local function log(text)
    LOGD("[LevelGuard] " .. tostring(text))
end

local function clickSafe()
    local now = os.clock()
    if now - GUI.lastClick < 0.35 then
        return false
    end
    GUI.lastClick = now
    return true
end

local function setup()

    if Guard.initialized then
        return true
    end

    -- GameData
    GD_InstanceField = GameData:GetField("Instance")
    if not GD_InstanceField then
        Guard.status = "GameData.Instance field failed"
        return false
    end
    GD_InstanceField = GD_InstanceField:cast("ptr")

    GD_AllPlayersField = GameData:GetField("AllPlayers")
    if not GD_AllPlayersField then
        Guard.status = "AllPlayers field failed"
        return false
    end
    GD_AllPlayersField = GD_AllPlayersField:cast("ptr")

    GD_GetPlayerCount = GameData:GetMethod("get_PlayerCount", 0)
    if not GD_GetPlayerCount then
        Guard.status = "PlayerCount method failed"
        return false
    end
    GD_GetPlayerCount = GD_GetPlayerCount:cast({
        ret = "int",
        args = {"ptr"}
    })

    -- NetworkedPlayerInfo
    PlayerLevelField = NetworkedPlayerInfo:GetField("PlayerLevel")
    if PlayerLevelField then
        PlayerLevelField = PlayerLevelField:cast("uint")
    end

    ClientIdField = NetworkedPlayerInfo:GetField("ClientId")
    if ClientIdField then
        ClientIdField = ClientIdField:cast("int")
    end

    PlayerNameMethod = NetworkedPlayerInfo:GetMethod("get_PlayerName", 0)
    if PlayerNameMethod then
        PlayerNameMethod = PlayerNameMethod:cast({
            ret = "string",
            args = {"ptr"}
        })
    end

    -- AmongUsClient
    AUC_InstanceField = AmongUsClient:GetField("Instance")
    if not AUC_InstanceField then
        Guard.status = "AmongUsClient.Instance field failed"
        return false
    end
    AUC_InstanceField = AUC_InstanceField:cast("ptr")

    AUC_GetAmHostMethod = AmongUsClient:GetMethod("get_AmHost", 0)
    if not AUC_GetAmHostMethod then
        Guard.status = "get_AmHost method failed"
        return false
    end
    AUC_GetAmHostMethod = AUC_GetAmHostMethod:cast({
        ret = "bool",
        args = {"ptr"}
    })

    AUC_KickPlayerMethod = AmongUsClient:GetMethod("KickPlayer", 2)
    if not AUC_KickPlayerMethod then
        Guard.status = "KickPlayer method failed"
        return false
    end
    AUC_KickPlayerMethod = AUC_KickPlayerMethod:cast({
        ret = "void",
        args = {"ptr", "int", "bool"}
    })

    Guard.initialized = true
    Guard.status = "Initialized"
    log("Initialized")

    return true
end

local function amHost()

    local client = AUC_InstanceField:GetStatic()

    if client == nil or client == 0 then
        return false
    end

    return AUC_GetAmHostMethod:Call(client) == true
end

local function kickPlayer(clientId, ban)

    local client = AUC_InstanceField:GetStatic()

    if client == nil or client == 0 then
        return false
    end

    AUC_KickPlayerMethod:Call(client, clientId, ban)
    return true
end

local function scan()

    if not setup() then
        return
    end

    local data = GD_InstanceField:GetStatic()

    if data == nil or data == 0 then
        Guard.status = "Waiting GameData"
        return
    end

    local list = GD_AllPlayersField:Get(data)

    if list == nil or list == 0 then
        Guard.status = "Waiting players"
        return
    end

    if not ListGetItem then

        ListGetItem = BOMBA.Class(list):GetMethod("get_Item", 1)

        if not ListGetItem then
            Guard.status = "get_Item failed"
            return
        end

        ListGetItem = ListGetItem:cast({
            ret = "ptr",
            args = {"ptr", "int"}
        })
    end

    local count = tonumber(GD_GetPlayerCount:Call(data)) or 0

    local found = {}
    local hostNow = amHost()

    Guard.successfulReads = 0
    Guard.failedReads = 0

    for i = 0, count - 1 do

        local info = ListGetItem:Call(list, i)

        if info ~= nil and info ~= 0 then

            local player = {
                name = "Unknown",
                level = 0,
                clientId = -1
            }

            if PlayerLevelField then
                player.level = tonumber(PlayerLevelField:Get(info)) or 0
            end

            if ClientIdField then
                player.clientId = tonumber(ClientIdField:Get(info)) or -1
            end

            if PlayerNameMethod then
                local name = PlayerNameMethod:Call(info)
                if name then
                    player.name = tostring(name)
                end
            end

            found[#found + 1] = player
            Guard.successfulReads = Guard.successfulReads + 1

            -- Auto kick/ban logic: only acts if we are host,
            -- Guard is enabled, and this player hasn't been
            -- processed yet in this session.
            if hostNow
                and Guard.enabled
                and player.clientId >= 0
                and not Guard.processed[player.clientId] then

                if player.level < GUI.minimumLevel
                    or player.level > GUI.maximumLevel then

                    log("Kicking " .. player.name ..
                        " (level " .. tostring(player.level) .. ")")

                    kickPlayer(player.clientId, GUI.banInsteadOfKick)
                    Guard.processed[player.clientId] = true
                else
                    -- Mark as checked so we don't re-scan the
                    -- same compliant player every interval.
                    Guard.processed[player.clientId] = true
                end
            end

        else
            Guard.failedReads = Guard.failedReads + 1
        end
    end

    Guard.players = found
    Guard.scanCount = Guard.scanCount + 1
    Guard.status = "OK " .. tostring(#found) .. " players"
end

local function update()

    if os.clock() >= Guard.nextScan then
        Guard.nextScan = os.clock() + Guard.interval
        scan()
    end
end

function DrawImGui(width, height)

    update()

    ImGui.SetNextWindowSize({420, 360}, ImGui.Cond_Once)

    if ImGui.Begin("Level Guard") then

        if ImGui.Button(
            Guard.enabled and "ON" or "OFF",
            {130, 45}
        ) and clickSafe() then

            Guard.enabled = not Guard.enabled

            if Guard.enabled then
                Guard.status = "Enabled"
            else
                Guard.status = "Disabled"
            end
        end

        ImGui.SameLine()

        if ImGui.Button("Reset Processed", {180, 45}) and clickSafe() then
            Guard.processed = {}
        end

        ImGui.Separator()

        ImGui.Text("Status: " .. tostring(Guard.status))
        ImGui.Text("Players: " .. tostring(#Guard.players))
        ImGui.Text("Am Host: " .. tostring(amHost()))

        ImGui.Separator()

        GUI.minimumLevel = ImGui.SliderInt(
            "Minimum Level", GUI.minimumLevel, 0, 1000
        )

        GUI.maximumLevel = ImGui.SliderInt(
            "Maximum Level", GUI.maximumLevel, 0, 1001
        )

        if ImGui.Button(
            GUI.banInsteadOfKick and "Ban" or "Kick",
            {150, 40}
        ) and clickSafe() then

            GUI.banInsteadOfKick = not GUI.banInsteadOfKick
        end

        ImGui.Separator()

        ImGui.Text("Reads: " .. tostring(Guard.successfulReads))
        ImGui.Text("Failed: " .. tostring(Guard.failedReads))
        ImGui.Text("Scans: " .. tostring(Guard.scanCount))

        ImGui.TouchRectCurrentWindow()

        ImGui.End()
    end
end

log("Level Guard loaded")

return "Level Guard loaded"
end

-- =====================================================================
-- SCRIPT: Player ESP
-- =====================================================================
local function load_PlayerESP()
-- PlayerESP v4.7
if _G.PlayerESPInstalled then
    _G.PlayerESP = not _G.PlayerESP
    return _G.PlayerESP and "Player ESP enabled" or "Player ESP disabled"
end

_G.PlayerESPInstalled = true
_G.PlayerESP = true

local PlayerControl       = BOMBA.Class("", "PlayerControl")
local NetworkedPlayerInfo = BOMBA.Class("", "NetworkedPlayerInfo")
local RoleBehaviour       = BOMBA.Class("", "RoleBehaviour")
local MeetingHud          = BOMBA.Class("", "MeetingHud")
local PlayerVoteArea      = BOMBA.Class("", "PlayerVoteArea")
local TMP_Text            = BOMBA.Class("TMPro", "TMP_Text")
local AmongUsClient       = BOMBA.Class("", "AmongUsClient")
local PlayerNameColor     = BOMBA.Class("", "PlayerNameColor")
local ShipStatus          = BOMBA.Class("", "ShipStatus")
local GameData            = BOMBA.Class("", "GameData")

local getData         = PlayerControl:GetMethod("get_Data", 0):cast({ret="ptr",args={"ptr"}})
local getPlayerName   = NetworkedPlayerInfo:GetMethod("get_PlayerName", 0):cast({ret="string",args={"ptr"}})
local getNiceName     = RoleBehaviour:GetMethod("get_NiceName", 0):cast({ret="string",args={"ptr"}})
local getIsImpostor   = RoleBehaviour:GetMethod("get_IsImpostor", 0):cast({ret="bool",args={"ptr"}})
local setText         = TMP_Text:GetMethod("set_text", 1):cast({ret="void",args={"ptr","string"}})
local GetClientFromPI = AmongUsClient:GetMethod("GetClientFromPlayerInfo", 1):cast({ret="ptr",args={"ptr","ptr"}})

local AUCInst           = AmongUsClient:GetField("Instance"):cast("ptr")
local SS_Field          = ShipStatus:GetField("Instance"):cast("ptr")
local voteNameTextField = PlayerVoteArea:GetField("NameText"):cast("ptr")
local LocalPlayerField  = PlayerControl:GetField("LocalPlayer"):cast("ptr")
local playerLevelField  = NetworkedPlayerInfo:GetField("PlayerLevel"):cast("uint")

local COSMETICS_OFF        = 0x50
local NAMETEXT_OFF         = 0x60
local NPI_DISCONNECTED_OFF = 0x64
local NPI_ROLE_OFF         = 0x68
local NPI_OBJECT_OFF       = 0x80
local CD_PLATFORMDATA_OFF  = 0x28
local PSD_PLATFORM_OFF     = 0x10

local PlatformNames = {
    [0]="Unknown",[1]="Epic",[2]="Steam",[3]="Mac",
    [4]="Microsoft",[5]="Itch",[6]="iPhone",[7]="Android",
    [8]="Switch",[9]="Xbox",[10]="PlayStation"
}

local gameStartTime = 0
local gameStarted   = false
local lastCheck     = 0

local function safeCall(fn)
    local ok, v = pcall(fn)
    if ok then return v end
    return nil
end

local function espReady()
    if not _G.PlayerESP then return false end
    local now = os.clock()
    if now - lastCheck >= 1.0 then
        lastCheck = now
        local ship = safeCall(function() return SS_Field:GetStatic() end)
        local inGame = ship ~= nil and ship ~= 0
        if not gameStarted and inGame then
            gameStarted   = true
            gameStartTime = now
        elseif gameStarted and not inGame then
            gameStarted = false
            for k in pairs(deadPC) do deadPC[k] = nil end
        end
    end
    if not gameStarted then return false end
    return (os.clock() - gameStartTime) >= 5.0
end

local cachedLocalInfo    = nil
local localInfoCacheTick = 0

local function invalidateLocalCache()
    cachedLocalInfo    = nil
    localInfoCacheTick = 0
end

local function getLocalInfo()
    localInfoCacheTick = localInfoCacheTick + 1
    if localInfoCacheTick < 60 and cachedLocalInfo ~= nil then return cachedLocalInfo end
    localInfoCacheTick = 0
    cachedLocalInfo = safeCall(function()
        local lp = LocalPlayerField:GetStatic()
        if not lp or lp == 0 then return nil end
        return getData:Call(lp)
    end)
    return cachedLocalInfo
end

local function isLocalPlayer(info)
    if not info then return false end
    local li = getLocalInfo()
    return li ~= nil and li == info
end

local platformResult = {}
local platformNext   = {}
local platformTries  = {}
local npiJoinTime    = {}

local PLATFORM_RETRY_DELAY = 1.0
local PLATFORM_MAX_TRIES   = 8

-- info doit etre un pointeur frais du tick courant
local function resolvePlatform(info)
    return safeCall(function()
        local client = AUCInst:GetStatic()
        if not client or client == 0 then return nil end
        local cd = GetClientFromPI:Call(client, info)
        if not cd or cd == 0 then return nil end
        local pd = BOMBA.read_ptr(cd, CD_PLATFORMDATA_OFF)
        if not pd or pd == 0 then return nil end
        local pid = BOMBA.read_int(pd, PSD_PLATFORM_OFF)
        if pid == nil then return nil end
        return PlatformNames[pid] or ("P" .. tostring(pid))
    end)
end

local function tryPlatform(key, info)
    local res = platformResult[key]
    if type(res) == "string" then return res end
    if (platformTries[key] or 0) >= PLATFORM_MAX_TRIES then return nil end
    local now = os.clock()
    if (platformNext[key] or 0) > now then return nil end
    platformTries[key] = (platformTries[key] or 0) + 1
    platformNext[key]  = now + PLATFORM_RETRY_DELAY
    local p = resolvePlatform(info)
    if p then platformResult[key] = p end
    return p
end

local pendingVotes  = {}
local deadPC        = {}
local labelSnap     = {}
local snapCount     = 0
local cache      = {}
local CACHE_TTL  = 120
local globalTick = 0
local pcPtrToKey = {}

local function purgeKey(key)
    cache[key]          = nil
    platformResult[key] = nil
    platformNext[key]   = nil
    platformTries[key]  = nil
    npiJoinTime[key]    = nil
end

local function purgeAll()
    for k in pairs(cache) do cache[k] = nil end
    for k in pairs(pcPtrToKey) do pcPtrToKey[k] = nil end
    invalidateLocalCache()
end

local function fullReset()
    for k in pairs(cache) do cache[k] = nil end
    for k in pairs(labelSnap) do labelSnap[k] = nil end
    snapCount = 0
    for k in pairs(platformResult) do platformResult[k] = nil end
    for k in pairs(platformNext) do platformNext[k] = nil end
    for k in pairs(platformTries) do platformTries[k] = nil end
    for k in pairs(pcPtrToKey) do pcPtrToKey[k] = nil end
    for k in pairs(npiJoinTime) do npiJoinTime[k] = nil end
    for k in pairs(deadPC) do deadPC[k] = nil end
    invalidateLocalCache()
end

local function buildLabel(info, name, level, platform)
    local roleName, isImpostor = nil, false
    local rolePtr = safeCall(function() return BOMBA.read_ptr(info, NPI_ROLE_OFF) end)
    if rolePtr and rolePtr ~= 0 then
        local rn = safeCall(function() return getNiceName:Call(rolePtr) end)
        if rn and rn ~= "" then
            roleName   = rn
            isImpostor = safeCall(function() return getIsImpostor:Call(rolePtr) end) or false
        end
    end
    local line1 = platform
        and string.format("<color=#FFA500>Lv:%d - %s</color>", level, platform)
        or  string.format("<color=#FFA500>Lv:%d</color>", level)
    local line2 = ""
    if roleName then
        line2 = isImpostor
            and string.format("<color=#FF4444>%s</color>", roleName)
            or  string.format("<color=#00FFFF>%s</color>", roleName)
    end
    if line2 ~= "" then
        return line1 .. "\n" .. line2 .. "\n" .. name
    end
    return line1 .. "\n" .. name
end

local function getCachedLabel(info)
    local key = tostring(info)

    local joinTime = npiJoinTime[key]
    if joinTime and (os.clock() - joinTime) < 3.0 then return nil end

    local entry = cache[key]
    if entry then
        entry.ticks = entry.ticks + 1
        if entry.platform == nil then
            local p = tryPlatform(key, info)
            if p then
                entry.platform = p
                entry.label    = buildLabel(info, entry.name, entry.level, p)
                labelSnap[key] = entry.label
            end
        end
        if entry.ticks < CACHE_TTL then return entry.label end
        entry.ticks = 0
        local newRolePtr = safeCall(function() return BOMBA.read_ptr(info, NPI_ROLE_OFF) end)
        if newRolePtr ~= entry.rolePtr then
            entry.rolePtr = newRolePtr
            entry.label   = buildLabel(info, entry.name, entry.level, entry.platform)
            labelSnap[key] = entry.label
        end
        return entry.label
    end

    local name = safeCall(function() return getPlayerName:Call(info) end)
    if not name or name == "" then return nil end

    local level = safeCall(function()
        local v = playerLevelField:Get(info)
        return v and (v + 1) or 1
    end) or 1

    local rolePtr  = safeCall(function() return BOMBA.read_ptr(info, NPI_ROLE_OFF) end)
    local platform = tryPlatform(key, info)
    local label    = buildLabel(info, name, level, platform)

    cache[key] = {
        label = label, name = name, level = level,
        platform = platform, rolePtr = rolePtr, ticks = 0
    }

    local pcPtr = safeCall(function() return BOMBA.read_ptr(info, NPI_OBJECT_OFF) end)
    if pcPtr and pcPtr ~= 0 then pcPtrToKey[tostring(pcPtr)] = key end
    if labelSnap[key] == nil then snapCount = snapCount + 1 end
    labelSnap[key] = label
    return label
end

local function applyLabel(info, textObject)
    if not info or not textObject then return end
    if isLocalPlayer(info) then return end
    local text = getCachedLabel(info)
    if text then safeCall(function() setText:Call(textObject, text) end) end
end

local addPlayerInfo = GameData:GetMethod("AddPlayerInfo", 1)
BOMBA.HOOK(addPlayerInfo, {ret="void",args={"ptr","ptr"}}, function(instance, info)
    local result = BOMBA.call_original(instance, info)
    safeCall(function()
        if not info or info == 0 then return end
        local key = tostring(info)
        purgeKey(key)
        npiJoinTime[key] = os.clock()
    end)
    return result
end)

local pcOnDestroy = PlayerControl:GetMethod("OnDestroy", 0)
BOMBA.HOOK(pcOnDestroy, {ret="void",args={"ptr"}}, function(instance)
    safeCall(function()
        if not instance or instance == 0 then return end
        local pcKey   = tostring(instance)
        deadPC[pcKey] = true
        local infoKey = pcPtrToKey[pcKey]
        if infoKey then purgeKey(infoKey); pcPtrToKey[pcKey] = nil end
        invalidateLocalCache()
    end)
    return BOMBA.call_original(instance)
end)

local npiOnDestroy = NetworkedPlayerInfo:GetMethod("OnDestroy", 0)
BOMBA.HOOK(npiOnDestroy, {ret="void",args={"ptr"}}, function(info)
    safeCall(function()
        if not info or info == 0 then return end
        local key = tostring(info)
        purgeKey(key)
        for pcKey, k in pairs(pcPtrToKey) do
            if k == key then pcPtrToKey[pcKey] = nil end
        end
    end)
    return BOMBA.call_original(info)
end)

local fixedUpdate = PlayerControl:GetMethod("FixedUpdate", 0)
BOMBA.HOOK(fixedUpdate, {ret="void",args={"ptr"}}, function(instance)
    local result = BOMBA.call_original(instance)
    if not espReady() or not instance then return result end

    globalTick = globalTick + 1
    if globalTick >= 5000 then
        globalTick = 0
        if #pendingVotes == 0 then purgeAll() end
    end

    -- un PlayerControl en cours de destruction est marque ici par OnDestroy
    if deadPC[tostring(instance)] then return result end

    local info = safeCall(function() return getData:Call(instance) end)
    if not info or info == 0 then return result end
    if isLocalPlayer(info) then return result end

    local disconnected = safeCall(function() return BOMBA.read_bool(info, NPI_DISCONNECTED_OFF) end)
    if disconnected then
        purgeKey(tostring(info))
        return result
    end

    local cosmetics = safeCall(function() return BOMBA.read_ptr(instance, COSMETICS_OFF) end)
    if not cosmetics or cosmetics == 0 then return result end

    local textObject = safeCall(function() return BOMBA.read_ptr(cosmetics, NAMETEXT_OFF) end)
    if not textObject or textObject == 0 then return result end

    applyLabel(info, textObject)
    return result
end)

local playerNameSet = PlayerNameColor:GetMethod("Set", 1)
BOMBA.HOOK(playerNameSet, {ret="void",args={"ptr"}}, function(player)
    local result = BOMBA.call_original(player)
    if not espReady() or not player then return result end

    if deadPC[tostring(player)] then return result end

    local info = safeCall(function() return getData:Call(player) end)
    if not info or info == 0 then return result end
    if isLocalPlayer(info) then return result end

    local disconnected = safeCall(function() return BOMBA.read_bool(info, NPI_DISCONNECTED_OFF) end)
    if disconnected then return result end

    local cosmetics = safeCall(function() return BOMBA.read_ptr(player, COSMETICS_OFF) end)
    if not cosmetics or cosmetics == 0 then return result end

    local textObject = safeCall(function() return BOMBA.read_ptr(cosmetics, NAMETEXT_OFF) end)
    if not textObject or textObject == 0 then return result end

    applyLabel(info, textObject)
    return result
end)

local function clearMeeting()
    for i = #pendingVotes, 1, -1 do pendingVotes[i] = nil end
end

local createButton = MeetingHud:GetMethod("CreateButton", 1)
BOMBA.HOOK(createButton, {ret="ptr",args={"ptr","ptr"}}, function(instance, info)
    local result = BOMBA.call_original(instance, info)
    -- ne rien ecrire ici : NameText n'est pas encore assigne
    safeCall(function()
        if not result or result == 0 then return end
        if not info or info == 0 then return end
        -- on ne garde QUE la cle (string) + le label deja sauvegarde.
        -- aucun pointeur NetworkedPlayerInfo n'est conserve.
        local key   = tostring(info)
        local label = labelSnap[key]
        local isLoc = isLocalPlayer(info) and true or false
        pendingVotes[#pendingVotes+1] = {
            area = result, key = key, label = label,
            isLocal = isLoc, done = false
        }
    end)
    return result
end)

local meetingUpdate = MeetingHud:GetMethod("Update", 0)
BOMBA.HOOK(meetingUpdate, {ret="void",args={"ptr"}}, function(instance)
    local result = BOMBA.call_original(instance)
    if not _G.PlayerESP then return result end
    if #pendingVotes == 0 then return result end

    safeCall(function()
        for i = 1, #pendingVotes do
            local v = pendingVotes[i]
            if not v.done then
                if v.isLocal or not v.area or v.area == 0 then
                    v.done = true
                else
                    -- label relu depuis la sauvegarde si absent au moment du report
                    local label = v.label or labelSnap[v.key]
                    if label then
                        local textObject = safeCall(function()
                            return voteNameTextField:Get(v.area)
                        end)
                        if textObject and textObject ~= 0 then
                            local ok = safeCall(function()
                                setText:Call(textObject, label)
                                return true
                            end)
                            if ok then v.done = true end
                        end
                    else
                        v.done = true
                    end
                end
            end
        end
    end)
    return result
end)

local meetingClose = MeetingHud:GetMethod("Close", 0)
BOMBA.HOOK(meetingClose, {ret="void",args={"ptr"}}, function(instance)
    safeCall(clearMeeting)
    return BOMBA.call_original(instance)
end)

local meetingOnDestroy = MeetingHud:GetMethod("OnDestroy", 0)
BOMBA.HOOK(meetingOnDestroy, {ret="void",args={"ptr"}}, function(instance)
    safeCall(clearMeeting)
    return BOMBA.call_original(instance)
end)

local _prevDrawImGui = DrawImGui

function DrawImGui(width, height)
    if _prevDrawImGui then pcall(_prevDrawImGui, width, height) end

    ImGui.SetNextWindowSize({280, 120}, ImGui.Cond_Once)
    if ImGui.Begin("ESP") then
        _G.PlayerESP = ImGui.Checkbox("Player ESP", _G.PlayerESP)

        local status
        if not gameStarted then
            status = "Not in game"
        elseif (os.clock() - gameStartTime) < 5.0 then
            status = "Waiting 5s..."
        else
            status = "Active"
        end
        ImGui.Text(status)

        local resolved = 0
        for _, v in pairs(platformResult) do
            if type(v) == "string" then resolved = resolved + 1 end
        end
        ImGui.Text(string.format("Devices: %d", resolved))
        ImGui.Text(string.format("Meeting rows: %d", #pendingVotes))
        ImGui.Text(string.format("Saved labels: %d", snapCount))

        if ImGui.Button("Reset cache") then fullReset() end
        ImGui.TouchRectCurrentWindow()
    end
    ImGui.End()
end

return "PlayerESP v4.7 loaded"
end

-- =====================================================================
-- SCRIPT: Ghost Chat
-- =====================================================================
local function load_GhostChat()
-- By LoapZ And AI-assisted (Me_LoapZ On Discord).
local enabled = true

local ChatController = BOMBA.Class("", "ChatController")
local PlayerControl = BOMBA.Class("", "PlayerControl")
local NetworkedPlayerInfo = BOMBA.Class("", "NetworkedPlayerInfo")

local AddChat = ChatController:GetMethod("AddChat", 3)

local LocalPlayerField = PlayerControl:GetField("LocalPlayer")
    :cast("ptr")

local GetData = PlayerControl:GetMethod("get_Data", 0)
    :cast({
        ret = "ptr",
        args = {"ptr"}
    })

local IsDeadField = NetworkedPlayerInfo:GetField("IsDead")
    :cast("bool")

function ChatController_AddChat(instance, sourcePlayer, chatText, censor)
    if not enabled or sourcePlayer == nil then
        return BOMBA.call_original(instance, sourcePlayer, chatText, censor)
    end

    local localPlayer = LocalPlayerField:GetStatic()

    if localPlayer == nil then
        return BOMBA.call_original(instance, sourcePlayer, chatText, censor)
    end

    local sourceData = GetData:Call(sourcePlayer)
    local localData = GetData:Call(localPlayer)

    if sourceData == nil or localData == nil then
        return BOMBA.call_original(instance, sourcePlayer, chatText, censor)
    end

    local sourceIsDead = IsDeadField:Get(sourceData)

    if not sourceIsDead then
        return BOMBA.call_original(instance, sourcePlayer, chatText, censor)
    end

    local wasDead = IsDeadField:Get(localData)

    if wasDead then
        return BOMBA.call_original(instance, sourcePlayer, chatText, censor)
    end

    IsDeadField:Set(localData, true)

    local result = BOMBA.call_original(instance, sourcePlayer, chatText, censor)

    IsDeadField:Set(localData, false)

    return result
end

BOMBA.HOOK(AddChat, {
    ret = "void",
    args = {"ptr", "ptr", "string", "bool"}
}, ChatController_AddChat)

function DrawImGui(width, height)
    ImGui.SetNextWindowSize({360, 160}, ImGui.Cond_Once)

    if ImGui.Begin("Ghost Chat", ImGui.WindowFlags_NoCollapse) then
        enabled = ImGui.Checkbox("See ghost messages", enabled)

        ImGui.Separator()

        if enabled then
            ImGui.Text("Ghost chat visibility: ON")
        else
            ImGui.Text("Ghost chat visibility: OFF")
        end
    end

    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

return "Ghost chat loaded"
end

-- =====================================================================
-- SCRIPT: Cooldowns
-- =====================================================================
local function load_Cooldowns()

local state = {
    ladder  = true,
    zipline = true,
}

-- Ladder: Destination @0x38 (Ladder*), CoolDown backing field @0x50 (float)
local LADDER_DEST     = 0x38
local LADDER_COOLDOWN = 0x50

-- ZiplineConsole: CoolDown backing field @0x48 (float)
local ZIPC_COOLDOWN = 0x48

local Ladder         = BOMBA.Class("", "Ladder")
local ZiplineConsole = BOMBA.Class("", "ZiplineConsole")

function Ladder_SetDestinationCooldown(instance)
    local ret = BOMBA.call_original(instance)

    if state.ladder and instance and instance ~= 0 then
        BOMBA.write_float(instance, LADDER_COOLDOWN, 0.0)
        local dest = BOMBA.read_ptr(instance, LADDER_DEST)
        if dest and dest ~= 0 then
            BOMBA.write_float(dest, LADDER_COOLDOWN, 0.0)
        end
    end

    return ret
end

function ZiplineConsole_Update(instance)
    local ret = BOMBA.call_original(instance)

    if state.zipline and instance and instance ~= 0 then
        BOMBA.write_float(instance, ZIPC_COOLDOWN, 0.0)
    end

    return ret
end

BOMBA.HOOK(Ladder:GetMethod("SetDestinationCooldown", 0),
    { ret = "void", args = {"ptr"} },
    Ladder_SetDestinationCooldown)

BOMBA.HOOK(ZiplineConsole:GetMethod("Update", 0),
    { ret = "void", args = {"ptr"} },
    ZiplineConsole_Update)

function DrawImGui(width, height)
    ImGui.SetNextWindowSize({300, 140}, ImGui.Cond_Once)
    if ImGui.Begin("Cooldowns", ImGui.WindowFlags_NoCollapse) then
        state.ladder  = ImGui.Checkbox("No Ladder Cooldown",  state.ladder)
        state.zipline = ImGui.Checkbox("No Zipline Cooldown", state.zipline)
    end
    ImGui.TouchRectCurrentWindow()
    ImGui.End()
end

return "No ladder/zipline cooldown v2 loaded"
end

-- =====================================================================
-- MENU
-- =====================================================================
local Tabs = {
    { label = "Anti Rejoin", load = load_AntiRejoin },
    { label = "Platform Spoofer", load = load_Spoofer },
    { label = "Disable Kill", load = load_DisableKill },
    { label = "Pet Player", load = load_PetPlayer },
    { label = "Lobby Extender", load = load_LobbyExtender },
    { label = "Jail Player", load = load_JailPlayer },
    { label = "Door Tracker", load = load_DoorTracker },
    { label = "Host Options", load = load_HostOptions },
    { label = "Host Kit", load = load_HostKit },
    { label = "Sabotage Toolkit", load = load_Sabotage },
    { label = "Door Closer", load = load_DoorCloser },
    { label = "Level Guard", load = load_LevelGuard },
    { label = "Player ESP", load = load_PlayerESP },
    { label = "Ghost Chat", load = load_GhostChat },
    { label = "Cooldowns", load = load_Cooldowns },
}

-- Sabotage Toolkit loads first, so Host Kit and Host Options can chain into it
local LOAD_ORDER = { 10, 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14, 15 }
local LEVEL_GUARD = 12

for _, i in ipairs(LOAD_ORDER) do
    local tab = Tabs[i]
    DrawImGui = nil
    local ok, err = pcall(tab.load)
    if ok then
        tab.draw = DrawImGui
        if tab.draw == nil then tab.error = "no menu returned: " .. tostring(err) end
    else
        tab.error = tostring(err)
    end
end
DrawImGui = nil

local RealImGui = ImGui
local function nothing() end

-- While a script draws, its own window calls are redirected into the pane
local PaneImGui = setmetatable({
    Begin = function() return true end,
    End = nothing,
    SetNextWindowSize = nothing,
    SetNextWindowPos = nothing,
    TouchRectCurrentWindow = nothing,
    TextColored = function(color, text)
        local pushed = pcall(RealImGui.PushStyleColor, RealImGui.Col_Text, color)
        RealImGui.Text(text)
        if pushed then RealImGui.PopStyleColor(1) end
    end,
}, { __index = RealImGui })

-- Draws nothing, so Level Guard keeps scanning when its tab is not open
local SilentImGui = setmetatable({
    Begin = function() return false end,
    End = nothing,
    SetNextWindowSize = nothing,
    TouchRectCurrentWindow = nothing,
}, { __index = RealImGui })

local function runDraw(tab, proxy, width, height)
    ImGui = proxy
    local ok, err = pcall(tab.draw, width, height)
    ImGui = RealImGui
    return ok, err
end

local activeTab = 1

local CYAN     = { 0.12, 0.77, 0.97, 1.0 }
local GREY     = { 0.50, 0.56, 0.64, 1.0 }
local SELECTED = { 0.07, 0.47, 0.66, 1.0 }
local IDLE     = { 0.06, 0.08, 0.11, 1.0 }
local HOVER    = { 0.09, 0.15, 0.21, 1.0 }
local HEADER   = { 0.06, 0.11, 0.15, 1.0 }

local function push(list)
    local n = 0
    for _, c in ipairs(list) do
        if c[1] ~= nil and pcall(RealImGui.PushStyleColor, c[1], c[2]) then n = n + 1 end
    end
    return n
end

local function pop(n)
    if n > 0 then RealImGui.PopStyleColor(n) end
end

local function colorButton(label, size, base, hover)
    local n = push({
        { RealImGui.Col_Button, base },
        { RealImGui.Col_ButtonHovered, hover },
        { RealImGui.Col_ButtonActive, hover },
    })
    local clicked = RealImGui.Button(label, size)
    pop(n)
    return clicked
end

local function colorText(color, text)
    local n = push({ { RealImGui.Col_Text, color } })
    RealImGui.Text(text)
    pop(n)
end

function DrawImGui(width, height)
    local winW = (width and width > 0) and width * 0.86 or 760
    local winH = (height and height > 0) and height * 0.90 or 500
    local sideW = math.floor(winW * 0.29)
    local btnW = sideW - 40
    local btnH = math.max(32, math.floor(winH * 0.068))
    local levelShown = false

    RealImGui.SetNextWindowSize({ winW, winH }, RealImGui.Cond_Once)
    local theme = push({
        { RealImGui.Col_WindowBg,      { 0.03, 0.04, 0.06, 0.97 } },
        { RealImGui.Col_ChildBg,       { 0.04, 0.05, 0.07, 1.0 } },
        { RealImGui.Col_TitleBg,       { 0.05, 0.11, 0.17, 1.0 } },
        { RealImGui.Col_TitleBgActive, { 0.05, 0.11, 0.17, 1.0 } },
        { RealImGui.Col_Border,        { 0.13, 0.18, 0.24, 1.0 } },
        { RealImGui.Col_CheckMark,     CYAN },
    })

    if RealImGui.Begin("All Tools") then
        if RealImGui.BeginChild("AllSidebar", { sideW, 0 }, true) then
            colorText(CYAN, "ALL TOOLS")
            colorText(GREY, "MOD MENU")
            RealImGui.Separator()
            RealImGui.Spacing()
            for i, tab in ipairs(Tabs) do
                local on = (activeTab == i)
                if colorButton(tab.label .. "##alltab" .. i, { btnW, btnH },
                        on and SELECTED or IDLE, on and SELECTED or HOVER) then
                    activeTab = i
                end
            end
        end
        RealImGui.EndChild()

        RealImGui.SameLine()
        if RealImGui.BeginChild("AllContent", { 0, 0 }, true) then
            local tab = Tabs[activeTab]
            colorButton("##allaccent", { 4, btnH }, CYAN, CYAN)
            RealImGui.SameLine()
            colorButton(tab.label .. "##allheader", { 0, btnH }, HEADER, HEADER)
            RealImGui.Spacing()

            if tab.draw then
                if activeTab == LEVEL_GUARD then levelShown = true end
                local ok, err = runDraw(tab, PaneImGui, width, height)
                if not ok then RealImGui.TextWrapped("draw error: " .. tostring(err)) end
            else
                RealImGui.TextWrapped("failed to load: " .. tostring(tab.error))
            end
        end
        RealImGui.EndChild()
    end
    RealImGui.TouchRectCurrentWindow()
    RealImGui.End()
    pop(theme)

    local guard = Tabs[LEVEL_GUARD]
    if guard.draw and not levelShown then runDraw(guard, SilentImGui, width, height) end
end

ALL_TOOLS_LOADED = true
return "All Tools loaded"
