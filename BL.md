--// BloxLose UI Library | Roblox (Luau)
local Bloxlose = {}
Bloxlose.__index = Bloxlose
Bloxlose.Version = "1.0.0"

local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local LocalPlayer = Players.LocalPlayer

local function hex(h) return Color3.fromHex(h) end

--[[ =====================================================================
  TEMA (edite aqui). Tudo em Color3. Antes do CreateWindow voce tambem pode usar:
  Bloxlose:SetTheme({Accent = "#3F87F5", Text = "#FFFFFF"})
===================================================================== ]]
Bloxlose.Theme = {
	Accent = hex("#3F87F5"),        -- cor principal (toggle ligado, slider, tab selecionada)
	Background = hex("#18181A"),    -- fundo da janela
	Sidebar = hex("#101012"),       -- cor da area das tabs
	SidebarTransparency = 0.6,      -- 60% transparente
	Card = hex("#242428"),          -- fundo dos cards
	CardStroke = hex("#37373D"),    -- contorno dos cards / janela
	Separator = hex("#2E2E34"),     -- linhas entre as linhas do card
	Field = hex("#141416"),         -- fundo de dropdown / input / caixa de valor
	FieldStroke = hex("#38383F"),
	Popup = hex("#1B1B1E"),         -- fundo de listas e janelas "..."
	Item = hex("#2B2B30"),          -- item selecionado
	TabSelected = hex("#2A2A2E"),   -- fundo da tab selecionada
	Text = hex("#EDEDF0"),          -- texto principal
	TextMuted = hex("#8D8D93"),     -- texto secundario
	TextDim = hex("#5C5C62"),
	TabIdle = hex("#8F8F94"),       -- texto de tab nao selecionada
	IconIdle = hex("#6E6E74"),      -- icone de tab nao selecionada
	IconCut = hex("#17171A"),       -- recortes dos icones preenchidos
	ToggleOff = hex("#2A2A2E"),
	ToggleKnobOff = hex("#8E8E93"),
	ToggleKnobOn = hex("#DCDCE0"),
	Track = hex("#3A3A40"),         -- trilho do slider
	Knob = hex("#DCDCE0"),
	LogoFill = hex("#3A3A3E"),
}
local T = Bloxlose.Theme

function Bloxlose:SetTheme(tbl)
	for k, v in pairs(tbl) do
		if type(v) == "string" then
			local ok, c = pcall(Color3.fromHex, v)
			if ok then T[k] = c end
		else
			T[k] = v
		end
	end
end

local function FontOf(weight)
	return Font.new("rbxasset://fonts/families/Inter.json", weight, Enum.FontStyle.Normal)
end
Bloxlose.Fonts = {
	Regular = FontOf(Enum.FontWeight.Regular),
	Medium = FontOf(Enum.FontWeight.Medium),
	SemiBold = FontOf(Enum.FontWeight.SemiBold),
	Bold = FontOf(Enum.FontWeight.Bold),
}

----------------------------------------------------------------------
-- Utilidades
----------------------------------------------------------------------
local function Create(class, props, children)
	local obj = Instance.new(class)
	if obj:IsA("GuiObject") then obj.BorderSizePixel = 0 end
	if obj:IsA("GuiButton") then obj.AutoButtonColor = false end
	local parent
	if props then
		for k, v in pairs(props) do
			if k == "Parent" then parent = v else obj[k] = v end
		end
	end
	if children then for _, c in ipairs(children) do c.Parent = obj end end
	if parent then obj.Parent = parent end
	return obj
end

local function Corner(p, r) return Create("UICorner", {CornerRadius = UDim.new(0, r), Parent = p}) end
local function Round(p) return Create("UICorner", {CornerRadius = UDim.new(0.5, 0), Parent = p}) end
local function Stroke(p, color, th, tr)
	return Create("UIStroke", {Color = color, Thickness = th or 1, Transparency = tr or 0, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = p})
end
local function Pad(p, t, r, b, l)
	return Create("UIPadding", {PaddingTop = UDim.new(0, t), PaddingRight = UDim.new(0, r), PaddingBottom = UDim.new(0, b), PaddingLeft = UDim.new(0, l), Parent = p})
end
local function List(p, gap, dir)
	return Create("UIListLayout", {Padding = UDim.new(0, gap or 0), FillDirection = dir or Enum.FillDirection.Vertical, SortOrder = Enum.SortOrder.LayoutOrder, Parent = p})
end

local function Text(props)
	local d = {
		BackgroundTransparency = 1, FontFace = Bloxlose.Fonts.Medium, TextSize = 14, TextColor3 = T.Text,
		TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Center, Text = "",
	}
	for k, v in pairs(props) do d[k] = v end
	return Create("TextLabel", d)
end

local function Tw(obj, t, props, style, dir)
	local tw = TweenService:Create(obj, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), props)
	tw:Play()
	return tw
end

local function Lighten(c, a) return c:Lerp(Color3.new(1, 1, 1), a) end

local function Viewport()
	local cam = workspace.CurrentCamera
	return cam and cam.ViewportSize or Vector2.new(1920, 1080)
end

local function ParseColor(v)
	if typeof(v) == "Color3" then return v end
	if type(v) == "string" then
		local h = v:gsub("#", "")
		if #h == 6 and h:match("^%x+$") then return Color3.fromHex("#" .. h) end
		if #h == 3 and h:match("^%x+$") then
			return Color3.fromHex("#" .. h:sub(1, 1):rep(2) .. h:sub(2, 2):rep(2) .. h:sub(3, 3):rep(2))
		end
	end
	return nil
end

local function ParseSize(v)
	if typeof(v) == "Vector2" then return v end
	if typeof(v) == "UDim2" then return Vector2.new(v.X.Offset, v.Y.Offset) end
	if type(v) == "table" then return Vector2.new(v[1] or 909, v[2] or 747) end
	if type(v) == "string" then
		local a, b = v:match("([%d%.]+)%s*,%s*([%d%.]+)")
		if a and b then return Vector2.new(tonumber(a), tonumber(b)) end
	end
	return nil
end

local function KeyName(k)
	if k == nil then return "None" end
	if k == Enum.UserInputType.MouseButton1 then return "M1" end
	if k == Enum.UserInputType.MouseButton2 then return "M2" end
	return k.Name
end

local function InputKey(i)
	if i.UserInputType == Enum.UserInputType.Keyboard then return i.KeyCode end
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.MouseButton2 then return i.UserInputType end
	return nil
end

-- chevron desenhado com duas barras (Rotation 0 = "^", 180 = "v")
local function Chevron(parent, color, size)
	size = size or 12
	local c = Create("Frame", {BackgroundTransparency = 1, AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(size, size), Parent = parent})
	local bars = {}
	for i = 1, 2 do
		bars[i] = Create("Frame", {
			BackgroundColor3 = color, AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(size * 0.62, 1.6),
			Position = UDim2.new(i == 1 and 0.31 or 0.69, 0, 0.5, 0), Rotation = i == 1 and -45 or 45, Parent = c,
		})
		Corner(bars[i], 1)
	end
	local obj = {Frame = c, Bars = bars}
	function obj.SetColor(col, animate)
		for _, b in ipairs(bars) do
			if animate then Tw(b, 0.15, {BackgroundColor3 = col}) else b.BackgroundColor3 = col end
		end
	end
	function obj.Flip(open) Tw(c, 0.2, {Rotation = open and 180 or 0}) end
	return obj
end

----------------------------------------------------------------------
-- Icones desenhados com Frames (sem depender de asset id) - todos aceitam SetColor
----------------------------------------------------------------------
local Icons = {}

local function NewIcon(parent, px, color)
	local ic = {Fills = {}, Strokes = {}}
	local s = px / 20
	ic.Root = Create("Frame", {BackgroundTransparency = 1, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(px, px), Parent = parent})
	-- Add(x, y, w, h, "fill"|"stroke", raio (true = circulo), rotacao, espessura, clip, pai)
	function ic.Add(x, y, w, h, mode, round, rot, thick, clip, par)
		local f = Create("Frame", {
			BackgroundColor3 = color, BackgroundTransparency = mode == "stroke" and 1 or 0,
			Position = UDim2.fromOffset(x * s, y * s), Size = UDim2.fromOffset(w * s, h * s),
			Rotation = rot or 0, ClipsDescendants = clip or false, Parent = par or ic.Root,
		})
		if round == true then Round(f) elseif round then Corner(f, round * s) end
		if mode == "stroke" then
			table.insert(ic.Strokes, Stroke(f, color, math.max(1, (thick or 2) * s), 0))
		else
			table.insert(ic.Fills, f)
		end
		return f
	end
	function ic.SetColor(c, animate)
		for _, f in ipairs(ic.Fills) do
			if animate then Tw(f, 0.15, {BackgroundColor3 = c}) else f.BackgroundColor3 = c end
		end
		for _, st in ipairs(ic.Strokes) do
			if animate then Tw(st, 0.15, {Color = c}) else st.Color = c end
		end
	end
	ic.Scale = s
	return ic
end

local function Cut(ic, x, y, w, h, round, rot, par)
	local s = ic.Scale
	local f = Create("Frame", {
		BackgroundColor3 = T.IconCut, Position = UDim2.fromOffset(x * s, y * s), Size = UDim2.fromOffset(w * s, h * s),
		Rotation = rot or 0, Parent = par or ic.Root,
	})
	if round == true then Round(f) elseif round then Corner(f, round * s) end
	return f
end

