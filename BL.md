--[[
	Bloxlose - Roblox UI Library (Luau)
	Arquivo unico. Funciona em executor e no Studio (LocalScript).

	local Lib = loadstring(readfile("Bloxlose.lua"))()
	local Window = Lib:CreateWindow({ Title = "Bloxlose", Subtitle = "Roblox - Internal" })

	local Aim = Window:AddCategory("AIM")
	local Rage = Aim:AddTab({ Name = "Rage", Icon = "crosshair" })
	local Legit = Aim:AddTab({ Name = "Legit", Icon = "mouse-pointer-click" })

	local Common = Window:AddCategory("COMMON")
	local Visuals = Common:AddGroup({ Name = "Visuals", Icon = "image" })
	local Players = Visuals:AddTab({ Name = "Players", Icon = "user" })
	local World = Visuals:AddTab({ Name = "World", Icon = "globe" })
	local Misc = Common:AddTab({ Name = "Miscellaneous", Icon = "layers" })

	local Card = Rage:AddCard({ Title = "Silent Aim" })
	local t = Card:AddToggle({ Name = "Enabled", Default = true, Callback = print })
	t.Popup:AddSlider({ Name = "Hit Chance", Min = 0, Max = 100, Default = 50 })

	Icones (Lucide, igual a Obsidian): Icon = "home" | 123456789 | "rbxassetid://..."
]]

local Players_ = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local GuiService = game:GetService("GuiService")

local LocalPlayer = Players_.LocalPlayer

-- ====================================================================
-- TEMA
-- ====================================================================
local T = {
	Accent = Color3.fromHex("3E86FF"),
	Background = Color3.fromHex("0B0B0D"),
	Sidebar = Color3.fromHex("0E0E11"),
	Card = Color3.fromHex("131316"),
	Field = Color3.fromHex("1C1C20"),
	FieldHover = Color3.fromHex("242428"),
	Chip = Color3.fromHex("1E1E22"),
	Row = Color3.fromHex("222226"),
	RowHover = Color3.fromHex("2A2A30"),
	Popup = Color3.fromHex("18181B"),
	Track = Color3.fromHex("2A2A2E"),
	Stroke = Color3.fromHex("232327"),
	Text = Color3.fromRGB(245, 245, 248),
	Sub = Color3.fromRGB(205, 205, 212),
	Dim = Color3.fromRGB(140, 140, 148),
	Dimmer = Color3.fromRGB(92, 92, 100),
}
T.AccentSoft = T.Accent:Lerp(Color3.new(1, 1, 1), 0.38)
T.SelectBG = T.Accent:Lerp(T.Sidebar, 0.78)

local FONT, BOLD = Enum.Font.GothamMedium, Enum.Font.GothamBold

local Lib = { Theme = T, Icons = {}, SidebarTransparency = 0.6, DefaultSize = Vector2.new(900, 720) }
local Window, Category, Group, Tab, Card = {}, {}, {}, {}, {}
for _, c in ipairs({ Window, Category, Group, Tab, Card }) do
	c.__index = c
end

-- ====================================================================
-- HELPERS
-- ====================================================================
local function new(class, props, kids)
	local o = Instance.new(class)
	local parent
	for k, v in pairs(props or {}) do
		if k == "Parent" then
			parent = v
		else
			o[k] = v
		end
	end
	for _, k in ipairs(kids or {}) do
		k.Parent = o
	end
	o.Parent = parent
	return o
end

local function corner(r)
	return new("UICorner", { CornerRadius = UDim.new(0, r) })
end

local function pill()
	return new("UICorner", { CornerRadius = UDim.new(1, 0) })
end

local function stroke(color, thickness, transparency)
	return new("UIStroke", {
		Color = color,
		Thickness = thickness or 1,
		Transparency = transparency or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	})
end

local function listLayout(padding, dir)
	return new("UIListLayout", {
		Padding = UDim.new(0, padding or 0),
		FillDirection = dir or Enum.FillDirection.Vertical,
		SortOrder = Enum.SortOrder.LayoutOrder,
	})
end

local function pad(l, t, r, b)
	return new("UIPadding", {
		PaddingLeft = UDim.new(0, l),
		PaddingTop = UDim.new(0, t),
		PaddingRight = UDim.new(0, r),
		PaddingBottom = UDim.new(0, b),
	})
end

local function tween(o, t, props, style, dir)
	local tw = TweenService:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), props)
	tw:Play()
	return tw
end

local function go(o, t, props, instant, style)
	if instant then
		for k, v in pairs(props) do
			o[k] = v
		end
		return
	end
	return tween(o, t, props, style)
end

local function label(parent, text, size, font, color, extra)
	local l = new("TextLabel", {
		BackgroundTransparency = 1,
		Text = text,
		TextSize = size,
		Font = font,
		TextColor3 = color,
		TextXAlignment = Enum.TextXAlignment.Left,
		Size = UDim2.fromScale(1, 1),
		Parent = parent,
	})
	for k, v in pairs(extra or {}) do
		l[k] = v
	end
	return l
end

local function fire(cb, ...)
	if not cb then
		return
	end
	task.spawn(function(...)
		local ok, err = pcall(cb, ...)
		if not ok then
			warn("[Bloxlose] callback: " .. tostring(err))
		end
	end, ...)
end

local function pressFx(btn, depth)
	local sc = new("UIScale", { Parent = btn })
	depth = depth or 0.95
	btn.MouseButton1Down:Connect(function()
		tween(sc, 0.07, { Scale = depth })
	end)
	local function up()
		tween(sc, 0.22, { Scale = 1 }, Enum.EasingStyle.Back)
	end
	btn.MouseButton1Up:Connect(up)
	btn.MouseLeave:Connect(up)
	return sc
end

Lib._moff = Vector2.zero

local function rawViewport()
	local c = workspace.CurrentCamera
	return c and c.ViewportSize or Vector2.new(1280, 720)
end

local function viewport()
	return rawViewport() + Lib._moff
end

local function mousePos()
	return UIS:GetMouseLocation() + Lib._moff
end

local function calibrate(obj)
	local a, sz = obj.AbsolutePosition, obj.AbsoluteSize
	if sz.Y > 40 or sz.Y <= 0 then
		return
	end
	local raw = UIS:GetMouseLocation()
	local inset = GuiService:GetGuiInset().Y
	if inset <= 0 then
		inset = 36
	end
	for _, oy in ipairs({ 0, -inset, inset }) do
		local y = raw.Y + oy
		if y >= a.Y and y <= a.Y + sz.Y then
			Lib._moff = Vector2.new(0, oy)
			return
		end
	end
end

local function inside(o, p)
	local a, s = o.AbsolutePosition, o.AbsoluteSize
	return p.X >= a.X and p.X <= a.X + s.X and p.Y >= a.Y and p.Y <= a.Y + s.Y
end

local function realHit(o, p)
	if not o.Visible or not inside(o, p) then
		return false
	end
	local a = o.Parent
	while a and a:IsA("GuiObject") do
		if not a.Visible then
			return false
		end
		if (a:IsA("ScrollingFrame") or a.ClipsDescendants) and not inside(a, p) then
			return false
		end
		a = a.Parent
	end
	return true
end

-- ====================================================================
-- ICONES (Lucide, igual a Obsidian)
-- ====================================================================
local LUCIDE_URLS = {
	"https://raw.githubusercontent.com/deividcomsono/lucide-roblox-direct/refs/heads/main/source.lua",
	"https://github.com/latte-soft/lucide-roblox/releases/latest/download/lucide-roblox.luau",
}

function Lib:SetIconModule(m)
	self.IconModule = m
end

function Lib:LoadLucide()
	if self.IconModule then
		return true
	end
	local last
	for _, url in ipairs(LUCIDE_URLS) do
		local ok, mod = pcall(function()
			return loadstring(game:HttpGet(url))()
		end)
		if ok and type(mod) == "table" and mod.GetAsset then
			self.IconModule = mod
			return true
		end
		last = mod
	end
	warn("[Bloxlose] Lucide nao carregou (precisa de executor com HttpGet): " .. tostring(last))
	return false
end

local function applyImage(img, icon)
	if type(icon) == "string" and Lib.Icons[icon] ~= nil then
		icon = Lib.Icons[icon]
	end
	if type(icon) == "string" and Lib.IconModule then
		local pok, a = pcall(function()
			return Lib.IconModule.GetAsset((icon:gsub("^lucide:", "")))
		end)
		if pok and a then
			img.Image = a.Url or ("rbxassetid://" .. tostring(a.Id))
			img.ImageRectOffset = a.ImageRectOffset or Vector2.zero
			img.ImageRectSize = a.ImageRectSize or Vector2.zero
			return true
		end
	end
	if type(icon) == "number" or tostring(icon):match("^%d+$") then
		img.Image = "rbxassetid://" .. tostring(icon)
		return true
	elseif type(icon) == "string" and (icon:find("rbxasset") or icon:find("http")) then
		img.Image = icon
		return true
	end
	return false
