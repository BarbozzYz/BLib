--[[
    BloxLose UI Library  •  Roblox - Internal
    Uso: cole no executor e execute. O exemplo de uso está no final do arquivo.

    API rápida:
      local Window = Library:CreateWindow({ Title, Subtitle, Logo, Accent, ToggleKey, Folder })
      Window:AddSection("AIM")
      local Tab   = Window:AddTab({ Name = "Rage", Icon = "crosshair" })
      local Multi = Window:AddTab({ Name = "Visuals", Icon = "image", Multi = true })
      local Sub   = Multi:AddSubTab({ Name = "Players", Icon = "user" })
      local Group = Tab:AddGroup({ Name = "Silent Aim", Side = "Left" | "Right" })
      Group:AddToggle({ Name, Default, Flag, Callback })        -> toggle:AddSettings() (janela "...")
      Group:AddSlider({ Name, Min, Max, Default, Decimals, Suffix, Flag, Callback })
      Group:AddDropdown({ Name, Options, Default, Multi, Flag, Callback,
                          Color = { Default, Flag, Callback } })   -> COLOR PICKER na frente do dropdown (Unique e Multi)
                          dropdown:AddColor({ Default, Flag, Callback })   (alternativa ao Color = ...)
      Group:AddColorPicker({ Name, Default, Toggle, ToggleDefault, Flag, Callback, ToggleCallback })
      Group:AddButton({ Name, Callback })   Group:AddLabel("texto")
    Ícones: qualquer nome da fonte Lucide (lucide.dev/icons), ex: "crosshair", "mouse",
    "image", "user", "globe", "settings", "eye", "sword", "shield", "zap", "target"...
    Também aceita "rbxassetid://ID". Se a fonte não carregar, usa ícones desenhados.
]]

local Players      = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS          = game:GetService("UserInputService")
local HttpService  = game:GetService("HttpService")
local TextService  = game:GetService("TextService")

local Library = { Flags = {} }

local Theme = {
    Accent              = Color3.fromRGB(59, 130, 246),
    Sidebar             = Color3.fromRGB(40, 40, 43),
    SidebarTransparency = 0.25,          -- transparência da área das tabs
    Content             = Color3.fromRGB(26, 26, 28),
    Group               = Color3.fromRGB(33, 33, 36),
    Stroke              = Color3.fromRGB(52, 52, 57),
    Divider             = Color3.fromRGB(44, 44, 48),
    Field               = Color3.fromRGB(19, 19, 21),
    Text                = Color3.fromRGB(234, 234, 238),
    TabText             = Color3.fromRGB(205, 205, 210),
    SubText             = Color3.fromRGB(150, 150, 156),
    Dim                 = Color3.fromRGB(108, 108, 114),
    ToggleOff           = Color3.fromRGB(46, 46, 50),
    KnobOff             = Color3.fromRGB(125, 125, 130),
    KnobOn              = Color3.fromRGB(226, 226, 230),
    Selected            = Color3.fromRGB(62, 62, 66),
}
Library.Theme = Theme

-- espaçamentos (ajuste aqui): evita texto encostando em controles e blocos colados
local Layout = {
    RowX      = 14,   -- margem esquerda do texto da linha
    RightX    = 16,   -- margem direita dos controles
    Gap       = 12,   -- distância mínima entre texto e controle
    GroupGap  = 20,   -- espaço entre um card e o título do próximo grupo
    TitleGap  = 8,    -- título do grupo -> card
    ValueW    = 46,   -- caixa de valor do slider
    FieldW    = 134,  -- caixa do dropdown
    Swatch    = 20,   -- quadrado de cor
    SwatchGap = 9,    -- quadrado de cor -> controle ao lado
}

local FONT, FONT_MED, FONT_BOLD = Enum.Font.Gotham, Enum.Font.GothamMedium, Enum.Font.GothamBold
local MB1, TOUCH, MOVE = Enum.UserInputType.MouseButton1, Enum.UserInputType.Touch, Enum.UserInputType.MouseMovement

-- ========================= helpers =========================
local function new(class, props)
    local o = Instance.new(class)
    for k, v in pairs(props or {}) do if k ~= "Parent" then o[k] = v end end
    if props and props.Parent then o.Parent = props.Parent end
    return o
end
local function tween(o, t, p, style, dir)
    local tw = TweenService:Create(o, TweenInfo.new(t or 0.18, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), p)
    tw:Play()
    return tw
end
local function corner(o, r) return new("UICorner", { CornerRadius = UDim.new(0, r or 6), Parent = o }) end
local function stroke(o, c, th, tr)
    return new("UIStroke", { Color = c or Theme.Stroke, Thickness = th or 1, Transparency = tr or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = o })
end
local function lighten(c, a) return c:Lerp(Color3.new(1, 1, 1), a or 0.45) end
local function text(p)
    local d = { BackgroundTransparency = 1, Font = FONT, TextColor3 = Theme.Text, TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left, BorderSizePixel = 0 }
    for k, v in pairs(p) do d[k] = v end
    return new("TextLabel", d)
end
local function list(parent, pad)
    return new("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, pad or 0), Parent = parent })
end
local function inside(gui, pos)
    if not gui or not gui.Visible then return false end
    local p, s = gui.AbsolutePosition, gui.AbsoluteSize
    return pos.X >= p.X and pos.X <= p.X + s.X and pos.Y >= p.Y and pos.Y <= p.Y + s.Y
end
local function textWidth(str, size, font)
    local ok, v = pcall(function() return TextService:GetTextSize(tostring(str), size, font, Vector2.new(10000, 100)).X end)
    return ok and v or (#tostring(str) * size * 0.55)
end
local function onDrag(frame, cb, startCb, endCb)
    local dragging = false
    frame.InputBegan:Connect(function(i)
        if i.UserInputType == MB1 or i.UserInputType == TOUCH then
            dragging = true
            if startCb then startCb() end
            cb(i.Position)
        end
    end)
    UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == MOVE or i.UserInputType == TOUCH) then cb(i.Position) end
    end)
    UIS.InputEnded:Connect(function(i)
        if (i.UserInputType == MB1 or i.UserInputType == TOUCH) and dragging then
            dragging = false
            if endCb then endCb() end
        end
    end)
end

local function chevron(parent, pos, color)
    local h = new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromOffset(10, 10),
        AnchorPoint = Vector2.new(0.5, 0.5), Position = pos, Parent = parent })
    for _, d in ipairs({ { 3, -45 }, { 7, 45 } }) do
        local l = new("Frame", { BackgroundColor3 = color or Theme.Text, BorderSizePixel = 0, Size = UDim2.fromOffset(6, 2),
            AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromOffset(d[1], 5), Rotation = d[2], Parent = h })
        corner(l, 1)
    end
    return h -- rotation 0 = ^ (fechado), 180 = v (aberto)
end

-- ========================= ícones (fonte Lucide) =========================
local LucideIcons
pcall(function()
    LucideIcons = loadstring(game:HttpGet("https://raw.githubusercontent.com/SiriusSoftwareLtd/Rayfield/main/icons.lua"))()
end)
local Aliases = { gear = "settings", folder = "folder", layers = "layers", image = "image" }
local function lucide(name)
    if not (LucideIcons and type(name) == "string") then return nil end
    local set = LucideIcons["48px"] or LucideIcons
    local r = set[Aliases[name] or name] or set[name]
    if type(r) ~= "table" then return nil end
    local id = r[1]
    return { Image = type(id) == "number" and ("rbxassetid://" .. id) or tostring(id),
        RectSize = Vector2.new(r[2][1], r[2][2]), RectOffset = Vector2.new(r[3][1], r[3][2]) }
end
Library.GetIcon = lucide