Icons.crosshair = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(3.5, 3.5, 13, 13, "stroke", true, 0, 1.9)
	ic.Add(8.2, 8.2, 3.6, 3.6, "fill", true)
	ic.Add(9.1, 0.5, 1.8, 4.5, "fill", 0.9) ic.Add(9.1, 15, 1.8, 4.5, "fill", 0.9)
	ic.Add(0.5, 9.1, 4.5, 1.8, "fill", 0.9) ic.Add(15, 9.1, 4.5, 1.8, "fill", 0.9)
	return ic
end
Icons.mouse = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(4.5, 1.2, 11, 17.6, "fill", 5.5)
	Cut(ic, 9.1, 2.6, 1.8, 5.6, 0.9)
	Cut(ic, 4.5, 8.2, 11, 1.6, 0)
	return ic
end
Icons.image = function(p, px, c)
	local ic = NewIcon(p, px, c)
	local r = ic.Add(1.5, 3, 17, 14, "fill", 3, 0, nil, true)
	Cut(ic, 10.8, 2.6, 3.8, 3.8, true, 0, r)
	Cut(ic, 1.2, 8.2, 8.5, 8.5, 0, 45, r)
	Cut(ic, 7.6, 9.4, 6.6, 6.6, 0, 45, r)
	return ic
end
Icons.user = function(p, px, c)
	local ic = NewIcon(p, px, c)
	local s = ic.Scale
	ic.Add(6, 2, 8, 8, "fill", true)
	local cont = Create("Frame", {BackgroundTransparency = 1, ClipsDescendants = true, Position = UDim2.fromOffset(3 * s, 11.5 * s), Size = UDim2.fromOffset(14 * s, 6.5 * s), Parent = ic.Root})
	ic.Add(0, 0, 14, 14, "fill", true, 0, nil, false, cont)
	return ic
end
Icons.globe = function(p, px, c)
	local ic = NewIcon(p, px, c)
	local s = ic.Scale
	ic.Add(1.5, 1.5, 17, 17, "fill", true)
	Cut(ic, 1.5, 9.1, 17, 1.8, 0)
	local e = Create("Frame", {BackgroundTransparency = 1, Position = UDim2.fromOffset(6.2 * s, 1.5 * s), Size = UDim2.fromOffset(7.6 * s, 17 * s), Parent = ic.Root})
	Round(e)
	Stroke(e, T.IconCut, math.max(1, 1.6 * s), 0)
	return ic
end
Icons.layers = function(p, px, c)
	local ic = NewIcon(p, px, c)
	local clip = Create("Frame", {BackgroundTransparency = 1, ClipsDescendants = true, Size = UDim2.fromScale(1, 1), Parent = ic.Root})
	ic.Add(5.5, 1, 9, 9, "fill", 1.2, 45, nil, false, clip)
	ic.Add(5.5, 5, 9, 9, "stroke", 1.2, 45, 1.7, false, clip)
	ic.Add(5.5, 9, 9, 9, "stroke", 1.2, 45, 1.7, false, clip)
	return ic
end
Icons.clipboard = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(3.8, 4, 12.4, 14.5, "stroke", 2.5, 0, 1.8)
	ic.Add(7, 1.8, 6, 4.2, "fill", 1.5)
	ic.Add(7, 9.4, 6, 1.5, "fill", 0.7) ic.Add(7, 12.4, 4, 1.5, "fill", 0.7)
	return ic
end
Icons.search = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(2, 2, 12, 12, "stroke", true, 0, 2.2)
	ic.Add(13.8, 12.4, 2.4, 6.4, "fill", 1.2, -45)
	return ic
end
Icons.dots = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(1.8, 8.3, 3.4, 3.4, "fill", true) ic.Add(8.3, 8.3, 3.4, 3.4, "fill", true) ic.Add(14.8, 8.3, 3.4, 3.4, "fill", true)
	return ic
end
Icons.dot = function(p, px, c)
	local ic = NewIcon(p, px, c)
	ic.Add(5, 5, 10, 10, "fill", true)
	return ic
end
Icons.target = Icons.crosshair
Icons.eye = Icons.globe
Icons.misc = Icons.layers

-- name = "crosshair" | "mouse" | "image" | "user" | "globe" | "layers" | "clipboard" | "search" | rbxassetid / numero
local function MakeIcon(parent, name, px, color)
	if type(name) == "number" or (type(name) == "string" and (name:match("^%d+$") or name:find("rbxasset"))) then
		local id = type(name) == "number" and ("rbxassetid://" .. name) or (name:match("^%d+$") and ("rbxassetid://" .. name) or name)
		local img = Create("ImageLabel", {BackgroundTransparency = 1, Image = id, ImageColor3 = color, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(px, px), Parent = parent})
		return {Root = img, SetColor = function(c, animate)
			if animate then Tw(img, 0.15, {ImageColor3 = c}) else img.ImageColor3 = c end
		end}
	end
	local builder = Icons[name or "dot"] or Icons.dot
	return builder(parent, px, color)
end
Bloxlose.Icons = Icons

----------------------------------------------------------------------
-- GUI + popups (todos os popups usam um "catcher": o clique fora fecha, sem depender de coordenadas)
----------------------------------------------------------------------
local State = {Gui = nil, Windows = nil, Overlay = nil, NotifyLayer = nil, Popups = {}, WindowList = {}, Accent = nil, NotifyCount = 0}

local function ParentGui(gui)
	if syn and syn.protect_gui then pcall(syn.protect_gui, gui) end
	local ok, hui = pcall(function() return gethui and gethui() end)
	if ok and hui then gui.Parent = hui return end
	local ok2 = pcall(function() gui.Parent = CoreGui end)
	if not ok2 or gui.Parent == nil then gui.Parent = LocalPlayer:WaitForChild("PlayerGui") end
end

local function Cleanup()
	local places = {}
	pcall(function() table.insert(places, CoreGui) end)
	local ok, hui = pcall(function() return gethui and gethui() end)
	if ok and hui then table.insert(places, hui) end
	for _, p in ipairs(places) do
		pcall(function()
			local o = p:FindFirstChild("Bloxlose")
			if o then o:Destroy() end
		end)
	end
end

local function GetGui()
	if State.Gui and State.Gui.Parent then return State.Gui end
	Cleanup()
	local gui = Create("ScreenGui", {
		Name = "Bloxlose", ResetOnSpawn = false, IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 1000,
	})
	ParentGui(gui)
	local function layer(name, z)
		return Create("Frame", {Name = name, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), ZIndex = z, Parent = gui})
	end
	State.Gui = gui
	State.Windows = layer("Windows", 1)
	State.Overlay = layer("Overlay", 5)
	State.NotifyLayer = layer("Notifications", 10)
	State.Popups = {}
	return gui
end

local function ClosePopup(entry)
	for i = #State.Popups, 1, -1 do
		local e = State.Popups[i]
		table.remove(State.Popups, i)
		if e.Catcher then e.Catcher:Destroy() end
		if e.OnClose then pcall(e.OnClose) end
		if e == entry then break end
	end
end

local function CloseAllPopups()
	if State.Popups[1] then ClosePopup(State.Popups[1]) end
end

local function PushPopup(frame, onClose)
	local z = (#State.Popups + 1) * 2
	local catcher = Create("TextButton", {Name = "Catcher", Text = "", BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), ZIndex = z, Parent = State.Overlay})
	frame.ZIndex = z + 1
	frame.Parent = State.Overlay
	local entry = {Frame = frame, Catcher = catcher, OnClose = onClose}
	table.insert(State.Popups, entry)
	catcher.MouseButton1Click:Connect(function() ClosePopup(entry) end)
	catcher.MouseButton2Click:Connect(function() ClosePopup(entry) end)
	return entry
end

-- contorno: frame levemente recuado dentro do CanvasGroup (o UIStroke fica por fora do frame, entao
-- precisa estar dentro dos limites do grupo para nao ser cortado)
local function Border(parent, radius, color, thick)
	thick = thick or 1
	local b = Create("Frame", {
		Name = "Border", BackgroundTransparency = 1, Position = UDim2.fromOffset(thick, thick),
		Size = UDim2.new(1, -thick * 2, 1, -thick * 2), ZIndex = 50, Parent = parent,
	})
	Corner(b, math.max(radius - thick, 0))
	return b, Stroke(b, color or T.CardStroke, thick, 0)
end

