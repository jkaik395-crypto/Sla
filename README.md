local Players = game:GetService("Players")
local player = Players.LocalPlayer

-- Create main screen
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BrookHub"
ScreenGui.Parent = player:WaitForChild("PlayerGui")

-- Main menu frame
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -100)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = true
MainFrame.Parent = ScreenGui

-- Title
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "🌟 BrookHub 🌟"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 20
Title.TextColor3 = Color3.fromRGB(0, 255, 0)
Title.Parent = MainFrame

-- ESP Button
local EspBtn = Instance.new("TextButton")
EspBtn.Size = UDim2.new(1, -20, 0, 30)
EspBtn.Position = UDim2.new(0, 10, 0, 50)
EspBtn.Text = "👀 Enable ESP"
EspBtn.Font = Enum.Font.Gotham
EspBtn.TextSize = 16
EspBtn.TextColor3 = Color3.new(1,1,1)
EspBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
EspBtn.Parent = MainFrame

-- Troll Button
local TrollBtn = Instance.new("TextButton")
TrollBtn.Size = UDim2.new(1, -20, 0, 30)
TrollBtn.Position = UDim2.new(0, 10, 0, 90)
TrollBtn.Text = "👻 Troll"
TrollBtn.Font = Enum.Font.Gotham
TrollBtn.TextSize = 16
TrollBtn.TextColor3 = Color3.new(1,1,1)
TrollBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
TrollBtn.Parent = MainFrame

-- Credits Button
local CredBtn = Instance.new("TextButton")
CredBtn.Size = UDim2.new(1, -20, 0, 30)
CredBtn.Position = UDim2.new(0, 10, 0, 130)
CredBtn.Text = "💎 Credits"
CredBtn.Font = Enum.Font.Gotham
CredBtn.TextSize = 16
CredBtn.TextColor3 = Color3.new(1,1,1)
CredBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
CredBtn.Parent = MainFrame

-- Close Button
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.Text = "X"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 16
CloseBtn.TextColor3 = Color3.fromRGB(255, 0, 0)
CloseBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
CloseBtn.Parent = MainFrame

-- Button functions
EspBtn.MouseButton1Click:Connect(function()
    -- Add ESP function here
    print("ESP Enabled")
end)

TrollBtn.MouseButton1Click:Connect(function()
    -- Add Troll function here
    print("Troll Activated")
end)

CredBtn.MouseButton1Click:Connect(function()
    -- Credits
    MainFrame.Visible = false
    local CreditFrame = Instance.new("Frame")
    CreditFrame.Size = UDim2.new(0, 300, 0, 150)
    CreditFrame.Position = UDim2.new(0.5, -150, 0.5, -75)
    CreditFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    CreditFrame.Parent = ScreenGui

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, 0, 1, 0)
    Label.Text = "💎 Credits 💎\nOwner👑: You\nDiscord: your_link"
    Label.Font = Enum.Font.GothamBold
    Label.TextSize = 16
    Label.TextColor3 = Color3.fromRGB(0,255,0)
    Label.BackgroundTransparency = 1
    Label.Parent = CreditFrame

    local ReturnBtn = Instance.new("TextButton")
    ReturnBtn.Size = UDim2.new(0, 80, 0, 30)
    ReturnBtn.Position = UDim2.new(0, 10, 1, -40)
    ReturnBtn.Text = "Return"
    ReturnBtn.Font = Enum.Font.Gotham
    ReturnBtn.TextSize = 14
    ReturnBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    ReturnBtn.TextColor3 = Color3.new(1,1,1)
    ReturnBtn.Parent = CreditFrame

    ReturnBtn.MouseButton1Click:Connect(function()
        CreditFrame:Destroy()
        MainFrame.Visible = true
    end)
end)

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

print("BrookHub loaded successfully!")
