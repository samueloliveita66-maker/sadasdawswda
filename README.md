repeat task.wait() until game:IsLoaded()

local TweenService    = game:GetService("TweenService")
local TeleportService = game:GetService("TeleportService")
local HttpService     = game:GetService("HttpService")
local Players         = game:GetService("Players")
local UIS             = game:GetService("UserInputService")
local RunService      = game:GetService("RunService")
local StarterGui      = game:GetService("StarterGui")

local LocalPlayer = Players.LocalPlayer
local placeId     = game.PlaceId

local AutoHop      = false
local Delay        = 10
local visited      = {}
local lang         = "PT"
local notifEnabled = true
local notifSound   = true
local showPlayers  = true
local flyEnabled   = false
local flySpeed     = 60
local walkSpeed    = 16
local currentSpeed = 16
local flyConn      = nil
local bodyVel      = nil
local bodyGyro     = nil

local request = (syn and syn.request) or (http and http.request) or http_request
local hasHTTP = request ~= nil

-- ══════════════════════════════════════════
--  TEXTOS
-- ══════════════════════════════════════════
local T = {
    PT = {
        subtitle    = "SERVER HOPPER  v3.2",
        smart       = "SMART HOP",
        low         = "SERVIDOR VAZIO",
        full        = "SERVIDOR CHEIO",
        rich        = "SERVIDOR RICO",
        random      = "RANDOM HOP",
        mid         = "SERVIDOR MÉDIO",
        autoHop     = "AUTO HOP",
        reset       = "RESETAR",
        delay       = "DELAY",
        notifOn     = "NOTIFICAÇÕES",
        lang        = "IDIOMA  PT/EN",
        music       = "MÚSICA",
        notifSnd    = "SOM NOTIF",
        showPlrs    = "VER PLAYERS",
        rejoin      = "RECONECTAR",
        copyJob     = "COPIAR JOB ID",
        clrVis      = "LIMPAR VISTOS",
        speed       = "VELOCIDADE",
        fly         = "VOAR",
        ready       = "Sistema pronto",
        proMode     = "Modo PRO ativo",
        simpleMode  = "Modo simples",
        searching   = "Buscando...",
        noHTTP      = "HTTP indisponivel",
        fetchErr    = "Erro na busca",
        teleport    = "Teleportando...",
        teleErr     = "Falha no teleport",
        smartSt     = "Smart: ",
        emptySt     = "Vazio: ",
        fullSt      = "Cheio: ",
        noFull      = "Nenhum cheio",
        richSearch  = "Procurando rico...",
        noServ      = "Sem servidores",
        richSt      = "Rico: ",
        randomSt    = "Random: ",
        midSt       = "Médio: ",
        autoOn      = "Auto Hop: LIGADO",
        autoOff     = "Auto Hop: DESLIGADO",
        autoCount   = "Hop em ",
        secs        = "s",
        joined      = "entrou no servidor",
        left        = "saiu do servidor",
        newAcc      = "CONTA NOVA",
        oldAcc      = "VETERANO",
        players     = " jogadores",
        secHop      = "HOP",
        secCfg      = "CONFIG",
        secOther    = "OUTRO",
        secMov      = "MOVIMENTO",
        copiedJob   = "Job ID copiado!",
        noClipboard = "Clipboard indisponivel",
        clearedVis  = "Visitados limpos!",
        musicOn     = "Música: ON",
        musicOff    = "Música: OFF",
        sndOn       = "Som notif: ON",
        sndOff      = "Som notif: OFF",
        plrsOn      = "Ver players: ON",
        plrsOff     = "Ver players: OFF",
        flyOn       = "Voar: LIGADO",
        flyOff      = "Voar: DESLIGADO",
        spd         = "Spd: ",
        resetOk     = "Personagem resetado",
    },
    EN = {
        subtitle    = "SERVER HOPPER  v3.2",
        smart       = "SMART HOP",
        low         = "EMPTY SERVER",
        full        = "FULL SERVER",
        rich        = "RICH SERVER",
        random      = "RANDOM HOP",
        mid         = "MID SERVER",
        autoHop     = "AUTO HOP",
        reset       = "RESET",
        delay       = "DELAY",
        notifOn     = "NOTIFICATIONS",
        lang        = "LANGUAGE  PT/EN",
        music       = "MUSIC",
        notifSnd    = "NOTIF SOUND",
        showPlrs    = "SHOW PLAYERS",
        rejoin      = "REJOIN",
        copyJob     = "COPY JOB ID",
        clrVis      = "CLEAR VISITED",
        speed       = "SPEED",
        fly         = "FLY",
        ready       = "System ready",
        proMode     = "PRO Mode active",
        simpleMode  = "Simple mode",
        searching   = "Searching...",
        noHTTP      = "HTTP unavailable",
        fetchErr    = "Fetch error",
        teleport    = "Teleporting...",
        teleErr     = "Teleport failed",
        smartSt     = "Smart: ",
        emptySt     = "Empty: ",
        fullSt      = "Full: ",
        noFull      = "None full",
        richSearch  = "Finding rich...",
        noServ      = "No servers",
        richSt      = "Rich: ",
        randomSt    = "Random: ",
        midSt       = "Mid: ",
        autoOn      = "Auto Hop: ON",
        autoOff     = "Auto Hop: OFF",
        autoCount   = "Hop in ",
        secs        = "s",
        joined      = "joined the server",
        left        = "left the server",
        newAcc      = "NEW ACC",
        oldAcc      = "VETERAN",
        players     = " players",
        secHop      = "HOP",
        secCfg      = "CONFIG",
        secOther    = "OTHER",
        secMov      = "MOVEMENT",
        copiedJob   = "Job ID copied!",
        noClipboard = "Clipboard unavailable",
        clearedVis  = "Visited cleared!",
        musicOn     = "Music: ON",
        musicOff    = "Music: OFF",
        sndOn       = "Notif sound: ON",
        sndOff      = "Notif sound: OFF",
        plrsOn      = "Show players: ON",
        plrsOff     = "Show players: OFF",
        flyOn       = "Fly: ON",
        flyOff      = "Fly: OFF",
        spd         = "Spd: ",
        resetOk     = "Character reset",
    }
}

