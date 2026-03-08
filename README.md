-- ============================================
-- 🇨🇺 CUBA HUB ULTRA PREMIUM v3.0
-- ============================================
-- 🚀 MENÚ ULTRA AVANZADO CON 100+ OPCIONES
-- 🎨 DISEÑO PREMIUM ANIMADO CON EFECTOS VISUALES
-- ⚡ MÁXIMO RENDIMIENTO - SIN LAGS
-- 🇪🇸 TODO EN ESPAÑOL - TRADUCCIÓN COMPLETA
-- ============================================

-- ESPERAR A QUE EL JUEGO CARGUE COMPLETAMENTE
if not game:IsLoaded() then
    game.Loaded:Wait()
end

wait(2)

-- ============================================
-- SERVICIOS Y VARIABLES AVANZADAS
-- ============================================
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")
local SoundService = game:GetService("SoundService")
local TextChatService = game:GetService("TextChatService")
local StarterGui = game:GetService("StarterGui")
local VirtualInputManager = game:GetService("VirtualInputManager")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local Camera = Workspace.CurrentCamera

-- ============================================
-- SISTEMA DE CONFIGURACIÓN AVANZADA
-- ============================================
local Config = {
    -- AIMBOT ULTRA AVANZADO
    Aimbot = {
        Enabled = false,
        TeamCheck = true,
        VisibilityCheck = true,
        Smoothness = 0.15,
        FOV = 120,
        TargetPart = "Head",
        TriggerKey = Enum.KeyCode.E,
        AutoShoot = false,
        ShowFOV = true,
        AimLock = false,
        Prediction = false,
        PredictionAmount = 0.12,
        SilentAim = false,
        TargetLockTime = 0.3,
        MultiTarget = false,
        MaxTargets = 3,
        BulletTP = false,
        HitboxExpander = false,
        HitboxSize = 5,
        NoSpread = false,
        NoRecoil = false,
        InstantKill = false,
        AimPriority = "Closest", -- Closest, Health, Distance
        AntiAim = false,
        AntiAimMode = "Spin"
    },
    
    -- ESP ULTRA COMPLETO
    ESP = {
        Enabled = false,
        Players = true,
        Zombies = true,
        Items = true,
        Vehicles = true,
        Weapons = true,
        Box = true,
        Box3D = false,
        Tracers = true,
        TracerStyle = "Line", -- Line, Curve, Dashed
        Names = true,
        Distance = true,
        Health = true,
        Armor = false,
        Weapon = true,
        TeamColor = true,
        Skeleton = false,
        Chams = false,
        ChamsColor = Color3.fromRGB(255, 0, 255),
        HeadDot = false,
        LookDirection = false,
        OffScreenArrows = false,
        MaxDistance = 5000,
        ItemESP = true,
        ItemFilter = {"Weapon", "Ammo", "Health", "Armor"},
        ZombieESP = true,
        ZombieTypes = {"Normal", "Special", "Boss"}
    },
    
    -- MOVIMIENTO AVANZADO
    Movimiento = {
        Volar = false,
        VolarSpeed = 50,
        Noclip = false,
        Velocidad = false,
        VelocidadAmount = 30,
        SuperSalto = false,
        SaltoAltura = 100,
        Invisible = false,
        InvisibleMode = "Partial", -- Partial, Full
        ModoDios = false,
        Teleport = false,
        TeleportMode = "Cursor", -- Cursor, Saved, Waypoint
        Spider = false,
        Freecam = false,
        FreecamSpeed = 20,
        Phase = false,
        Bhop = false,
        AutoRun = false,
        AntiAFK = false,
        AntiFall = false,
        WaterWalk = false,
        LadderGlitch = false,
        SitAnywhere = false,
        EmoteBypass = false
    },
    
    -- VISUALES ULTRA PREMIUM
    Visuales = {
        FullBright = false,
        Brightness = 2,
        XRay = false,
        XRayMode = "Transparent", -- Transparent, Wireframe
        Crosshair = false,
        CrosshairStyle = "Plus", -- Plus, Circle, Dot, Custom
        CrosshairColor = Color3.fromRGB(255, 255, 255),
        CrosshairSize = 10,
        ThirdPerson = false,
        ThirdDistance = 10,
        CameraFOV = false,
        CameraFOVAmount = 120,
        NoFog = false,
        NoHaze = false,
        NoGrass = false,
        NoTrees = false,
        NoWater = false,
        Skybox = false,
        SkyboxColor = Color3.fromRGB(0, 0, 0),
        Ambient = false,
        AmbientColor = Color3.fromRGB(255, 255, 255),
        Time = false,
        TimeAmount = 12,
        Weather = false,
        WeatherType = "Clear", -- Clear, Rain, Storm
        RemoveEffects = false,
        RemoveBlood = false,
        RemoveMuzzle = false,
        CustomShaders = false,
        ShaderType = "Cartoon", -- Cartoon, Realistic, Neon
        FPSBoost = false,
        Quality = false,
        QualityLevel = 1
    },
    
    -- COMBAT MEJORADO
    Combat = {
        KillAura = false,
        KillAuraRange = 15,
        KillAuraDelay = 0.1,
        KillAuraMode = "360", -- 360, 180, Front
        CriticalHits = false,
        CriticalChance = 100,
        Reach = false,
        ReachAmount = 5,
        DamageMultiplier = false,
        DamageAmount = 2,
        NoCooldown = false,
        InstantAttack = false,
        AutoBlock = false,
        BlockBreaker = false,
        FastUse = false,
        NoSwing = false,
        SilentAttack = false,
        AimAssist = false,
        AimAssistAmount = 0.5,
        TriggerBot = false,
        TriggerDelay = 0.05,
        AutoReload = false,
        NoSpread = false,
        NoRecoil = false,
        RapidFire = false,
        FireRate = 0.01,
        InfiniteAmmo = false,
        NoReload = false,
        BulletTP = false
    },
    
    -- AUTOMATIZACIÓN INTELIGENTE
    Automatizacion = {
        AutoFarm = false,
        FarmMode = "Zombies", -- Zombies, Items, Experience
        FarmRadius = 200,
        AutoLoot = false,
        LootFilter = {"Epic", "Legendary"},
        AutoHeal = false,
        HealThreshold = 50,
        AutoRevive = false,
        AutoSell = false,
        AutoBuy = false,
        AutoCraft = false,
        AutoUpgrade = false,
        AutoQuest = false,
        AutoDaily = false,
        AutoEvent = false,
        AutoBoss = false,
        AutoRaid = false,
        AutoTrade = false,
        AutoChat = false,
        ChatMessages = {"GG", "Nice", "Well played"},
        AutoEmote = false,
        EmoteList = {"Wave", "Dance", "Cheer"},
        AutoReport = false,
        AutoKick = false,
        AutoBan = false
    },
    
    -- UTILIDADES AVANZADAS
    Utilidades = {
        TeleportTool = false,
        WaypointSystem = false,
        SaveSystem = false,
        LoadSystem = false,
        BackupSystem = false,
        MacroSystem = false,
        ScriptLogger = false,
        PerformanceMonitor = false,
        NetworkMonitor = false,
        MemoryCleaner = false,
        CacheCleaner = false,
        LagReducer = false,
        FPSUnlocker = false,
        FPSTarget = 144,
        VSync = false,
        AntiLag = false,
        AntiCrash = false,
        AntiBan = false,
        AntiKick = false,
        AntiReport = false,
        Spoof = false,
        SpoofMode = "Hardware", -- Hardware, IP, Username
        VPN = false,
        Proxy = false,
        Encryption = false
    },
    
    -- DIVERSIÓN Y EXPERIMENTAL
    Diversión = {
        TrollMode = false,
        TrollOptions = {"Spin", "Dance", "Fly"},
        MorphSystem = false,
        MorphList = {"Chicken", "Dog", "Cat", "Dragon"},
        SizeChanger = false,
        SizeAmount = 2,
        GravityChanger = false,
        GravityAmount = 0.5,
        SpeedChanger = false,
        SpeedAmount = 2,
        JumpChanger = false,
        JumpAmount = 2,
        ColorChanger = false,
        ColorMode = "Rainbow", -- Rainbow, Custom, Team
        ParticleEffects = false,
        ParticleType = "Fire", -- Fire, Smoke, Sparkles
        SoundEffects = false,
        SoundList = {"Explosion", "Laugh", "Scream"},
        AnimationSystem = false,
        AnimationList = {"Moonwalk", "Glitch", "Float"},
        MemeMode = false,
        MemeEffects = {"Dab", "Floss", "Orange Justice"},
        PartyMode = false,
        PartyEffects = {"Confetti", "Balloons", "Music"},
        PrankMode = false,
        PrankList = {"FakeKick", "FakeBan", "FakeAdmin"}
    },
    
    -- CONFIGURACIÓN DEL MENÚ
    Menu = {
        Theme = "Dark", -- Dark, Light, Neon, Rainbow
        AccentColor = Color3.fromRGB(255, 50, 50),
        BackgroundBlur = true,
        Animations = true,
        AnimationSpeed = 0.3,
        Sounds = false,
        SoundVolume = 0.5,
        Notifications = true,
        NotificationPosition = "TopRight", -- TopLeft, TopRight, BottomLeft, BottomRight
        Keybinds = true,
        KeybindMode = "Hold", -- Hold, Toggle
        Language = "Spanish", -- Spanish, English, Portuguese
        Font = "Gotham", -- Gotham, Arial, Roboto, Comic
        FontSize = 14,
        Transparency = 0.1,
        Scale = 1.0,
        Position = "Center", -- Center, Left, Right, Custom
        AutoSave = true,
        AutoLoad = true,
        Backup = true,
        ResetKey = Enum.KeyCode.Delete,
        PanicKey = Enum.KeyCode.End,
        ToggleKey = Enum.KeyCode.Insert
    }
}

-- ============================================
-- VARIABLES GLOBALES AVANZADAS
-- ============================================
local espObjects = {}
local currentTarget = nil
local headTarget = nil
local connections = {}
local fovCircle = nil
local headFovCircle = nil
local crosshair = nil
local tabContents = {}
local currentTab = "AIMBOT"
local waypoints = {}
local macros = {}
local animations = {}
local sounds = {}
local particles = {}
local morphs = {}
local savedPositions = {}
local performanceData = {}
local networkData = {}
local logData = {}

-- ============================================
-- SISTEMA DE NOTIFICACIONES AVANZADO
-- ============================================
local NotificationSystem = {
    Queue = {},
    Active = {},
    MaxNotifications = 5,
    DefaultDuration = 3,
    Position = Config.Menu.NotificationPosition
}

function NotificationSystem.Show(title, text, duration, type)
    duration = duration or NotificationSystem.DefaultDuration
    type = type or "info"
    
    local colors = {
        info = Color3.fromRGB(0, 123, 255),
        success = Color3.fromRGB(40, 167, 69),
        warning = Color3.fromRGB(255, 193, 7),
        error = Color3.fromRGB(220, 53, 69)
    }
    
    local notification = {
        Title = title,
        Text = text,
        Duration = duration,
        Type = type,
        Color = colors[type] or colors.info,
        StartTime = tick(),
        Element = nil
    }
    
    table.insert(NotificationSystem.Queue, notification)
    NotificationSystem.ProcessQueue()
end

function NotificationSystem.ProcessQueue()
    if #NotificationSystem.Active >= NotificationSystem.MaxNotifications then return end
    if #NotificationSystem.Queue == 0 then return end
    
    local notification = table.remove(NotificationSystem.Queue, 1)
    NotificationSystem.CreateNotification(notification)