----------------------------------------------------------------------
-- Notify
----------------------------------------------------------------------
function Bloxlose:Notify(cfg)
	cfg = cfg or {}
	GetGui()
	local holder = State.NotifyHolder
	if not (holder and holder.Parent) then
		holder = Create("Frame", {
			Name = "Notify", BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -20, 1, -20),
			Size = UDim2.fromOffset(270, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = State.NotifyLayer,
		})
		Create("UIListLayout", {Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, HorizontalAlignment = Enum.HorizontalAlignment.Right, Parent = holder})
		State.NotifyHolder = holder
	end
	local accent = State.Accent or T.Accent
	State.NotifyCount = State.NotifyCount + 1
	local slot = Create("Frame", {BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, LayoutOrder = State.NotifyCount, Parent = holder})
	local box = Create("CanvasGroup", {
		BackgroundColor3 = T.Popup, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		Position = UDim2.new(1.15, 0, 0, 0), GroupTransparency = 1, Parent = slot,
	})
	Corner(box, 10)
	Border(box, 10)
	local content = Create("Frame", {BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = box})
	Pad(content, 12, 14, 18, 14)
	List(content, 4)
	Text({Text = cfg.Title or "Bloxlose", FontFace = Bloxlose.Fonts.SemiBold, TextSize = 15, Size = UDim2.new(1, 0, 0, 20), LayoutOrder = 1, Parent = content})
	if cfg.Description and cfg.Description ~= "" then
		Text({
			Text = cfg.Description, FontFace = Bloxlose.Fonts.Regular, TextSize = 13, TextColor3 = T.TextMuted, TextWrapped = true,
			TextYAlignment = Enum.TextYAlignment.Top, AutomaticSize = Enum.AutomaticSize.Y, Size = UDim2.new(1, 0, 0, 0), LayoutOrder = 2, Parent = content,
		})
	end
	local duration = cfg.Duration or 4
	local bar = Create("Frame", {BackgroundColor3 = accent, Position = UDim2.new(0, 14, 1, -7), Size = UDim2.new(1, -28, 0, 2), ZIndex = 5, Parent = box})
	Round(bar)
	local closed = false
	local function close()
		if closed then return end
		closed = true
		Tw(box, 0.25, {Position = UDim2.new(1.15, 0, 0, 0), GroupTransparency = 1}, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
		task.delay(0.3, function() slot:Destroy() end)
	end
	Tw(box, 0.3, {Position = UDim2.new(0, 0, 0, 0), GroupTransparency = 0})
	Tw(bar, duration, {Size = UDim2.new(0, 0, 0, 2)}, Enum.EasingStyle.Linear)
	task.delay(duration, close)
	return {Close = close}
end
----------------------------------------------------------------------
-- Classes
----------------------------------------------------------------------
local Window, Tab, Page, Section, Panel = {}, {}, {}, {}, {}
Window.__index = Window
Tab.__index = Tab
Page.__index = Page
Section.__index = Section
Panel.__index = Panel

local SIDE = 210

function Window:_c(conn) table.insert(self.Conns, conn) return conn end

-- funcao chamada agora e a cada SetAccent (recebe a cor principal)
function Window:Bind(fn)
	table.insert(self.AccentFns, fn)
	fn(self.Accent)
end

function Window:SetAccent(c)
	local col = ParseColor(c)
	if not col then return end
	self.Accent = col
	State.Accent = col
	for _, fn in ipairs(self.AccentFns) do pcall(fn, col) end
end

function Window:Notify(cfg) return Bloxlose:Notify(cfg) end

function Window:SetVisible(v)
	self.Visible = v and true or false
	self.Root.Visible = self.Visible
	if not self.Visible then CloseAllPopups() end
end
function Window:Toggle() self:SetVisible(not self.Visible) end

function Window:Destroy()
	if self.Destroyed then return end
	self.Destroyed = true
	CloseAllPopups()
	for _, c in ipairs(self.Conns) do pcall(function() c:Disconnect() end) end
	if self.Root then self.Root:Destroy() end
end

function Bloxlose:Unload()
	for _, w in ipairs(State.WindowList) do w:Destroy() end
	State.WindowList = {}
	if State.Gui then State.Gui:Destroy() end
	State.Gui, State.NotifyHolder = nil, nil
end

-- drag baseado em DELTA do mouse (nao depende de coordenadas absolutas: nunca "pula")
local function NewDrag(win, target)
	local active, startMouse, startPos = false, nil, nil
	local ctrl = {}
	function ctrl.Begin()
		active = true
		startMouse = UserInputService:GetMouseLocation()
		startPos = target.Position
		CloseAllPopups()
	end
	win:_c(UserInputService.InputChanged:Connect(function(i)
		if active and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = UserInputService:GetMouseLocation() - startMouse
			target.Position = UDim2.fromOffset(startPos.X.Offset + d.X, startPos.Y.Offset + d.Y)
		end
	end))
	win:_c(UserInputService.InputEnded:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then active = false end
	end))
	return ctrl
end

----------------------------------------------------------------------
-- CreateWindow
----------------------------------------------------------------------
function Bloxlose:CreateWindow(cfg)
	cfg = cfg or {}
	GetGui()
	local self = setmetatable({}, Window)
	self.Conns, self.AccentFns, self.Tabs = {}, {}, {}
	self.Accent = ParseColor(cfg.Accent or cfg.AccentColor) or T.Accent
	State.Accent = self.Accent
	self.Visible = true
	self.SearchText = ""
	self.Configs = cfg.Configs or {"Unnamed"}
	self.Config = cfg.Config or self.Configs[1]
	self.OnConfigSelected = cfg.OnConfigSelected
	self.OnClipboard = cfg.OnClipboard

	local vp = Viewport()
	local size = ParseSize(cfg.Size) or Vector2.new(909, 747)
	size = Vector2.new(math.min(size.X, vp.X - 20), math.min(size.Y, vp.Y - 20))
	self.Size = size

	local root = Create("CanvasGroup", {
		Name = "Window", BackgroundColor3 = T.Background, Active = true, Size = UDim2.fromOffset(size.X, size.Y),
		Position = UDim2.fromOffset((vp.X - size.X) / 2, (vp.Y - size.Y) / 2), Parent = State.Windows,
	})
	Corner(root, 14)
	Border(root, 14)
	self.Root = root
	local drag = NewDrag(self, root)
	root.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then drag.Begin() end
	end)

	-- Sidebar (60% transparente) -------------------------------------
	local side = Create("Frame", {
		Name = "Sidebar", BackgroundColor3 = T.Sidebar, BackgroundTransparency = T.SidebarTransparency,
		Size = UDim2.new(0, SIDE, 1, 0), Parent = root,
	})
	Create("Frame", {BackgroundColor3 = T.CardStroke, Position = UDim2.new(1, -1, 0, 0), Size = UDim2.new(0, 1, 1, 0), Parent = side})

	local glow = Create("Frame", {BackgroundColor3 = self.Accent, BackgroundTransparency = 0.86, Position = UDim2.fromOffset(14, 20), Size = UDim2.fromOffset(56, 56), Parent = side})
	Corner(glow, 16)
	local logo = Create("Frame", {BackgroundColor3 = T.LogoFill, Position = UDim2.fromOffset(18, 24), Size = UDim2.fromOffset(48, 48), Parent = side})
	Corner(logo, 12)
	local logoStroke = Stroke(logo, self.Accent, 2, 0.05)
	if cfg.LogoImage then
		Create("ImageLabel", {BackgroundTransparency = 1, Image = cfg.LogoImage, Size = UDim2.fromScale(1, 1), Parent = logo})
	else
		Text({Text = cfg.Logo or "BL", FontFace = Bloxlose.Fonts.Bold, TextSize = 20, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1), Parent = logo})
	end
	Text({Text = cfg.Title or "Bloxlose", FontFace = Bloxlose.Fonts.SemiBold, TextSize = 22, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(78, 21), Size = UDim2.new(1, -88, 0, 28), Parent = side})
	Text({Text = cfg.Subtitle or "Roblox - Internal", FontFace = Bloxlose.Fonts.Regular, TextSize = 12, TextColor3 = T.TextDim, Position = UDim2.fromOffset(78, 50), Size = UDim2.new(1, -88, 0, 14), Parent = side})
	self:Bind(function(c) glow.BackgroundColor3 = c logoStroke.Color = c end)

	self.TabList = Create("ScrollingFrame", {
		Name = "Tabs", BackgroundTransparency = 1, Position = UDim2.fromOffset(0, 112), Size = UDim2.new(1, 0, 1, -124),
		CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 0, Parent = side,
	})
	Pad(self.TabList, 0, 14, 0, 14)
	List(self.TabList, 3)

	-- Conteudo -------------------------------------------------------
	local content = Create("Frame", {Name = "Content", BackgroundTransparency = 1, Position = UDim2.fromOffset(SIDE, 0), Size = UDim2.new(1, -SIDE, 1, 0), Parent = root})
	local top = Create("Frame", {Name = "TopBar", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 66), Parent = content})
	Create("Frame", {BackgroundColor3 = T.CardStroke, Position = UDim2.new(0, 0, 1, -1), Size = UDim2.new(1, 0, 0, 1), Parent = top})
	self.PagesFrame = Create("Frame", {Name = "Pages", BackgroundTransparency = 1, ClipsDescendants = true, Position = UDim2.fromOffset(0, 66), Size = UDim2.new(1, 0, 1, -66), Parent = content})

	-- Config "Unnamed" (clipboard | nome v) ----------------------------
	local pill = Create("Frame", {Name = "Config", BackgroundColor3 = T.Card, Position = UDim2.fromOffset(26, 18), Size = UDim2.fromOffset(158, 30), Parent = top})
	Corner(pill, 8)
	local pillStroke = Stroke(pill, T.CardStroke, 1, 0)
	local clipBtn = Create("TextButton", {Name = "Clipboard", Text = "", BackgroundTransparency = 1, Size = UDim2.fromOffset(38, 30), Parent = pill})
	local clipIcon = MakeIcon(clipBtn, "clipboard", 18, T.TextMuted)
	Create("Frame", {BackgroundColor3 = T.CardStroke, Position = UDim2.fromOffset(38, 5), Size = UDim2.fromOffset(1, 20), Parent = pill})
	local nameBtn = Create("TextButton", {Name = "Name", Text = "", BackgroundTransparency = 1, Position = UDim2.fromOffset(39, 0), Size = UDim2.new(1, -39, 1, 0), Parent = pill})
	self.ConfigLabel = Text({Text = self.Config, TextSize = 14, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -42, 1, 0), Parent = nameBtn})
	local chev = Chevron(nameBtn, T.Text, 12)
	chev.Frame.Position = UDim2.new(1, -16, 0.5, 0)
	clipBtn.MouseEnter:Connect(function() clipIcon.SetColor(T.Text, true) end)
	clipBtn.MouseLeave:Connect(function() clipIcon.SetColor(T.TextMuted, true) end)
	clipBtn.MouseButton1Click:Connect(function()
		if self.OnClipboard then task.spawn(self.OnClipboard, self.Config) end
		Bloxlose:Notify({Title = "Config", Description = "Config \"" .. tostring(self.Config) .. "\" copiada.", Duration = 2.5})
	end)
	nameBtn.MouseButton1Click:Connect(function()
		chev.Flip(true)
		pillStroke.Color = self.Accent
		self:_openList(pill, self.Configs, function(it) return it == self.Config end, false, function(it)
			self:SetConfig(it)
		end, function() chev.Flip(false) Tw(pillStroke, 0.15, {Color = T.CardStroke}) end)
	end)

	-- Pesquisa (lupa -> barra animada a esquerda) ----------------------
	local searchBtn = Create("TextButton", {Name = "Search", Text = "", BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -24, 0.5, 0), Size = UDim2.fromOffset(32, 32), Parent = top})
	local searchIcon = MakeIcon(searchBtn, "search", 24, T.Text)
	local barW = 250
	local bar = Create("Frame", {
		Name = "SearchBar", BackgroundColor3 = T.Field, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -64, 0.5, 0),
		Size = UDim2.fromOffset(0, 32), ClipsDescendants = true, Visible = false, Parent = top,
	})
	Corner(bar, 8)
	local barStroke = Stroke(bar, T.FieldStroke, 1, 0)
	local sbox = Create("TextBox", {
		BackgroundTransparency = 1, ClearTextOnFocus = false, Text = "", PlaceholderText = "Search...", PlaceholderColor3 = T.TextDim,
		TextColor3 = T.Text, FontFace = Bloxlose.Fonts.Medium, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(14, 0), Size = UDim2.fromOffset(barW - 28, 32), Parent = bar,
	})
	local function setSearch(open)
		self.SearchOpen = open
		if open then
			bar.Visible = true
			Tw(bar, 0.28, {Size = UDim2.fromOffset(barW, 32)})
			searchIcon.SetColor(self.Accent, true)
			Tw(barStroke, 0.2, {Color = self.Accent})
			task.delay(0.15, function() if self.SearchOpen then sbox:CaptureFocus() end end)
		else
			sbox.Text = ""
			searchIcon.SetColor(T.Text, true)
			Tw(barStroke, 0.2, {Color = T.FieldStroke})
			Tw(bar, 0.22, {Size = UDim2.fromOffset(0, 32)})
			task.delay(0.24, function() if not self.SearchOpen then bar.Visible = false end end)
		end
	end
	searchBtn.MouseButton1Click:Connect(function() setSearch(not self.SearchOpen) end)
	sbox:GetPropertyChangedSignal("Text"):Connect(function()
		self.SearchText = sbox.Text
		if self.CurrentPage then self.CurrentPage:ApplySearch(sbox.Text) end
	end)
	sbox.FocusLost:Connect(function(enter)
		if sbox.Text == "" and self.SearchOpen then setSearch(false) end
	end)

	-- Tecla para abrir/fechar
	local toggleKey = cfg.ToggleKey or Enum.KeyCode.RightShift
	self:_c(UserInputService.InputBegan:Connect(function(input)
		if input.KeyCode == toggleKey and not UserInputService:GetFocusedTextBox() then self:Toggle() end
	end))

	table.insert(State.WindowList, self)
	return self