local function tx(k) return T[lang][k] or k end

-- ══════════════════════════════════════════
--  CORES
-- ══════════════════════════════════════════
local C = {
    bg        = Color3.fromRGB(8,   10,  18),
    panel     = Color3.fromRGB(13,  16,  28),
    card      = Color3.fromRGB(18,  22,  38),
    border    = Color3.fromRGB(35,  45,  80),
    accent    = Color3.fromRGB(0,   140, 255),
    accentDim = Color3.fromRGB(0,    70, 140),
    green     = Color3.fromRGB(0,   210,  90),
    red       = Color3.fromRGB(220,  50,  60),
    yellow    = Color3.fromRGB(255, 200,  40),
    white     = Color3.fromRGB(220, 228, 255),
    muted     = Color3.fromRGB(80,   95, 140),
    purple    = Color3.fromRGB(180,  80, 255),
    orange    = Color3.fromRGB(255, 130,  30),
    cyan      = Color3.fromRGB(0,   220, 210),
}

-- ══════════════════════════════════════════
--  HELPERS
-- ══════════════════════════════════════════
local function tw(obj, props, dur, style, dir)
    TweenService:Create(obj,
        TweenInfo.new(dur or 0.25, style or Enum.EasingStyle.Quart, dir or Enum.EasingDirection.Out),
        props):Play()
end

local function mkCorner(p, r)
    local c = Instance.new("UICorner", p); c.CornerRadius = UDim.new(0, r or 8); return c
end

local function mkStroke(p, col, thick)
    local s = Instance.new("UIStroke", p)
    s.Color = col or C.border; s.Thickness = thick or 1; return s
end

-- ══════════════════════════════════════════
--  MUSICA
-- ══════════════════════════════════════════
local sound = Instance.new("Sound")
sound.SoundId  = "rbxassetid://1843671235"
sound.Volume   = 0.35
sound.Looped   = false
sound.Parent   = game:GetService("SoundService")
sound:Play()

-- ══════════════════════════════════════════
--  GUI ROOT
-- ══════════════════════════════════════════
local gui = Instance.new("ScreenGui")
gui.Name           = "SamucaGodV32"
gui.ResetOnSpawn   = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent         = LocalPlayer:WaitForChild("PlayerGui")

-- ══════════════════════════════════════════
--  NOTIFICACOES
-- ══════════════════════════════════════════
local notifHolder = Instance.new("Frame", gui)
notifHolder.Name                  = "NotifHolder"
notifHolder.Size                  = UDim2.new(0, 285, 1, -20)
notifHolder.Position              = UDim2.new(1, -295, 0, 10)
notifHolder.BackgroundTransparency = 1

local notifList = Instance.new("UIListLayout", notifHolder)
notifList.SortOrder         = Enum.SortOrder.LayoutOrder
notifList.VerticalAlignment = Enum.VerticalAlignment.Top
notifList.Padding           = UDim.new(0, 7)

local notifCount = 0

local function getTag(name)
    local n = name:lower()
    if     n:find("god")  or n:find("king") or n:find("boss") then return "GOD",  C.yellow
    elseif n:find("pro")  or n:find("elite")                   then return "PRO",  C.accent
    elseif n:find("noob") or n:find("nub")                     then return "NOOB", C.muted
    elseif n:find("hack") or n:find("sus")                     then return "SUS",  C.red
    end
    return nil, nil
end

