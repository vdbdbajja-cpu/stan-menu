local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Configurações Globais (STAN MENU)
local Stan_Config = {
	ESP_Enabled = false,
	ESP_RGB = false,
	ESP_Color = Color3.fromRGB(160, 32, 240), -- Roxo Padrão
	ESP_Thickness = 1,
	
	Aim_Enabled = false,
	Aim_FOV = 150,
	Aim_Smooth = 3,
	Aim_Target = "Head",
	Aim_VisibleFOV = true
}

-- ==========================================
-- CRIAÇÃO DA INTERFACE (STAN MENU ROXO)
-- ==========================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "StanMenuGui"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

-- Botão Flutuante para Abrir/Fechar no Mobile
local OpenButton = Instance.new("TextButton")
OpenButton.Name = "OpenButton"
OpenButton.Parent = ScreenGui
OpenButton.BackgroundColor3 = Color3.fromRGB(45, 20, 70)
OpenButton.BorderSizePixel = 0
OpenButton.Position = UDim2.new(0.05, 0, 0.15, 0)
OpenButton.Size = UDim2.new(0, 40, 0, 40)
OpenButton.Font = Enum.Font.SourceSansBold
OpenButton.Text = "S"
OpenButton.TextColor3 = Color3.fromRGB(200, 150, 255)
OpenButton.TextSize = 22
Instance.new("UICorner", OpenButton).CornerRadius = UDim.new(0, 8)

local UIStrokeOpen = Instance.new("UIStroke")
UIStrokeOpen.Color = Color3.fromRGB(160, 32, 240)
UIStrokeOpen.Thickness = 1.5
UIStrokeOpen.Parent = OpenButton

-- Painel Principal
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 18, 22)
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.5, -175, 0.5, -110)
MainFrame.Size = UDim2.new(0, 350, 0, 220)
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Draggable = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

local UIStrokeMain = Instance.new("UIStroke")
UIStrokeMain.Color = Color3.fromRGB(100, 40, 150)
UIStrokeMain.Thickness = 1
UIStrokeMain.Parent = MainFrame

-- Título Topo
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Parent = MainFrame
TitleLabel.BackgroundTransparency = 1
TitleLabel.Position = UDim2.new(0, 15, 0, 5)
TitleLabel.Size = UDim2.new(0, 200, 0, 25)
TitleLabel.Font = Enum.Font.SourceSansBold
TitleLabel.Text = "STAN MENU"
TitleLabel.TextColor3 = Color3.fromRGB(210, 180, 255)
TitleLabel.TextSize = 16
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

-- Barra Lateral de Abas
local Sidebar = Instance.new("Frame")
Sidebar.Parent = MainFrame
Sidebar.BackgroundColor3 = Color3.fromRGB(26, 23, 28)
Sidebar.BorderSizePixel = 0
Sidebar.Position = UDim2.new(0, 0, 0, 35)
Sidebar.Size = UDim2.new(0, 80, 1, -35)
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 8)

-- Containers das Páginas (Conteúdo)
local PageAimbot = Instance.new("Frame")
PageAimbot.Parent = MainFrame
PageAimbot.BackgroundTransparency = 1
PageAimbot.Position = UDim2.new(0, 90, 0, 35)
PageAimbot.Size = UDim2.new(1, -95, 1, -35)
PageAimbot.Visible = true

local PageESP = Instance.new("Frame")
PageESP.Parent = MainFrame
PageESP.BackgroundTransparency = 1
PageESP.Position = UDim2.new(0, 90, 0, 35)
PageESP.Size = UDim2.new(1, -95, 1, -35)
PageESP.Visible = false

-- Botões da Aba Lateral
local TabAimBtn = Instance.new("TextButton")
TabAimBtn.Parent = Sidebar
TabAimBtn.BackgroundTransparency = 1
TabAimBtn.Position = UDim2.new(0, 0, 0, 10)
TabAimBtn.Size = UDim2.new(1, 0, 0, 30)
TabAimBtn.Font = Enum.Font.SourceSansBold
TabAimBtn.Text = "Aimbot"
TabAimBtn.TextColor3 = Color3.fromRGB(200, 150, 255)
TabAimBtn.TextSize = 14