end

function Window:SetConfigs(list)
	self.Configs = list
end

function Window:SetConfig(name)
	self.Config = name
	self.ConfigLabel.Text = tostring(name)
	if self.OnConfigSelected then task.spawn(self.OnConfigSelected, name) end
end

----------------------------------------------------------------------
-- Sidebar: itens de navegacao
----------------------------------------------------------------------
function Window:_navItem(parent, title, icon, o)
	local win = self
	local indent = o.Indent or 0
	local btn = Create("TextButton", {Name = title, Text = "", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, o.Height or 36), LayoutOrder = o.Order or 0, Parent = parent})
	local bg = Create("Frame", {BackgroundColor3 = T.TabSelected, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Parent = btn})
	Corner(bg, 8)
	local holder = Create("Frame", {BackgroundTransparency = 1, Position = UDim2.fromOffset(10 + indent, 0), Size = UDim2.new(0, 26, 1, 0), Parent = btn})
	local ic = MakeIcon(holder, icon, o.IconSize or 21, T.IconIdle)
	local label = Text({
		Text = title, TextSize = o.TextSize or 16, TextColor3 = T.TabIdle, TextTruncate = Enum.TextTruncate.AtEnd,
		Position = UDim2.fromOffset(46 + indent, 0), Size = UDim2.new(1, -(52 + indent), 1, 0), Parent = btn,
	})
	local item = {Button = btn, BG = bg, Label = label, Icon = ic, Selected = false, Hover = false}
	function item:Paint(animate)
		local acc = win.Accent
		local icc, txc
		if self.Selected then icc, txc = acc, T.Text
		elseif self.Hover then icc, txc = Lighten(acc, 0.4), Lighten(T.TabIdle, 0.25) -- hover: cor do selecionado, mais clara
		else icc, txc = T.IconIdle, T.TabIdle end
		ic.SetColor(icc, animate)
		if animate then Tw(label, 0.15, {TextColor3 = txc}) else label.TextColor3 = txc end
		local bgT = self.Selected and 0 or 1
		if animate then Tw(bg, 0.18, {BackgroundTransparency = bgT}) else bg.BackgroundTransparency = bgT end
	end
	btn.MouseEnter:Connect(function() item.Hover = true item:Paint(true) end)
	btn.MouseLeave:Connect(function() item.Hover = false item:Paint(true) end)
	win:Bind(function() item:Paint(false) end)
	return item
end

function Window:_select(item, page)
	if self.CurrentItem and self.CurrentItem ~= item then
		self.CurrentItem.Selected = false
		self.CurrentItem:Paint(true)
	end
	self.CurrentItem = item
	item.Selected = true
	item:Paint(true)
	CloseAllPopups()
	self:_showPage(page)
end

function Window:_showPage(page)
	if self.CurrentPage and self.CurrentPage ~= page then self.CurrentPage.Frame.Visible = false end
	self.CurrentPage = page
	page.Frame.Visible = true
	page:ApplySearch(self.SearchText or "")
	page:_play()
end

function Window:CreateTab(cfg)
	if type(cfg) == "string" then cfg = {Title = cfg} end
	cfg = cfg or {}
	local win = self
	local title = cfg.Title or "Tab"
	local tab = setmetatable({Window = win, Title = title, Children = {}, Multi = cfg.Multi and true or false, Expanded = cfg.Expanded ~= false}, Tab)
	win._order = (win._order or 0) + 1
	if cfg.Category and cfg.Category ~= win._category then
		win._category = cfg.Category
		local cat = Text({Text = cfg.Category, FontFace = Bloxlose.Fonts.Regular, TextSize = 15, TextColor3 = T.TextMuted, Size = UDim2.new(1, 0, 0, 34), TextYAlignment = Enum.TextYAlignment.Bottom, LayoutOrder = win._order, Parent = win.TabList})
		Pad(cat, 0, 0, 6, 16)
		win._order = win._order + 1
	end
	tab.Nav = win:_navItem(win.TabList, title, cfg.Icon, {Order = win._order})
	if tab.Multi then
		win._order = win._order + 1
		tab.ChildHolder = Create("Frame", {Name = title .. "_Children", BackgroundTransparency = 1, ClipsDescendants = true, Size = UDim2.new(1, 0, 0, 0), LayoutOrder = win._order, Parent = win.TabList})
		List(tab.ChildHolder, 2)
		tab.Arrow = Chevron(tab.Nav.Button, T.TextDim, 11)
		tab.Arrow.Frame.Position = UDim2.new(1, -16, 0.5, 0)
		tab.Arrow.Frame.Rotation = tab.Expanded and 0 or 180
		tab.Nav.Button.MouseButton1Click:Connect(function() tab:SetExpanded(not tab.Expanded) end)
	else
		tab.Page = win:_newPage(title)
		tab.Nav.Button.MouseButton1Click:Connect(function() win:_select(tab.Nav, tab.Page) end)
		if not win.CurrentItem then win:_select(tab.Nav, tab.Page) end
	end
	table.insert(win.Tabs, tab)
	return tab
end