local function showNotif(playerName, isJoin, accountAge)
    if not notifEnabled then return end
    if not showPlayers then return end
    notifCount += 1

    local tag, tagColor = getTag(playerName)
    local ageTag = ""
    if accountAge then
        if accountAge < 30        then ageTag = tx("newAcc")
        elseif accountAge > 365*3 then ageTag = tx("oldAcc") end
    end

    local card = Instance.new("Frame", notifHolder)
    card.Name             = "N"..notifCount
    card.Size             = UDim2.new(1, 0, 0, 62)
    card.BackgroundColor3 = C.panel
    card.LayoutOrder      = notifCount
    card.ClipsDescendants = true
    mkCorner(card, 10)
    mkStroke(card, isJoin and C.green or C.red, 1)

    local bar = Instance.new("Frame", card)
    bar.Size             = UDim2.new(0, 3, 1, 0)
    bar.BackgroundColor3 = isJoin and C.green or C.red
    bar.BorderSizePixel  = 0
    mkCorner(bar, 2)

    local dot = Instance.new("Frame", card)
    dot.Size             = UDim2.new(0, 7, 0, 7)
    dot.Position         = UDim2.new(0, 13, 0.5, -3)
    dot.BackgroundColor3 = isJoin and C.green or C.red
    dot.BorderSizePixel  = 0
    mkCorner(dot, 4)

    local nameL = Instance.new("TextLabel", card)
    nameL.Position            = UDim2.new(0, 27, 0, 10)
    nameL.Size                = UDim2.new(1, -35, 0, 18)
    nameL.BackgroundTransparency = 1
    nameL.Text                = playerName
    nameL.TextSize            = 13
    nameL.Font                = Enum.Font.GothamBold
    nameL.TextColor3          = C.white
    nameL.TextXAlignment      = Enum.TextXAlignment.Left
    nameL.TextTruncate        = Enum.TextTruncate.AtEnd

    if tag then
        local tl = Instance.new("TextLabel", card)
        tl.Position              = UDim2.new(0, 27, 0, 30)
        tl.Size                  = UDim2.new(0, 46, 0, 13)
        tl.BackgroundColor3      = tagColor
        tl.BackgroundTransparency = 0.75
        tl.Text                  = tag
        tl.TextSize              = 9
        tl.Font                  = Enum.Font.GothamBold
        tl.TextColor3            = tagColor
        mkCorner(tl, 3)
    end

    local stL = Instance.new("TextLabel", card)
    stL.Position            = UDim2.new(0, tag and 80 or 27, 0, 32)
    stL.Size                = UDim2.new(1, -100, 0, 13)
    stL.BackgroundTransparency = 1
    stL.Text                = (isJoin and "+ " or "- ")..tx(isJoin and "joined" or "left")
    stL.TextSize            = 10
    stL.Font                = Enum.Font.Gotham
    stL.TextColor3          = isJoin and C.green or C.red
    stL.TextXAlignment      = Enum.TextXAlignment.Left

    if ageTag ~= "" then
        local al = Instance.new("TextLabel", card)
        al.Position              = UDim2.new(1, -66, 0, 10)
        al.Size                  = UDim2.new(0, 58, 0, 13)
        al.BackgroundColor3      = C.accentDim
        al.BackgroundTransparency = 0.5
        al.Text                  = ageTag
        al.TextSize              = 9
        al.Font                  = Enum.Font.GothamBold
        al.TextColor3            = C.accent
        mkCorner(al, 3)
    end

    local pbg = Instance.new("Frame", card)
    pbg.Size             = UDim2.new(1, 0, 0, 2)
    pbg.Position         = UDim2.new(0, 0, 1, -2)
    pbg.BackgroundColor3 = C.border
    pbg.BorderSizePixel  = 0

    local pb = Instance.new("Frame", pbg)
    pb.Size             = UDim2.new(1, 0, 1, 0)
    pb.BackgroundColor3 = isJoin and C.green or C.red
    pb.BorderSizePixel  = 0

    card.Position = UDim2.new(1, 10, 0, 0)
    tw(card, {Position = UDim2.new(0,0,0,0)}, 0.3, Enum.EasingStyle.Quart)

    task.spawn(function()
        while card.Parent do
            tw(dot, {BackgroundTransparency=0.8}, 0.5)
            task.wait(0.5)
            tw(dot, {BackgroundTransparency=0}, 0.5)
            task.wait(0.5)
        end
    end)

    tw(pb, {Size = UDim2.new(0,0,1,0)}, 4.5, Enum.EasingStyle.Linear)
    task.delay(4.5, function()
        tw(card, {Position = UDim2.new(1,10,0,0)}, 0.22, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
        task.wait(0.28)
        card:Destroy()
    end)
end

Players.PlayerAdded:Connect(function(p)
    local age; pcall(function() age = p.AccountAge end)
    showNotif(p.Name, true, age)
end)

Players.PlayerRemoving:Connect(function(p)
    showNotif(p.Name, false, nil)
end)

task.delay(2, function()
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local age; pcall(function() age = p.AccountAge end)
            showNotif(p.Name, true, age)
            task.wait(0.35)
        end
    end
end)

-- ══════════════════════════════════════════
--  JANELA PRINCIPAL
-- ══════════════════════════════════════════
local WIN_W = 240
local WIN_H = 640

local shadow = Instance.new("Frame", gui)
shadow.Size             = UDim2.new(0, WIN_W+12, 0, WIN_H+12)
shadow.BackgroundColor3 = Color3.fromRGB(0,0,0)
shadow.BackgroundTransparency = 0.5
shadow.BorderSizePixel  = 0
mkCorner(shadow, 14)

local win = Instance.new("Frame", gui)
win.Name             = "Win"
win.Size             = UDim2.new(0, WIN_W, 0, WIN_H)
win.BackgroundColor3 = C.bg
win.ClipsDescendants = true
win.BorderSizePixel  = 0
mkCorner(win, 12)
mkStroke(win, C.border, 1)

local startX, startY = 60, 70
win.Position    = UDim2.new(0, startX, 0, startY)
shadow.Position = UDim2.new(0, startX-6, 0, startY-6)

-- ENTRADA SUAVE (sem glitch exagerado)
win.BackgroundTransparency = 1
shadow.BackgroundTransparency = 1
tw(win,    {BackgroundTransparency = 0}, 0.4, Enum.EasingStyle.Quart)
tw(shadow, {BackgroundTransparency = 0.5}, 0.4, Enum.EasingStyle.Quart)

-- ══════════════════════════════════════════
--  ARRASTE
-- ══════════════════════════════════════════
local dragging  = false
local dragStart = Vector2.new()
local winStart  = Vector2.new()

local function clampPos(x, y)
    local vp = game:GetService("Workspace").CurrentCamera.ViewportSize
    return math.clamp(x, 0, vp.X - WIN_W), math.clamp(y, 0, vp.Y - WIN_H)
end

local function updateWinPos(x, y)
    local cx, cy = clampPos(x, y)
    win.Position    = UDim2.new(0, cx, 0, cy)
    shadow.Position = UDim2.new(0, cx-6, 0, cy-6)
end

-- ══════════════════════════════════════════
--  HEADER
-- ══════════════════════════════════════════
local header = Instance.new("Frame", win)
header.Name             = "Header"
header.Size             = UDim2.new(1, 0, 0, 64)
header.BackgroundColor3 = C.panel
header.BorderSizePixel  = 0
header.ZIndex           = 5

local hGrad = Instance.new("UIGradient", header)
hGrad.Color    = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 60, 140)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(8, 10, 18)),
})
hGrad.Rotation = 90

local hLine = Instance.new("Frame", header)
hLine.Size             = UDim2.new(1, 0, 0, 1)
hLine.Position         = UDim2.new(0, 0, 1, 0)
hLine.BackgroundColor3 = C.accent
hLine.BackgroundTransparency = 0.35
hLine.BorderSizePixel  = 0