local TabEspBtn = Instance.new("TextButton")
TabEspBtn.Parent = Sidebar
TabEspBtn.BackgroundTransparency = 1
TabEspBtn.Position = UDim2.new(0, 0, 0, 45)
TabEspBtn.Size = UDim2.new(1, 0, 0, 30)
TabEspBtn.Font = Enum.Font.SourceSansBold
TabEspBtn.Text = "Visuals ESP"
TabEspBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
TabEspBtn.TextSize = 14

-- Lógica de troca de abas
TabAimBtn.MouseButton1Click:Connect(function()
	PageAimbot.Visible = true
	PageESP.Visible = false
	TabAimBtn.TextColor3 = Color3.fromRGB(200, 150, 255)
	TabEspBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
end)

TabEspBtn.MouseButton1Click:Connect(function()
	PageAimbot.Visible = false
	PageESP.Visible = true
	TabAimBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
	TabEspBtn.TextColor3 = Color3.fromRGB(200, 150, 255)
end)

OpenButton.MouseButton1Click:Connect(function()
	MainFrame.Visible = not MainFrame.Visible
end)

-- ==========================================
-- ELEMENTOS DA ABA AIMBOT
-- ==========================================
local AimToggle = Instance.new("TextButton")
AimToggle.Parent = PageAimbot
AimToggle.BackgroundColor3 = Color3.fromRGB(35, 30, 40)
AimToggle.Position = UDim2.new(0, 5, 0, 10)
AimToggle.Size = UDim2.new(1, -10, 0, 30)
AimToggle.Font = Enum.Font.SourceSansBold
AimToggle.Text = "Ativar Aimbot: OFF"
AimToggle.TextColor3 = Color3.fromRGB(255, 100, 100)
AimToggle.TextSize = 14
Instance.new("UICorner", AimToggle).CornerRadius = UDim.new(0, 4)

local FOVText = Instance.new("TextLabel")
FOVText.Parent = PageAimbot
FOVText.BackgroundTransparency = 1
FOVText.Position = UDim2.new(0, 5, 0, 50)
FOVText.Size = UDim2.new(1, -10, 0, 20)
FOVText.Font = Enum.Font.SourceSans
FOVText.Text = "Tamanho FOV: " .. Stan_Config.Aim_FOV
FOVText.TextColor3 = Color3.fromRGB(200, 200, 200)
FOVText.TextSize = 13
FOVText.TextXAlignment = Enum.TextXAlignment.Left

local FOVM = Instance.new("TextButton")
FOVM.Parent = PageAimbot
FOVM.BackgroundColor3 = Color3.fromRGB(45, 40, 50)
FOVM.Position = UDim2.new(0, 5, 0, 75)
FOVM.Size = UDim2.new(0, 115, 0, 25)
FOVM.Text = "FOV -"
FOVM.TextColor3 = Color3.fromRGB(255, 255, 255)
Instance.new("UICorner", FOVM).CornerRadius = UDim.new(0, 4)

local FOVP = Instance.new("TextButton")
FOVP.Parent = PageAimbot
FOVP.BackgroundColor3 = Color3.fromRGB(45, 40, 50)
FOVP.Position = UDim2.new(1, -120, 0, 75)
FOVP.Size = UDim2.new(0, 115, 0, 25)
FOVP.Text = "FOV +"
FOVP.TextColor3 = Color3.fromRGB(255, 255, 255)
Instance.new("UICorner", FOVP).CornerRadius = UDim.new(0, 4)

local SmoothText = Instance.new("TextLabel")
SmoothText.Parent = PageAimbot
SmoothText.BackgroundTransparency = 1
SmoothText.Position = UDim2.new(0, 5, 0, 110)
SmoothText.Size = UDim2.new(1, -10, 0, 20)
SmoothText.Font = Enum.Font.SourceSans
SmoothText.Text = "Suavizador (Smooth): " .. Stan_Config.Aim_Smooth
SmoothText.TextColor3 = Color3.fromRGB(200, 200, 200)
SmoothText.TextSize = 13
SmoothText.TextXAlignment = Enum.TextXAlignment.Left