function Tab:_resize()
	if not self.Multi then return end
	local h = self.Expanded and (#self.Children * 36) or 0
	Tw(self.ChildHolder, 0.22, {Size = UDim2.new(1, 0, 0, h)})
end

function Tab:SetExpanded(v)
	self.Expanded = v and true or false
	self.Arrow.Flip(not self.Expanded)
	self:_resize()
end

-- sub-tab (so existe dentro de uma tab Multi)
function Tab:CreateSubTab(cfg)
	if type(cfg) == "string" then cfg = {Title = cfg} end
	cfg = cfg or {}
	local win = self.Window
	local sub = setmetatable({Window = win, Parent = self, Title = cfg.Title or "Sub", Children = {}}, Tab)
	sub.Page = win:_newPage(sub.Title)
	sub.Nav = win:_navItem(self.ChildHolder, sub.Title, cfg.Icon, {Indent = 22, Height = 34, TextSize = 15, IconSize = 18, Order = #self.Children + 1})
	table.insert(self.Children, sub)
	self:_resize()
	sub.Nav.Button.MouseButton1Click:Connect(function() win:_select(sub.Nav, sub.Page) end)
	if not win.CurrentItem then win:_select(sub.Nav, sub.Page) end
	return sub
end

function Tab:CreateSection(cfg)
	assert(self.Page, "Esta tab e Multi: crie uma SubTab (Tab:CreateSubTab) e adicione as secoes nela")
	return self.Page:CreateSection(cfg)
end

----------------------------------------------------------------------
-- Paginas (duas colunas com scroll) e secoes (cards)
----------------------------------------------------------------------
function Window:_newPage(title)
	local page = setmetatable({Window = self, Title = title, Sections = {}, Cols = {}}, Page)
	page.Frame = Create("ScrollingFrame", {
		Name = title, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollBarThickness = 3, ScrollBarImageColor3 = T.Track, ScrollingDirection = Enum.ScrollingDirection.Y, Visible = false, Parent = self.PagesFrame,
	})
	local inner = Create("Frame", {BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = page.Frame})
	Pad(inner, 14, 30, 24, 26)
	for i = 1, 2 do
		local f = Create("Frame", {
			Name = "Col" .. i, BackgroundTransparency = 1, Position = UDim2.new(i == 1 and 0 or 0.5, i == 1 and 0 or 14, 0, 0),
			Size = UDim2.new(0.5, -14, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = inner,
		})
		List(f, 16)
		page.Cols[i] = {Frame = f, Count = 0}
	end
	return page
end

function Page:CreateSection(cfg)
	if type(cfg) == "string" then cfg = {Title = cfg} end
	cfg = cfg or {}
	local win = self.Window
	local idx = cfg.Column
	if idx == "Left" then idx = 1 elseif idx == "Right" then idx = 2 end
	if idx ~= 1 and idx ~= 2 then idx = (self.Cols[2].Count < self.Cols[1].Count) and 2 or 1 end
	local col = self.Cols[idx]
	col.Count = col.Count + 1

	local holder = Create("Frame", {Name = "Section", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 80), LayoutOrder = col.Count, Parent = col.Frame})
	Text({Text = cfg.Title or "Section", TextSize = 15, TextColor3 = T.TextMuted, Position = UDim2.fromOffset(3, 0), Size = UDim2.new(1, -6, 0, 22), Parent = holder})
	local card = Create("CanvasGroup", {Name = "Card", BackgroundColor3 = T.Card, Position = UDim2.fromOffset(0, 28), Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = holder})
	Corner(card, 10)
	card:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
		holder.Size = UDim2.new(1, 0, 0, card.AbsoluteSize.Y + 28)
	end)
	local body = Create("Frame", {Name = "Body", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = card})
	List(body, 0)
	Pad(body, 3, 0, 3, 0)
	Border(card, 10)

	local sec = setmetatable({Window = win, Page = self, Holder = holder, Card = card, Body = body, Rows = {}, _n = 0, TitleLower = (cfg.Title or ""):lower()}, Section)
	table.insert(self.Sections, sec)
	return sec
end

-- animacao leve de entrada dos cards
function Page:_play()
	for i, sec in ipairs(self.Sections) do
		sec.Card.Position = UDim2.fromOffset(0, 40)
		sec.Card.GroupTransparency = 1
		task.delay((i - 1) * 0.04, function()
			if sec.Card.Parent then Tw(sec.Card, 0.32, {Position = UDim2.fromOffset(0, 28), GroupTransparency = 0}) end
		end)
	end
end

function Page:ApplySearch(q)
	q = (q or ""):lower()
	for _, sec in ipairs(self.Sections) do
		local titleMatch = q ~= "" and sec.TitleLower:find(q, 1, true) ~= nil
		local any, first = false, true
		for _, r in ipairs(sec.Rows) do
			local show = q == "" or titleMatch or (r.Title ~= "" and r.Title:find(q, 1, true) ~= nil)
			r.Frame.Visible = show
			if show then
				any = true
				r.Sep.Visible = not first
				first = false
			end
		end
		sec.Holder.Visible = (q == "") or any
	end
end
----------------------------------------------------------------------
-- Popups: lista (dropdown / config), painel "..." e seletor de cor
----------------------------------------------------------------------
-- items: lista de nomes; isSelected(item) -> bool; multi: nao fecha ao escolher; onPick(item)
-- opts (opcional): {GetColor = function(item) -> Color3|nil, Editable = bool, OnColor = function(item, color)}
function Window:_openList(anchor, items, isSelected, multi, onPick, onClose, opts)
	opts = opts or {}
	local ov = State.Overlay
	local w = anchor.AbsoluteSize.X
	local itemH, gap, pad = 30, 2, 4
	local n = #items
	local visible = math.min(n, 7)
	local listH = visible * itemH + math.max(visible - 1, 0) * gap + pad * 2
	local f = Create("CanvasGroup", {Name = "List", BackgroundColor3 = T.Popup, Size = UDim2.fromOffset(w, listH), GroupTransparency = 1})
	Corner(f, 8)
	local scroll = Create("ScrollingFrame", {
		BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollBarThickness = n > 7 and 2 or 0, ScrollBarImageColor3 = T.Track, Parent = f,
	})
	Pad(scroll, pad, pad, pad, pad)
	List(scroll, gap)
	Border(f, 8, T.FieldStroke) -- mesma borda cinza do dropdown
	local buttons = {}
	local win = self
	local function refresh()
		for it, b in pairs(buttons) do
			local sel = isSelected(it)
			Tw(b.Btn, 0.12, {BackgroundTransparency = sel and 0 or 1})
			Tw(b.Label, 0.12, {TextColor3 = sel and T.Text or T.TextMuted})
			if b.Dot then b.Dot.Visible = sel end
		end
	end
	local entry
	for i, it in ipairs(items) do
		local btn = Create("TextButton", {Name = tostring(it), Text = "", BackgroundColor3 = T.Item, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, itemH), LayoutOrder = i, Parent = scroll})
		Corner(btn, 6)
		local color = opts.GetColor and opts.GetColor(it) or nil
		local right = 10
		local rec = {Btn = btn}
		if multi then
			rec.Dot = Create("Frame", {BackgroundColor3 = win.Accent, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(7, 7), Visible = false, Parent = btn})
			Round(rec.Dot)
			right = 26
		end
		local labelRight = right + 6
		if color then
			local sw
			if opts.Editable then
				sw = Create("TextButton", {Text = "", BackgroundColor3 = color, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -right, 0.5, 0), Size = UDim2.fromOffset(18, 18), ZIndex = 3, Parent = btn})
				sw.MouseButton1Click:Connect(function()
					win:_openPicker(sw, sw.BackgroundColor3, function(c)
						sw.BackgroundColor3 = c
						if opts.OnColor then opts.OnColor(it, c) end
					end)
				end)
			else
				sw = Create("Frame", {BackgroundColor3 = color, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -right, 0.5, 0), Size = UDim2.fromOffset(14, 14), Parent = btn})
			end
			Corner(sw, 5)
			rec.Swatch = sw
			labelRight = right + 30
		end
		rec.Label = Text({Text = tostring(it), TextSize = 14, TextColor3 = T.TextMuted, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -labelRight, 1, 0), Parent = btn})
		buttons[it] = rec
		btn.MouseEnter:Connect(function()
			if not isSelected(it) then Tw(btn, 0.1, {BackgroundTransparency = 0.6}) end
		end)
		btn.MouseLeave:Connect(function()
			if not isSelected(it) then Tw(btn, 0.1, {BackgroundTransparency = 1}) end
		end)
		btn.MouseButton1Click:Connect(function()
			onPick(it)
			if multi then refresh() else ClosePopup(entry) end
		end)
	end
	local ap, asz, ovp = anchor.AbsolutePosition, anchor.AbsoluteSize, ov.AbsolutePosition
	local x = ap.X - ovp.X
	local y = ap.Y - ovp.Y + asz.Y + 4
	if y + listH > ov.AbsoluteSize.Y - 8 then y = ap.Y - ovp.Y - listH - 4 end
	f.Position = UDim2.fromOffset(x, y - 6)
	entry = PushPopup(f, function()
		Tw(f, 0.12, {GroupTransparency = 1})
		task.delay(0.14, function() f:Destroy() end)
		if onClose then onClose() end
	end)
	refresh()
	Tw(f, 0.18, {Position = UDim2.fromOffset(x, y), GroupTransparency = 0})
	return entry
end

-- janela "..." ao lado da funcao (aceita os mesmos componentes das secoes)
function Window:_newPanel(title)
	local win = self
	local panel = setmetatable({Window = win, Rows = {}, _n = 0}, Panel)
	local f = Create("CanvasGroup", {Name = "Panel", BackgroundColor3 = T.Popup, Size = UDim2.fromOffset(250, 0), AutomaticSize = Enum.AutomaticSize.Y, GroupTransparency = 1})
	Corner(f, 10)
	local content = Create("Frame", {BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = f})
	List(content, 0)
	local head = Text({Text = title or "Settings", FontFace = Bloxlose.Fonts.SemiBold, TextSize = 14, TextColor3 = T.TextMuted, Size = UDim2.new(1, 0, 0, 40), LayoutOrder = 1, Parent = content})
	Pad(head, 0, 0, 0, 18)
	Create("Frame", {BackgroundColor3 = T.Separator, Size = UDim2.new(1, 0, 0, 1), LayoutOrder = 2, Parent = content})
	local body = Create("Frame", {Name = "Body", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, LayoutOrder = 3, Parent = content})
	List(body, 0)
	Pad(body, 0, 0, 3, 0)
	Border(f, 10)
	panel.Frame, panel.Body = f, body
	return panel