end

function NotificationSystem.CreateNotification(notification)
    local ScreenGui = game:GetService("CoreGui"):FindFirstChild("CubaHubUltra")
    if not ScreenGui then return end
    
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 300, 0, 80)
    frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    frame.BorderSizePixel = 0
    frame.BackgroundTransparency = 0.1
    
    local corner = Instance.new("UICorner", frame)
    corner.CornerRadius = UDim.new(0, 8)
    
    local stroke = Instance.new("UIStroke", frame)
    stroke.Color = notification.Color
    stroke.Thickness = 2
    
    local title = Instance.new("TextLabel", frame)
    title.Size = UDim2.new(1, -20, 0, 30)
    title.Position = UDim2.new(0, 10, 0, 5)
    title.BackgroundTransparency = 1
    title.Text = notification.Title
    title.TextColor3 = notification.Color
    title.TextSize = 16
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    
    local text = Instance.new("TextLabel", frame)
    text.Size = UDim2.new(1, -20, 0, 40)
    text.Position = UDim2.new(0, 10, 0, 30)
    text.BackgroundTransparency = 1
    text.Text = notification.Text
    text.TextColor3 = Color3.fromRGB(255, 255, 255)
    text.TextSize = 12
    text.Font = Enum.Font.Gotham
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.TextWrapped = true
    
    -- Posicionar según la configuración
    local positions = {
        TopRight = UDim2.new(1, -320, 0, 10 + (#NotificationSystem.Active * 90)),
        TopLeft = UDim2.new(0, 10, 0, 10 + (#NotificationSystem.Active * 90)),
        BottomRight = UDim2.new(1, -320, 1, -90 - (#NotificationSystem.Active * 90)),
        BottomLeft = UDim2.new(0, 10, 1, -90 - (#NotificationSystem.Active * 90))
    }
    
    frame.Position = positions[NotificationSystem.Position] or positions.TopRight
    frame.Parent = ScreenGui
    
    -- Animación de entrada
    frame.Size = UDim2.new(0, 0, 0, 80)
    local tween = TweenService:Create(frame, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 300, 0, 80)
    })
    tween:Play()
    
    notification.Element = frame
    table.insert(NotificationSystem.Active, notification)
    
    -- Eliminar después del tiempo
    task.spawn(function()
        wait(notification.Duration)
        NotificationSystem.RemoveNotification(notification)
    end)
end

function NotificationSystem.RemoveNotification(notification)
    if notification.Element then
        local tween = TweenService:Create(notification.Element, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Size = UDim2.new(0, 0, 0, 80),
            BackgroundTransparency = 1
        })
        tween:Play()
        tween.Completed:Connect(function()
            if notification.Element then
                notification.Element:Destroy()
            end
        end)
    end
    
    for i, notif in pairs(NotificationSystem.Active) do
        if notif == notification then
            table.remove(NotificationSystem.Active, i)
            break
        end
    end
    
    NotificationSystem.ProcessQueue()
end

-- ============================================
-- SISTEMA DE SONIDOS AVANZADO
-- ============================================
local SoundSystem = {
    Enabled = Config.Menu.Sounds,
    Volume = Config.Menu.SoundVolume,
    Sounds = {}
}

function SoundSystem.Play(soundType)
    if not SoundSystem.Enabled then return end
    
    local soundIds = {
        click = "rbxassetid://131961404",
        toggle = "rbxassetid://131961423",
        error = "rbxassetid://131961449",
        success = "rbxassetid://131961459",
        notification = "rbxassetid://131961471"
    }
    
    local soundId = soundIds[soundType] or soundIds.click
    local sound = Instance.new("Sound")
    sound.SoundId = soundId
    sound.Volume = SoundSystem.Volume
    sound.Parent = SoundService
    sound:Play()
    
    sound.Ended:Connect(function()
        sound:Destroy()
    end)
end

-- ============================================
-- CREACIÓN DE INTERFAZ ULTRA PREMIUM
-- ============================================
local ScreenGui = Instance.new("ScreenGui", CoreGui)
ScreenGui.Name = "CubaHubUltra"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true

-- EFECTO DE BLUR DE FONDO
if Config.Menu.BackgroundBlur then
    local blur = Instance.new("BlurEffect", Lighting)
    blur.Size = 24
    blur.Enabled = false
    
    local function toggleBlur(enabled)
        blur.Enabled = enabled
    end
    
    connections.blurToggle = UserInputService.InputBegan:Connect(function(input)
        if input.KeyCode == Config.Menu.ToggleKey then
            toggleBlur(Main.Visible)
        end
    end)
end

-- MARCO PRINCIPAL CON DISEÑO PREMIUM
local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 600, 0, 500)
Main.Position = UDim2.new(0.5, -300, 0.5, -250)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
Main.BackgroundTransparency = Config.Menu.Transparency
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Visible = true

-- ESQUINAS REDONDEADAS
local MainCorner = Instance.new("UICorner", Main)
MainCorner.CornerRadius = UDim.new(0, 15)

-- BORDE GRADIENTE ANIMADO
local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Color = Config.Menu.AccentColor
MainStroke.Thickness = 3
MainStroke.Transparency = 0

-- GRADIENTE PARA EL BORDE
local StrokeGradient = Instance.new("UIGradient", MainStroke)
StrokeGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 50, 50)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 150, 50)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 50, 50))
}
StrokeGradient.Rotation = 45

-- ANIMACIÓN DEL GRADIENTE
local gradientRotation = 0
connections.gradientAnimation = RunService.Heartbeat:Connect(function()
    gradientRotation = gradientRotation + 1
    StrokeGradient.Rotation = gradientRotation
end)

-- TÍTULO PREMIUM CON EFECTOS
local TitleFrame = Instance.new("Frame", Main)
TitleFrame.Size = UDim2.new(1, 0, 0, 60)
TitleFrame.Position = UDim2.new(0, 0, 0, 0)
TitleFrame.BackgroundColor3 = Config.Menu.AccentColor
TitleFrame.BorderSizePixel = 0

local TitleCorner = Instance.new("UICorner", TitleFrame)
TitleCorner.CornerRadius = UDim.new(0, 15)

-- GRADIENTE PARA EL TÍTULO
local TitleGradient = Instance.new("UIGradient", TitleFrame)
TitleGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 50, 50)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 100, 50)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 50, 50))
}

local Title = Instance.new("TextLabel", TitleFrame)
Title.Size = UDim2.new(1, -40, 1, 0)
Title.Position = UDim2.new(0, 20, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "🇨🇺 CUBA HUB ULTRA PREMIUM v3.0 🚀"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold
Title.TextStrokeTransparency = 0.5
Title.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)

-- BOTÓN DE CIERRE
local CloseButton = Instance.new("TextButton", TitleFrame)
CloseButton.Size = UDim2.new(0, 30, 0, 30)
CloseButton.Position = UDim2.new(1, -35, 0, 15)
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
CloseButton.BorderSizePixel = 0
CloseButton.Text = "✕"
CloseButton.TextColor3 = Color3.new(1, 1, 1)
CloseButton.TextSize = 16
CloseButton.Font = Enum.Font.GothamBold

local CloseCorner = Instance.new("UICorner", CloseButton)
CloseCorner.CornerRadius = UDim.new(0, 15)

CloseButton.MouseButton1Click:Connect(function()
    Main.Visible = false
    SoundSystem.Play("click")
end)

-- BOTÓN DE MINIMIZAR
local MinimizeButton = Instance.new("TextButton", TitleFrame)
MinimizeButton.Size = UDim2.new(0, 30, 0, 30)
MinimizeButton.Position = UDim2.new(1, -70, 0, 15)
MinimizeButton.BackgroundColor3 = Color3.fromRGB(255, 150, 50)
MinimizeButton.BorderSizePixel = 0
MinimizeButton.Text = "−"
MinimizeButton.TextColor3 = Color3.new(1, 1, 1)
MinimizeButton.TextSize = 16
MinimizeButton.Font = Enum.Font.GothamBold

local MinimizeCorner = Instance.new("UICorner", MinimizeButton)
MinimizeCorner.CornerRadius = UDim.new(0, 15)

MinimizeButton.MouseButton1Click:Connect(function()
    -- Implementar minimización
    SoundSystem.Play("click")
end)

-- CONTENEDOR DE PESTAÑAS AVANZADO
local TabContainer = Instance.new("Frame", Main)
TabContainer.Size = UDim2.new(1, -20, 1, -100)
TabContainer.Position = UDim2.new(0, 10, 0, 90)
TabContainer.BackgroundTransparency = 1
TabContainer.Name = "TabContainer"

-- PESTAÑAS AVANZADAS
local tabs = {
    "AIMBOT", "ESP", "MOVIMIENTO", "COMBAT", 
    "VISUALES", "AUTOMATIZACIÓN", "UTILIDADES", "DIVERSIÓN"
}
local tabButtons = {}

local TabButtonsFrame = Instance.new("Frame", Main)
TabButtonsFrame.Size = UDim2.new(1, -20, 0, 30)
TabButtonsFrame.Position = UDim2.new(0, 10, 0, 65)
TabButtonsFrame.BackgroundTransparency = 1

-- FUNCIÓN PARA CAMBIAR DE PESTAÑA CON ANIMACIONES
local function switchTab(tabName)
    currentTab = tabName
    
    -- Animación de salida
    for name, content in pairs(tabContents) do
        if content.Visible then
            local tween = TweenService:Create(content, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
                Position = UDim2.new(0, -50, 0, content.Position.Y.Offset),
                BackgroundTransparency = 1
            })
            tween:Play()
            tween.Completed:Connect(function()
                content.Visible = false
                content.Position = UDim2.new(0, 0, 0, 0)
                content.BackgroundTransparency = 0
            end)
        end
    end
    
    -- Animación de entrada
    if tabContents[tabName] then
        tabContents[tabName].Visible = true
        tabContents[tabName].Position = UDim2.new(0, 50, 0, 0)
        tabContents[tabName].BackgroundTransparency = 1
        
        local tween = TweenService:Create(tabContents[tabName], TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Position = UDim2.new(0, 0, 0, 0),
            BackgroundTransparency = 0
        })
        tween:Play()
    end
    
    -- Actualizar colores de botones con animación
    for name, btn in pairs(tabButtons) do
        local targetColor = name == tabName and Config.Menu.AccentColor or Color3.fromRGB(40, 40, 40)
        local tween = TweenService:Create(btn, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = targetColor
        })
        tween:Play()
    end
    
    SoundSystem.Play("toggle")
end