-- Logo lado esquerdo
local hDot = Instance.new("Frame", header)
hDot.Size             = UDim2.new(0, 6, 0, 6)
hDot.Position         = UDim2.new(0, 12, 0, 16)
hDot.BackgroundColor3 = C.accent
hDot.BorderSizePixel  = 0
mkCorner(hDot, 3)

local titleL = Instance.new("TextLabel", header)
titleL.Position       = UDim2.new(0, 24, 0, 8)
titleL.Size           = UDim2.new(1, -58, 0, 20)
titleL.BackgroundTransparency = 1
titleL.Text           = "SAMUCA GOD"
titleL.TextSize       = 14
titleL.Font           = Enum.Font.GothamBold
titleL.TextColor3     = C.white
titleL.TextXAlignment = Enum.TextXAlignment.Left

local subL = Instance.new("TextLabel", header)
subL.Position       = UDim2.new(0, 24, 0, 29)
subL.Size           = UDim2.new(1, -58, 0, 13)
subL.BackgroundTransparency = 1
subL.Text           = tx("subtitle")
subL.TextSize       = 9
subL.Font           = Enum.Font.Gotham
subL.TextColor3     = C.accent
subL.TextXAlignment = Enum.TextXAlignment.Left

-- Status pill
local pill = Instance.new("Frame", header)
pill.Size             = UDim2.new(1, -20, 0, 16)
pill.Position         = UDim2.new(0, 10, 0, 44)
pill.BackgroundColor3 = C.card
pill.BorderSizePixel  = 0
mkCorner(pill, 7)
mkStroke(pill, C.border, 1)

local sDot = Instance.new("Frame", pill)
sDot.Size             = UDim2.new(0, 6, 0, 6)
sDot.Position         = UDim2.new(0, 7, 0.5, -3)
sDot.BackgroundColor3 = C.green
sDot.BorderSizePixel  = 0
mkCorner(sDot, 3)

local statusL = Instance.new("TextLabel", pill)
statusL.Position       = UDim2.new(0, 18, 0, 0)
statusL.Size           = UDim2.new(1, -22, 1, 0)
statusL.BackgroundTransparency = 1
statusL.TextSize       = 9
statusL.Font           = Enum.Font.Gotham
statusL.TextColor3     = C.muted
statusL.TextXAlignment = Enum.TextXAlignment.Left
statusL.Text           = tx("ready")

local function setStatus(s) statusL.Text = s end

-- Botão minimizar
local minBtn = Instance.new("TextButton", header)
minBtn.Size             = UDim2.new(0, 22, 0, 22)
minBtn.Position         = UDim2.new(1, -28, 0, 7)
minBtn.BackgroundColor3 = C.card
minBtn.Text             = ""
minBtn.BorderSizePixel  = 0
mkCorner(minBtn, 11)
mkStroke(minBtn, C.border, 1)

local minIcon = Instance.new("TextLabel", minBtn)
minIcon.Size                = UDim2.new(1,0,1,0)
minIcon.BackgroundTransparency = 1
minIcon.Text                = "−"
minIcon.TextSize             = 14
minIcon.Font                 = Enum.Font.GothamBold
minIcon.TextColor3           = C.muted

local minimized = false
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    local targetH = minimized and 64 or WIN_H
    tw(win,    {Size = UDim2.new(0, WIN_W, 0, targetH)}, 0.28, Enum.EasingStyle.Quart)
    tw(shadow, {Size = UDim2.new(0, WIN_W+12, 0, targetH+12)}, 0.28, Enum.EasingStyle.Quart)
    minIcon.Text = minimized and "+" or "−"
end)

-- Arrastar
local dragBtn = Instance.new("TextButton", header)
dragBtn.Size                = UDim2.new(1, -38, 1, 0)
dragBtn.BackgroundTransparency = 1
dragBtn.Text                = ""
dragBtn.BorderSizePixel     = 0
dragBtn.ZIndex              = 10

dragBtn.MouseButton1Down:Connect(function(mx, my)
    dragging  = true
    dragStart = Vector2.new(mx, my)
    local ap  = win.AbsolutePosition
    winStart  = Vector2.new(ap.X, ap.Y)
end)

UIS.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - Vector3.new(dragStart.X, dragStart.Y, 0)
        updateWinPos(winStart.X + delta.X, winStart.Y + delta.Y)
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- Toggle button flutuante
local toggleBtn = Instance.new("TextButton", gui)
toggleBtn.Size             = UDim2.new(0, 40, 0, 40)
toggleBtn.Position         = UDim2.new(0, 10, 0, 78)
toggleBtn.BackgroundColor3 = C.panel
toggleBtn.Text             = ""
toggleBtn.BorderSizePixel  = 0
mkCorner(toggleBtn, 20)
mkStroke(toggleBtn, C.accent, 1)

local toggleL = Instance.new("TextLabel", toggleBtn)
toggleL.Size                = UDim2.new(1,0,1,0)
toggleL.BackgroundTransparency = 1
toggleL.Text                = "SG"
toggleL.TextSize             = 11
toggleL.Font                 = Enum.Font.GothamBold
toggleL.TextColor3           = C.accent

toggleBtn.MouseButton1Click:Connect(function()
    win.Visible    = not win.Visible
    shadow.Visible = win.Visible
end)

task.spawn(function()
    while true do
        tw(toggleBtn, {BackgroundColor3 = C.accentDim}, 1.4)
        task.wait(1.4)
        tw(toggleBtn, {BackgroundColor3 = C.panel}, 1.4)
        task.wait(1.4)
    end
end)

-- ══════════════════════════════════════════
--  CORPO SCROLL
-- ══════════════════════════════════════════
local body = Instance.new("ScrollingFrame", win)
body.Size                   = UDim2.new(1, 0, 1, -64)
body.Position               = UDim2.new(0, 0, 0, 64)
body.BackgroundTransparency = 1
body.BorderSizePixel        = 0
body.ScrollBarThickness     = 2
body.ScrollBarImageColor3   = C.accent
body.CanvasSize             = UDim2.new(0, 0, 0, 0)
body.AutomaticCanvasSize    = Enum.AutomaticSize.Y