local function drawIcon(parent, name, size, pos, color)
    local lc = lucide(name)
    if lc then
        local img = new("ImageLabel", { BackgroundTransparency = 1, Image = lc.Image, ImageRectSize = lc.RectSize,
            ImageRectOffset = lc.RectOffset, ImageColor3 = color, Size = UDim2.fromOffset(size, size),
            AnchorPoint = Vector2.new(0, 0.5), Position = pos, Parent = parent })
        return img, function(c) tween(img, 0.15, { ImageColor3 = c }) end
    end
    if type(name) == "string" and (name:find("rbxasset") or tonumber(name)) then
        local img = new("ImageLabel", { BackgroundTransparency = 1, Image = tonumber(name) and ("rbxassetid://" .. name) or name,
            ImageColor3 = color, Size = UDim2.fromOffset(size, size), AnchorPoint = Vector2.new(0, 0.5), Position = pos, Parent = parent })
        return img, function(c) tween(img, 0.15, { ImageColor3 = c }) end
    end
    local box = new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromOffset(18, 18), AnchorPoint = Vector2.new(0, 0.5),
        Position = pos, Parent = parent })
    new("UIScale", { Scale = size / 18, Parent = box })
    local parts = {}
    local function P(kind, x, y, w, h, r, rot)
        local f = new("Frame", { BorderSizePixel = 0, Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(w, h),
            Rotation = rot or 0, BackgroundColor3 = color, BackgroundTransparency = kind == "s" and 1 or 0, Parent = box })
        if r then corner(f, r) end
        if kind == "s" then table.insert(parts, new("UIStroke", { Thickness = 1.6, Color = color, Parent = f }))
        else table.insert(parts, f) end
        return f
    end
    local function L(x1, y1, x2, y2, th)   -- linha entre dois pontos
        local dx, dy = x2 - x1, y2 - y1
        local len = math.sqrt(dx * dx + dy * dy)
        local f = new("Frame", { BorderSizePixel = 0, BackgroundColor3 = color, AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset((x1 + x2) / 2, (y1 + y2) / 2), Size = UDim2.fromOffset(len + (th or 1.8), th or 1.8),
            Rotation = math.deg(math.atan2(dy, dx)), Parent = box }); corner(f, 1)
        table.insert(parts, f); return f
    end
    if name == "crosshair" then
        P("s", 3, 3, 12, 12, 6); P("f", 7.75, 7.75, 2.5, 2.5, 2)
        P("f", 8.2, 0, 1.6, 4, 1); P("f", 8.2, 14, 1.6, 4, 1); P("f", 0, 8.2, 4, 1.6, 1); P("f", 14, 8.2, 4, 1.6, 1)
    elseif name == "mouse" then
        P("s", 4, 1.5, 10, 15, 5); P("f", 8.2, 4, 1.6, 4, 1); L(4.5, 8.5, 13.5, 8.5, 1.4)
    elseif name == "image" or name == "eye" then
        if name == "image" then
            P("s", 1.5, 2.5, 15, 13, 3); P("f", 4.5, 5.5, 3, 3, 2)
            L(3, 14, 7.5, 9.5); L(7.5, 9.5, 10, 12); L(10, 12, 12, 10); L(12, 10, 15, 13)
        else
            P("s", 1, 4.5, 16, 9, 5); P("f", 6, 6, 6, 6, 3)
        end
    elseif name == "user" then
        P("s", 5.5, 1.5, 7, 7, 4); P("s", 2.5, 11, 13, 7, 4)
    elseif name == "globe" then
        P("s", 1.5, 1.5, 15, 15, 8); P("s", 6, 1.5, 6, 15, 4)
        L(2, 9, 16, 9, 1.4); L(3.5, 5, 14.5, 5, 1.2); L(3.5, 13, 14.5, 13, 1.2)
    elseif name == "layers" then
        local d = P("s", 4.5, 1.5, 9, 9, 2, 45)
        L(2, 10.5, 9, 14); L(9, 14, 16, 10.5); L(2, 13.5, 9, 17); L(9, 17, 16, 13.5)
    elseif name == "gear" then
        P("s", 4, 4, 10, 10, 5); P("f", 7.5, 7.5, 3, 3, 2)
        for k = 0, 7 do
            local ang = math.rad(k * 45)
            L(9 + math.cos(ang) * 6, 9 + math.sin(ang) * 6, 9 + math.cos(ang) * 8.3, 9 + math.sin(ang) * 8.3, 2.4)
        end
    elseif name == "folder" then
        P("s", 1.5, 4, 15, 11.5, 2); P("f", 1.5, 2.5, 6, 3, 1.5)
    else
        P("s", 4, 4, 10, 10, 5)
    end
    return box, function(c)
        for _, p in ipairs(parts) do
            if p:IsA("UIStroke") then tween(p, 0.15, { Color = c }) else tween(p, 0.15, { BackgroundColor3 = c }) end
        end
    end
end