local SmoothM = Instance.new("TextButton")
SmoothM.Parent = PageAimbot
SmoothM.BackgroundColor3 = Color3.fromRGB(45, 40, 50)
SmoothM.Position = UDim2.new(0, 5, 0, 135)
SmoothM.Size = UDim2.new(0, 115, 0, 25)
SmoothM.Text = "Mais Grude"
SmoothM.TextColor3 = Color3.fromRGB(255, 180, 180)
Instance.new("UICorner", SmoothM).CornerRadius = UDim.new(0, 4)

local SmoothP = Instance.new("TextButton")
SmoothP.Parent = PageAimbot
SmoothP.BackgroundColor3 = Color3.fromRGB(45, 40, 50)
SmoothP.Position = UDim2.new(1, -120, 0, 135)
SmoothP.Size = UDim2.new(0, 115, 0, 25)
SmoothP.Text = "Mais Suave"
SmoothP.TextColor3 = Color3.fromRGB(180, 255, 180)
Instance.new("UICorner", SmoothP).CornerRadius = UDim.new(0, 4)

-- Interações Aimbot
AimToggle.MouseButton1Click:Connect(function()
	Stan_Config.Aim_Enabled = not Stan_Config.Aim_Enabled
	AimToggle.Text = Stan_Config.Aim_Enabled and "Ativar Aimbot: ON" or "Ativar Aimbot: OFF"
	AimToggle.TextColor3 = Stan_Config.Aim_Enabled and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
end)
FOVM.MouseButton1Click:Connect(function()
	if Stan_Config.Aim_FOV > 30 then Stan_Config.Aim_FOV = Stan_Config.Aim_FOV - 20 FOVText.Text = "Tamanho FOV: " .. Stan_Config.Aim_FOV end
end)
FOVP.MouseButton1Click:Connect(function()
	if Stan_Config.Aim_FOV < 600 then Stan_Config.Aim_FOV = Stan_Config.Aim_FOV + 20 FOVText.Text = "Tamanho FOV: " .. Stan_Config.Aim_FOV end
end)
SmoothM.MouseButton1Click:Connect(function()
	if Stan_Config.Aim_Smooth > 1 then Stan_Config.Aim_Smooth = Stan_Config.Aim_Smooth - 0.5 SmoothText.Text = "Suavizador (Smooth): " .. Stan_Config.Aim_Smooth end
end)
SmoothP.MouseButton1Click:Connect(function()
	if Stan_Config.Aim_Smooth < 10 then Stan_Config.Aim_Smooth = Stan_Config.Aim_Smooth + 0.5 SmoothText.Text = "Suavizador (Smooth): " .. Stan_Config.Aim_Smooth end
end)

-- ==========================================
-- ELEMENTOS DA ABA ESP
-- ==========================================
local EspToggle = Instance.new("TextButton")
EspToggle.Parent = PageESP
EspToggle.BackgroundColor3 = Color3.fromRGB(35, 30, 40)
EspToggle.Position = UDim2.new(0, 5, 0, 10)
EspToggle.Size = UDim2.new(1, -10, 0, 30)
EspToggle.Font = Enum.Font.SourceSansBold
EspToggle.Text = "Ativar ESP: OFF"
EspToggle.TextColor3 = Color3.fromRGB(255, 100, 100)
EspToggle.TextSize = 14
Instance.new("UICorner", EspToggle).CornerRadius = UDim.new(0, 4)

local RgbToggle = Instance.new("TextButton")
RgbToggle.Parent = PageESP
RgbToggle.BackgroundColor3 = Color3.fromRGB(35, 30, 40)
RgbToggle.Position = UDim2.new(0, 5, 0, 50)
RgbToggle.Size = UDim2.new(1, -10, 0, 30)
RgbToggle.Font = Enum.Font.SourceSansBold
RgbToggle.Text = "Efeito RGB: OFF"
RgbToggle.TextColor3 = Color3.fromRGB(200, 200, 200)
RgbToggle.TextSize = 14
Instance.new("UICorner", RgbToggle).CornerRadius = UDim.new(0, 4)