end

local function makeIcon(parent, icon, size, color, pos, z)
	if icon == nil or icon == "" or icon == 0 then
		return nil
	end
	local img = new("ImageLabel", {
		BackgroundTransparency = 1,
		ImageColor3 = color,
		ScaleType = Enum.ScaleType.Fit,
		Size = UDim2.fromOffset(size, size),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = pos,
		ZIndex = z or 1,
		Parent = parent,
	})
	if not applyImage(img, icon) then
		img:Destroy()
		return nil
	end
	return img
end

local function tint(parts, color, instant)
	for _, p in ipairs(parts) do
		go(p[1], 0.15, { [p[2]] = color }, instant)
	end
end

-- seta: Rotation 180 = "^", 0 = "v"
local function drawChevron(parent, color, pos)
	local holder = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(10, 6),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = pos,
		Rotation = 180,
		Parent = parent,
	})
	local parts = {}
	for i, rot in ipairs({ 45, -45 }) do
		parts[i] = {
			new("Frame", {
				BackgroundColor3 = color,
				BorderSizePixel = 0,
				Size = UDim2.fromOffset(6, 1.6),
				AnchorPoint = Vector2.new(0.5, 0.5),
				Position = UDim2.fromOffset(i == 1 and 3 or 7, 3),
				Rotation = rot,
				Parent = holder,
			}),
			"BackgroundColor3",
		}
	end
	return holder, parts
end

local function drawSearch(parent, color, pos)
	local h = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(16, 16),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = pos,
		Parent = parent,
	})
	local ring = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(9, 9),
		Position = UDim2.fromOffset(2, 2),
		Parent = h,
	}, { pill() })
	local st = new("UIStroke", { Color = color, Thickness = 1.5, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = ring })
	local handle = new("Frame", {
		BackgroundColor3 = color,
		BorderSizePixel = 0,
		Size = UDim2.fromOffset(6, 1.6),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset(13, 13),
		Rotation = 45,
		Parent = h,
	})
	return h, { { st, "Color" }, { handle, "BackgroundColor3" } }
end

local function drawDots(parent, color, pos)
	local h = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(14, 4),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = pos,
		Parent = parent,
	})
	local parts = {}
	for i = 0, 2 do
		parts[#parts + 1] = {
			new("Frame", {
				BackgroundColor3 = color,
				BorderSizePixel = 0,
				Size = UDim2.fromOffset(3, 3),
				Position = UDim2.fromOffset(i * 5.5, 0.5),
				Parent = h,
			}, { pill() }),
			"BackgroundColor3",
		}
	end
	return h, parts
end

local function shortKey(k)
	if not k then
		return nil
	end
	if typeof(k) == "EnumItem" and k.EnumType == Enum.UserInputType then
		if k == Enum.UserInputType.MouseButton1 then return "MB1" end
		if k == Enum.UserInputType.MouseButton2 then return "MB2" end
		if k == Enum.UserInputType.MouseButton3 then return "MB3" end
		return k.Name
	end
	local n = k.Name:gsub("^Left", "L")
	n = n:gsub("^Right", "R")
	n = n:gsub("Control", "Ctrl")
	return n
end

local function bindMatches(key, input)
	if not key or not input then
		return false
	end
	if typeof(key) == "EnumItem" and key.EnumType == Enum.UserInputType then
		return input.UserInputType == key
	end
	return input.KeyCode == key
end

-- ====================================================================
-- GUI RAIZ
-- ====================================================================
local function getGui()
	if Lib._gui and Lib._gui.Parent then
		return Lib._gui
	end
	local gui = Instance.new("ScreenGui")
	gui.Name = "Bloxlose"
	gui.ResetOnSpawn = false
	gui.IgnoreGuiInset = true
	gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	gui.DisplayOrder = 999
	pcall(function()
		if gethui then
			gui.Parent = gethui()
		else
			gui.Parent = game:GetService("CoreGui")
		end
	end)
	if not gui.Parent then
		gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
	end
	Lib._gui = gui
	return gui
end

-- ====================================================================
-- POPUPS (pilha)
-- ====================================================================
function Window:_openPopup(p, parent)
	p.parent = parent
	local keep = {}
	local a = parent
	while a do
		keep[a] = true
		a = a.parent
	end
	for i = #self._stack, 1, -1 do
		local q = self._stack[i]
		if q and not keep[q] then
			q.Close()
		end
	end
	table.insert(self._stack, p)
end

function Window:_dropPopup(p)
	local idx = table.find(self._stack, p)
	if not idx then
		return
	end
	for i = #self._stack, idx + 1, -1 do
		local q = self._stack[i]
		if q then
			q.Close()
		end
	end
	local at = table.find(self._stack, p)
	if at then
		table.remove(self._stack, at)
	end
end

function Window:_closeAllPopups()
	for i = #self._stack, 1, -1 do
		local q = self._stack[i]
		if q then
			q.Close()
		end
	end
end

function Window:_clickOutside(m)
	local p = self._stack[#self._stack]
	while p and not p.Contains(m) do
		p.Close()
		p = self._stack[#self._stack]
	end
end

function Window:_anyPopupContains(m)
	for _, p in ipairs(self._stack) do
		if p.Contains(m) then
			return true
		end
	end
	return false
end

function Window:_connect(signal, fn)
	local c = signal:Connect(fn)
	table.insert(self._conns, c)
	return c
end

function Window:_reg(obj)
	table.insert(self._ui, obj)
	obj.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			calibrate(obj)
		end
	end)
	return obj
end

function Window:_overInteractive(p)
	for _, o in ipairs(self._ui) do
		if o.Parent and realHit(o, p) then
			return true
		end
	end
	return false
end

-- ====================================================================
-- KEYBIND BOX (teclado + MB1/MB2/MB3) - usado dentro das janelas de "..."
-- ====================================================================
local function keybindBox(win, parent, size, pos, anchor, default, onChange)
	local btn = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundColor3 = T.Field,
		Size = size,
		AnchorPoint = anchor,
		Position = pos,
		ZIndex = 3,
		Parent = parent,
	}, { corner(6), stroke(T.Stroke) })
	local st = parent:FindFirstChild(nil)
	local uiSt = btn:FindFirstChildOfClass("UIStroke")
	pressFx(btn, 0.94)
	local txt = label(btn, "none", 12, FONT, T.Dim, { TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 4 })
	win:_reg(btn)

	local obj = { Button = btn, Value = default, Waiting = false }
	local token, armedAt = 0, 0

	local function show()
		local n = shortKey(obj.Value)
		txt.Text = n or "none"
		txt.TextColor3 = n and T.Sub or T.Dim
	end

	function obj:Begin()
		if self.Waiting then
			return
		end
		self.Waiting = true
		token += 1
		armedAt = tick()
		local my = token
		tween(uiSt, 0.2, { Color = T.Accent })
		txt.TextColor3 = T.Accent
		task.spawn(function()
			local n = 1
			while obj.Waiting and token == my do
				txt.Text = string.rep(".", n)
				n = n % 3 + 1
				task.wait(0.7)
			end
		end)
	end
	function obj:Get()
		return self.Value
	end
	function obj:Set(k, silent)
		self.Value = k
		show()
		if not silent then
			fire(onChange, k)
		end
	end

	btn.MouseButton1Click:Connect(function()
		obj:Begin()
	end)
	btn.MouseButton2Click:Connect(function() end)
	btn.MouseEnter:Connect(function()
		if not obj.Waiting then
			tween(btn, 0.15, { BackgroundColor3 = T.FieldHover })
		end
	end)
	btn.MouseLeave:Connect(function()
		tween(btn, 0.15, { BackgroundColor3 = T.Field })
	end)
	win:_connect(UIS.InputBegan, function(input)
		if not obj.Waiting or tick() - armedAt < 0.08 then
			return
		end
		local kb = input.UserInputType == Enum.UserInputType.Keyboard
		local mb = input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.MouseButton2
			or input.UserInputType == Enum.UserInputType.MouseButton3
		if not (kb or mb) then
			return
		end
		obj.Waiting = false
		token += 1
		if kb then
			if input.KeyCode == Enum.KeyCode.Escape then
				obj.Value = nil
			elseif input.KeyCode ~= Enum.KeyCode.Unknown then
				obj.Value = input.KeyCode
			end
		else
			obj.Value = input.UserInputType
		end
		tween(uiSt, 0.2, { Color = T.Stroke })
		show()
		fire(onChange, obj.Value)
	end)
	show()
	return obj