-- ========================= janela =========================
function Library:CreateWindow(cfg)
    cfg = cfg or {}
    if cfg.Accent then Theme.Accent = cfg.Accent end
    local W = { Tabs = {}, _entries = {}, ConfigName = "Unnamed" }

    local gui = new("ScreenGui", { Name = "BloxLose", ResetOnSpawn = false, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        DisplayOrder = 999 })
    local ok = pcall(function()
        if gethui then gui.Parent = gethui()
        else
            if syn and syn.protect_gui then syn.protect_gui(gui) end
            gui.Parent = game:GetService("CoreGui")
        end
    end)
    if not ok or not gui.Parent then gui.Parent = Players.LocalPlayer:WaitForChild("PlayerGui") end
    W.Gui = gui

    local SW = 200
    local main = new("Frame", { Name = "Main", Size = cfg.Size or UDim2.fromOffset(800, 620), AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5), BackgroundTransparency = 1, Parent = gui })
    corner(main, 12); stroke(main, Theme.Stroke, 1, 0.25)
    local mScale = new("UIScale", { Scale = 0.94, Parent = main })
    W.Main = main
    W.SettingsLayer = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Parent = gui })
    W.PopupLayer    = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Parent = gui })

    -- sidebar
    local sidebar = new("Frame", { Size = UDim2.new(0, SW + 14, 1, 0), BackgroundColor3 = Theme.Sidebar,
        BackgroundTransparency = Theme.SidebarTransparency, BorderSizePixel = 0, Parent = main })
    corner(sidebar, 12)
    local content = new("Frame", { Size = UDim2.new(1, -SW, 1, 0), Position = UDim2.fromOffset(SW, 0),
        BackgroundColor3 = Theme.Content, BorderSizePixel = 0, Parent = main })
    corner(content, 12)
    new("Frame", { Size = UDim2.new(0, 14, 1, 0), BackgroundColor3 = Theme.Content, BorderSizePixel = 0, Parent = content })
    new("Frame", { Size = UDim2.new(0, 1, 1, 0), BackgroundColor3 = Color3.fromRGB(18, 18, 20), BorderSizePixel = 0, Parent = content })

    -- logo
    local glow = new("Frame", { Size = UDim2.fromOffset(52, 52), Position = UDim2.fromOffset(14, 16),
        BackgroundColor3 = Theme.Accent, BackgroundTransparency = 0.82, Parent = sidebar }); corner(glow, 14)
    local logo = new("Frame", { Size = UDim2.fromOffset(44, 44), Position = UDim2.fromOffset(18, 20),
        BackgroundColor3 = Color3.fromRGB(56, 56, 61), Parent = sidebar }); corner(logo, 10)
    local lstroke = stroke(logo, Theme.Accent, 1.5, 0)
    text({ Text = cfg.Logo or "BL", Font = FONT_BOLD, TextSize = 17, Size = UDim2.fromScale(1, 1),
        TextXAlignment = Enum.TextXAlignment.Center, Parent = logo })
    text({ Text = cfg.Title or "Bloxlose", Font = FONT_BOLD, TextSize = 18, Position = UDim2.fromOffset(72, 22),
        Size = UDim2.fromOffset(124, 20), Parent = sidebar })
    text({ Text = cfg.Subtitle or "Roblox - Internal", TextSize = 11, TextColor3 = Theme.Dim, Position = UDim2.fromOffset(74, 43),
        Size = UDim2.fromOffset(124, 14), Parent = sidebar })
    TweenService:Create(glow, TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
        { BackgroundTransparency = 0.93 }):Play()
    TweenService:Create(lstroke, TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
        { Transparency = 0.45 }):Play()

    local tabList = new("ScrollingFrame", { Position = UDim2.fromOffset(0, 96), Size = UDim2.new(0, SW, 1, -106),
        BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 0, CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = sidebar })
    list(tabList, 2)
    new("UIPadding", { PaddingLeft = UDim.new(0, 14), PaddingRight = UDim.new(0, 12), PaddingTop = UDim.new(0, 4), Parent = tabList })
    local order = 0
    local function nextOrder() order = order + 1 return order end

    -- topo do conteúdo
    local top = new("Frame", { Size = UDim2.new(1, 0, 0, 60), BackgroundTransparency = 1, Parent = content })
    new("Frame", { Size = UDim2.new(1, 0, 0, 1), Position = UDim2.new(0, 0, 1, -1), BackgroundColor3 = Theme.Divider,
        BorderSizePixel = 0, Parent = top })
    local pages = new("Frame", { Size = UDim2.new(1, 0, 1, -60), Position = UDim2.fromOffset(0, 60),
        BackgroundTransparency = 1, ClipsDescendants = true, Parent = content })

    -- ===== popups =====
    function W:OpenPopup(frame, anchor, close)
        if W._popup then W:ClosePopup() end
        W._popup = { Frame = frame, Anchor = anchor, Close = close }
    end
    function W:ClosePopup()
        local p = W._popup; W._popup = nil
        if p then p.Close() end
    end
    UIS.InputBegan:Connect(function(i)
        if i.UserInputType ~= MB1 and i.UserInputType ~= TOUCH then return end
        local pos = Vector2.new(i.Position.X, i.Position.Y)
        local p = W._popup
        local inPopup = p and (inside(p.Frame, pos) or inside(p.Anchor, pos))
        if p and not inPopup then W:ClosePopup() end
        local s = W._settings
        if s and not (inside(s.Frame, pos) or inside(s.Anchor, pos) or inPopup) then s:Close() end
    end)

    -- ===== dragging =====
    local function draggable(handle)
        local dragging, start, startPos
        handle.InputBegan:Connect(function(i)
            if i.UserInputType == MB1 or i.UserInputType == TOUCH then
                dragging, start, startPos = true, i.Position, main.Position
                W:ClosePopup(); if W._settings then W._settings:Close() end
            end
        end)
        UIS.InputChanged:Connect(function(i)
            if dragging and (i.UserInputType == MOVE or i.UserInputType == TOUCH) then
                local d = i.Position - start
                main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
            end
        end)
        UIS.InputEnded:Connect(function(i)
            if i.UserInputType == MB1 or i.UserInputType == TOUCH then dragging = false end
        end)
    end
    draggable(top)
    draggable(new("Frame", { Size = UDim2.new(0, SW, 0, 90), BackgroundTransparency = 1, Parent = sidebar }))

    -- ========================= elementos =========================
    local function makeSwitch(parent, pos, onChange)
        local sw = new("TextButton", { Text = "", AutoButtonColor = false, AnchorPoint = Vector2.new(1, 0.5), Position = pos,
            Size = UDim2.fromOffset(34, 20), BackgroundColor3 = Theme.ToggleOff, Parent = parent }); corner(sw, 10)
        local knob = new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0),
            Size = UDim2.fromOffset(14, 14), BackgroundColor3 = Theme.KnobOff, Parent = sw }); corner(knob, 7)
        local value = false
        local function set(v, silent)
            value = not not v
            tween(sw, 0.22, { BackgroundColor3 = value and Theme.Accent or Theme.ToggleOff })
            tween(knob, 0.22, { Position = value and UDim2.new(1, -17, 0.5, 0) or UDim2.new(0, 3, 0.5, 0),
                BackgroundColor3 = value and Theme.KnobOn or Theme.KnobOff }, Enum.EasingStyle.Back)
            if not silent then onChange(value) end
        end
        sw.MouseButton1Click:Connect(function() set(not value) end)
        sw.MouseEnter:Connect(function() tween(knob, 0.12, { Size = UDim2.fromOffset(15, 15) }) end)
        sw.MouseLeave:Connect(function() tween(knob, 0.12, { Size = UDim2.fromOffset(14, 14) }) end)
        return set, sw
    end

    -- COLOR PICKER reutilizável (quadrado S/V + barra de matiz + hex).
    -- `swatch` é o quadrado clicável (âncora do popup). onChange(cor) só dispara em mudanças feitas pelo usuário.
    local function attachColorPicker(swatch, initial, onChange)
        local obj = { Value = initial }
        local h, s, v = initial:ToHSV()
        local PW, PH = 196, 186
        local pop = new("Frame", { Visible = false, Size = UDim2.fromOffset(PW, 0), ClipsDescendants = true,
            BackgroundColor3 = Theme.Group, Parent = W.PopupLayer }); corner(pop, 8); stroke(pop)
        local sv = new("Frame", { Position = UDim2.fromOffset(10, 10), Size = UDim2.fromOffset(150, 130),
            BackgroundColor3 = Color3.fromHSV(h, 1, 1), BorderSizePixel = 0, Parent = pop }); corner(sv, 5)
        local wo = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = sv })
        corner(wo, 5); new("UIGradient", { Transparency = NumberSequence.new(0, 1), Parent = wo })
        local bo = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0, Parent = sv })
        corner(bo, 5); new("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0), Parent = bo })
        local cur = new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(10, 10),
            BackgroundTransparency = 1, Parent = sv }); corner(cur, 5); stroke(cur, Color3.new(1, 1, 1), 1.5)
        local hue = new("Frame", { Position = UDim2.fromOffset(170, 10), Size = UDim2.fromOffset(16, 130),
            BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = pop }); corner(hue, 5)
        local kps = {}
        for i = 0, 6 do table.insert(kps, ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(i / 6, 1, 1))) end
        new("UIGradient", { Rotation = 90, Color = ColorSequence.new(kps), Parent = hue })
        local hcur = new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.new(1, 4, 0, 4),
            BackgroundColor3 = Color3.new(1, 1, 1), Parent = hue }); corner(hcur, 2); stroke(hcur, Color3.fromRGB(20, 20, 20), 1)
        local hex = new("TextBox", { Position = UDim2.fromOffset(10, 150), Size = UDim2.fromOffset(176, 26),
            BackgroundColor3 = Theme.Field, Font = FONT_MED, TextSize = 12, TextColor3 = Theme.Text, ClearTextOnFocus = false,
            Text = "", Parent = pop }); corner(hex, 5); stroke(hex)

        local function update(silent)
            local c = Color3.fromHSV(h, s, v)
            obj.Value = c
            swatch.BackgroundColor3 = c
            sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
            cur.Position = UDim2.fromScale(s, 1 - v)
            hcur.Position = UDim2.new(0.5, 0, h, 0)
            hex.Text = "#" .. c:ToHex():upper()
            if not silent and onChange then onChange(c) end
        end
        function obj:Set(c, silent) h, s, v = c:ToHSV(); update(silent) end
        onDrag(sv, function(p)
            s = math.clamp((p.X - sv.AbsolutePosition.X) / sv.AbsoluteSize.X, 0, 1)
            v = 1 - math.clamp((p.Y - sv.AbsolutePosition.Y) / sv.AbsoluteSize.Y, 0, 1)
            update()
        end)
        onDrag(hue, function(p)
            h = math.clamp((p.Y - hue.AbsolutePosition.Y) / hue.AbsoluteSize.Y, 0, 0.999)
            update()
        end)
        hex.FocusLost:Connect(function()
            local ok2, c = pcall(Color3.fromHex, (hex.Text:gsub("#", "")))
            if ok2 and c then obj:Set(c) else update(true) end
        end)
        swatch.MouseEnter:Connect(function() tween(swatch, 0.12, { Size = UDim2.fromOffset(Layout.Swatch + 2, Layout.Swatch + 2) }) end)
        swatch.MouseLeave:Connect(function() tween(swatch, 0.12, { Size = UDim2.fromOffset(Layout.Swatch, Layout.Swatch) }) end)
        swatch.MouseButton1Click:Connect(function()
            if W._popup and W._popup.Frame == pop then W:ClosePopup() return end
            local ap, as = swatch.AbsolutePosition, swatch.AbsoluteSize
            pop.Position = UDim2.fromOffset(ap.X + as.X - PW, ap.Y + as.Y + 6)
            pop.Size = UDim2.fromOffset(PW, 0); pop.Visible = true
            tween(pop, 0.25, { Size = UDim2.fromOffset(PW, PH) })
            W:OpenPopup(pop, swatch, function()
                tween(pop, 0.14, { Size = UDim2.fromOffset(PW, 0) })
                task.delay(0.14, function() if not (W._popup and W._popup.Frame == pop) then pop.Visible = false end end)
            end)
        end)
        update(true)
        return obj
    end

    local buildElements

    local function createSettings(r, title)
        local dots = new("TextButton", { Text = "···", Font = FONT_BOLD, TextSize = 14, TextColor3 = Theme.Dim,
            BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -58, 0.5, 0),
            Size = UDim2.fromOffset(22, 20), Parent = r })
        dots.MouseEnter:Connect(function() tween(dots, 0.12, { TextColor3 = lighten(Theme.Accent, 0.4) }) end)
        dots.MouseLeave:Connect(function() if not dots:GetAttribute("open") then tween(dots, 0.12, { TextColor3 = Theme.Dim }) end end)

        local win = new("Frame", { Size = UDim2.fromOffset(260, 0), AutomaticSize = Enum.AutomaticSize.Y,
            BackgroundColor3 = Theme.Group, Visible = false, Parent = W.SettingsLayer })
        corner(win, 9); stroke(win)
        local sc = new("UIScale", { Scale = 0.92, Parent = win })
        list(win, 0)
        local head = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundTransparency = 1, LayoutOrder = 1, Parent = win })
        text({ Text = title, Font = FONT_MED, TextSize = 13, TextColor3 = Theme.SubText, Position = UDim2.fromOffset(16, 0),
            Size = UDim2.new(1, -40, 1, 0), Parent = head })
        local x = new("TextButton", { Text = "×", Font = FONT_MED, TextSize = 18, TextColor3 = Theme.Dim, BackgroundTransparency = 1,
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(20, 20), Parent = head })
        new("Frame", { Size = UDim2.new(1, 0, 0, 1), Position = UDim2.new(0, 0, 1, -1), BackgroundColor3 = Theme.Divider,
            BorderSizePixel = 0, Parent = head })
        local inner = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
            BackgroundTransparency = 1, LayoutOrder = 2, Parent = win })
        list(inner, 0)
        new("Frame", { Size = UDim2.new(1, 0, 0, 4), BackgroundTransparency = 1, LayoutOrder = 3, Parent = win })

        local S = { _count = 0, Frame = win, Anchor = dots }
        buildElements(S, inner, nil)
        local function place()
            local mp, ms = main.AbsolutePosition, main.AbsoluteSize
            local vh = workspace.CurrentCamera.ViewportSize.Y
            local y = math.clamp(r.AbsolutePosition.Y - 8, 4, math.max(4, vh - win.AbsoluteSize.Y - 60))
            win.Position = UDim2.fromOffset(mp.X + ms.X + 12, y)
        end
        function S:Open()
            if W._settings and W._settings ~= S then W._settings:Close() end
            W._settings = S; S.IsOpen = true
            dots:SetAttribute("open", true); tween(dots, 0.12, { TextColor3 = Theme.Accent })
            win.Visible = true; place()
            local target = win.Position
            win.Position = target - UDim2.fromOffset(10, 0); sc.Scale = 0.92
            tween(sc, 0.25, { Scale = 1 }); tween(win, 0.25, { Position = target })
        end
        function S:Close()
            S.IsOpen = false
            if W._settings == S then W._settings = nil end
            if W._popup then W:ClosePopup() end
            dots:SetAttribute("open", nil); tween(dots, 0.12, { TextColor3 = Theme.Dim })
            tween(sc, 0.12, { Scale = 0.92 })
            task.delay(0.12, function() if not S.IsOpen then win.Visible = false end end)
        end
        dots.MouseButton1Click:Connect(function() if S.IsOpen then S:Close() else S:Open() end end)
        x.MouseButton1Click:Connect(function() S:Close() end)
        return S
    end

    function buildElements(api, holder, page)
        api._count = api._count or 0
        local function row(h, name)
            local r = new("Frame", { Size = UDim2.new(1, 0, 0, h or 38), BackgroundTransparency = 1,
                LayoutOrder = api._count + 1, Parent = holder })
            if api._count > 0 then
                new("Frame", { Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = Theme.Divider, BorderSizePixel = 0, Parent = r })
            end
            api._count = api._count + 1
            local lbl
            if name then
                lbl = text({ Text = name, TextSize = 13, Font = FONT_MED, TextColor3 = Theme.Text, Position = UDim2.fromOffset(Layout.RowX, 0),
                    Size = UDim2.new(1, -(Layout.RowX * 2), 1, 0), TextTruncate = Enum.TextTruncate.AtEnd, Parent = r })
            end
            if page then table.insert(page.Rows, { Frame = r, Name = (name or ""):lower(), Group = api }) end
            return r, lbl
        end
        -- reserva `px` pixels à direita: o texto da linha nunca encosta nos controles (corta com "...")
        local function reserve(lbl, px)
            if lbl then lbl.Size = UDim2.new(1, -(Layout.RowX + px + Layout.Gap), 1, 0) end
        end
        local function reg(o, obj) if o.Flag then Library.Flags[o.Flag] = obj end end

        function api:AddToggle(o)
            local r, lbl = row(38, o.Name)
            local obj = { Type = "Toggle", Value = false, Row = r }
            local set = makeSwitch(r, UDim2.new(1, -Layout.RightX, 0, 19), function(v)
                obj.Value = v
                if o.Callback then task.spawn(o.Callback, v) end
            end)
            reserve(lbl, Layout.RightX + 34)
            function obj:Set(v, silent)
                obj.Value = not not v; set(v, true)
                if not silent and o.Callback then task.spawn(o.Callback, obj.Value) end
            end
            function obj:AddSettings(title)
                reserve(lbl, Layout.RightX + 34 + 40)     -- espaço extra para o "..."
                return createSettings(r, title or (o.Name .. " Settings"))
            end
            obj:Set(o.Default, true)
            reg(o, obj)
            return obj
        end

        function api:AddSlider(o)
            local r, lbl = row(38, o.Name)
            local min, max, dec, suf = o.Min or 0, o.Max or 100, o.Decimals or 1, o.Suffix or ""
            local box = new("TextBox", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
                Size = UDim2.fromOffset(Layout.ValueW, 16), BackgroundColor3 = Color3.fromRGB(40, 40, 44), Font = FONT, TextSize = 10,
                TextColor3 = Theme.SubText, ClearTextOnFocus = false, Text = "", Parent = r }); corner(box, 3)
            local hit = new("TextButton", { Text = "", AutoButtonColor = false, BackgroundTransparency = 1,
                AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 100, 0.5, 0), Size = UDim2.fromOffset(100, 16), Parent = r })
            local track = new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5),
                Size = UDim2.new(1, 0, 0, 4), BackgroundColor3 = Color3.fromRGB(58, 58, 63), BorderSizePixel = 0, Parent = hit })
            corner(track, 2)
            local fill = new("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = Theme.Accent, BorderSizePixel = 0, Parent = track })
            corner(fill, 2)
            local knob = new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5),
                Size = UDim2.fromOffset(11, 11), BackgroundColor3 = Theme.KnobOn, Parent = track }); corner(knob, 6)

            -- a trilha começa DEPOIS do texto (largura real medida) e termina antes da caixa de valor
            local natural = textWidth(o.Name or "", 13, FONT_MED)
            local function layout()
                local rw = r.AbsoluteSize.X
                if rw <= 0 then return end
                local rightEdge = rw - 10 - Layout.ValueW - Layout.Gap
                local left = math.max(math.min(Layout.RowX + natural + Layout.Gap, rw * 0.52), 70)
                hit.Position = UDim2.new(0, left, 0.5, 0)
                hit.Size = UDim2.fromOffset(math.max(48, rightEdge - left), 16)
                if lbl then lbl.Size = UDim2.new(0, math.max(20, left - Layout.RowX - 6), 1, 0) end
            end
            r:GetPropertyChangedSignal("AbsoluteSize"):Connect(layout)
            task.defer(layout)

            local obj = { Type = "Slider", Value = min, Row = r }
            local function fmt(v) return string.format("%." .. dec .. "f", v) .. suf end
            function obj:Set(v, silent)
                v = math.clamp(tonumber(v) or min, min, max)
                local m = 10 ^ dec; v = math.floor(v * m + 0.5) / m
                obj.Value = v
                local a = (max > min) and (v - min) / (max - min) or 0
                tween(fill, 0.08, { Size = UDim2.fromScale(a, 1) }); tween(knob, 0.08, { Position = UDim2.fromScale(a, 0.5) })
                box.Text = fmt(v)
                if not silent and o.Callback then task.spawn(o.Callback, v) end
            end
            onDrag(hit, function(p)
                local a = math.clamp((p.X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
                obj:Set(min + (max - min) * a)
            end, function() tween(knob, 0.12, { Size = UDim2.fromOffset(14, 14) }) end,
               function() tween(knob, 0.12, { Size = UDim2.fromOffset(11, 11) }) end)
            box.FocusLost:Connect(function()
                local s = box.Text:gsub("[^%d%.%-]", "")
                obj:Set(tonumber(s) or obj.Value)
            end)
            obj:Set(o.Default or min, true)
            reg(o, obj)
            return obj
        end

        function api:AddDropdown(o)
            local r, lbl = row(38, o.Name)
            local multi = o.Multi
            local fieldW = o.Width or Layout.FieldW
            local btn = new("TextButton", { Text = "", AutoButtonColor = false, AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -14, 0.5, 0), Size = UDim2.fromOffset(fieldW, 22),
                BackgroundColor3 = Theme.Field, Parent = r }); corner(btn, 5)
            local bs = stroke(btn, Theme.Stroke)
            local vl = text({ Text = "", TextSize = 12, Font = FONT_MED, Position = UDim2.fromOffset(10, 0),
                Size = UDim2.new(1, -32, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd, Parent = btn })
            local chev = chevron(btn, UDim2.new(1, -13, 0.5, 0))
            reserve(lbl, 14 + fieldW)
            btn.MouseEnter:Connect(function() tween(bs, 0.12, { Color = Color3.fromRGB(75, 75, 82) }) end)
            btn.MouseLeave:Connect(function()
                if not (W._popup and W._popup.Anchor == btn) then tween(bs, 0.12, { Color = Theme.Stroke }) end
            end)

            local lst = new("Frame", { Visible = false, BackgroundColor3 = Theme.Field, Size = UDim2.fromOffset(0, 0),
                ClipsDescendants = true, Parent = W.PopupLayer }); corner(lst, 6); stroke(lst)
            local inner = new("ScrollingFrame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
                ScrollBarThickness = 2, ScrollBarImageColor3 = Theme.Stroke, CanvasSize = UDim2.new(),
                AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = lst })
            list(inner, 2)
            new("UIPadding", { PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4), PaddingLeft = UDim.new(0, 4),
                PaddingRight = UDim.new(0, 4), Parent = inner })

            local obj = { Type = "Dropdown", Multi = multi, Options = o.Options or {}, Value = multi and {} or nil, Row = r }
            local items = {}
            local function isSel(v) if multi then return table.find(obj.Value, v) ~= nil end return obj.Value == v end
            local function display()
                if multi then vl.Text = #obj.Value > 0 and table.concat(obj.Value, ", ") or "None"
                else vl.Text = obj.Value ~= nil and tostring(obj.Value) or "None" end
            end
            local function refreshItems()
                for v, it in pairs(items) do
                    local s = isSel(v)
                    tween(it, 0.12, { BackgroundTransparency = s and 0 or 1, TextColor3 = s and Theme.Text or Theme.Dim })
                end
            end
            function obj:Refresh(opts)
                for _, it in pairs(items) do it:Destroy() end
                items = {}; obj.Options = opts or obj.Options
                for i, v in ipairs(obj.Options) do
                    local it = new("TextButton", { Text = tostring(v), Font = FONT_MED, TextSize = 12, AutoButtonColor = false,
                        TextXAlignment = Enum.TextXAlignment.Left, BackgroundColor3 = Color3.fromRGB(42, 42, 46),
                        BackgroundTransparency = 1, TextColor3 = Theme.Dim, Size = UDim2.new(1, 0, 0, 24), LayoutOrder = i, Parent = inner })
                    corner(it, 4); new("UIPadding", { PaddingLeft = UDim.new(0, 8), Parent = it })
                    it.MouseEnter:Connect(function() if not isSel(v) then tween(it, 0.1, { TextColor3 = Theme.SubText, BackgroundTransparency = 0.6 }) end end)
                    it.MouseLeave:Connect(function() if not isSel(v) then tween(it, 0.1, { TextColor3 = Theme.Dim, BackgroundTransparency = 1 }) end end)
                    it.MouseButton1Click:Connect(function()
                        if multi then
                            local t = table.clone(obj.Value)
                            local idx = table.find(t, v)
                            if idx then table.remove(t, idx) else table.insert(t, v) end
                            obj:Set(t)
                        else
                            obj:Set(v); W:ClosePopup()
                        end
                    end)
                    items[v] = it
                end
                refreshItems()
            end
            function obj:Set(v, silent)
                if multi then
                    local t = {}
                    for _, x in ipairs(type(v) == "table" and v or { v }) do
                        if table.find(obj.Options, x) and not table.find(t, x) then table.insert(t, x) end
                    end
                    obj.Value = t
                else
                    obj.Value = v
                end
                display(); refreshItems()
                if not silent and o.Callback then task.spawn(o.Callback, obj.Value) end
            end
            local function open()
                local ap, as = btn.AbsolutePosition, btn.AbsoluteSize
                local h = math.min(#obj.Options, 6) * 26 + 6
                lst.Position = UDim2.fromOffset(ap.X, ap.Y + as.Y + 4)
                lst.Size = UDim2.fromOffset(as.X, 0); lst.Visible = true
                tween(lst, 0.22, { Size = UDim2.fromOffset(as.X, h) }); tween(chev, 0.22, { Rotation = 180 })
                tween(bs, 0.15, { Color = Theme.Accent })
                W:OpenPopup(lst, btn, function()
                    tween(chev, 0.2, { Rotation = 0 }); tween(bs, 0.15, { Color = Theme.Stroke })
                    tween(lst, 0.14, { Size = UDim2.fromOffset(as.X, 0) })
                    task.delay(0.14, function() if not (W._popup and W._popup.Frame == lst) then lst.Visible = false end end)
                end)
            end
            btn.MouseButton1Click:Connect(function()
                if W._popup and W._popup.Frame == lst then W:ClosePopup() else open() end
            end)

            -- COLOR PICKER na frente do dropdown (à esquerda da caixa), para Unique e Multi
            function obj:AddColor(co)
                if obj.Color then return obj.Color end
                co = type(co) == "table" and co or { Default = co }
                local c0 = co.Default or Color3.fromRGB(255, 120, 120)
                local sw = new("TextButton", { Text = "", AutoButtonColor = false, AnchorPoint = Vector2.new(1, 0.5),
                    Position = UDim2.new(1, -(14 + fieldW + Layout.SwatchGap), 0.5, 0),
                    Size = UDim2.fromOffset(Layout.Swatch, Layout.Swatch), BackgroundColor3 = c0, Parent = r }); corner(sw, 5)
                reserve(lbl, 14 + fieldW + Layout.SwatchGap + Layout.Swatch)
                local cobj = { Type = "ColorPicker", Value = c0, Row = r }
                local picker = attachColorPicker(sw, c0, function(c)
                    cobj.Value = c
                    if co.Callback then task.spawn(co.Callback, c) end
                end)
                function cobj:Set(c, silent)
                    picker:Set(c, true); cobj.Value = c
                    if not silent and co.Callback then task.spawn(co.Callback, c) end
                end
                if co.Flag then Library.Flags[co.Flag] = cobj end
                obj.Color = cobj
                return cobj
            end
            if o.Color ~= nil then obj:AddColor(o.Color) end

            obj:Refresh()
            obj:Set(o.Default ~= nil and o.Default or (not multi and obj.Options[1]) or {}, true)
            reg(o, obj)
            return obj
        end

        function api:AddColorPicker(o)
            local r, lbl = row(38, o.Name)
            local obj = { Type = "ColorPicker", Value = o.Default or Color3.fromRGB(255, 120, 120), Enabled = nil, Row = r }
            if o.Toggle then
                local set = makeSwitch(r, UDim2.new(1, -Layout.RightX, 0, 19), function(val)
                    obj.Enabled = val
                    if o.ToggleCallback then task.spawn(o.ToggleCallback, val) end
                end)
                function obj:SetEnabled(val, silent)
                    obj.Enabled = not not val; set(val, true)
                    if not silent and o.ToggleCallback then task.spawn(o.ToggleCallback, obj.Enabled) end
                end
                obj:SetEnabled(o.ToggleDefault, true)
            end
            local swX = o.Toggle and (Layout.RightX + 34 + Layout.SwatchGap) or Layout.RightX
            local swatch = new("TextButton", { Text = "", AutoButtonColor = false, AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -swX, 0.5, 0), Size = UDim2.fromOffset(Layout.Swatch, Layout.Swatch),
                BackgroundColor3 = obj.Value, Parent = r }); corner(swatch, 5)
            reserve(lbl, swX + Layout.Swatch)
            local picker = attachColorPicker(swatch, obj.Value, function(c)
                obj.Value = c
                if o.Callback then task.spawn(o.Callback, c) end
            end)
            function obj:Set(c, silent)
                picker:Set(c, true); obj.Value = c
                if not silent and o.Callback then task.spawn(o.Callback, c) end
            end
            reg(o, obj)
            return obj
        end

        function api:AddButton(o)
            local r = row(38)
            local b = new("TextButton", { Text = o.Name, Font = FONT_MED, TextSize = 13, TextColor3 = Theme.Text, AutoButtonColor = false,
                BackgroundColor3 = Theme.Field, Position = UDim2.fromOffset(12, 6), Size = UDim2.new(1, -24, 1, -12), Parent = r })
            corner(b, 6); local st = stroke(b)
            if page then page.Rows[#page.Rows].Name = o.Name:lower() end
            b.MouseEnter:Connect(function() tween(st, 0.12, { Color = Theme.Accent }) end)
            b.MouseLeave:Connect(function() tween(st, 0.12, { Color = Theme.Stroke }) end)
            b.MouseButton1Click:Connect(function()
                tween(b, 0.08, { BackgroundColor3 = Theme.Accent }).Completed:Connect(function()
                    tween(b, 0.25, { BackgroundColor3 = Theme.Field })
                end)
                if o.Callback then task.spawn(o.Callback) end
            end)
            return b
        end

        function api:AddLabel(t)
            local r, l = row(32, t)
            l.TextColor3 = Theme.SubText
            return { Set = function(_, nt) l.Text = nt end }
        end
    end

    -- ========================= tabs / páginas =========================
    local function filterPage(T, q)
        if not T or not T.Rows then return end
        q = (q or ""):lower()
        local any = {}
        for _, rw in ipairs(T.Rows) do
            local vis = q == "" or rw.Name:find(q, 1, true) ~= nil
            rw.Frame.Visible = vis
            if vis then any[rw.Group] = true end
        end
        for _, G in ipairs(T.Groups) do G.Frame.Visible = q == "" or any[G] == true end
    end

    local function makePage(T)
        local page = new("ScrollingFrame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
            ScrollBarThickness = 2, ScrollBarImageColor3 = Theme.Stroke, CanvasSize = UDim2.new(),
            AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false, Parent = pages })
        page.ScrollingDirection = Enum.ScrollingDirection.Y
        -- colunas com largura calculada em pixels: nunca encostam na borda nem uma na outra
        local PADX, PADT, GAP = 22, 20, 16
        local wrap = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
            BackgroundTransparency = 1, Parent = page })
        new("UIPadding", { PaddingTop = UDim.new(0, PADT), PaddingBottom = UDim.new(0, 24), Parent = wrap })
        local cols = {}
        for i = 1, 2 do
            local c = new("Frame", { AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1,
                ClipsDescendants = false, Parent = wrap })
            list(c, Layout.GroupGap); cols[i] = c
        end
        local function layoutCols()
            local w = page.AbsoluteSize.X
            if w <= 0 then w = (main.AbsoluteSize.X > 0 and main.AbsoluteSize.X or 800) - SW end
            local cw = math.floor((w - PADX * 2 - GAP) / 2)
            cols[1].Size = UDim2.fromOffset(cw, 0); cols[1].Position = UDim2.fromOffset(PADX, 0)
            cols[2].Size = UDim2.fromOffset(cw, 0); cols[2].Position = UDim2.fromOffset(PADX + cw + GAP, 0)
        end
        layoutCols()
        page:GetPropertyChangedSignal("AbsoluteSize"):Connect(layoutCols)
        T.Page, T.Rows, T.Groups = page, {}, {}
        function T:AddGroup(go)
            go = type(go) == "string" and { Name = go } or go
            local col = (go.Side == "Right" or go.Side == 2) and cols[2] or cols[1]
            local g = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1,
                LayoutOrder = #T.Groups + 1, Parent = col })
            list(g, Layout.TitleGap)
            text({ Text = go.Name, TextSize = 14, Font = FONT_MED, TextColor3 = Theme.SubText, Position = UDim2.fromOffset(4, 0),
                Size = UDim2.new(1, -4, 0, 16), LayoutOrder = 1, Parent = g })
            local box = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
                BackgroundColor3 = Theme.Group, LayoutOrder = 2, Parent = g }); corner(box, 9); stroke(box)
            list(box, 0)
            new("UIPadding", { PaddingTop = UDim.new(0, 2), PaddingBottom = UDim.new(0, 2), Parent = box })
            local G = { Frame = g, Box = box, _count = 0 }
            table.insert(T.Groups, G)
            buildElements(G, box, T)
            return G
        end
    end

    local function tabButton(parent, name, ic, indent)
        local b = new("TextButton", { Text = "", AutoButtonColor = false, Size = UDim2.new(1, 0, 0, indent > 0 and 30 or 34),
            BackgroundColor3 = Theme.Selected, BackgroundTransparency = 1, LayoutOrder = nextOrder(), Parent = parent })
        corner(b, 7)
        local _, setI = drawIcon(b, ic, indent > 0 and 16 or 18, UDim2.new(0, 12 + indent, 0.5, 0), Theme.SubText)
        local l = text({ Text = name, Font = FONT_MED, TextSize = 14, TextColor3 = Theme.TabText,
            Position = UDim2.new(0, 44 + indent, 0, 0), Size = UDim2.new(1, -(48 + indent), 1, 0),
            TextTruncate = Enum.TextTruncate.AtEnd, Parent = b })
        return b, setI, l
    end

    function W:Refresh()
        for _, e in ipairs(W._entries) do
            local act, par = e.Active(), e.Parent and e.Parent()
            tween(e.Button, 0.2, { BackgroundTransparency = act and 0.35 or 1 })
            e.SetIcon(act and Theme.Accent or (par and lighten(Theme.Accent, 0.25)) or Theme.SubText)
            tween(e.Label, 0.2, { TextColor3 = (act or par) and Color3.new(1, 1, 1) or Theme.TabText })
        end
    end

    local function bindEntry(b, setI, l, isActive, isParent)
        local e = { Button = b, SetIcon = setI, Label = l, Active = isActive, Parent = isParent }
        table.insert(W._entries, e)
        local function busy() return isActive() or (isParent and isParent()) end
        b.MouseEnter:Connect(function()
            if not busy() then
                setI(lighten(Theme.Accent, 0.45))   -- cor do selected, mais clara
                tween(b, 0.15, { BackgroundTransparency = 0.8 })
            end
        end)
        b.MouseLeave:Connect(function()
            if not busy() then setI(Theme.SubText); tween(b, 0.15, { BackgroundTransparency = 1 }) end
        end)
    end

    function W:Select(T)
        if W.Current == T then return end
        W:ClosePopup(); if W._settings then W._settings:Close() end
        local old = W.Current
        if old then filterPage(old, ""); old.Page.Visible = false end
        W.Current = T
        T.Page.Visible = true
        T.Page.Position = UDim2.fromOffset(0, 12)
        tween(T.Page, 0.3, { Position = UDim2.fromOffset(0, 0) })
        filterPage(T, W.SearchText or "")
        W:Refresh()
    end

    function W:AddSection(name)
        local f = new("Frame", { Size = UDim2.new(1, 0, 0, #W.Tabs == 0 and 30 or 42), BackgroundTransparency = 1,
            LayoutOrder = nextOrder(), Parent = tabList })
        text({ Text = string.upper(name), TextSize = 14, TextColor3 = Theme.SubText, AnchorPoint = Vector2.new(0, 1),
            Position = UDim2.new(0, 2, 1, -6), Size = UDim2.new(1, 0, 0, 16), Parent = f })
    end

    function W:AddTab(o)
        o = type(o) == "string" and { Name = o } or o
        local T = { Name = o.Name, Sub = {} }
        table.insert(W.Tabs, T)
        local b, setI, l = tabButton(tabList, o.Name, o.Icon, 0)
        if o.Multi then
            local holder = new("Frame", { Size = UDim2.new(1, 0, 0, 0), BackgroundTransparency = 1, ClipsDescendants = true,
                LayoutOrder = nextOrder(), Parent = tabList })
            new("UIPadding", { PaddingTop = UDim.new(0, 2), Parent = holder })
            list(holder, 2)
            local chev = chevron(b, UDim2.new(1, -14, 0.5, 0), Theme.Dim)
            chev.Rotation = 90
            T.Open = false
            function T:SetOpen(v)
                T.Open = v
                tween(holder, 0.28, { Size = UDim2.new(1, 0, 0, v and (#T.Sub * 32 + 2) or 0) })
                tween(chev, 0.28, { Rotation = v and 180 or 90 })
            end
            function T:AddSubTab(so)
                so = type(so) == "string" and { Name = so } or so
                local st = { Name = so.Name, Parent = T }
                local sb, ssetI, sl = tabButton(holder, so.Name, so.Icon or "user", 16)
                makePage(st)
                bindEntry(sb, ssetI, sl, function() return W.Current == st end)
                sb.MouseButton1Click:Connect(function() W:Select(st) end)
                table.insert(T.Sub, st)
                if not W.Current then W:Select(st) end
                if T.Open then T:SetOpen(true) end
                return st
            end
            bindEntry(b, setI, l, function() return false end, function() return W.Current and W.Current.Parent == T end)
            b.MouseButton1Click:Connect(function()
                T:SetOpen(not T.Open)
                if T.Open and T.Sub[1] and not (W.Current and W.Current.Parent == T) then W:Select(T.Sub[1]) end
            end)
        else
            makePage(T)
            bindEntry(b, setI, l, function() return W.Current == T end)
            b.MouseButton1Click:Connect(function() W:Select(T) end)
            if not W.Current then W:Select(T) end
        end
        return T
    end

    -- ========================= busca (lupa) =========================
    local searchBtn = new("TextButton", { Text = "", BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -20, 0, 30), Size = UDim2.fromOffset(26, 26), Parent = top })
    local ring = new("Frame", { Position = UDim2.fromOffset(3, 3), Size = UDim2.fromOffset(14, 14), BackgroundTransparency = 1, Parent = searchBtn })
    corner(ring, 7); local ringS = new("UIStroke", { Thickness = 2.2, Color = Theme.Text, Parent = ring })
    local handle = new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromOffset(19.5, 19.5),
        Size = UDim2.fromOffset(8, 2.6), Rotation = 45, BackgroundColor3 = Theme.Text, BorderSizePixel = 0, Parent = searchBtn })
    corner(handle, 1)
    searchBtn.MouseEnter:Connect(function() local c = lighten(Theme.Accent, 0.45); tween(ringS, 0.15, { Color = c }); tween(handle, 0.15, { BackgroundColor3 = c }) end)
    searchBtn.MouseLeave:Connect(function() if not W.SearchOpen then tween(ringS, 0.15, { Color = Theme.Text }); tween(handle, 0.15, { BackgroundColor3 = Theme.Text }) end end)

    local sbox = new("Frame", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -54, 0, 30), Size = UDim2.fromOffset(0, 30),
        BackgroundColor3 = Theme.Field, BackgroundTransparency = 1, ClipsDescendants = true, Visible = false, Parent = top })
    corner(sbox, 7); local sbs = stroke(sbox, Theme.Stroke, 1, 1)
    local input = new("TextBox", { Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -24, 1, 0), BackgroundTransparency = 1,
        Font = FONT, TextSize = 13, TextColor3 = Theme.Text, PlaceholderText = "Search function...",
        PlaceholderColor3 = Theme.Dim, Text = "", ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left,
        TextTransparency = 1, Parent = sbox })
    input:GetPropertyChangedSignal("Text"):Connect(function()
        W.SearchText = input.Text; filterPage(W.Current, input.Text)
    end)
    searchBtn.MouseButton1Click:Connect(function()
        W.SearchOpen = not W.SearchOpen
        if W.SearchOpen then
            sbox.Visible = true
            tween(sbox, 0.35, { Size = UDim2.fromOffset(230, 30), BackgroundTransparency = 0 }, Enum.EasingStyle.Back)
            tween(sbs, 0.3, { Transparency = 0 }); tween(input, 0.3, { TextTransparency = 0 })
            local c = Theme.Accent; tween(ringS, 0.15, { Color = c }); tween(handle, 0.15, { BackgroundColor3 = c })
            task.delay(0.1, function() input:CaptureFocus() end)
        else
            input.Text = ""
            tween(sbox, 0.25, { Size = UDim2.fromOffset(0, 30), BackgroundTransparency = 1 })
            tween(sbs, 0.2, { Transparency = 1 }); tween(input, 0.15, { TextTransparency = 1 })
            tween(ringS, 0.15, { Color = Theme.Text }); tween(handle, 0.15, { BackgroundColor3 = Theme.Text })
            task.delay(0.25, function() if not W.SearchOpen then sbox.Visible = false end end)
        end
    end)

    -- ========================= configs ("Unnamed") =========================
    local root = cfg.Folder or "BloxLose"
    local folder = root .. "/configs"
    local fs = writefile and readfile and isfolder and makefolder and listfiles and isfile
    local function ensure()
        if not fs then return false end
        if not isfolder(root) then makefolder(root) end
        if not isfolder(folder) then makefolder(folder) end
        return true
    end

    local cfgBtn = new("TextButton", { Text = "", AutoButtonColor = false, Position = UDim2.fromOffset(24, 15),
        Size = UDim2.fromOffset(152, 30), BackgroundColor3 = Color3.fromRGB(30, 30, 33), Parent = top })
    corner(cfgBtn, 6); local cbs = stroke(cfgBtn)
    local clip = new("Frame", { Position = UDim2.fromOffset(12, 8), Size = UDim2.fromOffset(12, 15), BackgroundTransparency = 1, Parent = cfgBtn })
    corner(clip, 2); new("UIStroke", { Thickness = 1.5, Color = Theme.SubText, Parent = clip })
    local clipTop = new("Frame", { Position = UDim2.fromOffset(15, 6), Size = UDim2.fromOffset(6, 4), BackgroundColor3 = Theme.SubText,
        BorderSizePixel = 0, Parent = cfgBtn }); corner(clipTop, 1)
    new("Frame", { Position = UDim2.fromOffset(36, 0), Size = UDim2.new(0, 1, 1, 0), BackgroundColor3 = Theme.Stroke, BorderSizePixel = 0, Parent = cfgBtn })
    local cfgLabel = text({ Text = W.ConfigName, Font = FONT_MED, TextSize = 13, Position = UDim2.fromOffset(50, 0),
        Size = UDim2.new(1, -76, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd, Parent = cfgBtn })
    local cfgChev = chevron(cfgBtn, UDim2.new(1, -16, 0.5, 0))
    cfgBtn.MouseEnter:Connect(function() tween(cbs, 0.12, { Color = Color3.fromRGB(75, 75, 82) }) end)
    cfgBtn.MouseLeave:Connect(function() tween(cbs, 0.12, { Color = Theme.Stroke }) end)

    function W:SaveConfig(name)
        name = name or W.ConfigName
        if not ensure() then return false end
        local data = {}
        for flag, obj in pairs(Library.Flags) do
            if obj.Type == "ColorPicker" then data[flag] = { Color = obj.Value:ToHex(), Enabled = obj.Enabled }
            else data[flag] = obj.Value end
        end
        writefile(folder .. "/" .. name .. ".json", HttpService:JSONEncode(data))
        return true
    end
    function W:LoadConfig(name)
        W.ConfigName = name; cfgLabel.Text = name
        if not ensure() or not isfile(folder .. "/" .. name .. ".json") then return false end
        local ok2, data = pcall(function() return HttpService:JSONDecode(readfile(folder .. "/" .. name .. ".json")) end)
        if not ok2 then return false end
        for flag, val in pairs(data) do
            local obj = Library.Flags[flag]
            if obj then
                if obj.Type == "ColorPicker" then
                    pcall(function() obj:Set(Color3.fromHex(val.Color)) end)
                    if obj.SetEnabled and val.Enabled ~= nil then obj:SetEnabled(val.Enabled) end
                else obj:Set(val) end
            end
        end
        return true
    end
    function W:ListConfigs()
        local out = { "Unnamed" }
        if ensure() then
            for _, p in ipairs(listfiles(folder)) do
                local n = p:match("([^/\\]+)%.json$")
                if n and not table.find(out, n) then table.insert(out, n) end
            end
        end
        return out
    end

    local cpop = new("Frame", { Visible = false, BackgroundColor3 = Theme.Field, Size = UDim2.fromOffset(190, 0),
        ClipsDescendants = true, Parent = W.PopupLayer }); corner(cpop, 7); stroke(cpop)
    local cin = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = cpop })
    list(cin, 2)
    new("UIPadding", { PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4), PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4), Parent = cin })
    local function citem(txt, i, color, cb)
        local it = new("TextButton", { Text = txt, Font = FONT_MED, TextSize = 12, AutoButtonColor = false, TextXAlignment = Enum.TextXAlignment.Left,
            BackgroundColor3 = Color3.fromRGB(42, 42, 46), BackgroundTransparency = 1, TextColor3 = color or Theme.SubText,
            Size = UDim2.new(1, 0, 0, 24), LayoutOrder = i, Parent = cin }); corner(it, 4)
        new("UIPadding", { PaddingLeft = UDim.new(0, 8), Parent = it })
        it.MouseEnter:Connect(function() tween(it, 0.1, { BackgroundTransparency = 0.4 }) end)
        it.MouseLeave:Connect(function() tween(it, 0.1, { BackgroundTransparency = 1 }) end)
        it.MouseButton1Click:Connect(function() cb(); W:ClosePopup() end)
    end
    local function openConfigs()
        for _, c in ipairs(cin:GetChildren()) do if c:IsA("TextButton") then c:Destroy() end end
        local names = W:ListConfigs()
        for i, n in ipairs(names) do
            citem((n == W.ConfigName and "● " or "   ") .. n, i, n == W.ConfigName and Theme.Text or Theme.SubText, function() W:LoadConfig(n) end)
        end
        citem("Save current", #names + 1, Theme.Accent, function() W:SaveConfig() end)
        citem("+ New config", #names + 2, lighten(Theme.Accent, 0.35), function()
            local n = "Config " .. #names; W.ConfigName = n; cfgLabel.Text = n; W:SaveConfig(n)
        end)
        local ap, as = cfgBtn.AbsolutePosition, cfgBtn.AbsoluteSize
        local hgt = (#names + 2) * 26 + 6
        cpop.Position = UDim2.fromOffset(ap.X, ap.Y + as.Y + 6); cpop.Size = UDim2.fromOffset(190, 0); cpop.Visible = true
        tween(cpop, 0.22, { Size = UDim2.fromOffset(190, hgt) }); tween(cfgChev, 0.22, { Rotation = 180 })
        W:OpenPopup(cpop, cfgBtn, function()
            tween(cfgChev, 0.2, { Rotation = 0 }); tween(cpop, 0.14, { Size = UDim2.fromOffset(190, 0) })
            task.delay(0.14, function() if not (W._popup and W._popup.Frame == cpop) then cpop.Visible = false end end)
        end)
    end
    cfgBtn.MouseButton1Click:Connect(function()
        if W._popup and W._popup.Frame == cpop then W:ClosePopup() else openConfigs() end
    end)
    if cfg.AutoLoad ~= false then task.delay(0.5, function() W:LoadConfig("Unnamed") end) end

    -- ========================= abrir / fechar =========================
    W.Visible = true
    tween(mScale, 0.35, { Scale = 1 }, Enum.EasingStyle.Back)
    function W:SetVisible(v)
        W.Visible = v
        if v then
            main.Visible = true; mScale.Scale = 0.94; tween(mScale, 0.3, { Scale = 1 }, Enum.EasingStyle.Back)
        else
            W:ClosePopup(); if W._settings then W._settings:Close() end
            tween(mScale, 0.15, { Scale = 0.94 })
            task.delay(0.15, function() if not W.Visible then main.Visible = false end end)
        end
    end
    UIS.InputBegan:Connect(function(i, gp)
        if not gp and i.KeyCode == (cfg.ToggleKey or Enum.KeyCode.RightShift) then W:SetVisible(not W.Visible) end
    end)
    function W:Destroy() gui:Destroy() end

    return W
end


return Library
