-- ⚡ RENINIX HUB COMPLETO - Cole direto no executor! (Estilo Xmenu Dark) 🧠💎
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local player = Players.LocalPlayer
local PLACE_ID = 109983668079237

-- Vars
local character = player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")
local baseCFrame
local noclipEnabled, espEnabled, crashing = false
local connections = {}

player.CharacterAdded:Connect(function(char)
    character = char
    humanoid = char:WaitForChild("Humanoid")
    rootPart = char:WaitForChild("HumanoidRootPart")
end)

-- UI XMENU STYLE (Dark, Toggles Azuis, Draggable)
local sg = Instance.new("ScreenGui", player.PlayerGui)
sg.Name = "ReninixHub"
sg.ResetOnSpawn = false

local mf = Instance.new("Frame", sg)
mf.Size = UDim2.new(0, 500, 0, 450)
mf.Position = UDim2.new(0.5, -250, 0.5, -225)
mf.BackgroundColor3 = Color3.fromRGB(20,20,20)
mf.Active = true
mf.Draggable = true
mf.Visible = false  -- Escondido no início

local uc = Instance.new("UICorner", mf)
uc.CornerRadius = UDim.new(0,12)

-- Título
local tl = Instance.new("TextLabel", mf)
tl.Size = UDim2.new(1,0,0,60)
tl.BackgroundTransparency = 1
tl.Text = "⚡ Reninix Hub"
tl.TextColor3 = Color3.new(1,1,1)
tl.TextSize = 28
tl.Font = Enum.Font.GothamBold

-- Content
local sf = Instance.new("ScrollingFrame", mf)
sf.Size = UDim2.new(1,-20,1,-80)
sf.Position = UDim2.new(0,10,0,70)
sf.BackgroundTransparency = 1
sf.CanvasSize = UDim2.new(0,0,0,800)

-- Toggle Function
local function addToggle(text, callback)
    local btn = Instance.new("TextButton", sf)
    btn.Size = UDim2.new(1,0,0,50)
    btn.BackgroundColor3 = Color3.fromRGB(40,40,40)
    btn.Text = text .. ": OFF"
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.Gotham
    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.Text = text .. ": " .. (state and "ON" or "OFF")
        btn.BackgroundColor3 = state and Color3.fromRGB(0,150,255) or Color3.fromRGB(40,40,40)
        callback(state)
    end)
end

-- Noclip
addToggle("⭐ Noclip", function(on)
    noclipEnabled = on
    if on then
        connections.noclip = RunService.Heartbeat:Connect(function()
            for _, p in pairs(character:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide = false end
            end
        end)
    else
        connections.noclip:Disconnect()
        for _, p in pairs(character:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = true end
        end
    end
end)

-- ESP 100M+
addToggle("🧠 100M+ ESP", function(on)
    espEnabled = on
    if on then
        connections.esp = RunService.Heartbeat:Connect(function()
            for _, m in pairs(workspace:GetChildren()) do
                if m:IsA("Model") and m:FindFirstChild("Value") and m.Value.Value >= 100000000 and m ~= character then
                    if not m:FindFirstChild("ESP") then
                        local box = Instance.new("BoxHandleAdornment", m)
                        box.Name = "ESP"
                        box.Adornee = m.PrimaryPart
                        box.Size = Vector3.new(4,6,4)
                        box.Color3 = Color3.new(1,1,0)
                        box.Transparency = 0.5
                        box.AlwaysOnTop = true
                    end
                end
            end
        end)
    else
        connections.esp:Disconnect()
        for _, m in pairs(workspace:GetChildren()) do
            if m:FindFirstChild("ESP") then m.ESP:Destroy() end
        end
    end
end)

-- Server Crash
addToggle("💥 Server Crash", function(on)
    crashing = on
    if on then
        connections.crash = RunService.Heartbeat:Connect(function()
            for _, r in pairs(game:GetDescendants()) do
                if r:IsA("RemoteEvent") then
                    pcall(r.FireServer, r, "crash")
                end
            end
        end)
    else
        connections.crash:Disconnect()
    end
end)

-- Botões
local function addBtn(text, callback)
    local btn = Instance.new("TextButton", sf)
    btn.Size = UDim2.new(1,0,0,45)
    btn.BackgroundColor3 = Color3.fromRGB(0,170,255)
    btn.Text = text
    btn.TextColor3 = Color3.new(0,0,0)
    btn.Font = Enum.Font.GothamBold
    btn.MouseButton1Click:Connect(callback)
end

addBtn("📍 Set Base", function()
    baseCFrame = rootPart.CFrame
    print("Base set!")
end)

addBtn("🚀 TP Base", function()
    if baseCFrame then
        rootPart.CFrame = baseCFrame
    end
end)

addBtn("💀 Self Crash", function()
    TeleportService:Teleport(0, player)
end)

addBtn("🚀 Hopper 100M+", function()
    -- Hopper simples pra servers novos
    TeleportService:Teleport(PLACE_ID, player)
end)

-- Toggle Menu com INSERT
local UIS = game:GetService("UserInputService")
mf.Visible = false
UIS.InputBegan:Connect(function(inp)
    if inp.KeyCode == Enum.KeyCode.Insert then
        mf.Visible = not mf.Visible
    end
end)

print("⚡ Reninix Hub carregado! Pressione INSERT pra abrir!")