end

-- ====================================================================
-- SWITCH (toggle) com animacao de "travel" leve
-- ====================================================================
local function buildSwitch(win, parent, pos, cb)
	local track = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundColor3 = T.Track,
		Size = UDim2.fromOffset(34, 18),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = pos,
		ZIndex = 3,
		Parent = parent,
	}, { pill() })
	local knob = new("Frame", {
		BackgroundColor3 = Color3.fromRGB(235, 235, 240),
		BorderSizePixel = 0,
		Size = UDim2.fromOffset(13, 13),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 10, 0.5, 0),
		Parent = track,
	}, { pill() })
	win:_reg(track)

	local obj = { Button = track, Value = false }
	function obj:Get()
		return self.Value
	end
	function obj:Set(v, silent, instant)
		v = not not v
		self.Value = v
		local dest = v and UDim2.new(1, -10, 0.5, 0) or UDim2.new(0, 10, 0.5, 0)
		local col = v and T.Accent or T.Track
		if instant then
			knob.Position = dest
			track.BackgroundColor3 = col
		else
			tween(track, 0.2, { BackgroundColor3 = col })
			tween(knob, 0.32, { Position = dest }, Enum.EasingStyle.Back)
			tween(knob, 0.1, { Size = UDim2.fromOffset(18, 13) }, Enum.EasingStyle.Quad).Completed:Connect(function()
				tween(knob, 0.24, { Size = UDim2.fromOffset(13, 13) }, Enum.EasingStyle.Back)
			end)
		end
		if not silent then
			fire(cb, v)
		end
	end
	track.MouseButton1Click:Connect(function()
		obj:Set(not obj.Value)
	end)
	return obj
end

-- ====================================================================
-- COLOR SWATCH + JANELA DO COLORPICKER
-- ====================================================================
local function colorSwatch(win, parent, o, parentPopup)
	local color = o.Default or Color3.new(1, 1, 1)
	local h, s, v = color:ToHSV()
	local sw = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundColor3 = color,
		Size = UDim2.fromOffset(28, 18),
		ZIndex = 3,
		Parent = parent,
	}, { corner(5), stroke(T.Stroke) })
	pressFx(sw, 0.92)
	win:_reg(sw)

	local PWID, PHEI = 196, 184
	local pop = new("CanvasGroup", {
		Visible = false,
		Active = true,
		BackgroundColor3 = T.Popup,
		GroupTransparency = 1,
		Size = UDim2.fromOffset(PWID, PHEI),
		Parent = win.Overlay,
	}, { corner(10), stroke(T.Stroke) })
	local popScale = new("UIScale", { Scale = 0.94, Parent = pop })

	local sv = new("Frame", {
		BackgroundColor3 = Color3.fromHSV(h, 1, 1),
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(14, 14),
		Size = UDim2.fromOffset(168, 100),
		Parent = pop,
	}, { corner(6) })
	new("Frame", {
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		Size = UDim2.fromScale(1, 1),
		Parent = sv,
	}, { corner(6), new("UIGradient", { Transparency = NumberSequence.new(0, 1) }) })
	new("Frame", {
		BackgroundColor3 = Color3.new(0, 0, 0),
		BorderSizePixel = 0,
		Size = UDim2.fromScale(1, 1),
		Parent = sv,
	}, { corner(6), new("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0) }) })
	local svCur = new("Frame", {
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Size = UDim2.fromOffset(12, 12),
		ZIndex = 5,
		Parent = sv,
	}, { pill(), stroke(Color3.new(1, 1, 1), 2) })

	local hb = new("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(14, 124),
		Size = UDim2.fromOffset(168, 10),
		Parent = pop,
	})
	local hues = {
		Color3.fromRGB(255, 0, 0), Color3.fromRGB(255, 255, 0), Color3.fromRGB(0, 255, 0),
		Color3.fromRGB(0, 255, 255), Color3.fromRGB(0, 0, 255), Color3.fromRGB(255, 0, 255),
		Color3.fromRGB(255, 0, 0),
	}
	for i = 1, 6 do
		new("Frame", {
			BackgroundColor3 = Color3.new(1, 1, 1),
			BorderSizePixel = 0,
			Position = UDim2.fromOffset((i - 1) * 28, 0),
			Size = UDim2.fromOffset(28, 10),
			Parent = hb,
		}, { new("UIGradient", { Color = ColorSequence.new(hues[i], hues[i + 1]) }) })
	end
	local hCur = new("Frame", {
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Size = UDim2.fromOffset(6, 16),
		ZIndex = 5,
		Parent = hb,
	}, { corner(3), stroke(Color3.new(0, 0, 0), 1, 0.5) })

	local prev = new("Frame", {
		BackgroundColor3 = color,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(14, 148),
		Size = UDim2.fromOffset(30, 22),
		Parent = pop,
	}, { corner(6), stroke(T.Stroke) })
	local hexWrap = new("Frame", {
		BackgroundColor3 = T.Field,
		Position = UDim2.fromOffset(52, 148),
		Size = UDim2.fromOffset(130, 22),
		Parent = pop,
	}, { corner(6), stroke(T.Stroke) })
	local hex = new("TextBox", {
		BackgroundTransparency = 1,
		Text = "",
		PlaceholderText = "HEX",
		PlaceholderColor3 = T.Dimmer,
		ClearTextOnFocus = false,
		Font = FONT,
		TextSize = 12,
		TextColor3 = T.Text,
		TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(10, 0),
		Size = UDim2.new(1, -20, 1, 0),
		Parent = hexWrap,
	})

	local obj = { Button = sw }
	local popup = {}
	local mode, isOpen, follow, flip, openColor = nil, false, nil, false, color

	local function paint()
		sw.BackgroundColor3 = color
		prev.BackgroundColor3 = color
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		if not hex:IsFocused() then
			hex.Text = string.upper(color:ToHex())
		end
	end
	local function setHSV(nh, ns, nv, silent)
		h, s, v = nh, ns, nv
		color = Color3.fromHSV(h, s, v)
		paint()
		if not silent then
			fire(o.Changed, color)
		end
	end
	local function step()
		local p, sz = sw.AbsolutePosition, sw.AbsoluteSize
		local x = flip and (p.X - PWID - 8) or (p.X + sz.X + 8)
		local y = math.clamp(p.Y - 20, 8, math.max(8, viewport().Y - PHEI - 8))
		pop.Position = UDim2.fromOffset(x, y)
		if mode then
			local m = mousePos()
			if mode == "sv" then
				setHSV(
					h,
					math.clamp((m.X - sv.AbsolutePosition.X) / sv.AbsoluteSize.X, 0, 1),
					1 - math.clamp((m.Y - sv.AbsolutePosition.Y) / sv.AbsoluteSize.Y, 0, 1)
				)
			else
				setHSV(math.clamp((m.X - hb.AbsolutePosition.X) / hb.AbsoluteSize.X, 0, 0.999), s, v)
			end
		end
		svCur.Position = UDim2.fromScale(s, 1 - v)
		hCur.Position = UDim2.fromScale(h, 0.5)
	end

	function popup.Contains(pt)
		return inside(sw, pt) or (pop.Visible and inside(pop, pt))
	end
	function popup.Close()
		if not isOpen then
			return
		end
		isOpen = false
		mode = nil
		if follow then
			follow:Disconnect()
			follow = nil
		end
		win:_dropPopup(popup)
		tween(pop, 0.16, { GroupTransparency = 1 })
		tween(popScale, 0.16, { Scale = 0.94 })
		task.delay(0.18, function()
			if not isOpen then
				pop.Visible = false
			end
		end)
		if color ~= openColor then
			fire(o.Callback, color)
		end
	end
	function popup.Open()
		if isOpen then
			return
		end
		win:_openPopup(popup, parentPopup)
		isOpen = true
		openColor = color
		local p, sz = sw.AbsolutePosition, sw.AbsoluteSize
		flip = p.X + sz.X + 8 + PWID > viewport().X - 8
		step()
		pop.Visible = true
		tween(pop, 0.22, { GroupTransparency = 0 })
		tween(popScale, 0.28, { Scale = 1 }, Enum.EasingStyle.Back)
		follow = RunService.RenderStepped:Connect(step)
	end
	sw.MouseButton1Click:Connect(function()
		if isOpen then
			popup.Close()
		else
			popup.Open()
		end
	end)

	local function begin(input, m)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			mode = m
		end
	end
	sv.InputBegan:Connect(function(i)
		begin(i, "sv")
	end)
	hb.InputBegan:Connect(function(i)
		calibrate(hb)
		begin(i, "hue")
	end)
	win:_connect(UIS.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			mode = nil
		end
	end)
	win:_connect(UIS.InputBegan, function(input)
		if isOpen and (input.KeyCode == Enum.KeyCode.Return or input.KeyCode == Enum.KeyCode.KeypadEnter) then
			if hex:IsFocused() then
				hex:ReleaseFocus(true)
				local ok, c = pcall(Color3.fromHex, hex.Text)
				if ok and c then
					setHSV(c:ToHSV())
				end
			end
			task.defer(popup.Close)
		end
	end)
	hex.FocusLost:Connect(function()
		local ok, c = pcall(Color3.fromHex, hex.Text)
		if ok and c then
			setHSV(c:ToHSV())
		else
			paint()
		end
	end)

	function obj:Get()
		return color
	end
	function obj:Set(c, silent)
		local nh, ns, nv = c:ToHSV()
		setHSV(nh, ns, nv, silent)
		if not silent then
			fire(o.Callback, color)
		end
	end
	paint()
	return obj
end

-- ====================================================================
-- CARD (tambem usado como container da janela de "...")
-- ====================================================================
local HEAD_H = 40

function Card:_contentH()
	local h, n = 0, 0
	for _, r in ipairs(self._rows) do
		h += r.H
		n += 1
	end
	return n == 0 and 0 or (h + 12 * (n - 1))
end

function Card:_apply()
	self._holder.Size = UDim2.new(1, 0, 0, HEAD_H + 10 + self:_contentH() + 16)
end

function Card:_row(name, h)
	local row = new("Frame", {
		Name = name or "Row",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, h),
		LayoutOrder = #self._rows + 1,
		Parent = self._body,
	})
	table.insert(self._rows, { Row = row, H = h, Name = name or "" })
	self:_apply()
	return row
end

function Tab:AddCard(o)
	o = o or {}
	local win = self.Win
	local right = o.Side == "Right" or (o.Side == nil and #self.Cards % 2 == 1)
	local card = setmetatable({ Win = win, Tab = self, Title = o.Title or "Card", _rows = {} }, Card)

	card._holder = new("Frame", {
		Name = card.Title,
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, HEAD_H + 26),
		LayoutOrder = #self.Cards + 1,
		Parent = right and self.Right or self.Left,
	})
	card.Frame = new("Frame", {
		BackgroundColor3 = T.Card,
		BorderSizePixel = 0,
		Size = UDim2.fromScale(1, 1),
		Parent = card._holder,
	}, { corner(10), stroke(T.Stroke) })

	label(card.Frame, card.Title, 14, BOLD, T.Text, {
		Position = UDim2.fromOffset(16, 0),
		Size = UDim2.new(1, -32, 0, HEAD_H),
		TextTruncate = Enum.TextTruncate.AtEnd,
	})
	new("Frame", {
		BackgroundColor3 = T.Stroke,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(0, HEAD_H),
		Size = UDim2.new(1, 0, 0, 1),
		Parent = card.Frame,
	})
	card._body = new("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, HEAD_H + 10),
		Size = UDim2.new(1, 0, 1, -(HEAD_H + 10)),
		Parent = card.Frame,
	}, { listLayout(12), pad(16, 0, 16, 0) })

	table.insert(self.Cards, card)
	card:_apply()
	return card