local ManualColorsText = Instance.new("TextLabel")
ManualColorsText.Parent = PageESP
ManualColorsText.BackgroundTransparency = 1
ManualColorsText.Position = UDim2.new(0, 5, 0, 95)
ManualColorsText.Size = UDim2.new(1, -10, 0, 20)
ManualColorsText.Font = Enum.Font.SourceSans
ManualColorsText.Text = "Trocar Cor Corrigida (Se RGB estiver OFF):"
ManualColorsText.TextColor3 = Color3.fromRGB(160, 160, 160)
ManualColorsText.TextSize = 13
ManualColorsText.TextXAlignment = Enum.TextXAlignment.Left

local ColorBar = Instance.new("Frame")
ColorBar.Parent = PageESP
ColorBar.BackgroundTransparency = 1
ColorBar.Position = UDim2.new(0, 5, 0, 120)
ColorBar.Size = UDim2.new(1, -10, 0, 35)

local paleta = {
	{Color3.fromRGB(160, 32, 240), UDim2.new(0, 0, 0, 0)},   -- Roxo
	{Color3.fromRGB(255, 0, 0), UDim2.new(0, 60, 0, 0)},     -- Vermelho
	{Color3.fromRGB(0, 255, 0), UDim2.new(0, 120, 0, 0)},    -- Verde
	{Color3.fromRGB(0, 150, 255), UDim2.new(0, 180, 0, 0)}   -- Azul
}

for _, pData in ipairs(paleta) do
	local b = Instance.new("TextButton")
	b.Parent = ColorBar
	b.BackgroundColor3 = pData[1]
	b.Position = pData[2]
	b.Size = UDim2.new(0, 50, 0, 30)
	b.Text = ""
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 4)
	b.MouseButton1Click:Connect(function()
		if not Stan_Config.ESP_RGB then Stan_Config.ESP_Color = pData[1] end
	end)
end

-- Interações ESP
EspToggle.MouseButton1Click:Connect(function()
	Stan_Config.ESP_Enabled = not Stan_Config.ESP_Enabled
	EspToggle.Text = Stan_Config.ESP_Enabled and "Ativar ESP: ON" or "Ativar ESP: OFF"
	EspToggle.TextColor3 = Stan_Config.ESP_Enabled and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
end)
RgbToggle.MouseButton1Click:Connect(function()
	Stan_Config.ESP_RGB = not Stan_Config.ESP_RGB
	RgbToggle.Text = Stan_Config.ESP_RGB and "Efeito RGB: ON" or "Efeito RGB: OFF"
	RgbToggle.TextColor3 = Stan_Config.ESP_RGB and Color3.fromRGB(255, 255, 100) or Color3.fromRGB(200, 200, 200)
end)

-- ==========================================
-- ENGINE: RENDERIZADOR DO ESP 3D-TO-2D
-- ==========================================
local espCache = {}

local function createESP(player)
	if player == LocalPlayer then return end
	local box = Drawing.new("Square")
	box.Visible = false
	box.Thickness = Stan_Config.ESP_Thickness
	box.Filled = false
	local line = Drawing.new("Line")
	line.Visible = false
	line.Thickness = 1
	local text = Drawing.new("Text")
	text.Visible = false
	text.Color = Color3.fromRGB(255, 255, 255)
	text.Size = 13
	text.Center = true
	text.Outline = true
	espCache[player] = {box = box, line = line, text = text}
end

local function removeESP(player)
	if espCache[player] then
		espCache[player].box:Remove()
		espCache[player].line:Remove()
		espCache[player].text:Remove()
		espCache[player] = nil
	end
end

for _, p in ipairs(Players:GetPlayers()) do createESP(p) end
Players.PlayerAdded:Connect(createESP)
Players.PlayerRemoving:Connect(removeESP)