-- CREAR BOTONES DE PESTAÑAS CON DISEÑO PREMIUM
for i, tabName in ipairs(tabs) do
    local tabBtn = Instance.new("TextButton", TabButtonsFrame)
    tabBtn.Size = UDim2.new(1/#tabs, -3, 1, 0)
    tabBtn.Position = UDim2.new((i-1)/#tabs, 0, 0, 0)
    tabBtn.Text = tabName
    tabBtn.BackgroundColor3 = i == 1 and Config.Menu.AccentColor or Color3.fromRGB(40, 40, 40)
    tabBtn.TextColor3 = Color3.new(1, 1, 1)
    tabBtn.Font = Enum.Font.GothamBold
    tabBtn.TextSize = 10
    tabBtn.BorderSizePixel = 0
    
    local corner = Instance.new("UICorner", tabBtn)
    corner.CornerRadius = UDim.new(0, 5)
    
    -- Efecto hover
    tabBtn.MouseEnter:Connect(function()
        if tabName ~= currentTab then
            local tween = TweenService:Create(tabBtn, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                BackgroundColor3 = Color3.fromRGB(60, 60, 60)
            })
            tween:Play()
        end
    end)
    
    tabBtn.MouseLeave:Connect(function()
        if tabName ~= currentTab then
            local tween = TweenService:Create(tabBtn, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                BackgroundColor3 = Color3.fromRGB(40, 40, 40)
            })
            tween:Play()
        end
    end)
    
    tabBtn.MouseButton1Click:Connect(function()
        switchTab(tabName)
    end)
    
    tabButtons[tabName] = tabBtn
    
    -- CONTENIDO DE PESTAÑA CON DISEÑO AVANZADO
    local tabContent = Instance.new("ScrollingFrame", TabContainer)
    tabContent.Size = UDim2.new(1, 0, 1, 0)
    tabContent.Position = UDim2.new(0, 0, 0, 0)
    tabContent.BackgroundTransparency = 0.05
    tabContent.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    tabContent.BorderSizePixel = 0
    tabContent.ScrollBarThickness = 8
    tabContent.ScrollBarImageColor3 = Config.Menu.AccentColor
    tabContent.Visible = i == 1
    tabContent.Name = tabName .. "Content"
    
    local contentCorner = Instance.new("UICorner", tabContent)
    contentCorner.CornerRadius = UDim.new(0, 8)
    
    local UIListLayout = Instance.new("UIListLayout", tabContent)
    UIListLayout.Padding = UDim.new(0, 8)
    UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
    
    -- Padding interno
    local UIPadding = Instance.new("UIPadding", tabContent)
    UIPadding.PaddingTop = UDim.new(0, 10)
    UIPadding.PaddingLeft = UDim.new(0, 10)
    UIPadding.PaddingRight = UDim.new(0, 10)
    UIPadding.PaddingBottom = UDim.new(0, 10)
    
    tabContents[tabName] = tabContent
end

-- ============================================
-- SISTEMA DE CONTROLES AVANZADO
-- ============================================
local function createToggle(tabName, name, callback, default, description)
    local content = tabContents[tabName]
    if not content then return end
    
    local frame = Instance.new("Frame", content)
    frame.Size = UDim2.new(1, 0, 0, 40)
    frame.BackgroundTransparency = 0.8
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    frame.LayoutOrder = #content:GetChildren()
    
    local corner = Instance.new("UICorner", frame)
    corner.CornerRadius = UDim.new(0, 6)
    
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.Text = name
    label.TextColor3 = Color3.new(1, 1, 1)
    label.Font = Enum.Font.Gotham
    label.TextSize = 14
    label.BackgroundTransparency = 1
    label.TextXAlignment = Enum.TextXAlignment.Left
    
    if description then
        local descLabel = Instance.new("TextLabel", frame)
        descLabel.Size = UDim2.new(0.6, 0, 0, 15)
        descLabel.Position = UDim2.new(0, 10, 0, 25)
        descLabel.Text = description
        descLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
        descLabel.Font = Enum.Font.Gotham
        descLabel.TextSize = 10
        descLabel.BackgroundTransparency = 1
        descLabel.TextXAlignment = Enum.TextXAlignment.Left
        descLabel.TextWrapped = true
    end
    
    local toggle = Instance.new("TextButton", frame)
    toggle.Size = UDim2.new(0, 50, 0, 25)
    toggle.Position = UDim2.new(1, -60, 0, 7.5)
    toggle.Text = default and "✓" or "✕"
    toggle.BackgroundColor3 = default and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(200, 0, 0)
    toggle.TextColor3 = Color3.new(1, 1, 1)
    toggle.Font = Enum.Font.GothamBold
    toggle.TextSize = 16
    
    local toggleCorner = Instance.new("UICorner", toggle)
    toggleCorner.CornerRadius = UDim.new(0, 12)
    
    -- Animación del toggle
    toggle.MouseButton1Click:Connect(function()
        local current = toggle.Text == "✓"
        local newState = not current
        toggle.Text = newState and "✓" or "✕"
        
        local targetColor = newState and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(200, 0, 0)
        local tween = TweenService:Create(toggle, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = targetColor
        })
        tween:Play()
        
        callback(newState)
        SoundSystem.Play("toggle")
        
        -- Notificación
        NotificationSystem.Show("Configuración", name .. (newState and " activado" or " desactivado"), 2, "success")
    end)
    
    -- Efecto hover
    toggle.MouseEnter:Connect(function()
        local tween = TweenService:Create(toggle, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(0, 55, 0, 28)
        })
        tween:Play()
    end)
    
    toggle.MouseLeave:Connect(function()
        local tween = TweenService:Create(toggle, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(0, 50, 0, 25)
        })
        tween:Play()
    end)
    
    return toggle
end

local function createSlider(tabName, name, min, max, default, callback, description, suffix)
    local content = tabContents[tabName]
    if not content then return end
    
    suffix = suffix or ""
    
    local frame = Instance.new("Frame", content)
    frame.Size = UDim2.new(1, 0, 0, 60)
    frame.BackgroundTransparency = 0.8
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    frame.LayoutOrder = #content:GetChildren()
    
    local corner = Instance.new("UICorner", frame)
    corner.CornerRadius = UDim.new(0, 6)
    
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(1, -20, 0, 20)
    label.Position = UDim2.new(0, 10, 0, 5)
    label.Text = name .. ": " .. default .. suffix
    label.TextColor3 = Color3.new(1, 1, 1)
    label.Font = Enum.Font.Gotham
    label.TextSize = 14
    label.BackgroundTransparency = 1
    label.TextXAlignment = Enum.TextXAlignment.Left
    
    if description then
        local descLabel = Instance.new("TextLabel", frame)
        descLabel.Size = UDim2.new(1, -20, 0, 15)
        descLabel.Position = UDim2.new(0, 10, 0, 20)
        descLabel.Text = description
        descLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
        descLabel.Font = Enum.Font.Gotham
        descLabel.TextSize = 10
        descLabel.BackgroundTransparency = 1
        descLabel.TextXAlignment = Enum.TextXAlignment.Left
        descLabel.TextWrapped = true
    end
    
    local slider = Instance.new("Frame", frame)
    slider.Size = UDim2.new(1, -20, 0, 8)
    slider.Position = UDim2.new(0, 10, 0, 45)
    slider.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    
    local sliderCorner = Instance.new("UICorner", slider)
    sliderCorner.CornerRadius = UDim.new(1, 0)
    
    local fill = Instance.new("Frame", slider)
    fill.Size = UDim2.new((default - min)/(max - min), 0, 1, 0)
    fill.BackgroundColor3 = Config.Menu.AccentColor
    
    local fillCorner = Instance.new("UICorner", fill)
    fillCorner.CornerRadius = UDim.new(1, 0)
    
    local handle = Instance.new("Frame", fill)
    handle.Size = UDim2.new(0, 16, 0, 16)
    handle.Position = UDim2.new(1, -8, 0.5, -8)
    handle.BackgroundColor3 = Color3.new(1, 1, 1)
    
    local handleCorner = Instance.new("UICorner", handle)
    handleCorner.CornerRadius = UDim.new(1, 0)
    
    local dragging = false
    
    local function update(value)
        local normalized = math.clamp(value, min, max)
        fill.Size = UDim2.new((normalized - min)/(max - min), 0, 1, 0)
        label.Text = name .. ": " .. math.floor(normalized) .. suffix
        callback(normalized)
    end
    
    slider.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            SoundSystem.Play("click")
        end
    end)
    
    slider.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local mousePos = input.Position
            local sliderPos = slider.AbsolutePosition
            local sliderSize = slider.AbsoluteSize
            local relative = math.clamp((mousePos.X - sliderPos.X) / sliderSize.X, 0, 1)
            update(min + (max - min) * relative)
        end
    end)
    
    -- Efecto hover
    slider.MouseEnter:Connect(function()
        local tween = TweenService:Create(slider, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = Color3.fromRGB(80, 80, 80)
        })
        tween:Play()
    end)
    
    slider.MouseLeave:Connect(function()
        local tween = TweenService:Create(slider, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = Color3.fromRGB(60, 60, 60)
        })
        tween:Play()
    end)
    
    return label
end

local function createButton(tabName, name, callback, description, color)
    local content = tabContents[tabName]
    if not content then return end
    
    color = color or Config.Menu.AccentColor
    
    local frame = Instance.new("Frame", content)
    frame.Size = UDim2.new(1, 0, 0, 40)
    frame.BackgroundTransparency = 0.8
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    frame.LayoutOrder = #content:GetChildren()
    
    local corner = Instance.new("UICorner", frame)
    corner.CornerRadius = UDim.new(0, 6)
    
    local button = Instance.new("TextButton", frame)
    button.Size = UDim2.new(1, -20, 0, 30)
    button.Position = UDim2.new(0, 10, 0, 5)
    button.Text = name
    button.BackgroundColor3 = color
    button.TextColor3 = Color3.new(1, 1, 1)
    button.Font = Enum.Font.GothamBold
    button.TextSize = 14
    button.BorderSizePixel = 0
    
    local buttonCorner = Instance.new("UICorner", button)
    buttonCorner.CornerRadius = UDim.new(0, 5)
    
    if description then
        local descLabel = Instance.new("TextLabel", frame)
        descLabel.Size = UDim2.new(1, -20, 0, 15)
        descLabel.Position = UDim2.new(0, 10, 0, 35)
        descLabel.Text = description
        descLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
        descLabel.Font = Enum.Font.Gotham
        descLabel.TextSize = 10
        descLabel.BackgroundTransparency = 1
        descLabel.TextXAlignment = Enum.TextXAlignment.Left
        descLabel.TextWrapped = true
    end
    
    button.MouseButton1Click:Connect(function()
        callback()
        SoundSystem.Play("click")
        
        -- Animación de feedback
        local originalSize = button.Size
        button.Size = UDim2.new(1, -25, 0, 25)
        local tween = TweenService:Create(button, TweenInfo.new(0.1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = originalSize
        })
        tween:Play()
    end)
    
    -- Efecto hover
    button.MouseEnter:Connect(function()
        local tween = TweenService:Create(button, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = Color3.new(color.r * 1.2, color.g * 1.2, color.b * 1.2)
        })
        tween:Play()
    end)
    
    button.MouseLeave:Connect(function()
        local tween = TweenService:Create(button, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            BackgroundColor3 = color
        })
        tween:Play()
    end)
    
    return button
end