end

-- ---------- TOGGLE (switch) com "..." opcional que abre janela com mais componentes ----------
function Card:AddToggle(o)
	local win = self.Win
	local hasDots = o.Dots ~= false and not self._isPopup
	local switchW = 44
	local rightW = switchW + (hasDots and 26 or 0)
	local row = self:_row(o.Name, 28)

	local lbl = label(row, o.Name, 13, FONT, T.Sub, {
		Size = UDim2.new(1, -rightW, 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd,
	})
	local sw = buildSwitch(win, row, UDim2.new(1, 0, 0.5, 0))
	local el = { Row = row, Value = false }
	function el:Get()
		return sw:Get()
	end
	function el:Set(v, silent, instant)
		sw:Set(v, true, instant)
		el.Value = sw.Value
		go(lbl, 0.2, { TextColor3 = v and T.Text or T.Sub }, instant)
		if not silent then
			fire(o.Callback, v)
		end
	end
	sw.Button.MouseButton1Click:Connect(function()
		go(lbl, 0.2, { TextColor3 = sw.Value and T.Text or T.Sub })
		fire(o.Callback, sw.Value)
		el.Value = sw.Value
	end)

	if hasDots then
		local dots = new("TextButton", {
			Text = "",
			BackgroundTransparency = 1,
			Size = UDim2.fromOffset(22, 22),
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, -switchW - 6, 0.5, 0),
			ZIndex = 3,
			Parent = row,
		})
		local _, dotParts = drawDots(dots, T.Dim, UDim2.fromScale(0.5, 0.5))
		win:_reg(dots)

		local PW = 210
		local pop = new("CanvasGroup", {
			Visible = false,
			Active = true,
			BackgroundColor3 = T.Popup,
			GroupTransparency = 1,
			Size = UDim2.fromOffset(PW, 60),
			Parent = win.Overlay,
		}, { corner(10), stroke(T.Stroke) })
		local popScale = new("UIScale", { Scale = 0.94, Parent = pop })
		local popBody = new("Frame", {
			BackgroundTransparency = 1,
			Size = UDim2.fromScale(1, 1),
			Parent = pop,
		}, { listLayout(12), pad(14, 14, 14, 14) })

		local container = setmetatable({ Win = win, _rows = {}, _body = popBody, _isPopup = true }, Card)
		function container:_apply()
			pop.Size = UDim2.fromOffset(PW, math.max(self:_contentH() + 28, 28))
		end
		el.Popup = container

		local popup, isOpen, follow = {}, false, nil
		container._popup = popup

		local function place()
			local p, s = dots.AbsolutePosition, dots.AbsoluteSize
			local x = p.X + s.X + 8
			if x + PW > viewport().X - 8 then
				x = p.X - PW - 8
			end
			local y = math.clamp(p.Y - 10, 8, math.max(8, viewport().Y - pop.AbsoluteSize.Y - 8))
			pop.Position = UDim2.fromOffset(x, y)
		end
		function popup.Contains(pt)
			return inside(dots, pt) or (pop.Visible and inside(pop, pt))
		end
		function popup.Close()
			if not isOpen then
				return
			end
			isOpen = false
			if follow then
				follow:Disconnect()
				follow = nil
			end
			win:_dropPopup(popup)
			tween(pop, 0.16, { GroupTransparency = 1 })
			tween(popScale, 0.16, { Scale = 0.94 })
			tint(dotParts, T.Dim)
			task.delay(0.18, function()
				if not isOpen then
					pop.Visible = false
				end
			end)
		end
		function popup.Open()
			if isOpen then
				return
			end
			win:_openPopup(popup, nil)
			isOpen = true
			place()
			pop.Visible = true
			tween(pop, 0.22, { GroupTransparency = 0 })
			tween(popScale, 0.28, { Scale = 1 }, Enum.EasingStyle.Back)
			tint(dotParts, T.Accent)
			follow = RunService.RenderStepped:Connect(place)
		end
		dots.MouseButton1Click:Connect(function()
			if isOpen then
				popup.Close()
			else
				popup.Open()
			end
		end)
		dots.MouseEnter:Connect(function()
			if not isOpen then
				tint(dotParts, T.Sub)
			end
		end)
		dots.MouseLeave:Connect(function()
			if not isOpen then
				tint(dotParts, T.Dim)
			end
		end)
	end

	el:Set(o.Default, true, true)
	return el
end