-- ==========================================
-- ENGINE: CÁLCULO DE MIRA E ALVO PROXIMO
-- ==========================================
local function getClosestPlayerToCrosshair()
	local closestPlayer = nil
	local shortestDistance = math.huge
	local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(Stan_Config.Aim_Target) and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
			local targetPart = player.Character[Stan_Config.Aim_Target]
			local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)

			if onScreen and screenPos.Z > 0 then
				local magnitude = (Vector2.new(screenPos.X, screenPos.Y) - centerScreen).Magnitude
				if magnitude < Stan_Config.Aim_FOV and magnitude < shortestDistance then
					shortestDistance = magnitude
					closestPlayer = targetPart
				end
			end
		end
	end
	return closestPlayer
end

-- FOV Circle
local FOVCircle = Drawing.new("Circle")
FOVCircle.Color = Color3.fromRGB(160, 32, 240) -- Segue a paleta roxa do menu
FOVCircle.Thickness = 1
FOVCircle.NumSides = 60
FOVCircle.Filled = false
FOVCircle.Visible = true

-- ==========================================
-- LOOP PRINCIPAL (TRAVAMENTO E ATUALIZAÇÃO)
-- ==========================================
RunService:BindToRenderStep("StanMenu_Core", Enum.RenderPriority.Camera.Value + 1, function()
	local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
	
	-- Atualiza FOV
	FOVCircle.Position = centerScreen
	FOVCircle.Radius = Stan_Config.Aim_FOV
	FOVCircle.Visible = Stan_Config.Aim_Enabled and Stan_Config.Aim_VisibleFOV

	-- Sistema RGB
	local currentActiveColor = Stan_Config.ESP_Color
	if Stan_Config.ESP_RGB then
		local hue = (tick() % 4) / 4
		currentActiveColor = Color3.fromHSV(hue, 1, 1)
		FOVCircle.Color = currentActiveColor
	else
		FOVCircle.Color = Color3.fromRGB(160, 32, 240)
	end

	-- Lógica Aim Assist Mobile
	if Stan_Config.Aim_Enabled then
		local target = getClosestPlayerToCrosshair()
		if target then
			local targetCFrame = CFrame.new(Camera.CFrame.Position, target.Position)
			Camera.CFrame = Camera.CFrame:Lerp(targetCFrame, 1 / Stan_Config.Aim_Smooth)
		end
	end

	-- Lógica Visual ESP Realista
	for player, v in pairs(espCache) do
		if Stan_Config.ESP_Enabled and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
			local character = player.Character
			local hrp = character.HumanoidRootPart
			
			local topWorld = (hrp.CFrame * CFrame.new(0, 3, 0)).Position
			local bottomWorld = (hrp.CFrame * CFrame.new(0, -3.5, 0)).Position

			local topScreen, topOnScreen = Camera:WorldToViewportPoint(topWorld)
			local bottomScreen, bottomOnScreen = Camera:WorldToViewportPoint(bottomWorld)

			if topOnScreen and bottomOnScreen and topScreen.Z > 0 then
				local distance = math.floor((LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and (LocalPlayer.Character.HumanoidRootPart.Position - hrp.Position).Magnitude) or 0)
				local height = math.abs(topScreen.Y - bottomScreen.Y)
				local width = height / 1.6

				-- Caixa Fina Fixada
				v.box.Size = Vector2.new(width, height)
				v.box.Position = Vector2.new(topScreen.X - (width / 2), topScreen.Y)
				v.box.Color = currentActiveColor
				v.box.Visible = true

				-- Linha de Origem Inferior
				v.line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
				v.line.To = Vector2.new(bottomScreen.X, bottomScreen.Y)
				v.line.Color = currentActiveColor
				v.line.Visible = true

				-- Texto
				v.text.Text = player.Name .. " [" .. distance .. "m]"
				v.text.Position = Vector2.new(topScreen.X, topScreen.Y - 15)
				v.text.Visible = true
			else
				v.box.Visible = false v.line.Visible = false v.text.Visible = false
			end
		else
			v.box.Visible = false v.line.Visible = false v.text.Visible = false
		end
	end
end)