local function createDropdown(tabName, name, options, callback, default, description)
    local content = tabContents[tabName]
    if not content then return end
    
    local frame = Instance.new("Frame", content)
    frame.Size = UDim2.new(1, 0, 0, 40)
    frame.BackgroundTransparency = 0.8
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    frame.LayoutOrder = #content:GetChildren()
    
    local corner = Instance.new("UICorner", frame)
    corner.CornerRadius = UDim.new(0, 6)
    
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.Text = name
    label.TextColor3 = Color3.new(1, 1, 1)
    label.Font = Enum.Font.Gotham
    label.TextSize = 14
    label.BackgroundTransparency = 1
    label.TextXAlignment = Enum.TextXAlignment.Left
    
    local dropdown = Instance.new("TextButton", frame)
    dropdown.Size = UDim2.new(0.35, 0, 0, 30)
    dropdown.Position = UDim2.new(0.65, -10, 0, 5)
    dropdown.Text = default or options[1]
    dropdown.BackgroundColor3 = Color3.fromRGB(50, 50, 55)
    dropdown.TextColor3 = Color3.new(1, 1, 1)
    dropdown.Font = Enum.Font.Gotham
    dropdown.TextSize = 12
    dropdown.BorderSizePixel = 0
    
    local dropdownCorner = Instance.new("UICorner", dropdown)
    dropdownCorner.CornerRadius = UDim.new(0, 5)
    
    local isOpen = false
    local dropdownList = Instance.new("ScrollingFrame", frame)
    dropdownList.Size = UDim2.new(0.35, 0, 0, 150)
    dropdownList.Position = UDim2.new(0.65, -10, 0, 35)
    dropdownList.BackgroundTransparency = 0.2
    dropdownList.BackgroundColor3 = Color3.fromRGB(40, 40, 45)
    dropdownList.BorderSizePixel = 0
    dropdownList.Visible = false
    dropdownList.ScrollBarThickness = 6
    dropdownList.ScrollBarImageColor3 = Config.Menu.AccentColor
    
    local listCorner = Instance.new("UICorner", dropdownList)
    listCorner.CornerRadius = UDim.new(0, 5)
    
    local listLayout = Instance.new("UIListLayout", dropdownList)
    listLayout.Padding = UDim.new(0, 2)
    
    -- Crear opciones
    for i, option in pairs(options) do
        local optionBtn = Instance.new("TextButton", dropdownList)
        optionBtn.Size = UDim2.new(1, -10, 0, 25)
        optionBtn.Position = UDim2.new(0, 5, 0, (i-1) * 27)
        optionBtn.Text = option
        optionBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 65)
        optionBtn.TextColor3 = Color3.new(1, 1, 1)
        optionBtn.Font = Enum.Font.Gotham
        optionBtn.TextSize = 12
        optionBtn.BorderSizePixel = 0
        optionBtn.TextXAlignment = Enum.TextXAlignment.Left
        
        local optionCorner = Instance.new("UICorner", optionBtn)
        optionCorner.CornerRadius = UDim.new(0, 3)
        
        optionBtn.MouseButton1Click:Connect(function()
            dropdown.Text = option
            isOpen = false
            dropdownList.Visible = false
            callback(option)
            SoundSystem.Play("click")
        end)
        
        optionBtn.MouseEnter:Connect(function()
            optionBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 85)
        end)
        
        optionBtn.MouseLeave:Connect(function()
            optionBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 65)
        end)
    end
    
    dropdown.MouseButton1Click:Connect(function()
        isOpen = not isOpen
        dropdownList.Visible = isOpen
        SoundSystem.Play("toggle")
    end)
    
    -- Cerrar dropdown si se hace clic fuera
    UserInputService.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            if isOpen then
                isOpen = false
                dropdownList.Visible = false
            end
        end
    end)
    
    return dropdown
end

-- ============================================
-- AGREGAR TODOS LOS CONTROLES A LAS PESTAÑAS
-- ============================================

-- PESTAÑA AIMBOT
createToggle("AIMBOT", "Activar Aimbot", function(state) Config.Aimbot.Enabled = state end, false, "Activa el aimbot principal con todas las funciones avanzadas")
createToggle("AIMBOT", "Verificar Equipo", function(state) Config.Aimbot.TeamCheck = state end, true, "No apunta a miembros de tu equipo")
createToggle("AIMBOT", "Verificar Visibilidad", function(state) Config.Aimbot.VisibilityCheck = state end, true, "Solo apunta a enemigos visibles")
createToggle("AIMBOT", "Auto Disparar", function(state) Config.Aimbot.AutoShoot = state end, false, "Dispara automáticamente al apuntar")
createToggle("AIMBOT", "Aim Lock", function(state) Config.Aimbot.AimLock = state end, false, "Bloquea la mira en el objetivo")
createToggle("AIMBOT", "Predicción", function(state) Config.Aimbot.Prediction = state end, false, "Predice el movimiento del objetivo")
createToggle("AIMBOT", "Silent Aim", function(state) Config.Aimbot.SilentAim = state end, false, "Aimbot silencioso sin mover la cámara")
createToggle("AIMBOT", "Multi-Target", function(state) Config.Aimbot.MultiTarget = state end, false, "Apunta a múltiples objetivos")
createToggle("AIMBOT", "Bullet TP", function(state) Config.Aimbot.BulletTP = state end, false, "Teletransporta balas al objetivo")
createToggle("AIMBOT", "Hitbox Expander", function(state) Config.Aimbot.HitboxExpander = state end, false, "Aumenta el tamaño de los hitboxes")
createToggle("AIMBOT", "No Spread", function(state) Config.Aimbot.NoSpread = state end, false, "Elimina la dispersión de balas")
createToggle("AIMBOT", "No Recoil", function(state) Config.Aimbot.NoRecoil = state end, false, "Elimina el retroceso de armas")
createToggle("AIMBOT", "Instant Kill", function(state) Config.Aimbot.InstantKill = state end, false, "Mata instantáneamente al objetivo")
createToggle("AIMBOT", "Anti-Aim", function(state) Config.Aimbot.AntiAim = state end, false, "Evita que otros te apunten")

createSlider("AIMBOT", "FOV", 20, 500, 120, function(value) Config.Aimbot.FOV = value end, "Campo de visión del aimbot", "px")
createSlider("AIMBOT", "Suavizado", 1, 100, 15, function(value) Config.Aimbot.Smoothness = value / 100 end, "Suavidad del movimiento de la cámara", "%")
createSlider("AIMBOT", "Predicción", 1, 50, 12, function(value) Config.Aimbot.PredictionAmount = value / 100 end, "Cantidad de predicción de movimiento", "%")
createSlider("AIMBOT", "Hitbox Size", 1, 20, 5, function(value) Config.Aimbot.HitboxSize = value end, "Tamaño del hitbox expandido", "px")
createSlider("AIMBOT", "Max Targets", 1, 10, 3, function(value) Config.Aimbot.MaxTargets = value end, "Máximo de objetivos simultáneos", "")

createDropdown("AIMBOT", "Parte Objetivo", {"Head", "Chest", "Torso", "Arms", "Legs"}, function(value) Config.Aimbot.TargetPart = value end, "Head", "Parte del cuerpo a la que apuntar")
createDropdown("AIMBOT", "Prioridad", {"Closest", "Health", "Distance", "Angle"}, function(value) Config.Aimbot.AimPriority = value end, "Closest", "Prioridad de selección de objetivos")
createDropdown("AIMBOT", "Tecla Disparo", {"E", "Q", "R", "F", "C", "V"}, function(value) Config.Aimbot.TriggerKey = Enum.KeyCode[value] end, "E", "Tecla para activar el aimbot")
createDropdown("AIMBOT", "Modo Anti-Aim", {"Spin", "Jitter", "Fake Angle", "Down"}, function(value) Config.Aimbot.AntiAimMode = value end, "Spin", "Modo de anti-aim")

-- PESTAÑA ESP
createToggle("ESP", "Activar ESP", function(state) Config.ESP.Enabled = state end, false, "Activa todas las funciones de ESP")
createToggle("ESP", "ESP Jugadores", function(state) Config.ESP.Players = state end, true, "Muestra información de jugadores")
createToggle("ESP", "ESP Zombies", function(state) Config.ESP.Zombies = state end, true, "Muestra información de zombies")
createToggle("ESP", "ESP Items", function(state) Config.ESP.Items = state end, true, "Muestra items en el mapa")
createToggle("ESP", "ESP Vehículos", function(state) Config.ESP.Vehicles = state end, true, "Muestra vehículos")
createToggle("ESP", "ESP Armas", function(state) Config.ESP.Weapons = state end, true, "Muestra armas en el suelo")
createToggle("ESP", "Cajas 2D", function(state) Config.ESP.Box = state end, true, "Muestra cajas alrededor de objetivos")
createToggle("ESP", "Cajas 3D", function(state) Config.ESP.Box3D = state end, false, "Muestra cajas 3D realistas")
createToggle("ESP", "Tracers", function(state) Config.ESP.Tracers = state end, true, "Líneas desde tu posición a objetivos")
createToggle("ESP", "Nombres", function(state) Config.ESP.Names = state end, true, "Muestra nombres de jugadores")
createToggle("ESP", "Distancia", function(state) Config.ESP.Distance = state end, true, "Muestra distancia a objetivos")
createToggle("ESP", "Salud", function(state) Config.ESP.Health = state end, true, "Muestra barra de salud")
createToggle("ESP", "Armadura", function(state) Config.ESP.Armor = state end, false, "Muestra nivel de armadura")
createToggle("ESP", "Arma Actual", function(state) Config.ESP.Weapon = state end, true, "Muestra arma equipada")
createToggle("ESP", "Color por Equipo", function(state) Config.ESP.TeamColor = state end, true, "Usa colores de equipo")
createToggle("ESP", "Esqueleto", function(state) Config.ESP.Skeleton = state end, false, "Muestra esqueleto del personaje")
createToggle("ESP", "Chams", function(state) Config.ESP.Chams = state end, false, "Colorea personajes a través de paredes")
createToggle("ESP", "Punto Cabeza", function(state) Config.ESP.HeadDot = state end, false, "Muestra punto en la cabeza")
createToggle("ESP", "Dirección Mirada", function(state) Config.ESP.LookDirection = state end, false, "Muestra dirección de la mirada")
createToggle("ESP", "Flechas Fuera de Pantalla", function(state) Config.ESP.OffScreenArrows = state end, false, "Flechas indicando objetivos fuera de pantalla")

createSlider("ESP", "Distancia Máxima", 100, 10000, 5000, function(value) Config.ESP.MaxDistance = value end, "Distancia máxima para mostrar ESP", "m")

createDropdown("ESP", "Estilo Tracer", {"Line", "Curve", "Dashed", "Gradient"}, function(value) Config.ESP.TracerStyle = value end, "Line", "Estilo de las líneas tracer")

-- PESTAÑA MOVIMIENTO
createToggle("MOVIMIENTO", "Volar", function(state) Config.Movimiento.Volar = state end, false, "Activa el modo vuelo")
createToggle("MOVIMIENTO", "Noclip", function(state) Config.Movimiento.Noclip = state end, false, "Atraviesa paredes")
createToggle("MOVIMIENTO", "Super Velocidad", function(state) Config.Movimiento.Velocidad = state end, false, "Aumenta la velocidad de movimiento")
createToggle("MOVIMIENTO", "Super Salto", function(state) Config.Movimiento.SuperSalto = state end, false, "Aumenta la altura de salto")
createToggle("MOVIMIENTO", "Invisible", function(state) Config.Movimiento.Invisible = state end, false, "Hazte invisible")
createToggle("MOVIMIENTO", "Modo Dios", function(state) Config.Movimiento.ModoDios = state end, false, "Invencibilidad y mejoras")
createToggle("MOVIMIENTO", "Teletransporte", function(state) Config.Movimiento.Teleport = state end, false, "Teletransporte a posiciones")
createToggle("MOVIMIENTO", "Spider", function(state) Config.Movimiento.Spider = state end, false, "Camina en paredes")
createToggle("MOVIMIENTO", "Freecam", function(state) Config.Movimiento.Freecam = state end, false, "Cámara libre")
createToggle("MOVIMIENTO", "Phase", function(state) Config.Movimiento.Phase = state end, false, "Atraviesa objetos")
createToggle("MOVIMIENTO", "Bunny Hop", function(state) Config.Movimiento.Bhop = state end, false, "Salto automático al mover")
createToggle("MOVIMIENTO", "Auto Run", function(state) Config.Movimiento.AutoRun = state end, false, "Correr automáticamente")
createToggle("MOVIMIENTO", "Anti-AFK", function(state) Config.Movimiento.AntiAFK = state end, false, "Evita ser desconectado por inactividad")
createToggle("MOVIMIENTO", "Anti Caída", function(state) Config.Movimiento.AntiFall = state end, false, "No recibes daño por caídas")
createToggle("MOVIMIENTO", "Caminar sobre Agua", function(state) Config.Movimiento.WaterWalk = state end, false, "Camina sobre el agua")
createToggle("MOVIMIENTO", "Glitch Escaleras", function(state) Config.Movimiento.LadderGlitch = state end, false, "Glitch en escaleras")
createToggle("MOVIMIENTO", "Sentar en Cualquier Lugar", function(state) Config.Movimiento.SitAnywhere = state end, false, "Puedes sentarte en cualquier lugar")
createToggle("MOVIMIENTO", "Emote Bypass", function(state) Config.Movimiento.EmoteBypass = state end, false, "Usa emotes en cualquier lugar")