-- ---------- SLIDER (valor num "chip" arredondado a direita, igual a referencia) ----------
function Card:AddSlider(o)
	local win = self.Win
	local min, max, inc = o.Min or 0, o.Max or 100, o.Increment or 1
	local decimals = o.Decimals
	if decimals == nil then
		decimals = (inc < 1) and 2 or 1
	end
	local suffix = o.Suffix or ""
	local row = self:_row(o.Name, 36)
	local lbl = label(row, o.Name, 13, FONT, T.Sub, { Size = UDim2.new(1, -70, 0, 16) })
	local chip = new("Frame", {
		BackgroundColor3 = T.Chip,
		BorderSizePixel = 0,
		AnchorPoint = Vector2.new(1, 0),
		Position = UDim2.new(1, 0, 0, 0),
		Size = UDim2.fromOffset(60, 18),
		Parent = row,
	}, { corner(5), stroke(T.Stroke) })
	local chipTxt = label(chip, "", 11, BOLD, T.Sub, { TextXAlignment = Enum.TextXAlignment.Center })
	local track = new("Frame", {
		BackgroundColor3 = T.Track,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(0, 26),
		Size = UDim2.new(1, 0, 0, 4),
		Parent = row,
	}, { pill() })
	local fill = new("Frame", {
		BackgroundColor3 = T.Accent,
		BorderSizePixel = 0,
		Size = UDim2.fromScale(0, 1),
		Parent = track,
	}, { pill() })
	local thumb = new("Frame", {
		BackgroundColor3 = Color3.fromRGB(235, 235, 240),
		BorderSizePixel = 0,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Size = UDim2.fromOffset(10, 10),
		Position = UDim2.fromScale(0, 0.5),
		ZIndex = 3,
		Parent = track,
	}, { pill() })
	local hit = new("TextButton", {
		Text = "",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, 16),
		Size = UDim2.new(1, 0, 0, 22),
		ZIndex = 4,
		Parent = row,
	})
	win:_reg(hit)

	local el = { Row = row }
	local value = math.clamp(o.Default or min, min, max)
	local target = (value - min) / (max - min)
	local shown = target
	local dragging, hovering, conn = false, false, nil

	local function fmt(n)
		return string.format("%." .. decimals .. "f", n)
	end
	local function text()
		chipTxt.Text = fmt(value) .. suffix
	end
	local function thumbSize()
		local s = (dragging and 14) or (hovering and 12) or 10
		tween(thumb, 0.15, { Size = UDim2.fromOffset(s, s) }, Enum.EasingStyle.Back)
	end
	local function render(a)
		fill.Size = UDim2.new(a, 0, 1, 0)
		thumb.Position = UDim2.new(a, 0, 0.5, 0)
	end
	local function setValue(a, silent)
		a = math.clamp(a, 0, 1)
		local v = min + a * (max - min)
		v = math.clamp(math.floor(v / inc + 0.5) * inc, min, max)
		v = tonumber(string.format("%.6f", v))
		target = (v - min) / (max - min)
		if v ~= value then
			value = v
			text()
			if not silent then
				fire(o.Callback, v)
			end
		end
	end
	local function loop()
		if conn then
			return
		end
		conn = RunService.RenderStepped:Connect(function(dt)
			if dragging then
				setValue((mousePos().X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1))
			end
			shown = shown + (target - shown) * (1 - math.exp(-dt * 14))
			render(shown)
			if not dragging and math.abs(target - shown) < 0.0005 then
				shown = target
				render(shown)
				conn:Disconnect()
				conn = nil
			end
		end)
	end
	hit.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			thumbSize()
			loop()
		end
	end)
	hit.MouseEnter:Connect(function()
		hovering = true
		thumbSize()
	end)
	hit.MouseLeave:Connect(function()
		hovering = false
		thumbSize()
	end)
	win:_connect(UIS.InputEnded, function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
			dragging = false
			thumbSize()
		end
	end)

	text()
	render(shown)
	function el:Get()
		return value
	end
	function el:Set(v, silent)
		setValue((v - min) / (max - min), silent)
		text()
		loop()
	end
	return el
end

-- ---------- COLOR (swatch sozinho, ou com um switch junto, como na referencia) ----------
function Card:AddColor(o)
	local win = self.Win
	local hasSwitch = o.Toggle == true
	local row = self:_row(o.Name, 26)
	label(row, o.Name, 13, FONT, T.Sub, { Size = UDim2.new(0.6, 0, 1, 0) })

	local el = {}
	local swPos = hasSwitch and UDim2.new(1, -44 - 10, 0.5, 0) or UDim2.new(1, 0, 0.5, 0)
	local swAnchor = Vector2.new(1, 0.5)
	local holder = new("Frame", {
		BackgroundTransparency = 1,
		AnchorPoint = swAnchor,
		Position = swPos,
		Size = UDim2.fromOffset(28, 18),
		Parent = row,
	})
	local swatch = colorSwatch(win, holder, { Default = o.Default, Callback = o.Callback, Changed = o.Changed }, self._popup)
	swatch.Button.Size = UDim2.fromScale(1, 1)
	swatch.Button.Position = UDim2.fromScale(0, 0)
	swatch.Button.AnchorPoint = Vector2.new(0, 0)

	function el:GetColor()
		return swatch:Get()
	end
	function el:SetColor(c, silent)
		swatch:Set(c, silent)
	end

	if hasSwitch then
		local sw = buildSwitch(win, row, UDim2.new(1, 0, 0.5, 0))
		sw:Set(o.Default2 ~= nil and o.Default2 or o.DefaultState, true, true)
		sw.Button.MouseButton1Click:Connect(function()
			fire(o.ToggleCallback, sw.Value)
			el.Value = sw.Value
		end)
		function el:Get()
			return sw:Get()
		end
		function el:Set(v, silent, instant)
			sw:Set(v, silent, instant)
			el.Value = sw.Value
		end
		el.Value = sw.Value
	end
	return el
end

function Card:AddColorPicker(o)
	return self:AddColor(o)
end