local bPad = Instance.new("UIPadding", body)
bPad.PaddingLeft   = UDim.new(0, 10)
bPad.PaddingRight  = UDim.new(0, 10)
bPad.PaddingTop    = UDim.new(0, 10)
bPad.PaddingBottom = UDim.new(0, 10)

local bLayout = Instance.new("UIListLayout", body)
bLayout.SortOrder = Enum.SortOrder.LayoutOrder
bLayout.Padding   = UDim.new(0, 6)

local lo = 0
local allBtns = {}

local function mkSection(key)
    lo += 1
    local f = Instance.new("Frame", body)
    f.Size             = UDim2.new(1, 0, 0, 14)
    f.BackgroundTransparency = 1
    f.LayoutOrder      = lo

    local l = Instance.new("TextLabel", f)
    l.Size             = UDim2.new(0, 90, 1, 0)
    l.BackgroundTransparency = 1
    l.Text             = tx(key)
    l.TextSize         = 9
    l.Font             = Enum.Font.GothamBold
    l.TextColor3       = C.accent
    l.TextXAlignment   = Enum.TextXAlignment.Left

    local ln = Instance.new("Frame", f)
    ln.Position        = UDim2.new(0, 94, 0.5, 0)
    ln.Size            = UDim2.new(1, -94, 0, 1)
    ln.BackgroundColor3 = C.border
    ln.BorderSizePixel = 0

    return l
end