end

function Panel:Open(anchor)
	if self.Entry then ClosePopup(self.Entry) return end
	local f = self.Frame
	f.GroupTransparency = 1
	local entry
	entry = PushPopup(f, function()
		if self.Entry == entry then self.Entry = nil end
		Tw(f, 0.12, {GroupTransparency = 1})
		task.delay(0.14, function() if not self.Entry then f.Parent = nil end end)
	end)
	self.Entry = entry
	local ov = State.Overlay
	local ap, asz, ovp, osz = anchor.AbsolutePosition, anchor.AbsoluteSize, ov.AbsolutePosition, ov.AbsoluteSize
	local x = ap.X + asz.X + 10 - ovp.X
	if x + 250 > osz.X - 8 then x = ap.X - 260 - ovp.X end
	x = math.max(8, x)
	local y = ap.Y - ovp.Y - 4
	f.Position = UDim2.fromOffset(x - 10, y)
	task.spawn(function()
		RunService.Heartbeat:Wait()
		local h = f.AbsoluteSize.Y
		local yy = math.max(8, math.min(y, osz.Y - h - 8))
		Tw(f, 0.2, {Position = UDim2.fromOffset(x, yy), GroupTransparency = 0})
	end)
end

function Panel:Close()
	if self.Entry then ClosePopup(self.Entry) end
end

-- seletor de cor: quadrado saturacao/brilho + barra de matiz + hex.
-- O eixo vertical do quadrado usa o hit-test da propria UI (faixas finas): nao depende da posicao do mouse na tela.
function Window:_openPicker(anchor, color, cb)
	local win = self
	if self._pickerEntry then
		local same = self._pickerAnchor == anchor
		ClosePopup(self._pickerEntry)
		if same then return end
	end
	local W, H = 232, 246
	local SVW, SVH, ROWS = 204, 144, 48
	local h, s, v = color:ToHSV()
	local f = Create("CanvasGroup", {Name = "ColorPicker", BackgroundColor3 = T.Popup, Size = UDim2.fromOffset(W, H), GroupTransparency = 1})
	Corner(f, 10)
	Border(f, 10)
	local conns = {}

	-- quadrado S/V
	local sv = Create("Frame", {BackgroundColor3 = Color3.fromHSV(h, 1, 1), Position = UDim2.fromOffset(14, 14), Size = UDim2.fromOffset(SVW, SVH), Parent = f})
	Corner(sv, 8)
	local white = Create("Frame", {BackgroundColor3 = Color3.new(1, 1, 1), Size = UDim2.fromScale(1, 1), Parent = sv})
	Corner(white, 8)
	Create("UIGradient", {Rotation = 0, Transparency = NumberSequence.new(0, 1), Parent = white})
	local black = Create("Frame", {BackgroundColor3 = Color3.new(0, 0, 0), Size = UDim2.fromScale(1, 1), Parent = sv})
	Corner(black, 8)
	Create("UIGradient", {Rotation = 90, Transparency = NumberSequence.new(1, 0), Parent = black})
	local ring = Create("Frame", {BackgroundTransparency = 1, AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(16, 16), ZIndex = 8, Parent = sv})
	Round(ring)
	Stroke(ring, Color3.new(1, 1, 1), 2.5, 0)
	local ringIn = Create("Frame", {BackgroundTransparency = 1, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(16, 16), ZIndex = 8, Parent = ring})
	Round(ringIn)
	Stroke(ringIn, Color3.fromRGB(20, 20, 22), 1, 0.35)

	-- barra de matiz
	local hue = Create("Frame", {BackgroundColor3 = Color3.new(1, 1, 1), Position = UDim2.fromOffset(14, 14 + SVH + 14), Size = UDim2.fromOffset(SVW, 12), Parent = f})
	Corner(hue, 6)
	local keys = {}
	for i = 0, 6 do table.insert(keys, ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(math.min(i / 6, 0.9999), 1, 1))) end
	Create("UIGradient", {Color = ColorSequence.new(keys), Parent = hue})
	local hknob = Create("Frame", {BackgroundColor3 = Color3.new(1, 1, 1), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.fromOffset(16, 16), ZIndex = 3, Parent = hue})
	Round(hknob)
	Stroke(hknob, T.Popup, 2, 0)
	local hhit = Create("TextButton", {Text = "", BackgroundTransparency = 1, Position = UDim2.fromOffset(8, 14 + SVH + 8), Size = UDim2.fromOffset(SVW + 12, 24), ZIndex = 4, Parent = f})

	-- preview + hex
	local rowY = 14 + SVH + 14 + 12 + 16
	local preview = Create("Frame", {BackgroundColor3 = color, Position = UDim2.fromOffset(14, rowY), Size = UDim2.fromOffset(34, 34), Parent = f})
	Corner(preview, 8)
	local hexField = Create("Frame", {BackgroundColor3 = T.Field, Position = UDim2.fromOffset(58, rowY), Size = UDim2.new(1, -72, 0, 34), Parent = f})
	Corner(hexField, 7)
	local hexStroke = Stroke(hexField, T.FieldStroke, 1, 0)
	local hexBox = Create("TextBox", {
		BackgroundTransparency = 1, ClearTextOnFocus = false, Text = "", PlaceholderText = "#RRGGBB", PlaceholderColor3 = T.TextDim,
		TextColor3 = T.Text, FontFace = Bloxlose.Fonts.Medium, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(12, 0), Size = UDim2.new(1, -24, 1, 0), Parent = hexField,
	})

	local function refresh(skipHex)
		local c = Color3.fromHSV(h, s, v)
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		ring.Position = UDim2.fromOffset(s * SVW, (1 - v) * SVH)
		hknob.Position = UDim2.new(h, 0, 0.5, 0)
		hknob.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		preview.BackgroundColor3 = c
		if not skipHex then hexBox.Text = "#" .. c:ToHex():upper() end
		if cb then cb(c) end
	end

	-- quadrado: X pelo mouse; Y pela faixa que o ponteiro esta (MouseEnter de cada faixa)
	local curRow = math.clamp(math.floor((1 - v) * (ROWS - 1) + 1.5), 1, ROWS)
	local svDrag, hueDrag = false, false
	local function pickSV()
		local x = UserInputService:GetMouseLocation().X
		s = math.clamp((x - sv.AbsolutePosition.X) / math.max(sv.AbsoluteSize.X, 1), 0, 1)
		v = 1 - (curRow - 1) / (ROWS - 1)
		refresh()
	end
	local function pickHue()
		local x = UserInputService:GetMouseLocation().X
		h = math.clamp((x - hue.AbsolutePosition.X) / math.max(hue.AbsoluteSize.X, 1), 0, 0.9999)
		refresh()
	end
	local strips = Create("Frame", {BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), ZIndex = 5, Parent = sv})
	for i = 1, ROWS do
		local b = Create("TextButton", {
			Name = "Row" .. i, Text = "", BackgroundTransparency = 1, Position = UDim2.new(0, 0, (i - 1) / ROWS, 0),
			Size = UDim2.new(1, 0, 1 / ROWS, 1), ZIndex = 5, Parent = strips,
		})
		b.MouseEnter:Connect(function()
			curRow = i
			if svDrag then pickSV() end
		end)
		b.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				curRow = i
				svDrag = true
				pickSV()
			end
		end)
	end
	hhit.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			hueDrag = true
			pickHue()
		end
	end)
	table.insert(conns, UserInputService.InputChanged:Connect(function(input)
		if input.UserInputType ~= Enum.UserInputType.MouseMovement and input.UserInputType ~= Enum.UserInputType.Touch then return end
		if svDrag then pickSV() elseif hueDrag then pickHue() end
	end))
	table.insert(conns, UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			svDrag, hueDrag = false, false
		end
	end))
	hexBox.Focused:Connect(function() Tw(hexStroke, 0.15, {Color = win.Accent}) end)
	hexBox.FocusLost:Connect(function()
		Tw(hexStroke, 0.15, {Color = T.FieldStroke})
		local c = ParseColor(hexBox.Text)
		if c then h, s, v = c:ToHSV() curRow = math.clamp(math.floor((1 - v) * (ROWS - 1) + 1.5), 1, ROWS) end
		refresh()
	end)
	refresh()

	local ov = State.Overlay
	local ap, asz, ovp, osz = anchor.AbsolutePosition, anchor.AbsoluteSize, ov.AbsolutePosition, ov.AbsoluteSize
	local x = math.max(8, math.min(ap.X - ovp.X + asz.X - W, osz.X - W - 8))
	local y = ap.Y - ovp.Y + asz.Y + 8
	if y + H > osz.Y - 8 then y = ap.Y - ovp.Y - H - 8 end
	f.Position = UDim2.fromOffset(x, y - 6)
	local entry
	entry = PushPopup(f, function()
		for _, cn in ipairs(conns) do cn:Disconnect() end
		if self._pickerEntry == entry then self._pickerEntry = nil end
		Tw(f, 0.12, {GroupTransparency = 1})
		task.delay(0.14, function() f:Destroy() end)
	end)
	self._pickerEntry, self._pickerAnchor = entry, anchor
	Tw(f, 0.18, {Position = UDim2.fromOffset(x, y), GroupTransparency = 0})