-- ---------- DROPDOWN (Single / Multi) -- aparece embaixo do campo ----------
function Card:AddDropdown(o)
	local win = self.Win
	local multi = o.Multi == true
	local parentPopup = self._popup
	local row = self:_row(o.Name, 50)
	label(row, o.Name, 13, FONT, T.Sub, { Size = UDim2.new(1, 0, 0, 16) })
	local box = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundColor3 = T.Field,
		Position = UDim2.fromOffset(0, 20),
		Size = UDim2.new(1, 0, 0, 30),
		ZIndex = 3,
		Parent = row,
	}, { corner(7) })
	local bst = new("UIStroke", { Color = T.Stroke, Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = box })
	local txt = label(box, "", 13, FONT, T.Dim, {
		Position = UDim2.fromOffset(12, 0),
		Size = UDim2.new(1, -36, 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd,
		ZIndex = 4,
	})
	local chev, chevParts = drawChevron(box, T.Dim, UDim2.new(1, -16, 0.5, 0))
	win:_reg(box)

	local ITEM_H, GAP, PAD, SEP = 30, 2, 6, 4
	local lst = new("Frame", {
		Visible = false,
		BackgroundColor3 = T.Row,
		ClipsDescendants = true,
		Size = UDim2.fromOffset(100, 0),
		Parent = win.Overlay,
	}, { corner(8), stroke(T.Stroke) })

	local el = { Row = row, Options = o.Options or {}, Multi = multi }
	local selected = {}
	local single = nil
	local items, fullH = {}, 0
	local popup, isOpen, follow, width = {}, false, nil, 100

	local function isSel(opt)
		if multi then
			return selected[opt] == true
		end
		return single == opt
	end
	local function summary()
		if multi then
			local t = {}
			for _, opt in ipairs(el.Options) do
				if selected[opt] then
					t[#t + 1] = tostring(opt)
				end
			end
			return #t > 0 and table.concat(t, ", ") or (o.Placeholder or "None")
		end
		return single ~= nil and tostring(single) or (o.Placeholder or "Select")
	end
	local function boxText(instant)
		go(txt, 0.18, { TextColor3 = isOpen and T.Accent or T.Dim }, instant)
		txt.Text = summary()
	end
	local function paintItems(instant)
		for _, it in ipairs(items) do
			local sel = isSel(it.Opt)
			go(it.Btn, 0.15, { BackgroundTransparency = sel and 0 or 1 }, instant)
			go(it.Label, 0.15, { TextColor3 = sel and T.Accent or T.Dim }, instant)
		end
		boxText(instant)
	end
	local function build()
		for _, it in ipairs(items) do
			it.Btn:Destroy()
		end
		items = {}
		for i, opt in ipairs(el.Options) do
			local b = new("TextButton", {
				Text = "",
				AutoButtonColor = false,
				BackgroundColor3 = T.RowHover,
				BackgroundTransparency = 1,
				Position = UDim2.fromOffset(PAD, PAD + (i - 1) * (ITEM_H + GAP)),
				Size = UDim2.new(1, -PAD * 2, 0, ITEM_H),
				Parent = lst,
			}, { corner(6) })
			local lb = label(b, tostring(opt), 13, FONT, T.Dim, { Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -16, 1, 0) })
			b.MouseEnter:Connect(function()
				if not isSel(opt) then
					tween(b, 0.1, { BackgroundTransparency = 0.55 })
				end
			end)
			b.MouseLeave:Connect(function()
				if not isSel(opt) then
					tween(b, 0.1, { BackgroundTransparency = 1 })
				end
			end)
			b.MouseButton1Click:Connect(function()
				if multi then
					selected[opt] = not selected[opt] or nil
				else
					single = opt
				end
				paintItems()
				fire(o.Callback, el:Get())
				if not multi then
					popup.Close()
				end
			end)
			items[i] = { Btn = b, Label = lb, Opt = opt }
		end
		fullH = PAD * 2 + #el.Options * ITEM_H + math.max(#el.Options - 1, 0) * GAP
		paintItems(true)
	end

	-- sempre logo ABAIXO do campo, mesma largura
	local function place()
		local p, s = box.AbsolutePosition, box.AbsoluteSize
		lst.Position = UDim2.fromOffset(p.X, p.Y + s.Y + SEP)
	end
	function popup.Contains(pt)
		return inside(box, pt) or (lst.Visible and inside(lst, pt))
	end
	function popup.Close()
		if not isOpen then
			return
		end
		isOpen = false
		if follow then
			follow:Disconnect()
			follow = nil
		end
		win:_dropPopup(popup)
		tween(chev, 0.2, { Rotation = 180 })
		tint(chevParts, T.Dim)
		tween(bst, 0.2, { Color = T.Stroke })
		boxText()
		tween(lst, 0.16, { Size = UDim2.fromOffset(width, 0) })
		task.delay(0.18, function()
			if not isOpen then
				lst.Visible = false
			end
		end)
	end
	function popup.Open()
		if isOpen then
			return
		end
		win:_openPopup(popup, parentPopup)
		isOpen = true
		width = box.AbsoluteSize.X
		lst.Size = UDim2.fromOffset(width, 0)
		place()
		lst.Visible = true
		tween(lst, 0.22, { Size = UDim2.fromOffset(width, fullH) }, Enum.EasingStyle.Quint)
		tween(chev, 0.2, { Rotation = 0 })
		tint(chevParts, T.Accent)
		tween(bst, 0.2, { Color = T.Accent })
		boxText()
		follow = RunService.RenderStepped:Connect(place)
	end
	box.MouseButton1Click:Connect(function()
		if isOpen then
			popup.Close()
		else
			popup.Open()
		end
	end)
	box.MouseEnter:Connect(function()
		if not isOpen then
			tween(box, 0.15, { BackgroundColor3 = T.FieldHover })
		end
	end)
	box.MouseLeave:Connect(function()
		tween(box, 0.15, { BackgroundColor3 = T.Field })
	end)

	function el:Get()
		if multi then
			local t = {}
			for _, opt in ipairs(self.Options) do
				if selected[opt] then
					t[#t + 1] = opt
				end
			end
			return t
		end
		return single
	end
	function el:Set(v, silent)
		if multi then
			selected = {}
			for _, opt in ipairs(type(v) == "table" and v or { v }) do
				selected[opt] = true
			end
		else
			single = v
		end
		paintItems()
		if not silent then
			fire(o.Callback, self:Get())
		end
	end
	function el:Refresh(options)
		self.Options = options
		build()
	end

	if multi then
		for _, opt in ipairs(type(o.Default) == "table" and o.Default or {}) do
			selected[opt] = true
		end
	else
		single = o.Default or (not o.NoDefault and el.Options[1] or nil)
	end
	build()
	return el
end

-- ---------- KEYBIND (teclado e MB1/MB2/MB3), util dentro das janelas de "..." ----------
function Card:AddKeybind(o)
	local win = self.Win
	local row = self:_row(o.Name, 26)
	label(row, o.Name, 13, FONT, T.Sub, { Size = UDim2.new(0.5, 0, 1, 0) })
	local el = {}
	el.Row = row
	local kb = keybindBox(win, row, UDim2.fromOffset(90, 22), UDim2.fromScale(1, 0.5), Vector2.new(1, 0.5), o.Default, function(k)
		fire(o.Changed, k)
	end)
	el._kb = kb
	local hit = new("TextButton", {
		Text = "",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, -96, 1, 0),
		ZIndex = 2,
		Parent = row,
	})
	win:_reg(hit)
	hit.MouseButton1Click:Connect(function()
		kb:Begin()
	end)
	if o.Callback then
		win:_connect(UIS.InputBegan, function(input, gp)
			if not gp and not kb.Waiting and bindMatches(kb.Value, input) then
				fire(o.Callback, kb.Value)
			end
		end)
	end
	function el:Get()
		return kb.Value
	end
	function el:Set(k, silent)
		kb:Set(k, silent)
	end
	return el
end

-- ---------- TEXTBOX ----------
function Card:AddTextBox(o)
	local win = self.Win
	local row = self:_row(o.Name, 50)
	label(row, o.Name, 13, FONT, T.Sub, { Size = UDim2.new(1, 0, 0, 16) })
	local wrap = new("Frame", {
		BackgroundColor3 = T.Field,
		Position = UDim2.fromOffset(0, 20),
		Size = UDim2.new(1, 0, 0, 30),
		ZIndex = 3,
		Parent = row,
	}, { corner(7), stroke(T.Stroke) })
	local box = new("TextBox", {
		BackgroundTransparency = 1,
		Text = o.Default or "",
		PlaceholderText = o.Placeholder or "Enter text...",
		PlaceholderColor3 = T.Dim,
		ClearTextOnFocus = false,
		Font = FONT,
		TextSize = 13,
		TextColor3 = T.Sub,
		TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(12, 0),
		Size = UDim2.new(1, -24, 1, 0),
		ZIndex = 4,
		Parent = wrap,
	})
	win:_reg(wrap)
	local st = wrap:FindFirstChildOfClass("UIStroke")
	box.Focused:Connect(function()
		tween(st, 0.15, { Color = T.Accent })
	end)
	box.FocusLost:Connect(function(enter)
		tween(st, 0.15, { Color = T.Stroke })
		fire(o.Callback, box.Text, enter)
	end)
	return {
		Row = row,
		Get = function()
			return box.Text
		end,
		Set = function(_, v, silent)
			box.Text = tostring(v)
			if not silent then
				fire(o.Callback, box.Text, false)
			end
		end,
	}
end

function Card:AddLabel(text)
	local row = self:_row(text, 18)
	label(row, text, 12, FONT, T.Dim)
	return row
end

-- ====================================================================
-- SIDEBAR: CATEGORY / GROUP / TAB
-- ====================================================================
local ITEM_H, INDENT = 32, 16

local function makeItemButton(win, parentList, depth, order)
	local btn = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundColor3 = T.SelectBG,
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, ITEM_H),
		LayoutOrder = order,
		Parent = parentList,
	}, { corner(7) })
	win:_reg(btn)
	return btn
end

function Tab:_paint(on, hover, instant)
	local col = on and T.Accent or (hover and T.AccentSoft or T.Dim)
	go(self._label, 0.15, { TextColor3 = col }, instant)
	if self._icon then
		go(self._icon, 0.15, { ImageColor3 = col }, instant)
	end
	go(self.Button, 0.15, { BackgroundTransparency = on and 0.15 or 1 }, instant)
end

function Tab:_playIn()
	self.Page.Position = UDim2.fromOffset(0, 12)
	tween(self.Page, 0.32, { Position = UDim2.fromOffset(0, 0) })
	for i, card in ipairs(self.Cards) do
		card.Frame.BackgroundTransparency = 1
		local target = card.Frame.BackgroundTransparency
		task.delay((i - 1) * 0.04, function()
			tween(card.Frame, 0.3, { BackgroundTransparency = 0 })
		end)
	end
end

function Tab:Select(instant)
	self.Win:_selectTab(self, instant)
end

local function buildTab(win, parentList, depth, o)
	local tab = setmetatable({ Win = win, Name = o.Name, Cards = {} }, Tab)
	local order = #win._order + 1
	win._order[order] = true

	tab.Button = makeItemButton(win, parentList, depth, order)
	tab._icon = makeIcon(tab.Button, o.Icon, 15, T.Dim, UDim2.fromOffset(16 + depth * INDENT, ITEM_H / 2))
	tab._label = label(tab.Button, o.Name, 13, FONT, T.Dim, {
		Position = UDim2.fromOffset(16 + depth * INDENT + (tab._icon and 22 or 0), 0),
		Size = UDim2.new(1, -(16 + depth * INDENT + (tab._icon and 22 or 0) + 10), 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd,
	})

	local hovering = false
	tab.Button.MouseEnter:Connect(function()
		hovering = true
		if win.ActiveTab ~= tab then
			tab:_paint(false, true)
		end
	end)
	tab.Button.MouseLeave:Connect(function()
		hovering = false
		if win.ActiveTab ~= tab then
			tab:_paint(false, false)
		end
	end)
	tab.Button.MouseButton1Click:Connect(function()
		win:_selectTab(tab)
	end)

	tab.Page = new("ScrollingFrame", {
		Name = o.Name,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Size = UDim2.fromScale(1, 1),
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = T.Accent,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Visible = false,
		Parent = win._pages,
	})
	local colHolder = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = tab.Page,
	}, { listLayout(14, Enum.FillDirection.Horizontal), pad(18, 16, 18, 16) })
	local function column(ord)
		return new("Frame", {
			BackgroundTransparency = 1,
			Size = UDim2.new(0.5, -7, 0, 0),
			AutomaticSize = Enum.AutomaticSize.Y,
			LayoutOrder = ord,
			Parent = colHolder,
		}, { listLayout(14) })
	end
	tab.Left, tab.Right = column(1), column(2)

	table.insert(win.Tabs, tab)
	tab:_paint(false, false, true)
	if not win.ActiveTab then
		win:_selectTab(tab, true)
	end
	return tab