createSlider("MOVIMIENTO", "Velocidad Vuelo", 10, 200, 50, function(value) Config.Movimiento.VolarSpeed = value end, "Velocidad de vuelo", "")
createSlider("MOVIMIENTO", "Velocidad Movimiento", 20, 100, 30, function(value) Config.Movimiento.VelocidadAmount = value end, "Velocidad de movimiento", "")
createSlider("MOVIMIENTO", "Altura Salto", 50, 500, 100, function(value) Config.Movimiento.SaltoAltura = value end, "Altura del super salto", "")
createSlider("MOVIMIENTO", "Velocidad Freecam", 10, 100, 20, function(value) Config.Movimiento.FreecamSpeed = value end, "Velocidad de la cámara libre", "")

createDropdown("MOVIMIENTO", "Modo Invisible", {"Partial", "Full", "Semi"}, function(value) Config.Movimiento.InvisibleMode = value end, "Partial", "Tipo de invisibilidad")
createDropdown("MOVIMIENTO", "Modo Teleport", {"Cursor", "Saved", "Waypoint"}, function(value) Config.Movimiento.TeleportMode = value end, "Cursor", "Modo de teletransporte")

-- PESTAÑA COMBAT
createToggle("COMBAT", "Kill Aura", function(state) Config.Combat.KillAura = state end, false, "Ataca automáticamente a enemigos cercanos")
createToggle("COMBAT", "Golpes Críticos", function(state) Config.Combat.CriticalHits = state end, false, "Aumenta probabilidad de golpes críticos")
createToggle("COMBAT", "Alcance Extendido", function(state) Config.Combat.Reach = state end, false, "Aumenta el alcance de ataque")
createToggle("COMBAT", "Multiplicador Daño", function(state) Config.Combat.DamageMultiplier = state end, false, "Multiplica el daño causado")
createToggle("COMBAT", "Sin Enfriamiento", function(state) Config.Combat.NoCooldown = state end, false, "Elimina tiempo de espera")
createToggle("COMBAT", "Ataque Instantáneo", function(state) Config.Combat.InstantAttack = state end, false, "Ataques sin animación")
createToggle("COMBAT", "Auto Bloqueo", function(state) Config.Combat.AutoBlock = state end, false, "Bloquea ataques automáticamente")
createToggle("COMBAT", "Rompedor Bloques", function(state) Config.Combat.BlockBreaker = state end, false, "Rompe bloques instantáneamente")
createToggle("COMBAT", "Uso Rápido", function(state) Config.Combat.FastUse = state end, false, "Usa objetos rápidamente")
createToggle("COMBAT", "Sin Animación Golpe", function(state) Config.Combat.NoSwing = state end, false, "Ataca sin animación")
createToggle("COMBAT", "Ataque Silencioso", function(state) Config.Combat.SilentAttack = state end, false, "Ataques silenciosos")
createToggle("COMBAT", "Asistencia de Apuntado", function(state) Config.Combat.AimAssist = state end, false, "Ayuda al apuntado")
createToggle("COMBAT", "Trigger Bot", function(state) Config.Combat.TriggerBot = state end, false, "Dispara automáticamente al apuntar")
createToggle("COMBAT", "Auto Recarga", function(state) Config.Combat.AutoReload = state end, false, "Recarga automáticamente")
createToggle("COMBAT", "Sin Dispersión", function(state) Config.Combat.NoSpread = state end, false, "Balas sin dispersión")
createToggle("COMBAT", "Sin Retroceso", function(state) Config.Combat.NoRecoil = state end, false, "Sin retroceso en armas")
createToggle("COMBAT", "Fuego Rápido", function(state) Config.Combat.RapidFire = state end, false, "Aumenta cadencia de disparo")
createToggle("COMBAT", "Munición Infinita", function(state) Config.Combat.InfiniteAmmo = state end, false, "Munición infinita")
createToggle("COMBAT", "Sin Recarga", function(state) Config.Combat.NoReload = state end, false, "Dispara sin recargar")
createToggle("COMBAT", "Teletransporte Balas", function(state) Config.Combat.BulletTP = state end, false, "Balas impactan instantáneamente")

createSlider("COMBAT", "Rango Kill Aura", 5, 50, 15, function(value) Config.Combat.KillAuraRange = value end, "Rango del Kill Aura", "m")
createSlider("COMBAT", "Retardo Kill Aura", 1, 100, 10, function(value) Config.Combat.KillAuraDelay = value / 100 end, "Retardo entre ataques", "s")
createSlider("COMBAT", "Probabilidad Críticos", 1, 100, 100, function(value) Config.Combat.CriticalChance = value end, "Probabilidad de golpes críticos", "%")
createSlider("COMBAT", "Alcance Extendido", 1, 20, 5, function(value) Config.Combat.ReachAmount = value end, "Alcance adicional", "m")
createSlider("COMBAT", "Multiplicador Daño", 1, 10, 2, function(value) Config.Combat.DamageAmount = value end, "Multiplicador de daño", "x")
createSlider("COMBAT", "Asistencia Apuntado", 1, 100, 50, function(value) Config.Combat.AimAssistAmount = value / 100 end, "Fuerza de asistencia", "%")
createSlider("COMBAT", "Retardo Trigger", 1, 100, 5, function(value) Config.Combat.TriggerDelay = value / 100 end, "Retardo del trigger", "s")
createSlider("COMBAT", "Cadencia Disparo", 1, 100, 1, function(value) Config.Combat.FireRate = value / 100 end, "Tiempo entre disparos", "s")

createDropdown("COMBAT", "Modo Kill Aura", {"360", "180", "Front", "Back"}, function(value) Config.Combat.KillAuraMode = value end, "360", "Modo de ataque del Kill Aura")

-- PESTAÑA VISUALES
createToggle("VISUALES", "FullBright", function(state) Config.Visuales.FullBright = state end, false, "Elimina oscuridad del mapa")
createToggle("VISUALES", "XRay", function(state) Config.Visuales.XRay = state end, false, "Ve a través de paredes")
createToggle("VISUALES", "Crosshair", function(state) Config.Visuales.Crosshair = state end, false, "Crosshair personalizado")
createToggle("VISUALES", "Tercera Persona", function(state) Config.Visuales.ThirdPerson = state end, false, "Cámara en tercera persona")
createToggle("VISUALES", "FOV Cámara", function(state) Config.Visuales.CameraFOV = state end, false, "Aumenta campo de visión")
createToggle("VISUALES", "Sin Niebla", function(state) Config.Visuales.NoFog = state end, false, "Elimina efectos de niebla")
createToggle("VISUALES", "Sin Bruma", function(state) Config.Visuales.NoHaze = state end, false, "Elimina bruma atmosférica")
createToggle("VISUALES", "Sin Pasto", function(state) Config.Visuales.NoGrass = state end, false, "Elimina pasto para mejor rendimiento")
createToggle("VISUALES", "Sin Árboles", function(state) Config.Visuales.NoTrees = state end, false, "Elimina árboles para mejor rendimiento")
createToggle("VISUALES", "Sin Agua", function(state) Config.Visuales.NoWater = state end, false, "Elimina efectos de agua")
createToggle("VISUALES", "Cielo Personalizado", function(state) Config.Visuales.Skybox = state end, false, "Cambia el color del cielo")
createToggle("VISUALES", "Ambiente Personalizado", function(state) Config.Visuales.Ambient = state end, false, "Cambia iluminación ambiental")
createToggle("VISUALES", "Tiempo Personalizado", function(state) Config.Visuales.Time = state end, false, "Cambia la hora del día")
createToggle("VISUALES", "Clima Personalizado", function(state) Config.Visuales.Weather = state end, false, "Cambia el clima")
createToggle("VISUALES", "Eliminar Efectos", function(state) Config.Visuales.RemoveEffects = state end, false, "Elimina efectos visuales")
createToggle("VISUALES", "Eliminar Sangre", function(state) Config.Visuales.RemoveBlood = state end, false, "Elimina efectos de sangre")
createToggle("VISUALES", "Eliminar Destello", function(state) Config.Visuales.RemoveMuzzle = state end, false, "Elimina destello de armas")
createToggle("VISUALES", "Shaders Personalizados", function(state) Config.Visuales.CustomShaders = state end, false, "Aplica shaders gráficos")
createToggle("VISUALES", "Boost FPS", function(state) Config.Visuales.FPSBoost = state end, false, "Optimiza rendimiento")
createToggle("VISUALES", "Calidad Gráfica", function(state) Config.Visuales.Quality = state end, false, "Ajusta calidad gráfica")

createSlider("VISUALES", "Brillo", 1, 5, 2, function(value) Config.Visuales.Brightness = value end, "Nivel de brillo", "")
createSlider("VISUALES", "FOV Cámara", 60, 120, 120, function(value) Config.Visuales.CameraFOVAmount = value end, "Campo de visión de cámara", "°")
createSlider("VISUALES", "Hora del Día", 0, 24, 12, function(value) Config.Visuales.TimeAmount = value end, "Hora del día", ":00")
createSlider("VISUALES", "Nivel Calidad", 1, 21, 1, function(value) Config.Visuales.QualityLevel = value end, "Nivel de calidad gráfica", "")

createDropdown("VISUALES", "Modo XRay", {"Transparent", "Wireframe", "Outline"}, function(value) Config.Visuales.XRayMode = value end, "Transparent", "Modo de visión a través de paredes")
createDropdown("VISUALES", "Estilo Crosshair", {"Plus", "Circle", "Dot", "Cross", "Triangle"}, function(value) Config.Visuales.CrosshairStyle = value end, "Plus", "Estilo del crosshair")
createDropdown("VISUALES", "Tipo Clima", {"Clear", "Rain", "Storm", "Snow", "Fog"}, function(value) Config.Visuales.WeatherType = value end, "Clear", "Tipo de clima")
createDropdown("VISUALES", "Tipo Shader", {"Cartoon", "Realistic", "Neon", "Vintage", "Monochrome"}, function(value) Config.Visuales.ShaderType = value end, "Cartoon", "Tipo de shader gráfico")