local function mkBtn(key, accent, icon, onClick)
    lo += 1
    local row = Instance.new("Frame", body)
    row.Size             = UDim2.new(1, 0, 0, 36)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel  = 0
    row.LayoutOrder      = lo
    mkCorner(row, 8)
    mkStroke(row, C.border, 1)

    local iBox = Instance.new("Frame", row)
    iBox.Size             = UDim2.new(0, 28, 0, 28)
    iBox.Position         = UDim2.new(0, 4, 0.5, -14)
    iBox.BackgroundColor3 = accent
    iBox.BackgroundTransparency = 0.8
    iBox.BorderSizePixel  = 0
    mkCorner(iBox, 6)

    local iL = Instance.new("TextLabel", iBox)
    iL.Size                = UDim2.new(1,0,1,0)
    iL.BackgroundTransparency = 1
    iL.Text                = icon
    iL.TextSize             = 12
    iL.Font                 = Enum.Font.GothamBold
    iL.TextColor3           = accent

    local lbl = Instance.new("TextLabel", row)
    lbl.Position       = UDim2.new(0, 38, 0, 0)
    lbl.Size           = UDim2.new(1, -50, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text           = tx(key)
    lbl.TextSize       = 11
    lbl.Font           = Enum.Font.GothamBold
    lbl.TextColor3     = C.white
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local chev = Instance.new("TextLabel", row)
    chev.Size             = UDim2.new(0, 14, 1, 0)
    chev.Position         = UDim2.new(1, -16, 0, 0)
    chev.BackgroundTransparency = 1
    chev.Text             = "›"
    chev.TextSize         = 14
    chev.Font             = Enum.Font.GothamBold
    chev.TextColor3       = C.muted

    local btn = Instance.new("TextButton", row)
    btn.Size                = UDim2.new(1,0,1,0)
    btn.BackgroundTransparency = 1
    btn.Text                = ""
    btn.BorderSizePixel     = 0

    btn.MouseEnter:Connect(function()
        tw(row, {BackgroundColor3 = C.panel}, 0.1)
        tw(lbl, {TextColor3 = accent}, 0.1)
        mkStroke(row, accent, 1)
    end)
    btn.MouseLeave:Connect(function()
        tw(row, {BackgroundColor3 = C.card}, 0.1)
        tw(lbl, {TextColor3 = C.white}, 0.1)
        mkStroke(row, C.border, 1)
    end)
    btn.MouseButton1Click:Connect(function()
        tw(row, {BackgroundColor3 = accent}, 0.06)
        task.wait(0.06)
        tw(row, {BackgroundColor3 = C.panel}, 0.18)
        onClick()
    end)

    table.insert(allBtns, {lbl=lbl, key=key})
    return lbl
end

local function mkToggle(key, init, colOn, icon, onToggle)
    lo += 1
    local row = Instance.new("Frame", body)
    row.Size             = UDim2.new(1, 0, 0, 36)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel  = 0
    row.LayoutOrder      = lo
    mkCorner(row, 8)
    mkStroke(row, C.border, 1)

    local iBox = Instance.new("Frame", row)
    iBox.Size             = UDim2.new(0, 28, 0, 28)
    iBox.Position         = UDim2.new(0, 4, 0.5, -14)
    iBox.BackgroundColor3 = init and colOn or C.muted
    iBox.BackgroundTransparency = 0.8
    iBox.BorderSizePixel  = 0
    mkCorner(iBox, 6)

    local iL = Instance.new("TextLabel", iBox)
    iL.Size                = UDim2.new(1,0,1,0)
    iL.BackgroundTransparency = 1
    iL.Text                = icon
    iL.TextSize             = 12
    iL.Font                 = Enum.Font.GothamBold
    iL.TextColor3           = init and colOn or C.muted

    local lbl = Instance.new("TextLabel", row)
    lbl.Position       = UDim2.new(0, 38, 0, 0)
    lbl.Size           = UDim2.new(1, -78, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text           = tx(key)
    lbl.TextSize       = 11
    lbl.Font           = Enum.Font.GothamBold
    lbl.TextColor3     = init and colOn or C.muted
    lbl.TextXAlignment = Enum.TextXAlignment.Left

    local track = Instance.new("Frame", row)
    track.Size             = UDim2.new(0, 34, 0, 18)
    track.Position         = UDim2.new(1, -40, 0.5, -9)
    track.BackgroundColor3 = init and colOn or C.border
    track.BorderSizePixel  = 0
    mkCorner(track, 9)

    local knob = Instance.new("Frame", track)
    knob.Size             = UDim2.new(0, 12, 0, 12)
    knob.Position         = init and UDim2.new(1,-15,0.5,-6) or UDim2.new(0,3,0.5,-6)
    knob.BackgroundColor3 = Color3.new(1,1,1)
    knob.BorderSizePixel  = 0
    mkCorner(knob, 6)

    local state = init
    local btn   = Instance.new("TextButton", row)
    btn.Size                = UDim2.new(1,0,1,0)
    btn.BackgroundTransparency = 1
    btn.Text                = ""
    btn.BorderSizePixel     = 0

    local function refresh()
        local col = state and colOn or C.muted
        tw(track, {BackgroundColor3 = state and colOn or C.border}, 0.16)
        tw(knob,  {Position = state and UDim2.new(1,-15,0.5,-6) or UDim2.new(0,3,0.5,-6)}, 0.16)
        tw(lbl,   {TextColor3 = col}, 0.16)
        tw(iBox,  {BackgroundColor3 = col}, 0.16)
        tw(iL,    {TextColor3 = col}, 0.16)
    end

    btn.MouseButton1Click:Connect(function()
        state = not state
        refresh()
        onToggle(state)
    end)

    table.insert(allBtns, {lbl=lbl, key=key})
    return lbl
end

-- Slider de delay
local delayLbl, delayValL
local function mkDelay()
    lo += 1
    local row = Instance.new("Frame", body)
    row.Size             = UDim2.new(1, 0, 0, 48)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel  = 0
    row.LayoutOrder      = lo
    mkCorner(row, 8)
    mkStroke(row, C.border, 1)

    local top = Instance.new("Frame", row)
    top.Size             = UDim2.new(1,-16, 0, 20)
    top.Position         = UDim2.new(0, 8, 0, 6)
    top.BackgroundTransparency = 1

    delayLbl = Instance.new("TextLabel", top)
    delayLbl.Size             = UDim2.new(0.5,0,1,0)
    delayLbl.BackgroundTransparency = 1
    delayLbl.Text             = tx("delay")
    delayLbl.TextSize         = 11
    delayLbl.Font             = Enum.Font.GothamBold
    delayLbl.TextColor3       = C.muted
    delayLbl.TextXAlignment   = Enum.TextXAlignment.Left

    delayValL = Instance.new("TextLabel", top)
    delayValL.Size            = UDim2.new(0.5,0,1,0)
    delayValL.Position        = UDim2.new(0.5,0,0,0)
    delayValL.BackgroundTransparency = 1
    delayValL.Text            = Delay.."s"
    delayValL.TextSize        = 11
    delayValL.Font            = Enum.Font.GothamBold
    delayValL.TextColor3      = C.accent
    delayValL.TextXAlignment  = Enum.TextXAlignment.Right

    local trackBg = Instance.new("Frame", row)
    trackBg.Size             = UDim2.new(1,-16, 0, 4)
    trackBg.Position         = UDim2.new(0, 8, 0, 32)
    trackBg.BackgroundColor3 = C.border
    trackBg.BorderSizePixel  = 0
    mkCorner(trackBg, 2)

    local fill = Instance.new("Frame", trackBg)
    fill.Size             = UDim2.new((Delay-5)/25, 0, 1, 0)
    fill.BackgroundColor3 = C.accent
    fill.BorderSizePixel  = 0
    mkCorner(fill, 2)

    local steps = {5,10,15,20,25,30}
    local idx   = 2

    local zone = Instance.new("TextButton", row)
    zone.Size                = UDim2.new(1,0,1,0)
    zone.BackgroundTransparency = 1
    zone.Text                = ""
    zone.BorderSizePixel     = 0

    zone.MouseButton1Click:Connect(function()
        idx   = idx % #steps + 1
        Delay = steps[idx]
        delayValL.Text = Delay.."s"
        tw(fill, {Size = UDim2.new((Delay-5)/25, 0, 1, 0)}, 0.18)
    end)
end

-- Slider de Speed
local speedValL
local function mkSpeedSlider()
    lo += 1
    local row = Instance.new("Frame", body)
    row.Size             = UDim2.new(1, 0, 0, 48)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel  = 0
    row.LayoutOrder      = lo
    mkCorner(row, 8)
    mkStroke(row, C.border, 1)

    local top = Instance.new("Frame", row)
    top.Size             = UDim2.new(1,-16, 0, 20)
    top.Position         = UDim2.new(0, 8, 0, 6)
    top.BackgroundTransparency = 1

    local spdLbl = Instance.new("TextLabel", top)
    spdLbl.Size             = UDim2.new(0.5,0,1,0)
    spdLbl.BackgroundTransparency = 1
    spdLbl.Text             = tx("speed")
    spdLbl.TextSize         = 11
    spdLbl.Font             = Enum.Font.GothamBold
    spdLbl.TextColor3       = C.orange
    spdLbl.TextXAlignment   = Enum.TextXAlignment.Left

    speedValL = Instance.new("TextLabel", top)
    speedValL.Size            = UDim2.new(0.5,0,1,0)
    speedValL.Position        = UDim2.new(0.5,0,0,0)
    speedValL.BackgroundTransparency = 1
    speedValL.Text            = currentSpeed
    speedValL.TextSize        = 11
    speedValL.Font            = Enum.Font.GothamBold
    speedValL.TextColor3      = C.orange
    speedValL.TextXAlignment  = Enum.TextXAlignment.Right

    local trackBg = Instance.new("Frame", row)
    trackBg.Size             = UDim2.new(1,-16, 0, 4)
    trackBg.Position         = UDim2.new(0, 8, 0, 32)
    trackBg.BackgroundColor3 = C.border
    trackBg.BorderSizePixel  = 0
    mkCorner(trackBg, 2)

    local fill = Instance.new("Frame", trackBg)
    fill.Size             = UDim2.new((currentSpeed-16)/184, 0, 1, 0)
    fill.BackgroundColor3 = C.orange
    fill.BorderSizePixel  = 0
    mkCorner(fill, 2)

    local speeds = {16, 30, 50, 80, 100, 150, 200}
    local idx    = 1

    local zone = Instance.new("TextButton", row)
    zone.Size                = UDim2.new(1,0,1,0)
    zone.BackgroundTransparency = 1
    zone.Text                = ""
    zone.BorderSizePixel     = 0

    zone.MouseButton1Click:Connect(function()
        idx          = idx % #speeds + 1
        currentSpeed = speeds[idx]
        speedValL.Text = currentSpeed
        tw(fill, {Size = UDim2.new((currentSpeed-16)/184, 0, 1, 0)}, 0.18)
        local char = LocalPlayer.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed = currentSpeed end
        end
    end)
end

-- ══════════════════════════════════════════
--  VOAR
-- ══════════════════════════════════════════
local function stopFly()
    flyEnabled = false
    if flyConn then flyConn:Disconnect(); flyConn = nil end
    local char = LocalPlayer.Character
    if char then
        if bodyVel  then bodyVel:Destroy();  bodyVel  = nil end
        if bodyGyro then bodyGyro:Destroy(); bodyGyro = nil end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.PlatformStand = false
        end
    end
end

local function startFly()
    flyEnabled = true
    local char = LocalPlayer.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    hum.PlatformStand = true

    bodyVel = Instance.new("BodyVelocity", hrp)
    bodyVel.Velocity      = Vector3.new(0,0,0)
    bodyVel.MaxForce      = Vector3.new(math.huge, math.huge, math.huge)

    bodyGyro = Instance.new("BodyGyro", hrp)
    bodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
    bodyGyro.D         = 100
    bodyGyro.P         = 10000

    flyConn = RunService.RenderStepped:Connect(function()
        local cam = game:GetService("Workspace").CurrentCamera
        if not cam or not hrp or not hrp.Parent then stopFly(); return end

        local dir = Vector3.new(0, 0, 0)
        if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
        if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0,1,0) end

        if dir.Magnitude > 0 then
            bodyVel.Velocity = dir.Unit * flySpeed
        else
            bodyVel.Velocity = Vector3.new(0,0,0)
        end

        bodyGyro.CFrame = cam.CFrame
    end)
end

-- Reconectar fly quando personagem muda
LocalPlayer.CharacterAdded:Connect(function()
    task.wait(1)
    if flyEnabled then startFly() end
    local char = LocalPlayer.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = currentSpeed end
    end
end)

-- ══════════════════════════════════════════
--  LOGICA SERVIDORES
-- ══════════════════════════════════════════
local function safeTeleport(sid)
    setStatus(tx("teleport"))
    for _ = 1,3 do
        local ok = pcall(function()
            if sid then TeleportService:TeleportToPlaceInstance(placeId, sid, LocalPlayer)
            else TeleportService:Teleport(placeId, LocalPlayer) end
        end)
        if ok then return end
        task.wait(2)
    end
    setStatus(tx("teleErr"))
end

local function getServers(pages)
    if not hasHTTP then setStatus(tx("noHTTP")); return {} end
    pages = pages or 1
    setStatus(tx("searching"))
    local all, cur = {}, ""
    for _ = 1, pages do
        local url = "https://games.roblox.com/v1/games/"..placeId.."/servers/Public?sortOrder=Desc&limit=100"
        if cur ~= "" then url = url.."&cursor="..cur end
        local ok, res = pcall(function() return request({Url=url,Method="GET"}) end)
        if not ok or not res or not res.Body then setStatus(tx("fetchErr")); break end
        local data = HttpService:JSONDecode(res.Body)
        if data and data.data then
            for _, v in pairs(data.data) do
                if v.id ~= game.JobId and not visited[v.id] then table.insert(all, v) end
            end
        end
        cur = (data and data.nextPageCursor) or ""
        if cur == "" then break end
        task.wait(0.5)
    end
    return all
end

local function hopBest()
    local s = getServers()
    if #s>0 then visited[s[1].id]=true; setStatus(tx("smartSt")..s[1].playing..tx("players")); safeTeleport(s[1].id)
    else safeTeleport() end
end

local function hopLow()
    local s = getServers()
    if #s>0 then local l=s[#s]; visited[l.id]=true; setStatus(tx("emptySt")..l.playing..tx("players")); safeTeleport(l.id)
    else safeTeleport() end
end

local function hopFull()
    local s = getServers()
    if #s>0 then
        for _,v in pairs(s) do
            if v.playing >= v.maxPlayers-1 then
                visited[v.id]=true; setStatus(tx("fullSt")..v.playing.."/"..v.maxPlayers); safeTeleport(v.id); return
            end
        end
        setStatus(tx("noFull"))
    end
    safeTeleport()
end

local function hopRich()
    setStatus(tx("richSearch"))
    local s = getServers(3)
    if #s==0 then setStatus(tx("noServ")); safeTeleport(); return end
    local best, bs = nil, -1
    for _,v in pairs(s) do
        local p,m = v.playing or 0, v.maxPlayers or 1
        local oc  = p/m
        local sc  = oc>=0.95 and p*0.8 or oc>=0.6 and p*1.2 or p*oc
        if sc>bs then bs=sc; best=v end
    end
    if best then
        visited[best.id]=true
        local pct = math.floor((best.playing/best.maxPlayers)*100)
        setStatus(tx("richSt")..best.playing.."/"..best.maxPlayers.." ("..pct.."%)")
        task.wait(1.5); safeTeleport(best.id)
    else safeTeleport() end
end

local function hopRandom()
    local s = getServers()
    if #s > 0 then
        local r = s[math.random(1, #s)]
        visited[r.id] = true
        setStatus(tx("randomSt")..r.playing..tx("players"))
        safeTeleport(r.id)
    else
        safeTeleport()
    end
end

local function hopMid()
    local s = getServers()
    if #s > 0 then
        local best, bs = nil, math.huge
        for _, v in pairs(s) do
            local ratio = v.playing / math.max(v.maxPlayers or 1, 1)
            local diff  = math.abs(ratio - 0.5)
            if diff < bs then bs = diff; best = v end
        end
        if best then
            visited[best.id] = true
            setStatus(tx("midSt")..best.playing.."/"..best.maxPlayers)
            safeTeleport(best.id)
        else
            safeTeleport()
        end
    else
        safeTeleport()
    end
end

-- ══════════════════════════════════════════
--  MONTAR UI
-- ══════════════════════════════════════════

-- HOP
mkSection("secHop")
mkBtn("smart",  C.accent,  ">>", hopBest)
mkBtn("low",    C.muted,   "○",  hopLow)
mkBtn("full",   C.yellow,  "!!",  hopFull)
mkBtn("rich",   C.green,   "$",  hopRich)
mkBtn("random", C.purple,  "?",  hopRandom)
mkBtn("mid",    C.orange,  "~",  hopMid)

-- MOVIMENTO
mkSection("secMov")
mkSpeedSlider()
mkToggle("fly", false, C.cyan, "✦", function(s)
    if s then
        startFly()
        setStatus(tx("flyOn"))
    else
        stopFly()
        setStatus(tx("flyOff"))
    end
end)

-- CONFIG
mkSection("secCfg")
mkToggle("autoHop", false, C.accent, "A", function(s)
    AutoHop = s
    setStatus(s and tx("autoOn") or tx("autoOff"))
end)
mkToggle("notifOn", true, C.green, "N", function(s)
    notifEnabled = s
end)
mkToggle("notifSnd", true, C.purple, "S", function(s)
    notifSound = s
    setStatus(s and tx("sndOn") or tx("sndOff"))
end)
mkToggle("showPlrs", true, C.cyan, "P", function(s)
    showPlayers = s
    setStatus(s and tx("plrsOn") or tx("plrsOff"))
end)
mkDelay()

-- OUTRO
mkSection("secOther")
mkBtn("reset", C.red, "↺", function()
    -- Respawn correto via StarterGui
    local ok = pcall(function()
        StarterGui:SetCore("ResetButtonCallback", false)
    end)
    local char = LocalPlayer.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.Health = 0
        end
    end
    setStatus(tx("resetOk"))
end)
mkBtn("lang", C.yellow, "L", function()
    lang = lang=="PT" and "EN" or "PT"
    setStatus(tx("ready"))
    subL.Text = tx("subtitle")
    if delayLbl  then delayLbl.Text  = tx("delay") end
    if delayValL then delayValL.Text = Delay.."s"  end
    for _,item in pairs(allBtns) do item.lbl.Text = tx(item.key) end
end)
mkBtn("music", C.purple, "♪", function()
    if sound.IsPlaying then
        TweenService:Create(sound, TweenInfo.new(0.5), {Volume = 0}):Play()
        task.wait(0.5)
        sound:Pause()
        setStatus(tx("musicOff"))
    else
        sound:Resume()
        TweenService:Create(sound, TweenInfo.new(0.5), {Volume = 0.35}):Play()
        setStatus(tx("musicOn"))
    end
end)
mkBtn("rejoin", C.accent, "⟳", function()
    safeTeleport(nil)
end)
mkBtn("copyJob", C.muted, "C", function()
    local jobId = tostring(game.JobId)
    if setclipboard then
        setclipboard(jobId)
        setStatus(tx("copiedJob").." "..jobId:sub(1,8).."...")
    elseif clipboardcopy then
        clipboardcopy(jobId)
        setStatus(tx("copiedJob").." "..jobId:sub(1,8).."...")
    else
        setStatus(tx("noClipboard")..": "..jobId:sub(1,12))
    end
end)
mkBtn("clrVis", C.red, "V", function()
    visited = {}
    setStatus(tx("clearedVis"))
end)

-- ══════════════════════════════════════════
--  AUTO HOP LOOP
-- ══════════════════════════════════════════
task.spawn(function()
    while true do
        task.wait(1)
        if #visited > 50 then visited = {} end
        if AutoHop then
            for i = Delay, 1, -1 do
                setStatus(tx("autoCount")..i..tx("secs"))
                task.wait(1)
                if not AutoHop then break end
            end
            if AutoHop then hopBest() end
        end
    end
end)

-- ══════════════════════════════════════════
--  TECLAS
-- ══════════════════════════════════════════
UIS.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.Insert then
        win.Visible    = not win.Visible
        shadow.Visible = win.Visible
    end
    if i.KeyCode == Enum.KeyCode.RightControl then
        AutoHop = not AutoHop
        setStatus(AutoHop and tx("autoOn") or tx("autoOff"))
    end
    if i.KeyCode == Enum.KeyCode.RightShift then hopRich() end
    if i.KeyCode == Enum.KeyCode.F5          then hopRandom() end
    if i.KeyCode == Enum.KeyCode.F6          then hopMid() end
    if i.KeyCode == Enum.KeyCode.F then
        -- Toggle fly com F (apenas quando não digitando)
        flyEnabled = not flyEnabled
        if flyEnabled then startFly(); setStatus(tx("flyOn"))
        else stopFly(); setStatus(tx("flyOff")) end
    end
end)

-- ══════════════════════════════════════════
--  STATUS INICIAL
-- ══════════════════════════════════════════
sDot.BackgroundColor3 = hasHTTP and C.green or C.yellow
setStatus(hasHTTP and tx("proMode") or tx("simpleMode"))