end

function Category:AddTab(o)
	if type(o) == "string" then
		o = { Name = o }
	end
	return buildTab(self.Win, self._list, 0, o)
end

function Group:AddTab(o)
	if type(o) == "string" then
		o = { Name = o }
	end
	local tab = buildTab(self.Win, self._childList, 1, o)
	return tab
end

function Group:_apply(instant)
	local h = self.Open and (#self._children * (ITEM_H + 2)) or 0
	go(self._childHolder, 0.26, { Size = UDim2.new(1, 0, 0, h) }, instant)
end

function Group:SetOpen(v, instant)
	self.Open = not not v
	self:_apply(instant)
end

function Category:AddGroup(o)
	if type(o) == "string" then
		o = { Name = o }
	end
	local win = self.Win
	local order = #win._order + 1
	win._order[order] = true
	local grp = setmetatable({ Win = win, Name = o.Name, Open = o.Open or false, _children = {} }, Group)

	grp.Button = makeItemButton(win, self._list, 0, order)
	grp._icon = makeIcon(grp.Button, o.Icon, 15, T.Dim, UDim2.fromOffset(16, ITEM_H / 2))
	grp._label = label(grp.Button, o.Name, 13, FONT, T.Dim, {
		Position = UDim2.fromOffset(16 + (grp._icon and 22 or 0), 0),
		Size = UDim2.new(1, -(16 + (grp._icon and 22 or 0) + 10), 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd,
	})
	win:_reg(grp.Button)
	grp.Button.MouseEnter:Connect(function()
		tween(grp._label, 0.15, { TextColor3 = T.AccentSoft })
		if grp._icon then
			tween(grp._icon, 0.15, { ImageColor3 = T.AccentSoft })
		end
	end)
	grp.Button.MouseLeave:Connect(function()
		tween(grp._label, 0.15, { TextColor3 = T.Dim })
		if grp._icon then
			tween(grp._icon, 0.15, { ImageColor3 = T.Dim })
		end
	end)

	-- container animado que guarda os sub-itens (tabs filhos)
	local holderOrder = order + 0.5
	grp._childHolder = new("Frame", {
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		Size = UDim2.new(1, 0, 0, 0),
		LayoutOrder = order,
		Parent = self._list,
	})
	grp._childList = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		Parent = grp._childHolder,
	}, { listLayout(2) })

	-- precisamos que o childHolder venha logo depois do botao na lista: usamos LayoutOrder fracionado
	grp.Button.LayoutOrder = order
	grp._childHolder.LayoutOrder = order
	-- forcamos a ordem exata inserindo o holder como irmao, com +0.5 nao suportado (int);
	-- entao criamos o holder DENTRO de um frame-pai que contem botao + filhos, preservando ordem:
	grp.Button.Parent = nil
	local wrapper = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = order,
		Parent = self._list,
	}, { listLayout(2) })
	grp.Button.LayoutOrder = 1
	grp.Button.Parent = wrapper
	grp._childHolder.LayoutOrder = 2
	grp._childHolder.Parent = wrapper

	function grp:AddTab(oo)
		local t = Group.AddTab(self, oo)
		table.insert(self._children, t)
		self:_apply(true)
		return t
	end

	grp.Button.MouseButton1Click:Connect(function()
		grp:SetOpen(not grp.Open)
	end)

	table.insert(win.Groups, grp)
	return grp
end

function Window:AddCategory(name)
	local order = #self._order + 1
	self._order[order] = true
	local holder = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = order,
		Parent = self._sideList,
	}, { listLayout(2) })
	label(holder, string.upper(name), 11, BOLD, T.Dimmer, {
		Position = UDim2.fromOffset(16, 0),
		Size = UDim2.new(1, -24, 0, 24),
	})
	local cat = setmetatable({ Win = self, Name = name, _list = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = holder,
	}, { listLayout(2) }) }, Category)
	table.insert(self.Categories, cat)
	return cat
end

function Window:_selectTab(tab, instant)
	if self.ActiveTab == tab then
		return
	end
	self.ActiveTab = tab
	self:_closeAllPopups()
	for _, t in ipairs(self.Tabs) do
		local on = t == tab
		t:_paint(on, false, instant)
		t.Page.Visible = on
	end
	if not instant then
		tab:_playIn()
	end
end

-- ====================================================================
-- WINDOW
-- ====================================================================
function Window:_applySearch()
	local tab = self.ActiveTab
	if not tab then
		return
	end
	local q = string.lower(self._query or "")
	for _, card in ipairs(tab.Cards) do
		local titleHit = q == "" or string.find(string.lower(card.Title), q, 1, true) ~= nil
		local any = false
		for _, r in ipairs(card._rows) do
			local hit = titleHit or string.find(string.lower(r.Name), q, 1, true) ~= nil
			r.Row.Visible = hit
			any = any or hit
		end
		card._holder.Visible = titleHit or any
		card:_apply()
	end
end

function Window:Toggle(v)
	if v == nil then
		v = not self.Shown
	end
	self.Shown = v
	if v then
		self.Root.Visible = true
		self.Overlay.Visible = true
		self._scale.Scale = 0.94
		self.Main.BackgroundTransparency = 1
		tween(self._scale, 0.3, { Scale = 1 }, Enum.EasingStyle.Back)
		tween(self.Main, 0.22, { BackgroundTransparency = 0 })
		if self.ActiveTab then
			self.ActiveTab:_playIn()
		end
	else
		self:_closeAllPopups()
		self.Root.Visible = false
		self.Overlay.Visible = false
	end
end

function Window:Destroy()
	self:_closeAllPopups()
	for _, c in ipairs(self._conns) do
		c:Disconnect()
	end
	self.Root:Destroy()
	self.Overlay:Destroy()
end

-- API simples de config (cosmetica por enquanto; o sistema completo de salvar/carregar
-- sera adicionado quando voce pedir a aba de Settings)
function Window:SetConfigName(name)
	self._configName.Text = name
end

