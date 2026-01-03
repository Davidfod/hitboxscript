local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local UICorner_Main = Instance.new("UICorner")
local UIGradient_Main = Instance.new("UIGradient")
local Title = Instance.new("TextLabel")
local ToggleButton = Instance.new("TextButton")
local UICorner_Button = Instance.new("UICorner")
local CloseButton = Instance.new("TextButton")
local MinimizeButton = Instance.new("TextButton")
local Credits = Instance.new("TextLabel")
local TopBar = Instance.new("Frame")
local UICorner_Top = Instance.new("UICorner")

ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.Name = "CyberNoDry_PremiumHub"

MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Position = UDim2.new(0.4, 0, 0.4, 0)
MainFrame.Size = UDim2.new(0, 220, 0, 160)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.ClipsDescendants = true

UICorner_Main.CornerRadius = UDim.new(0, 10)
UICorner_Main.Parent = MainFrame

UIGradient_Main.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(180, 180, 180))
}
UIGradient_Main.Rotation = 45
UIGradient_Main.Parent = MainFrame

TopBar.Name = "TopBar"
TopBar.Parent = MainFrame
TopBar.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
TopBar.Size = UDim2.new(1, 0, 0, 35)

UICorner_Top.CornerRadius = UDim.new(0, 10)
UICorner_Top.Parent = TopBar

Title.Parent = TopBar
Title.Size = UDim2.new(0.7, 0, 1, 0)
Title.Position = UDim2.new(0.05, 0, 0, 0)
Title.Text = "CyberNoDry Hub"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left

ToggleButton.Parent = MainFrame
ToggleButton.Position = UDim2.new(0.1, 0, 0.38, 0)
ToggleButton.Size = UDim2.new(0.8, 0, 0.3, 0)
ToggleButton.Text = "Hitbox: OFF"
ToggleButton.Font = Enum.Font.GothamSemibold
ToggleButton.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 14
ToggleButton.BorderSizePixel = 0

UICorner_Button.CornerRadius = UDim.new(0, 8)
UICorner_Button.Parent = ToggleButton

Credits.Parent = MainFrame
Credits.Position = UDim2.new(0, 0, 0.82, 0)
Credits.Size = UDim2.new(1, 0, 0, 25)
Credits.Text = "Direitos autorais: CyberNoDry"
Credits.TextColor3 = Color3.fromRGB(0, 255, 180)
Credits.BackgroundTransparency = 1
Credits.Font = Enum.Font.GothamSemibold
Credits.TextSize = 11

CloseButton.Parent = TopBar
CloseButton.Text = "✕"
CloseButton.Position = UDim2.new(0.85, 0, 0.15, 0)
CloseButton.Size = UDim2.new(0, 25, 0, 25)
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.Font = Enum.Font.GothamBold
Instance.new("UICorner", CloseButton).CornerRadius = UDim.new(1, 0)

MinimizeButton.Parent = TopBar
MinimizeButton.Text = "—"
MinimizeButton.Position = UDim2.new(0.7, 0, 0.15, 0)
MinimizeButton.Size = UDim2.new(0, 25, 0, 25)
MinimizeButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
MinimizeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeButton.Font = Enum.Font.GothamBold
Instance.new("UICorner", MinimizeButton).CornerRadius = UDim.new(1, 0)

_G.HitboxEnabled = false
_G.Size = 150 

local function ResetarHitboxes()
    for _, player in pairs(game:GetService("Players"):GetPlayers()) do
        if player ~= game:GetService("Players").LocalPlayer then
            pcall(function()
                if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                    player.Character.HumanoidRootPart.Size = Vector3.new(2, 2, 1)
                    player.Character.HumanoidRootPart.Transparency = 1
                end
            end)
        end
    end
end

ToggleButton.MouseButton1Click:Connect(function()
    _G.HitboxEnabled = not _G.HitboxEnabled
    if _G.HitboxEnabled then
        ToggleButton.Text = "Hitbox: ON"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(40, 200, 100)
    else
        ToggleButton.Text = "Hitbox: OFF"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
        ResetarHitboxes()
    end
end)

game:GetService("RunService").RenderStepped:Connect(function()
    if _G.HitboxEnabled then
        for _, player in pairs(game:GetService("Players"):GetPlayers()) do
            if player ~= game:GetService("Players").LocalPlayer then
                pcall(function()
                    local root = player.Character.HumanoidRootPart
                    root.Size = Vector3.new(_G.Size, _G.Size, _G.Size)
                    root.Transparency = 0.85
                    root.CanCollide = false
                end)
            end
        end
    end
end)

CloseButton.MouseButton1Click:Connect(function()
    _G.HitboxEnabled = false
    ResetarHitboxes()
    ScreenGui:Destroy()
end)

local minimizado = false
MinimizeButton.MouseButton1Click:Connect(function()
    if not minimizado then
        MainFrame:TweenSize(UDim2.new(0, 220, 0, 35), "Out", "Back", 0.3, true)
        ToggleButton.Visible = false
        Credits.Visible = false
    else
        MainFrame:TweenSize(UDim2.new(0, 220, 0, 160), "Out", "Back", 0.3, true)
        task.wait(0.1)
        ToggleButton.Visible = true
        Credits.Visible = true
    end
    minimizado = not minimizado
end)

print("Hub de CyberNoDry carregado!")
