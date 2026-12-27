
--[[
    LSMENU v1.0
    Roblox Studio - LocalScript
    Interface compacta preta e roxa
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Evita duplicar a interface
local old = playerGui:FindFirstChild("LSMENU")
if old then old:Destroy() end

local purple = Color3.fromRGB(145, 75, 220)
local dark = Color3.fromRGB(15, 12, 21)
local white = Color3.fromRGB(240, 230, 255)

local gui = Instance.new("ScreenGui")
gui.Name = "LSMENU"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(245, 220)
main.Position = UDim2.new(0.5, -122, 0.5, -110)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = purple
stroke.Thickness = 2
stroke.Parent = main

-- Cabeçalho
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 38)
header.BackgroundColor3 = Color3.fromRGB(37, 22, 52)
header.BorderSizePixel = 0
header.Parent = main

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 10)
headerCorner.Parent = header

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -75, 1, 0)
title.Position = UDim2.fromOffset(12, 0)
title.BackgroundTransparency = 1
title.Text = "LSMENU"
title.TextColor3 = white
title.Font = Enum.Font.GothamBold
title.TextSize = 17
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

local minimize = Instance.new("TextButton")
minimize.Size = UDim2.fromOffset(28, 27)
minimize.Position = UDim2.new(1, -63, 0, 5)
minimize.Text = "-"
minimize.TextSize = 20
minimize.Font = Enum.Font.GothamBold
minimize.TextColor3 = white
minimize.BackgroundColor3 = purple
minimize.Parent = header

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(28, 27)
close.Position = UDim2.new(1, -31, 0, 5)
close.Text = "X"
close.TextSize = 14
close.Font = Enum.Font.GothamBold
close.TextColor3 = white
close.BackgroundColor3 = Color3.fromRGB(100, 35, 100)
close.Parent = header

-- Status
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -20, 0, 22)
status.Position = UDim2.fromOffset(10, 42)
status.BackgroundTransparency = 1
status.Text = "BAZOOKA FOR ANIMALS"
status.TextColor3 = purple
status.Font = Enum.Font.GothamBold
status.TextSize = 11
status.Parent = main

local function createToggle(name, y)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -24, 0, 36)
    button.Position = UDim2.fromOffset(12, y)
    button.BackgroundColor3 = Color3.fromRGB(35, 27, 45)
    button.Text = name .. "  [OFF]"
    button.TextColor3 = white
    button.TextSize = 12
    button.Font = Enum.Font.GothamBold
    button.AutoButtonColor = true
    button.Parent = main

    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 7)
    c.Parent = button

    local enabled = false

    button.MouseButton1Click:Connect(function()
        enabled = not enabled

        button.Text = name .. (enabled and "  [ON]" or "  [OFF]")
        button.BackgroundColor3 = enabled
            and Color3.fromRGB(83, 43, 125)
            or Color3.fromRGB(35, 27, 45)

        status.Text = name .. (enabled and " ATIVADO" or " DESATIVADO")
    end)

    return button
end

local autoTrain = createToggle("AUTO TRAIN", 70)
local bestPet = createToggle("BEST PET", 112)
local auto2x = createToggle("AUTO 2X", 154)

-- Arrastar com mouse
local dragging = false
local dragStart
local startPosition

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart

        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- Minimizar
local minimized = false

minimize.MouseButton1Click:Connect(function()
    minimized = not minimized

    for _, obj in ipairs(main:GetChildren()) do
        if obj ~= header and obj ~= stroke then
            obj.Visible = not minimized
        end
    end

    main.Size = minimized
        and UDim2.fromOffset(245, 38)
        or UDim2.fromOffset(245, 220)
end)

-- Fechar
close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)