-- PESTAÑA AUTOMATIZACIÓN
createToggle("AUTOMATIZACIÓN", "Auto Farm", function(state) Config.Automatizacion.AutoFarm = state end, false, "Farm automático de recursos")
createToggle("AUTOMATIZACIÓN", "Auto Loot", function(state) Config.Automatizacion.AutoLoot = state end, false, "Recoge items automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Curar", function(state) Config.Automatizacion.AutoHeal = state end, false, "Se cura automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Revivir", function(state) Config.Automatizacion.AutoRevive = state end, false, "Revive compañeros automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Vender", function(state) Config.Automatizacion.AutoSell = state end, false, "Vende items automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Comprar", function(state) Config.Automatizacion.AutoBuy = state end, false, "Compra items automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Fabricar", function(state) Config.Automatizacion.AutoCraft = state end, false, "Fabrica items automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Mejorar", function(state) Config.Automatizacion.AutoUpgrade = state end, false, "Mejora equipos automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Misiones", function(state) Config.Automatizacion.AutoQuest = state end, false, "Completa misiones automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Diario", function(state) Config.Automatizacion.AutoDaily = state end, false, "Recompensas diarias automáticas")
createToggle("AUTOMATIZACIÓN", "Auto Eventos", function(state) Config.Automatizacion.AutoEvent = state end, false, "Participa en eventos automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Jefes", function(state) Config.Automatizacion.AutoBoss = state end, false, "Caza jefes automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Raid", function(state) Config.Automatizacion.AutoRaid = state end, false, "Participa en raids automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Intercambio", function(state) Config.Automatizacion.AutoTrade = state end, false, "Intercambia items automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Chat", function(state) Config.Automatizacion.AutoChat = state end, false, "Envía mensajes automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Emote", function(state) Config.Automatizacion.AutoEmote = state end, false, "Usa emotes automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Reportar", function(state) Config.Automatizacion.AutoReport = state end, false, "Reporta jugadores automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Kickear", function(state) Config.Automatizacion.AutoKick = state end, false, "Kickea jugadores automáticamente")
createToggle("AUTOMATIZACIÓN", "Auto Banear", function(state) Config.Automatizacion.AutoBan = state end, false, "Banea jugadores automáticamente")

createSlider("AUTOMATIZACIÓN", "Radio Farm", 50, 500, 200, function(value) Config.Automatizacion.FarmRadius = value end, "Radio de acción del auto farm", "m")
createSlider("AUTOMATIZACIÓN", "Umbral Curación", 10, 100, 50, function(value) Config.Automatizacion.HealThreshold = value end, "Salud mínima para curarse", "%")

createDropdown("AUTOMATIZACIÓN", "Modo Farm", {"Zombies", "Items", "Experience", "Resources", "All"}, function(value) Config.Automatizacion.FarmMode = value end, "Zombies", "Tipo de farm automático")
createDropdown("AUTOMATIZACIÓN", "Filtro Loot", {"Epic", "Legendary", "Rare", "Common", "All"}, function(value) Config.Automatizacion.LootFilter = {value} end, "Epic", "Filtro de items para recoger")

-- PESTAÑA UTILIDADES
createToggle("UTILIDADES", "Herramienta Teleport", function(state) Config.Utilidades.TeleportTool = state end, false, "Herramienta para teletransportarse")
createToggle("UTILIDADES", "Sistema Waypoints", function(state) Config.Utilidades.WaypointSystem = state end, false, "Sistema de puntos de referencia")
createToggle("UTILIDADES", "Sistema Guardado", function(state) Config.Utilidades.SaveSystem = state end, false, "Guarda posiciones y configuraciones")
createToggle("UTILIDADES", "Sistema Carga", function(state) Config.Utilidades.LoadSystem = state end, false, "Carga configuraciones guardadas")
createToggle("UTILIDADES", "Sistema Backup", function(state) Config.Utilidades.BackupSystem = state end, false, "Crea backups automáticos")
createToggle("UTILIDADES", "Sistema Macros", function(state) Config.Utilidades.MacroSystem = state end, false, "Crea y ejecuta macros")
createToggle("UTILIDADES", "Logger Scripts", function(state) Config.Utilidades.ScriptLogger = state end, false, "Registra actividad de scripts")
createToggle("UTILIDADES", "Monitor Rendimiento", function(state) Config.Utilidades.PerformanceMonitor = state end, false, "Monitorea rendimiento del juego")
createToggle("UTILIDADES", "Monitor Red", function(state) Config.Utilidades.NetworkMonitor = state end, false, "Monitorea conexión de red")
createToggle("UTILIDADES", "Limpiador Memoria", function(state) Config.Utilidades.MemoryCleaner = state end, false, "Limpia memoria RAM")
createToggle("UTILIDADES", "Limpiador Cache", function(state) Config.Utilidades.CacheCleaner = state end, false, "Limpia cache del juego")
createToggle("UTILIDADES", "Reductor Lag", function(state) Config.Utilidades.LagReducer = state end, false, "Reduce el lag del juego")
createToggle("UTILIDADES", "Desbloqueador FPS", function(state) Config.Utilidades.FPSUnlocker = state end, false, "Desbloquea FPS máximos")
createToggle("UTILIDADES", "VSync", function(state) Config.Utilidades.VSync = state end, false, "Sincronización vertical")
createToggle("UTILIDADES", "Anti Lag", function(state) Config.Utilidades.AntiLag = state end, false, "Previene lag y caídas")
createToggle("UTILIDADES", "Anti Crash", function(state) Config.Utilidades.AntiCrash = state end, false, "Previene cierres inesperados")
createToggle("UTILIDADES", "Anti Ban", function(state) Config.Utilidades.AntiBan = state end, false, "Protección contra baneos")
createToggle("UTILIDADES", "Anti Kick", function(state) Config.Utilidades.AntiKick = state end, false, "Evita ser kickeado")
createToggle("UTILIDADES", "Anti Report", function(state) Config.Utilidades.AntiReport = state end, false, "Evita ser reportado")
createToggle("UTILIDADES", "Spoof", function(state) Config.Utilidades.Spoof = state end, false, "Oculta tu identidad")
createToggle("UTILIDADES", "VPN", function(state) Config.Utilidades.VPN = state end, false, "Conexión VPN integrada")
createToggle("UTILIDADES", "Proxy", function(state) Config.Utilidades.Proxy = state end, false, "Conexión proxy integrada")
createToggle("UTILIDADES", "Encriptación", function(state) Config.Utilidades.Encryption = state end, false, "Encripta tu conexión")

createSlider("UTILIDADES", "FPS Objetivo", 60, 360, 144, function(value) Config.Utilidades.FPSTarget = value end, "FPS objetivo a alcanzar", "")

createDropdown("UTILIDADES", "Modo Spoof", {"Hardware", "IP", "Username", "All"}, function(value) Config.Utilidades.SpoofMode = value end, "Hardware", "Tipo de spoof a aplicar")

-- PESTAÑA DIVERSIÓN
createToggle("DIVERSIÓN", "Modo Troll", function(state) Config.Diversión.TrollMode = state end, false, "Modo troll con efectos divertidos")
createToggle("DIVERSIÓN", "Sistema Morph", function(state) Config.Diversión.MorphSystem = state end, false, "Transformate en otros personajes")
createToggle("DIVERSIÓN", "Cambiador Tamaño", function(state) Config.Diversión.SizeChanger = state end, false, "Cambia tu tamaño")
createToggle("DIVERSIÓN", "Cambiador Gravedad", function(state) Config.Diversión.GravityChanger = state end, false, "Modifica la gravedad")
createToggle("DIVERSIÓN", "Cambiador Velocidad", function(state) Config.Diversión.SpeedChanger = state end, false, "Modifica tu velocidad")
createToggle("DIVERSIÓN", "Cambiador Salto", function(state) Config.Diversión.JumpChanger = state end, false, "Modifica tu salto")
createToggle("DIVERSIÓN", "Cambiador Color", function(state) Config.Diversión.ColorChanger = state end, false, "Cambia tu color")
createToggle("DIVERSIÓN", "Efectos Partículas", function(state) Config.Diversión.ParticleEffects = state end, false, "Añade efectos de partículas")
createToggle("DIVERSIÓN", "Efectos Sonido", function(state) Config.Diversión.SoundEffects = state end, false, "Añade efectos de sonido")
createToggle("DIVERSIÓN", "Sistema Animaciones", function(state) Config.Diversión.AnimationSystem = state end, false, "Usa animaciones personalizadas")
createToggle("DIVERSIÓN", "Modo Meme", function(state) Config.Diversión.MemeMode = state end, false, "Modo con efectos de memes")
createToggle("DIVERSIÓN", "Modo Fiesta", function(state) Config.Diversión.PartyMode = state end, false, "Modo fiesta con efectos especiales")
createToggle("DIVERSIÓN", "Modo Broma", function(state) Config.Diversión.PrankMode = state end, false, "Modo bromas a otros jugadores")

createSlider("DIVERSIÓN", "Multiplicador Tamaño", 0.1, 10, 2, function(value) Config.Diversión.SizeAmount = value end, "Multiplicador de tamaño", "x")
createSlider("DIVERSIÓN", "Multiplicador Gravedad", 0, 2, 0.5, function(value) Config.Diversión.GravityAmount = value end, "Multiplicador de gravedad", "x")
createSlider("DIVERSIÓN", "Multiplicador Velocidad", 0.5, 5, 2, function(value) Config.Diversión.SpeedAmount = value end, "Multiplicador de velocidad", "x")
createSlider("DIVERSIÓN", "Multiplicador Salto", 0.5, 5, 2, function(value) Config.Diversión.JumpAmount = value end, "Multiplicador de salto", "x")

createDropdown("DIVERSIÓN", "Opciones Troll", {"Spin", "Dance", "Fly", "Invisible", "Giant", "Tiny"}, function(value) Config.Diversión.TrollOptions = {value} end, "Spin", "Efectos troll disponibles")
createDropdown("DIVERSIÓN", "Lista Morph", {"Chicken", "Dog", "Cat", "Dragon", "Robot", "Ghost"}, function(value) Config.Diversión.MorphList = {value} end, "Chicken", "Personajes disponibles para morph")
createDropdown("DIVERSIÓN", "Modo Color", {"Rainbow", "Custom", "Team", "Random"}, function(value) Config.Diversión.ColorMode = value end, "Rainbow", "Modo de color")
createDropdown("DIVERSIÓN", "Tipo Partículas", {"Fire", "Smoke", "Sparkles", "Hearts", "Stars", "Magic"}, function(value) Config.Diversión.ParticleType = value end, "Fire", "Tipo de efectos de partículas")
createDropdown("DIVERSIÓN", "Lista Sonidos", {"Explosion", "Laugh", "Scream", "Bell", "Whistle", "Clap"}, function(value) Config.Diversión.SoundList = {value} end, "Explosion", "Sonidos disponibles")
createDropdown("DIVERSIÓN", "Lista Animaciones", {"Moonwalk", "Glitch", "Float", "Teleport", "Spin", "Dance"}, function(value) Config.Diversión.AnimationList = {value} end, "Moonwalk", "Animaciones personalizadas")
createDropdown("DIVERSIÓN", "Efectos Meme", {"Dab", "Floss", "Orange Justice", "Renegade", "Savage", "Fresh"}, function(value) Config.Diversión.MemeEffects = {value} end, "Dab", "Efectos de memes")
createDropdown("DIVERSIÓN", "Efectos Fiesta", {"Confetti", "Balloons", "Music", "Lights", "Fireworks", "Streamers"}, function(value) Config.Diversión.PartyEffects = {value} end, "Confetti", "Efectos de fiesta")
createDropdown("DIVERSIÓN", "Lista Bromas", {"FakeKick", "FakeBan", "FakeAdmin", "FakeMessage", "FakeDeath", "FakeGift"}, function(value) Config.Diversión.PrankList = {value} end, "FakeKick", "Tipos de bromas")