function Lib:CreateWindow(opts)
	opts = opts or {}
	if opts.AutoLucide ~= false and not Lib.IconModule and not Lib._lucideTried then
		Lib._lucideTried = true
		Lib:LoadLucide()
	end
	local gui = getGui()
	local vp = viewport()
	local W = opts.Size and opts.Size.X.Offset or self.DefaultSize.X
	local H = opts.Size and opts.Size.Y.Offset or self.DefaultSize.Y
	local MINW, MINH = 620, 420
	local SB, TOPH = opts.SidebarWidth or 210, 46

	local win = setmetatable({
		Gui = gui, Tabs = {}, Groups = {}, Categories = {}, _order = {},
		_conns = {}, _ui = {}, _stack = {}, Shown = false,
	}, Window)
	if opts.ToggleKey == nil then
		win.ToggleKey = Enum.KeyCode.RightShift
	else
		win.ToggleKey = opts.ToggleKey or nil
	end

	local curPos = Vector2.new(math.floor((vp.X - W) / 2), math.floor((vp.Y - H) / 2))
	local tgtPos = curPos
	local curSize, tgtSize = Vector2.new(W, H), Vector2.new(W, H)

	local root = new("Frame", {
		Name = "Window",
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(W, H),
		Position = UDim2.fromOffset(curPos.X, curPos.Y),
		Visible = false,
		Parent = gui,
	})
	win._scale = new("UIScale", { Scale = 1, Parent = root })
	local overlay = new("Frame", {
		Name = "Overlay",
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 100,
		Visible = false,
		Parent = gui,
	})
	win.Root, win.Overlay = root, overlay

	win.Main = new("Frame", {
		Name = "Main",
		BackgroundColor3 = T.Background,
		BorderSizePixel = 0,
		Size = UDim2.fromScale(1, 1),
		Parent = root,
	}, { corner(10), stroke(T.Stroke) })

	-- ---------- SIDEBAR (60% transparente por padrao) ----------
	local side = new("Frame", {
		Name = "Sidebar",
		BackgroundColor3 = T.Sidebar,
		BackgroundTransparency = opts.SidebarTransparency or Lib.SidebarTransparency,
		BorderSizePixel = 0,
		Size = UDim2.new(0, SB, 1, 0),
		Parent = win.Main,
	}, { new("UICorner", { CornerRadius = UDim.new(0, 10) }) })
	new("Frame", {
		BackgroundColor3 = side.BackgroundColor3,
		BackgroundTransparency = side.BackgroundTransparency,
		BorderSizePixel = 0,
		Position = UDim2.new(0, SB / 2, 0, 0),
		Size = UDim2.new(0, SB / 2, 1, 0),
		Parent = win.Main,
	}) -- cobre o arredondamento do lado direito do sidebar

	local logoRow = new("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, 14),
		Size = UDim2.new(1, 0, 0, 40),
		Parent = side,
	})
	local logoBox = new("Frame", {
		BackgroundColor3 = T.Accent,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(14, 0),
		Size = UDim2.fromOffset(40, 40),
		Parent = logoRow,
	}, { corner(10) })
	label(logoBox, opts.LogoText or "BL", 15, BOLD, Color3.new(1, 1, 1), { TextXAlignment = Enum.TextXAlignment.Center })
	label(logoRow, opts.Title or "Bloxlose", 15, BOLD, T.Text, {
		Position = UDim2.fromOffset(64, 2),
		Size = UDim2.fromOffset(SB - 80, 18),
	})
	label(logoRow, opts.Subtitle or "Roblox - Internal", 11, FONT, T.Dim, {
		Position = UDim2.fromOffset(64, 20),
		Size = UDim2.fromOffset(SB - 80, 16),
	})
	new("Frame", {
		BackgroundColor3 = T.Stroke,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(0, 66),
		Size = UDim2.new(1, 0, 0, 1),
		Parent = side,
	})

	win._sideList = new("ScrollingFrame", {
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(0, 76),
		Size = UDim2.new(1, 0, 1, -86),
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollBarThickness = 0,
		Parent = side,
	}, { listLayout(14), pad(8, 0, 8, 10) })

	-- ---------- TOPBAR (config "Unnamed" + busca) ----------
	local content = new("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(SB, 0),
		Size = UDim2.new(1, -SB, 1, 0),
		Parent = win.Main,
	})
	local top = new("Frame", {
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, TOPH),
		Parent = content,
	})
	new("Frame", {
		BackgroundColor3 = T.Stroke,
		BorderSizePixel = 0,
		Position = UDim2.fromOffset(0, TOPH - 1),
		Size = UDim2.new(1, 0, 0, 1),
		Parent = top,
	})

	local cfgBtn = new("TextButton", {
		Text = "",
		AutoButtonColor = false,
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.fromOffset(16, TOPH / 2),
		Size = UDim2.fromOffset(170, 30),
		Parent = top,
	})
	win:_reg(cfgBtn)
	local clip = makeIcon(cfgBtn, "clipboard", 15, T.Dim, UDim2.fromOffset(10, 15))
	win._configName = label(cfgBtn, opts.ConfigName or "Unnamed", 13, FONT, T.Sub, {
		Position = UDim2.fromOffset(26, 0),
		Size = UDim2.fromOffset(110, 30),
	})
	local cfgChev, cfgChevParts = drawChevron(cfgBtn, T.Dim, UDim2.fromOffset(150, 15))
	cfgBtn.MouseEnter:Connect(function()
		tween(win._configName, 0.15, { TextColor3 = T.Text })
	end)
	cfgBtn.MouseLeave:Connect(function()
		tween(win._configName, 0.15, { TextColor3 = T.Sub })
	end)
	-- aba de configs completa (salvar/carregar) sera adicionada quando pedida;
	-- por enquanto o clique so da um feedback visual
	cfgBtn.MouseButton1Click:Connect(function()
		tween(cfgChev, 0.2, { Rotation = 0 }).Completed:Connect(function()
			task.wait(0.15)
			tween(cfgChev, 0.2, { Rotation = 180 })
		end)
	end)

	-- lupa + busca animada
	local searchBtn = new("TextButton", {
		Text = "",
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -16, 0.5, 0),
		Size = UDim2.fromOffset(26, 26),
		Parent = top,
	})
	local _, searchParts = drawSearch(searchBtn, T.Dim, UDim2.fromScale(0.5, 0.5))
	win:_reg(searchBtn)
	local searchBox = new("Frame", {
		BackgroundColor3 = T.Field,
		ClipsDescendants = true,
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -50, 0.5, 0),
		Size = UDim2.fromOffset(0, 26),
		Parent = top,
	}, { corner(13) })
	local searchSt = new("UIStroke", { Color = T.Stroke, Thickness = 1, Transparency = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = searchBox })
	local sbox = new("TextBox", {
		BackgroundTransparency = 1,
		Text = "",
		PlaceholderText = "Search...",
		PlaceholderColor3 = T.Dimmer,
		ClearTextOnFocus = false,
		Font = FONT,
		TextSize = 12,
		TextColor3 = T.Text,
		TextXAlignment = Enum.TextXAlignment.Left,
		Position = UDim2.fromOffset(12, 0),
		Size = UDim2.fromOffset(176, 26),
		Parent = searchBox,
	})
	win:_reg(searchBox)
	local searchOpen = false
	local function setSearch(v)
		searchOpen = v
		tween(searchBox, 0.3, { Size = UDim2.fromOffset(v and 200 or 0, 26) })
		tween(searchSt, 0.2, { Transparency = v and 0 or 1 })
		tint(searchParts, v and T.Text or T.Dim)
		if v then
			task.delay(0.16, function()
				if searchOpen then
					sbox:CaptureFocus()
				end
			end)
		else
			sbox:ReleaseFocus()
			sbox.Text = ""
		end
	end
	searchBtn.MouseButton1Click:Connect(function()
		setSearch(not searchOpen)
	end)
	searchBtn.MouseEnter:Connect(function()
		if not searchOpen then
			tint(searchParts, T.Text)
		end
	end)
	searchBtn.MouseLeave:Connect(function()
		if not searchOpen then
			tint(searchParts, T.Dim)
		end
	end)
	sbox.FocusLost:Connect(function()
		if sbox.Text == "" and searchOpen then
			setSearch(false)
		end
	end)
	win:_connect(sbox:GetPropertyChangedSignal("Text"), function()
		win._query = sbox.Text
		win:_applySearch()
	end)

	-- ---------- AREA DOS CARDS ----------
	win._pages = new("Frame", {
		Name = "Pages",
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		Position = UDim2.fromOffset(0, TOPH),
		Size = UDim2.new(1, 0, 1, -TOPH),
		Parent = content,
	})

	-- ---------- drag em qualquer parte vazia ----------
	local dragging, dragOff = false, Vector2.zero
	local function beginDrag(input)
		if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then
			return
		end
		local m = mousePos()
		local rp, rs = root.AbsolutePosition, root.AbsoluteSize
		if m.X < rp.X or m.X > rp.X + rs.X or m.Y < rp.Y or m.Y > rp.Y + rs.Y then
			return
		end
		if win:_anyPopupContains(m) or win:_overInteractive(m) then
			return
		end
		dragging = true
		dragOff = m - curPos
	end
	win.Main.InputBegan:Connect(beginDrag)
	win:_connect(UIS.InputBegan, function(input, gp)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			if gp then
				return
			end
			local m = mousePos()
			win:_clickOutside(m)
		elseif win.ToggleKey and not gp and input.KeyCode == win.ToggleKey then
			win:Toggle()
		end
	end)
	win:_connect(UIS.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
	win:_connect(RunService.RenderStepped, function(dt)
		local v = viewport()
		if dragging then
			local m = mousePos()
			tgtPos = Vector2.new(
				math.clamp(m.X - dragOff.X, -curSize.X + 80, v.X - 80),
				math.clamp(m.Y - dragOff.Y, 0, v.Y - 40)
			)
		end
		if (tgtPos - curPos).Magnitude > 0.05 then
			curPos = curPos:Lerp(tgtPos, 1 - math.exp(-dt * 18))
			root.Position = UDim2.fromOffset(math.floor(curPos.X + 0.5), math.floor(curPos.Y + 0.5))
		end
	end)

	task.defer(function()
		win:Toggle(true)
	end)

	return win
end

--[[ ==================== EXEMPLO COMPLETO ====================
(veja BloxloseEx.lua para um exemplo completo igual a referencia)
]]

return Lib