end

----------------------------------------------------------------------
-- Componentes (valem para Section e para a janela "...")
----------------------------------------------------------------------
local Comp = {}

function Comp._next(self)
	self._n = self._n + 1
	return self._n
end

-- linha com separador no topo (o separador da primeira linha visivel e escondido)
function Comp._row(self, height, title, clickable)
	local class = clickable and "TextButton" or "Frame"
	local props = {Name = "Row", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, height), LayoutOrder = self:_next(), Parent = self.Body}
	if clickable then props.Text = "" end
	local row = Create(class, props)
	local sep = Create("Frame", {Name = "Sep", BackgroundColor3 = T.Separator, Size = UDim2.new(1, 0, 0, 1), Visible = #self.Rows > 0, Parent = row})
	table.insert(self.Rows, {Frame = row, Sep = sep, Title = (title or ""):lower()})
	return row
end

local function RowLabel(row, title, rightSpace)
	return Text({Text = title, TextSize = 15, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(19, 0), Size = UDim2.new(1, -(19 + (rightSpace or 130)), 1, 0), Parent = row})
end

local function RightBox(row)
	local right = Create("Frame", {
		Name = "Right", BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -18, 0.5, 0),
		Size = UDim2.new(0, 0, 0, 24), AutomaticSize = Enum.AutomaticSize.X, Parent = row,
	})
	local l = List(right, 12, Enum.FillDirection.Horizontal)
	l.VerticalAlignment = Enum.VerticalAlignment.Center
	return right
end

local function MakeSwatch(win, parent, order, color, cb)
	local btn = Create("TextButton", {Name = "Swatch", Text = "", BackgroundColor3 = color, Size = UDim2.fromOffset(20, 20), LayoutOrder = order, Parent = parent})
	Corner(btn, 5)
	local obj = {Color = color, Button = btn}
	function obj:Set(c, silent)
		self.Color = c
		btn.BackgroundColor3 = c
		if not silent and cb then task.spawn(cb, c) end
	end
	function obj:Get() return self.Color end
	btn.MouseButton1Click:Connect(function()
		win:_openPicker(btn, obj.Color, function(c) obj:Set(c) end)
	end)
	return obj
end

-- Toggle (+ cor + janela "...") ------------------------------------------
function Comp:CreateToggle(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Toggle"
	local row = self:_row(40, title, true)
	RowLabel(row, title, 150)
	local right = RightBox(row)
	local sw = Create("Frame", {Name = "Switch", BackgroundColor3 = T.ToggleOff, Size = UDim2.fromOffset(34, 20), LayoutOrder = 3, Parent = right})
	Round(sw)
	local swStroke = Stroke(sw, T.CardStroke, 1, 0)
	local knob = Create("Frame", {BackgroundColor3 = T.ToggleKnobOff, AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0), Size = UDim2.fromOffset(14, 14), Parent = sw})
	Round(knob)

	local on = o.State == true
	local function paint(animate)
		local g = {BackgroundColor3 = on and win.Accent or T.ToggleOff}
		local k = {Position = UDim2.new(0, on and 17 or 3, 0.5, 0), BackgroundColor3 = on and T.ToggleKnobOn or T.ToggleKnobOff}
		if animate then
			Tw(sw, 0.18, g)
			Tw(knob, 0.2, k)
			Tw(swStroke, 0.18, {Transparency = on and 1 or 0})
		else
			for p, val in pairs(g) do sw[p] = val end
			for p, val in pairs(k) do knob[p] = val end
			swStroke.Transparency = on and 1 or 0
		end
	end
	paint(false)
	win:Bind(function() if on then sw.BackgroundColor3 = win.Accent end end)

	local obj = {Row = row}
	function obj:Set(v, silent)
		v = v and true or false
		if v == on then return end
		on = v
		paint(true)
		if not silent and o.Callback then task.spawn(o.Callback, on) end
	end
	function obj:Get() return on end
	row.MouseButton1Click:Connect(function() obj:Set(not on) end)

	function obj:AddColor(c)
		c = c or {}
		obj.Color = MakeSwatch(win, right, 2, ParseColor(c.Default) or Color3.fromRGB(255, 114, 114), c.Callback)
		return obj.Color
	end
	function obj:AddSettings(stitle)
		if obj.Settings then return obj.Settings end
		local dots = Create("TextButton", {Name = "Dots", Text = "", BackgroundTransparency = 1, Size = UDim2.fromOffset(22, 20), LayoutOrder = 1, Parent = right})
		local ic = MakeIcon(dots, "dots", 18, T.TextMuted)
		dots.MouseEnter:Connect(function() ic.SetColor(T.Text, true) end)
		dots.MouseLeave:Connect(function() ic.SetColor(T.TextMuted, true) end)
		local panel = win:_newPanel(stitle or title)
		dots.MouseButton1Click:Connect(function() panel:Open(row) end)
		obj.Settings = panel
		return panel
	end
	if o.Color then obj:AddColor(type(o.Color) == "table" and o.Color or {Default = o.Color}) end
	if o.Settings then obj:AddSettings(type(o.Settings) == "string" and o.Settings or title) end
	return obj
end

-- Slider -------------------------------------------------------------------
function Comp:CreateSlider(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Slider"
	local row = self:_row(40, title, false)
	local min, max = o.Min or o.MinValue or 0, o.Max or o.MaxValue or 100
	local decimals = o.Decimals or 1
	local inc = o.Increment or (10 ^ -decimals)
	local suffix = o.Suffix or ""
	local fmt = "%." .. decimals .. "f"
	RowLabel(row, title, 190)
	local track = Create("Frame", {BackgroundColor3 = T.Track, Position = UDim2.new(0.4, 0, 0.5, -2), Size = UDim2.new(0.6, -76, 0, 4), Parent = row})
	Round(track)
	local fill = Create("Frame", {BackgroundColor3 = win.Accent, Size = UDim2.fromScale(0, 1), Parent = track})
	Round(fill)
	local knob = Create("Frame", {BackgroundColor3 = T.Knob, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(1, 0, 0.5, 0), Size = UDim2.fromOffset(12, 12), ZIndex = 3, Parent = fill})
	Round(knob)
	win:Bind(function(c) fill.BackgroundColor3 = c end)
	local field = Create("Frame", {BackgroundColor3 = T.Field, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(58, 22), Parent = row})
	Corner(field, 4)
	local fstroke = Stroke(field, T.FieldStroke, 1, 0)
	local vbox = Create("TextBox", {
		BackgroundTransparency = 1, ClearTextOnFocus = false, Text = "", TextColor3 = T.TextMuted, FontFace = Bloxlose.Fonts.Medium,
		TextSize = 11, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1), Parent = field,
	})
	local hit = Create("TextButton", {Text = "", BackgroundTransparency = 1, Position = UDim2.new(0.4, -8, 0.5, -14), Size = UDim2.new(0.6, -60, 0, 28), ZIndex = 4, Parent = row})

	local value = math.clamp(o.Default or o.Value or min, min, max)
	local function render(animate)
		vbox.Text = string.format(fmt, value) .. suffix
		local r = (max > min) and (value - min) / (max - min) or 0
		if animate then Tw(fill, 0.08, {Size = UDim2.fromScale(r, 1)}, Enum.EasingStyle.Quad) else fill.Size = UDim2.fromScale(r, 1) end
	end
	render(false)

	local obj = {Row = row}
	function obj:Set(v, silent)
		v = math.clamp(math.floor((v - min) / inc + 0.5) * inc + min, min, max)
		if v == value then render(true) return end
		value = v
		render(true)
		if not silent and o.Callback then task.spawn(o.Callback, value) end
	end
	function obj:Get() return value end

	local dragging = false
	local function update()
		local x = UserInputService:GetMouseLocation().X
		obj:Set(min + (max - min) * math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1))
	end
	hit.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			Tw(knob, 0.12, {Size = UDim2.fromOffset(14, 14)})
			update()
		end
	end)
	win:_c(UserInputService.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then update() end
	end))
	win:_c(UserInputService.InputEnded:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
			dragging = false
			Tw(knob, 0.12, {Size = UDim2.fromOffset(12, 12)})
		end
	end))
	vbox.Focused:Connect(function() Tw(fstroke, 0.15, {Color = win.Accent}) end)
	vbox.FocusLost:Connect(function()
		Tw(fstroke, 0.15, {Color = T.FieldStroke})
		local n = tonumber((vbox.Text:gsub("[^%d%.%-]", "")))
		if n then obj:Set(n) else render(false) end
	end)
	return obj
end