-- ============================================
-- SISTEMA DE FUNCIONES AVANZADAS
-- ============================================

-- Funciones AIMBOT (Marcomod + Headshot)
function getClosestPlayer()
    local closest = nil
    local maxDist = Config.Aimbot.FOV
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            if Config.Aimbot.TeamCheck and player.Team and LocalPlayer.Team and player.Team == LocalPlayer.Team then 
                continue 
            end
            
            local char = player.Character
            local targetPart = char:FindFirstChild(Config.Aimbot.TargetPart) or char:FindFirstChild("HumanoidRootPart")
            if not targetPart then continue end
            
            if Config.Aimbot.VisibilityCheck then
                local origin = workspace.CurrentCamera.CFrame.Position
                local ray = Ray.new(origin, (targetPart.Position - origin).Unit * 1000)
                local hit, pos = workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character, char})
                if hit and not hit:IsDescendantOf(char) then continue end
            end
                
            local screenPos, onScreen = workspace.CurrentCamera:WorldToViewportPoint(targetPart.Position)
            if onScreen then
                local mousePos = Vector2.new(Mouse.X, Mouse.Y)
                local targetPos = Vector2.new(screenPos.X, screenPos.Y)
                local distance = (mousePos - targetPos).Magnitude
                
                if distance < maxDist then
                    maxDist = distance
                    closest = player
                end
            end
        end
    end
    
    return closest
end

function getHeadPosition(character)
    local head = character:FindFirstChild("Head")
    if head then
        return head.Position
    else
        local humanoidRoot = character:FindFirstChild("HumanoidRootPart")
        if humanoidRoot then
            return humanoidRoot.Position + Vector3.new(0, 1.8, 0)
        end
    end
    return nil
end

function getHeadTargetInFOV()
    local camera = workspace.CurrentCamera
    local mousePos = Vector2.new(Mouse.X, Mouse.Y)
    local closestTarget = nil
    local closestDistance = Config.Aimbot.FOV
    
    for _, targetPlayer in pairs(Players:GetPlayers()) do
        if targetPlayer ~= LocalPlayer and targetPlayer.Character then
            local character = targetPlayer.Character
            local humanoid = character:FindFirstChild("Humanoid")
            
            if humanoid and humanoid.Health > 0 then
                local headPosition = getHeadPosition(character)
                if headPosition then
                    local screenPoint = camera:WorldToViewportPoint(headPosition)
                    if screenPoint.Z > 0 then
                        local distance = (Vector2.new(screenPoint.X, screenPoint.Y) - mousePos).Magnitude
                        
                        if distance < closestDistance then
                            closestDistance = distance
                            closestTarget = targetPlayer
                        end
                    end
                end
            end
        end
    end
    return closestTarget
end

-- Funciones ESP
function createESP(player)
    if espObjects[player] then return end
    
    local esp = {
        Box = nil,
        Box3D = nil,
        Tracer = nil,
        Name = nil,
        Distance = nil,
        Health = nil,
        Weapon = nil,
        Skeleton = nil,
        Chams = nil,
        HeadDot = nil,
        LookDirection = nil
    }
    
    if Config.ESP.Box then
        local box = Drawing.new("Square")
        box.Thickness = 2
        box.Filled = false
        box.Visible = false
        esp.Box = box
    end
    
    if Config.ESP.Tracers then
        local tracer = Drawing.new("Line")
        tracer.Thickness = 2
        tracer.Visible = false
        esp.Tracer = tracer
    end
    
    if Config.ESP.Names then
        local name = Drawing.new("Text")
        name.Size = 16
        name.Center = true
        name.Outline = true
        name.Visible = false
        esp.Name = name
    end
    
    if Config.ESP.Distance then
        local dist = Drawing.new("Text")
        dist.Size = 14
        dist.Center = true
        dist.Outline = true
        dist.Visible = false
        esp.Distance = dist
    end
    
    if Config.ESP.Health then
        local health = Drawing.new("Text")
        health.Size = 12
        health.Center = true
        health.Outline = true
        health.Visible = false
        esp.Health = health
    end
    
    if Config.ESP.Weapon then
        local weapon = Drawing.new("Text")
        weapon.Size = 12
        weapon.Center = true
        weapon.Outline = true
        weapon.Visible = false
        esp.Weapon = weapon
    end
    
    if Config.ESP.HeadDot then
        local headDot = Drawing.new("Circle")
        headDot.Radius = 3
        headDot.Thickness = 2
        headDot.Filled = true
        headDot.Visible = false
        esp.HeadDot = headDot
    end
    
    espObjects[player] = esp
end

function updateESP()
    for player, esp in pairs(espObjects) do
        if not player or not player.Character or not player.Character:FindFirstChild("Humanoid") or player.Character.Humanoid.Health <= 0 then
            clearESP(player)
            continue
        end
        
        local char = player.Character
        local hum = char.Humanoid
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then continue end
        
        local pos, onScreen = workspace.CurrentCamera:WorldToViewportPoint(root.Position)
        if not onScreen then
            for _, obj in pairs(esp) do
                if obj then obj.Visible = false end
            end
            continue
        end
        
        local screenPos = Vector2.new(pos.X, pos.Y)
        local scale = 1000 / pos.Z
        local width, height = 4000 / pos.Z, 6000 / pos.Z
        
        local color
        if Config.ESP.TeamColor and player.Team then
            color = player.Team.TeamColor.Color
        else
            color = Color3.fromRGB(255, 50, 50)
        end
        
        -- Actualizar Box
        if esp.Box then
            esp.Box.Size = Vector2.new(width, height)
            esp.Box.Position = screenPos - Vector2.new(width/2, height/2)
            esp.Box.Color = color
            esp.Box.Visible = Config.ESP.Enabled and Config.ESP.Box
        end
        
        -- Actualizar Tracer
        if esp.Tracer then
            esp.Tracer.From = Vector2.new(workspace.CurrentCamera.ViewportSize.X/2, workspace.CurrentCamera.ViewportSize.Y)
            esp.Tracer.To = screenPos
            esp.Tracer.Color = color
            esp.Tracer.Visible = Config.ESP.Enabled and Config.ESP.Tracers
        end
        
        -- Actualizar Nombre
        if esp.Name then
            esp.Name.Text = player.Name
            esp.Name.Position = screenPos - Vector2.new(0, height/2 + 15)
            esp.Name.Color = color
            esp.Name.Visible = Config.ESP.Enabled and Config.ESP.Names
        end
        
        -- Actualizar Distancia
        if esp.Distance then
            local distance = (root.Position - workspace.CurrentCamera.CFrame.Position).Magnitude
            esp.Distance.Text = string.format("[%.0fm]", distance)
            esp.Distance.Position = screenPos + Vector2.new(0, height/2 + 5)
            esp.Distance.Color = Color3.fromRGB(255, 255, 255)
            esp.Distance.Visible = Config.ESP.Enabled and Config.ESP.Distance
        end
        
        -- Actualizar Salud
        if esp.Health then
            local healthPercent = (hum.Health / hum.MaxHealth) * 100
            esp.Health.Text = string.format("%.0f%%", healthPercent)
            esp.Health.Position = screenPos + Vector2.new(0, height/2 + 20)
            esp.Health.Color = healthPercent > 50 and Color3.fromRGB(0, 255, 0) or healthPercent > 25 and Color3.fromRGB(255, 255, 0) or Color3.fromRGB(255, 0, 0)
            esp.Health.Visible = Config.ESP.Enabled and Config.ESP.Health
        end
        
        -- Actualizar Head Dot
        if esp.HeadDot then
            local head = char:FindFirstChild("Head")
            if head then
                local headPos = workspace.CurrentCamera:WorldToViewportPoint(head.Position)
                if headPos.Z > 0 then
                    esp.HeadDot.Position = Vector2.new(headPos.X, headPos.Y)
                    esp.HeadDot.Color = color
                    esp.HeadDot.Visible = Config.ESP.Enabled and Config.ESP.HeadDot
                end
            end
        end
    end
end

function clearESP(player)
    if espObjects[player] then
        for _, obj in pairs(espObjects[player]) do
            if obj then obj:Remove() end
        end
        espObjects[player] = nil
    end
end

-- ============================================
-- CREAR CÍRCULOS FOV AVANZADOS
-- ============================================
fovCircle = Drawing.new("Circle")
fovCircle.Visible = Config.Aimbot.ShowFOV
fovCircle.Radius = Config.Aimbot.FOV
fovCircle.Color = Color3.fromRGB(255, 255, 255)
fovCircle.Thickness = 2
fovCircle.Filled = false

headFovCircle = Drawing.new("Circle")
headFovCircle.Visible = Config.HeadAimbot.ShowFOV
headFovCircle.Radius = Config.HeadAimbot.FOV
headFovCircle.Color = Color3.fromRGB(255, 0, 0)
headFovCircle.Thickness = 2
headFovCircle.Filled = false

-- ============================================
-- CONEXIONES PRINCIPALES AVANZADAS
-- ============================================

-- Actualizar ESP
connections.espUpdate = RunService.RenderStepped:Connect(function()
    if Config.ESP.Enabled then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                createESP(player)
            end
        end
        updateESP()
    end
end)

-- Actualizar círculos FOV
connections.fovUpdate = RunService.RenderStepped:Connect(function()
    if fovCircle then
        fovCircle.Visible = Config.Aimbot.ShowFOV
        fovCircle.Position = Vector2.new(Mouse.X, Mouse.Y)
        fovCircle.Radius = Config.Aimbot.FOV
    end
    
    if headFovCircle then
        headFovCircle.Visible = Config.HeadAimbot.ShowFOV
        headFovCircle.Position = Vector2.new(Mouse.X, Mouse.Y)
        headFovCircle.Radius = Config.HeadAimbot.FOV
    end
end)

-- Aimbot Loop (Marcomod)
connections.aimbotLoop = RunService.RenderStepped:Connect(function()
    if not Config.Aimbot.Enabled then
        currentTarget = nil
        return
    end
    
    local triggerPressed = UserInputService:IsKeyDown(Config.Aimbot.TriggerKey)
    if not triggerPressed and not Config.Aimbot.AutoShoot then
        currentTarget = nil
        return
    end
    
    if not currentTarget or not currentTarget.Character or not currentTarget.Character:FindFirstChild("Humanoid") or currentTarget.Character.Humanoid.Health <= 0 then
        currentTarget = getClosestPlayer()
    end
    
    if currentTarget and currentTarget.Character then
        local char = currentTarget.Character
        local targetPart = char:FindFirstChild(Config.Aimbot.TargetPart) or char:FindFirstChild("HumanoidRootPart")
        
        if targetPart then
            local camera = workspace.CurrentCamera
            local targetPos = targetPart.Position
            
            -- Aplicar predicción
            if Config.Aimbot.Prediction then
                local humanoid = char:FindFirstChild("Humanoid")
                if humanoid then
                    targetPos = targetPos + humanoid.MoveVelocity * Config.Aimbot.PredictionAmount
                end
            end
            
            local currentPos = camera.CFrame.Position
            local direction = (targetPos - currentPos).Unit
            
            -- Aplicar suavizado
            local currentLook = camera.CFrame.LookVector
            local smoothed = currentLook:Lerp(direction, Config.Aimbot.Smoothness)
            
            camera.CFrame = CFrame.new(currentPos, currentPos + smoothed)
            
            if Config.Aimbot.AutoShoot then
                mouse1click()
            end
        end
    end
end)