-- Dropdown: Mode = "Unique" (1 opcao) ou "Multi" (varias).
-- Cores: Color = {Default, Callback} (swatch ao lado do dropdown) e/ou itens com cor:
--   Items = {"A", {Name = "B", Color = Color3...}}   |   ItemColors = true deixa a cor de cada item editavel
function Comp:CreateDropdown(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Dropdown"
	local multi = (o.Mode == "Multi") or o.Multi == true
	local editable = o.ItemColors == true

	local items, colors = {}, {}
	local function load(list)
		items, colors = {}, {}
		for _, it in ipairs(list or {}) do
			if type(it) == "table" then
				local name = it.Name or it.Title or tostring(it[1])
				table.insert(items, name)
				colors[name] = ParseColor(it.Color)
			else
				table.insert(items, it)
			end
		end
		if editable then
			for _, name in ipairs(items) do
				if not colors[name] then colors[name] = win.Accent end
			end
		end
	end
	load(o.Items or o.Options)

	local row = self:_row(40, title, true)
	RowLabel(row, title, 190)
	local right = RightBox(row)
	local box = Create("Frame", {Name = "Box", BackgroundColor3 = T.Field, LayoutOrder = 2, Size = UDim2.fromOffset(o.Width or 140, 24), Parent = right})
	Corner(box, 5)
	local boxStroke = Stroke(box, T.FieldStroke, 1, 0)
	local dotsHolder = Create("Frame", {BackgroundTransparency = 1, Position = UDim2.fromOffset(10, 0), Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X, Parent = box})
	local dl = List(dotsHolder, 3, Enum.FillDirection.Horizontal)
	dl.VerticalAlignment = Enum.VerticalAlignment.Center
	local label = Text({Text = "", TextSize = 13, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -30, 1, 0), Parent = box})
	local chev = Chevron(box, T.Text, 11)
	chev.Frame.Position = UDim2.new(1, -13, 0.5, 0)

	local selected = {}
	if multi then
		for _, v in ipairs(type(o.Default) == "table" and o.Default or {}) do selected[v] = true end
	else
		selected[o.Default or items[1]] = true
	end
	local function selectedList()
		local list = {}
		for _, it in ipairs(items) do if selected[it] then table.insert(list, it) end end
		return list
	end
	local function render()
		local list = selectedList()
		label.Text = (#list == 0) and (multi and "None" or "") or table.concat(list, ", ")
		-- bolinhas com as cores dos itens selecionados (ate 3)
		for _, ch in ipairs(dotsHolder:GetChildren()) do
			if ch:IsA("Frame") then ch:Destroy() end
		end
		local shown = 0
		for _, it in ipairs(list) do
			if colors[it] and shown < 3 then
				shown = shown + 1
				local d = Create("Frame", {BackgroundColor3 = colors[it], Size = UDim2.fromOffset(10, 10), LayoutOrder = shown, Parent = dotsHolder})
				Corner(d, 3)
			end
		end
		local off = shown > 0 and (shown * 13 + 7) or 0
		label.Position = UDim2.fromOffset(10 + off, 0)
		label.Size = UDim2.new(1, -(30 + off), 1, 0)
	end
	render()

	local obj = {Row = row, Colors = colors}
	local function value()
		if multi then return selectedList() end
		return selectedList()[1]
	end
	function obj:Get() return value() end
	function obj:Set(v, silent)
		selected = {}
		if multi then for _, x in ipairs(type(v) == "table" and v or {v}) do selected[x] = true end else selected[v] = true end
		render()
		if not silent and o.Callback then task.spawn(o.Callback, value()) end
	end
	function obj:SetItems(list) load(list) obj.Colors = colors render() end
	function obj:GetItemColor(name) return colors[name] end
	function obj:SetItemColor(name, c)
		colors[name] = ParseColor(c)
		render()
	end
	-- uma cor para o dropdown inteiro (swatch ao lado da caixa)
	function obj:AddColor(c)
		c = c or {}
		obj.Color = MakeSwatch(win, right, 1, ParseColor(c.Default) or Color3.fromRGB(255, 114, 114), c.Callback)
		return obj.Color
	end
	if o.Color then obj:AddColor(type(o.Color) == "table" and o.Color or {Default = o.Color}) end

	local open = false
	row.MouseButton1Click:Connect(function()
		if open then return end
		open = true
		chev.Flip(true)
		boxStroke.Color = win.Accent
		boxStroke.Thickness = 1.5
		win:_openList(box, items, function(it) return selected[it] == true end, multi, function(it)
			if multi then selected[it] = (not selected[it]) or nil else selected = {[it] = true} end
			render()
			if o.Callback then task.spawn(o.Callback, value()) end
		end, function()
			open = false
			chev.Flip(false)
			Tw(boxStroke, 0.15, {Color = T.FieldStroke, Thickness = 1})
		end, {
			GetColor = function(it) return colors[it] end,
			Editable = editable,
			OnColor = function(it, col)
				colors[it] = col
				render()
				if o.ColorCallback then task.spawn(o.ColorCallback, it, col) end
			end,
		})
	end)
	return obj
end

-- ColorPicker (so a cor) --------------------------------------------------
function Comp:CreateColorPicker(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Color"
	local row = self:_row(40, title, false)
	RowLabel(row, title, 70)
	local right = RightBox(row)
	local sw = MakeSwatch(win, right, 1, ParseColor(o.Default) or Color3.fromRGB(255, 114, 114), o.Callback)
	sw.Row = row
	return sw
end

-- Button ---------------------------------------------------------------------
function Comp:CreateButton(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Button"
	local row = self:_row(44, title, false)
	local btn = Create("TextButton", {Text = "", BackgroundColor3 = T.Item, Position = UDim2.fromOffset(16, 9), Size = UDim2.new(1, -32, 0, 26), Parent = row})
	Corner(btn, 6)
	Stroke(btn, T.CardStroke, 1, 0)
	local label = Text({Text = title, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1), Parent = btn})
	btn.MouseEnter:Connect(function() Tw(btn, 0.12, {BackgroundColor3 = Lighten(T.Item, 0.06)}) end)
	btn.MouseLeave:Connect(function() Tw(btn, 0.12, {BackgroundColor3 = T.Item}) end)
	btn.MouseButton1Down:Connect(function() Tw(btn, 0.06, {BackgroundColor3 = win.Accent}) end)
	btn.MouseButton1Up:Connect(function() Tw(btn, 0.15, {BackgroundColor3 = Lighten(T.Item, 0.06)}) end)
	btn.MouseButton1Click:Connect(function() if o.Callback then task.spawn(o.Callback) end end)
	local obj = {Row = row}
	function obj:SetTitle(t) label.Text = t end
	return obj
end

-- Input ----------------------------------------------------------------------
function Comp:CreateInput(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Input"
	local row = self:_row(40, title, false)
	RowLabel(row, title, 170)
	local box = Create("Frame", {BackgroundColor3 = T.Field, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -18, 0.5, 0), Size = UDim2.fromOffset(o.Width or 140, 24), Parent = row})
	Corner(box, 5)
	local st = Stroke(box, T.FieldStroke, 1, 0)
	local tb = Create("TextBox", {
		BackgroundTransparency = 1, ClearTextOnFocus = false, Text = o.Default or "", PlaceholderText = o.Placeholder or "Type...", PlaceholderColor3 = T.TextDim,
		TextColor3 = T.Text, FontFace = Bloxlose.Fonts.Medium, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -20, 1, 0), Parent = box,
	})
	tb.Focused:Connect(function() Tw(st, 0.15, {Color = win.Accent}) end)
	tb.FocusLost:Connect(function()
		Tw(st, 0.15, {Color = T.FieldStroke})
		if o.Callback then task.spawn(o.Callback, tb.Text) end
	end)
	local obj = {Row = row}
	function obj:Get() return tb.Text end
	function obj:Set(v) tb.Text = tostring(v) end
	return obj
end

-- Keybind --------------------------------------------------------------------
function Comp:CreateKeybind(o)
	o = o or {}
	local win = self.Window
	local title = o.Title or "Keybind"
	local row = self:_row(40, title, false)
	RowLabel(row, title, 120)
	local btn = Create("TextButton", {Text = "", BackgroundColor3 = T.Field, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -18, 0.5, 0), Size = UDim2.fromOffset(76, 24), Parent = row})
	Corner(btn, 5)
	local st = Stroke(btn, T.FieldStroke, 1, 0)
	local label = Text({Text = "", TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromScale(1, 1), Parent = btn})
	local key = o.Default
	local listening = false
	local function show() label.Text = key and KeyName(key) or "None" end
	show()
	btn.MouseButton1Click:Connect(function()
		if listening then return end
		listening = true
		Tw(st, 0.15, {Color = win.Accent})
		task.spawn(function()
			local n = 0
			while listening do
				n = n % 3 + 1
				label.Text = string.rep(".", n)
				task.wait(0.4)
			end
		end)
		local conn
		conn = UserInputService.InputBegan:Connect(function(input)
			local k = InputKey(input)
			if not k then return end
			conn:Disconnect()
			if k == Enum.KeyCode.Escape or k == Enum.KeyCode.Backspace then k = nil end
			key = k
			task.delay(0.1, function() listening = false end)
			show()
			Tw(st, 0.15, {Color = T.FieldStroke})
			if o.Changed then task.spawn(o.Changed, key) end
		end)
	end)
	win:_c(UserInputService.InputBegan:Connect(function(input)
		if listening or not key or UserInputService:GetFocusedTextBox() then return end
		if InputKey(input) == key and o.Callback then task.spawn(o.Callback, key) end
	end))
	local obj = {Row = row}
	function obj:Get() return key end
	function obj:Set(k) key = k show() end
	return obj
end

-- Label ----------------------------------------------------------------------
function Comp:CreateLabel(o)
	if type(o) == "string" then o = {Title = o} end
	o = o or {}
	local row = self:_row(34, o.Title, false)
	local l = Text({Text = o.Title or "", TextSize = 14, TextColor3 = T.TextMuted, TextTruncate = Enum.TextTruncate.AtEnd, Position = UDim2.fromOffset(19, 0), Size = UDim2.new(1, -38, 1, 0), Parent = row})
	local obj = {Row = row}
	function obj:Set(t) l.Text = t end
	return obj
end

Comp.CreateToogle = Comp.CreateToggle
for k, v in pairs(Comp) do
	Section[k] = v
	Panel[k] = v
end

return Bloxlose