-- Aimbot Cabeza Loop (Headshot)
connections.headAimbotLoop = RunService.RenderStepped:Connect(function()
    if not Config.HeadAimbot.Enabled then
        headTarget = nil
        return
    end
    
    if UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        headTarget = getHeadTargetInFOV()
    else
        headTarget = nil
    end
    
    if headTarget and headTarget.Character then
        local character = headTarget.Character
        local aimPosition = getHeadPosition(character)
        if not aimPosition then return end
        
        local cam = workspace.CurrentCamera
        local aimScreenPos = cam:WorldToViewportPoint(aimPosition)
        
        if aimScreenPos.Z > 0 then
            local moveX = (aimScreenPos.X - Mouse.X) * Config.HeadAimbot.Speed
            local moveY = (aimScreenPos.Y - Mouse.Y) * Config.HeadAimbot.Speed
            mousemoverel(moveX, moveY)
        end
    end
end)

-- Movimiento Loop (Cuba Hub)
connections.movementLoop = RunService.RenderStepped:Connect(function()
    local character = LocalPlayer.Character
    if not character then return end
    
    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid then return end
    
    -- Volar
    if Config.Movimiento.Volar then
        humanoid:ChangeState(Enum.HumanoidStateType.Flying)
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftAlt) then
            character.HumanoidRootPart.Velocity = Vector3.new(0, Config.Movimiento.VolarSpeed, 0)
        end
    end
    
    -- Noclip
    if Config.Movimiento.Noclip then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
    
    -- Velocidad
    if Config.Movimiento.Velocidad then
        humanoid.WalkSpeed = Config.Movimiento.VelocidadAmount
    else
        humanoid.WalkSpeed = 16
    end
    
    -- Super Salto
    if Config.Movimiento.SuperSalto then
        humanoid.JumpPower = Config.Movimiento.SaltoAltura
    else
        humanoid.JumpPower = 50
    end
    
    -- Modo Dios
    if Config.Movimiento.ModoDios then
        humanoid.MaxHealth = math.huge
        humanoid.Health = math.huge
    else
        humanoid.MaxHealth = 100
        if humanoid.Health > 100 then
            humanoid.Health = 100
        end
    end
    
    -- Anti Caída
    if Config.Movimiento.AntiFall then
        if humanoid:GetState() == Enum.HumanoidStateType.Freefall then
            humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
    
    -- Bunny Hop
    if Config.Movimiento.Bhop and humanoid.MoveDirection.Magnitude > 0 then
        humanoid:Jump()
    end
end)

-- Visuales Loop
connections.visualsLoop = RunService.RenderStepped:Connect(function()
    -- FullBright
    if Config.Visuales.FullBright then
        Lighting.Brightness = Config.Visuales.Brightness
        Lighting.OutdoorAmbient = Color3.new(1, 1, 1)
    else
        Lighting.Brightness = 1
        Lighting.OutdoorAmbient = Color3.new(0.5, 0.5, 0.5)
    end
    
    -- FOV Cámara
    if Config.Visuales.CameraFOV then
        Camera.FieldOfView = Config.Visuales.CameraFOVAmount
    else
        Camera.FieldOfView = 70
    end
    
    -- Sin Niebla
    if Config.Visuales.NoFog then
        Lighting.FogEnd = math.huge
        Lighting.FogStart = math.huge
    else
        Lighting.FogEnd = 1000
        Lighting.FogStart = 0
    end
    
    -- Tiempo Personalizado
    if Config.Visuales.Time then
        Lighting.ClockTime = Config.Visuales.TimeAmount
    end
    
    -- Crosshair
    if Config.Visuales.Crosshair then
        if not crosshair then
            crosshair = Drawing.new("Line")
            crosshair.Visible = true
            crosshair.Color = Config.Visuales.CrosshairColor
            crosshair.Thickness = 2
            
            local centerX = workspace.CurrentCamera.ViewportSize.X / 2
            local centerY = workspace.CurrentCamera.ViewportSize.Y / 2
            
            if Config.Visuales.CrosshairStyle == "Plus" then
                crosshair.From = Vector2.new(centerX - Config.Visuales.CrosshairSize, centerY)
                crosshair.To = Vector2.new(centerX + Config.Visuales.CrosshairSize, centerY)
                
                local crosshair2 = Drawing.new("Line")
                crosshair2.Visible = true
                crosshair2.Color = Config.Visuales.CrosshairColor
                crosshair2.Thickness = 2
                crosshair2.From = Vector2.new(centerX, centerY - Config.Visuales.CrosshairSize)
                crosshair2.To = Vector2.new(centerX, centerY + Config.Visuales.CrosshairSize)
            end
        end
    elseif crosshair then
        crosshair:Remove()
        crosshair = nil
    end
end)

-- ============================================
-- LIMPIEZA Y MANTENIMIENTO
-- ============================================
Players.PlayerRemoving:Connect(function(player)
    clearESP(player)
end)

local function cleanup()
    -- Desconectar todas las conexiones
    for _, conn in pairs(connections) do
        if conn then conn:Disconnect() end
    end
    
    -- Eliminar objetos de dibujo
    if fovCircle then fovCircle:Remove() end
    if headFovCircle then headFovCircle:Remove() end
    if crosshair then crosshair:Remove() end
    
    -- Limpiar ESP
    for _, esp in pairs(espObjects) do
        for _, obj in pairs(esp) do
            if obj then obj:Remove() end
        end
    end
    
    -- Eliminar interfaz
    if ScreenGui then ScreenGui:Destroy() end
    
    -- Restaurar configuraciones originales
    Lighting.Brightness = 1
    Lighting.FogEnd = 1000
    Lighting.FogStart = 0
    Camera.FieldOfView = 70
    
    print("🇨🇺 CUBA HUB ULTRA - Limpiado completamente")
end

-- ============================================
-- CONTROLES DE TECLADO AVANZADOS
-- ============================================
local function createKeybindDisplay()
    local keybindFrame = Instance.new("Frame", ScreenGui)
    keybindFrame.Size = UDim2.new(0, 200, 0, 150)
    keybindFrame.Position = UDim2.new(1, -210, 0, 10)
    keybindFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    keybindFrame.BorderSizePixel = 0
    keybindFrame.Visible = true
    
    local corner = Instance.new("UICorner", keybindFrame)
    corner.CornerRadius = UDim.new(0, 8)
    
    local title = Instance.new("TextLabel", keybindFrame)
    title.Size = UDim2.new(1, 0, 0, 25)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.Text = "🎮 CONTROLES"
    title.TextColor3 = Config.Menu.AccentColor
    title.TextSize = 14
    title.Font = Enum.Font.GothamBold
    title.BackgroundTransparency = 1
    
    local keybinds = {
        "INSERT: Menú",
        "DELETE: Panic",
        "END: Reset",
        "E: Aimbot",
        "Right Click: Head Aim",
        "LeftAlt: Volar"
    }
    
    for i, keybind in pairs(keybinds) do
        local label = Instance.new("TextLabel", keybindFrame)
        label.Size = UDim2.new(1, -10, 0, 20)
        label.Position = UDim2.new(0, 5, 0, 25 + (i-1) * 20)
        label.Text = keybind
        label.TextColor3 = Color3.fromRGB(200, 200, 200)
        label.TextSize = 10
        label.Font = Enum.Font.Gotham
        label.BackgroundTransparency = 1
        label.TextXAlignment = Enum.TextXAlignment.Left
    end
end

createKeybindDisplay()

UserInputService.InputBegan:Connect(function(input)
    -- Toggle Menú
    if input.KeyCode == Config.Menu.ToggleKey then
        Main.Visible = not Main.Visible
        SoundSystem.Play("toggle")
        NotificationSystem.Show("Menú", Main.Visible and "Menú abierto" or "Menú cerrado", 2, "info")
    end
    
    -- Panic Button
    if input.KeyCode == Config.Menu.PanicKey then
        cleanup()
        NotificationSystem.Show("PANIC", "Script desactivado completamente", 3, "error")
    end
    
    -- Reset Button
    if input.KeyCode == Config.Menu.ResetKey then
        -- Resetear todas las configuraciones
        for category, settingsTable in pairs(Config) do
            if type(settingsTable) == "table" then
                for key, value in pairs(settingsTable) do
                    if type(value) == "boolean" then
                        settingsTable[key] = false
                    elseif type(value) == "number" then
                        -- Resetear a valores por defecto
                        if key == "FOV" then settingsTable[key] = 120
                        elseif key == "Smoothness" then settingsTable[key] = 0.15
                        elseif key == "Speed" then settingsTable[key] = 30
                        else settingsTable[key] = 1 end
                    end
                end
            end
        end
        NotificationSystem.Show("Reset", "Todas las configuraciones reiniciadas", 3, "warning")
    end
end)

-- ============================================
-- SISTEMA DE RENDIMIENTO
-- ============================================
local fpsCounter = 0
local lastTime = tick()

connections.performanceMonitor = RunService.Heartbeat:Connect(function()
    fpsCounter = fpsCounter + 1
    local currentTime = tick()
    
    if currentTime - lastTime >= 1 then
        local fps = fpsCounter
        fpsCounter = 0
        lastTime = currentTime
        
        -- Actualizar título con FPS
        if Main then
            Main.Title.Text = string.format("🇨🇺 CUBA HUB ULTRA PREMIUM v3.0 🚀 | FPS: %d", fps)
        end
        
        -- Optimización automática
        if fps < 30 and Config.Visuales.FPSBoost then
            -- Reducir calidad automáticamente
            for _, part in pairs(Workspace:GetDescendants()) do
                if part:IsA("BasePart") and not part.Parent:FindFirstChild("Humanoid") then
                    part.Material = Enum.Material.Plastic
                end
            end
        end
    end
end)

-- ============================================
-- MENSAJE DE INICIO PREMIUM
-- ============================================
NotificationSystem.Show("🇨🇺 CUBA HUB ULTRA", "¡Sistema cargado con éxito!\n100+ opciones disponibles", 5, "success")
NotificationSystem.Show("🎮 Controles", "INSERT - Menú | DELETE - Panic | END - Reset", 4, "info")

print("========================================")
print("🇨🇺 CUBA HUB ULTRA PREMIUM v3.0 CARGADO")
print("========================================")
print("🚀 CARACTERÍSTICAS PREMIUM:")
print("• 100+ opciones avanzadas")
print("• 8 pestañas organizadas")
print("• Diseño ultra premium animado")
print("• Sistema de notificaciones")
print("• Monitor de rendimiento")
print("• Sistema de sonidos")
print("• Todo en español")
print("========================================")
print("🎮 CONTROLES:")
print("INSERT - Mostrar/ocultar menú")
print("DELETE - Panic (desactivar todo)")
print("END - Resetear configuraciones")
print("E - Tecla aimbot principal")
print("Clic derecho - Aimbot cabeza")
print("LeftAlt - Volar")
print("========================================")
print("⚡ DISFRUTA DEL MEJOR SCRIPT PREMIUM")
print("========================================")

