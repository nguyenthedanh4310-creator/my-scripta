-- Lớp Kính Bảo Vệ Hình Vuông cho Roblox Dead Rail - Tương thích KRNL
-- Script tạo lá chắn hình vuông bảo vệ và chặn NPC

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- Biến toàn cục
local shieldActive = false
local shieldSize = 50
local shieldParts = {}
local shieldConnection = nil
local gui = nil
local npcCollection = {}

-- Tạo GUI điều khiển
function createControlGUI()
    -- Tạo ScreenGui
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "ShieldControlGUI"
    screenGui.Parent = player.PlayerGui
    
    -- Nút điều khiển chính (góc màn hình)
    local mainButton = Instance.new("TextButton")
    mainButton.Name = "MainControlButton"
    mainButton.Size = UDim2.new(0, 120, 0, 40)
    mainButton.Position = UDim2.new(1, -130, 0, 20)
    mainButton.AnchorPoint = Vector2.new(0, 0)
    mainButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    mainButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    mainButton.Text = "Mở Menu"
    mainButton.Font = Enum.Font.GothamBold
    mainButton.TextSize = 14
    mainButton.BorderSizePixel = 0
    mainButton.ZIndex = 10
    mainButton.Parent = screenGui
    
    -- Menu chính (ẩn ban đầu)
    local mainMenu = Instance.new("Frame")
    mainMenu.Name = "MainMenu"
    mainMenu.Size = UDim2.new(0, 350, 0, 280)
    mainMenu.Position = UDim2.new(0.5, -175, 0.5, -140)
    mainMenu.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
    mainMenu.BorderSizePixel = 0
    mainMenu.Visible = false
    mainMenu.ZIndex = 5
    mainMenu.Parent = screenGui
    
    -- Tiêu đề menu
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, 0, 0, 40)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.BackgroundColor3 = Color3.fromRGB(30, 40, 60)
    title.TextColor3 = Color3.fromRGB(0, 200, 255)
    title.Text = "KÍNH BẢO VỆ HÌNH VUÔNG"
    title.Font = Enum.Font.GothamBold
    title.TextSize = 16
    title.BorderSizePixel = 0
    title.ZIndex = 6
    title.Parent = mainMenu
    
    -- Nút đóng menu
    local closeButton = Instance.new("TextButton")
    closeButton.Name = "CloseButton"
    closeButton.Size = UDim2.new(0, 30, 0, 30)
    closeButton.Position = UDim2.new(1, -35, 0, 5)
    closeButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeButton.Text = "X"
    closeButton.Font = Enum.Font.GothamBold
    closeButton.TextSize = 16
    closeButton.BorderSizePixel = 0
    closeButton.ZIndex = 7
    closeButton.Parent = mainMenu
    
    -- Nhãn kích thước
    local sizeLabel = Instance.new("TextLabel")
    sizeLabel.Name = "SizeLabel"
    sizeLabel.Size = UDim2.new(1, -40, 0, 30)
    sizeLabel.Position = UDim2.new(0, 20, 0, 60)
    sizeLabel.BackgroundTransparency = 1
    sizeLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    sizeLabel.Text = "Kích thước lá chắn: 50"
    sizeLabel.Font = Enum.Font.Gotham
    sizeLabel.TextSize = 14
    sizeLabel.TextXAlignment = Enum.TextXAlignment.Left
    sizeLabel.ZIndex = 6
    sizeLabel.Parent = mainMenu
    
    -- Ô nhập kích thước
    local sizeInput = Instance.new("TextBox")
    sizeInput.Name = "SizeInput"
    sizeInput.Size = UDim2.new(0, 80, 0, 30)
    sizeInput.Position = UDim2.new(1, -100, 0, 60)
    sizeInput.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    sizeInput.TextColor3 = Color3.fromRGB(255, 255, 255)
    sizeInput.Text = "50"
    sizeInput.Font = Enum.Font.Gotham
    sizeInput.TextSize = 14
    sizeInput.PlaceholderText = "1-200"
    sizeInput.ZIndex = 6
    sizeInput.Parent = mainMenu
    
    -- Thông báo NPC
    local npcLabel = Instance.new("TextLabel")
    npcLabel.Name = "NpcLabel"
    npcLabel.Size = UDim2.new(1, -40, 0, 50)
    npcLabel.Position = UDim2.new(0, 20, 0, 100)
    npcLabel.BackgroundTransparency = 1
    npcLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    npcLabel.Text = "Lá chắn sẽ chặn: Zombie, Sói, Ma cà rồng, Tesla và tất cả NPC"
    npcLabel.Font = Enum.Font.Gotham
    npcLabel.TextSize = 12
    npcLabel.TextXAlignment = Enum.TextXAlignment.Left
    npcLabel.TextWrapped = true
    npcLabel.ZIndex = 6
    npcLabel.Parent = mainMenu
    
    -- Nút bật kính
    local activateButton = Instance.new("TextButton")
    activateButton.Name = "ActivateButton"
    activateButton.Size = UDim2.new(0.45, 0, 0, 40)
    activateButton.Position = UDim2.new(0.025, 0, 0.75, 0)
    activateButton.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
    activateButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    activateButton.Text = "BẬT KÍNH"
    activateButton.Font = Enum.Font.GothamBold
    activateButton.TextSize = 14
    activateButton.BorderSizePixel = 0
    activateButton.ZIndex = 6
    activateButton.Parent = mainMenu
    
    -- Nút tắt kính
    local deactivateButton = Instance.new("TextButton")
    deactivateButton.Name = "DeactivateButton"
    deactivateButton.Size = UDim2.new(0.45, 0, 0, 40)
    deactivateButton.Position = UDim2.new(0.525, 0, 0.75, 0)
    deactivateButton.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
    deactivateButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    deactivateButton.Text = "TẮT KÍNH"
    deactivateButton.Font = Enum.Font.GothamBold
    deactivateButton.TextSize = 14
    deactivateButton.BorderSizePixel = 0
    deactivateButton.ZIndex = 6
    deactivateButton.Parent = mainMenu
    
    -- Xử lý sự kiện
    local menuOpen = false
    
    mainButton.MouseButton1Click:Connect(function()
        menuOpen = not menuOpen
        mainMenu.Visible = menuOpen
        mainButton.Text = menuOpen and "Đóng Menu" or "Mở Menu"
    end)
    
    closeButton.MouseButton1Click:Connect(function()
        menuOpen = false
        mainMenu.Visible = false
        mainButton.Text = "Mở Menu"
    end)
    
    -- Xử lý ô nhập kích thước
    sizeInput.FocusLost:Connect(function(enterPressed)
        local newSize = tonumber(sizeInput.Text)
        if newSize and newSize >= 1 and newSize <= 200 then
            shieldSize = newSize
            sizeLabel.Text = "Kích thước lá chắn: " .. shieldSize
            sizeInput.Text = tostring(shieldSize)
            
            -- Cập nhật kích thước shield nếu đang bật
            if shieldActive then
                updateShieldSize()
            end
        else
            -- Nếu nhập không hợp lệ, khôi phục giá trị cũ
            sizeInput.Text = tostring(shieldSize)
        end
    end)
    
    -- Xử lý nút bật/tắt
    activateButton.MouseButton1Click:Connect(function()
        activateShield()
    end)
    
    deactivateButton.MouseButton1Click:Connect(function()
        deactivateShield()
    end)
    
    return screenGui
end

-- Tìm và lưu trữ tất cả NPC trong game
function collectNPCs()
    npcCollection = {}
    
    -- Tìm các NPC trong workspace
    for _, obj in pairs(Workspace:GetDescendants()) do
        if isNPC(obj) then
            table.insert(npcCollection, obj)
        end
    end
    
    -- Theo dõi NPC mới được thêm vào
    Workspace.DescendantAdded:Connect(function(obj)
        if isNPC(obj) then
            table.insert(npcCollection, obj)
        end
    end)
end

-- Kiểm tra xem object có phải là NPC không
function isNPC(obj)
    if obj:IsA("Model") then
        local humanoid = obj:FindFirstChildOfClass("Humanoid")
        local head = obj:FindFirstChild("Head")
        
        if humanoid and head then
            local name = obj.Name:lower()
            
            -- Kiểm tra tên các NPC trong Dead Rail
            if string.find(name, "zombie") or 
               string.find(name, "wolf") or 
               string.find(name, "vampire") or 
               string.find(name, "tesla") or
               string.find(name, "werewolf") or
               string.find(name, "miner") or
               string.find(name, "banker") or
               string.find(name, "outlaw") or
               string.find(name, "goliath") or
               string.find(name, "easter") then
                return true
            end
            
            -- Kiểm tra các NPC khác dựa trên appearance
            if not game.Players:GetPlayerFromCharacter(obj) then
                return true
            end
        end
    end
    return false
end

-- Đẩy NPC ra khỏi lá chắn
function pushNPCsAway()
    for _, npc in pairs(npcCollection) do
        if npc and npc.Parent then
            local humanoidRootPart = npc:FindFirstChild("HumanoidRootPart") or npc:FindFirstChild("Head")
            if humanoidRootPart and character and humanoidRootPart then
                local npcPos = humanoidRootPart.Position
                local playerPos = humanoidRootPart.Position
                local distance = (npcPos - playerPos).Magnitude
                
                -- Nếu NPC ở quá gần, đẩy chúng ra
                if distance < shieldSize / 2 + 5 then
                    local direction = (npcPos - playerPos).Unit
                    local newPosition = playerPos + direction * (shieldSize / 2 + 10)
                    
                    -- Đẩy NPC ra xa
                    humanoidRootPart.Velocity = direction * 50
                    
                    -- Gây sát thương cho NPC nếu cần
                    local humanoid = npc:FindFirstChildOfClass("Humanoid")
                    if humanoid then
                        humanoid:TakeDamage(10) -- Gây 10 damage mỗi lần chạm
                    end
                end
            end
        end
    end
end

-- Tạo lá chắn hình vuông bảo vệ
function createShield()
    if not character then return end
    
    -- Xóa shield cũ nếu có
    for _, part in pairs(shieldParts) do
        if part then
            part:Destroy()
        end
    end
    shieldParts = {}
    
    -- Tạo các phần của shield (hình hộp)
    local shieldPart = Instance.new("Part")
    shieldPart.Name = "Shield"
    shieldPart.Size = Vector3.new(shieldSize, shieldSize, shieldSize)
    shieldPart.Shape = Enum.PartType.Block
    shieldPart.Material = Enum.Material.Neon
    shieldPart.BrickColor = BrickColor.new("Bright blue")
    shieldPart.Transparency = 0.7
    shieldPart.CanCollide = false
    shieldPart.Anchored = true
    shieldPart.Parent = workspace
    
    -- Tạo hiệu ứng cho shield
    local glow = Instance.new("SurfaceLight")
    glow.Brightness = 2
    glow.Range = shieldSize
    glow.Color = Color3.fromRGB(0, 100, 255)
    glow.Parent = shieldPart
    
    -- Tạo các cạnh của hình vuông để dễ nhìn hơn
    createShieldEdges(shieldPart.Position, shieldSize)
    
    table.insert(shieldParts, shieldPart)
    
    return shieldPart
end

-- Tạo các cạnh của lá chắn hình vuông
function createShieldEdges(position, size)
    local edgeThickness = 2
    local halfSize = size / 2
    
    -- Tạo 12 cạnh cho hình hộp
    local edges = {
        -- Các cạnh đáy
        {CFrame.new(position.X, position.Y - halfSize, position.Z - halfSize), Vector3.new(size, edgeThickness, edgeThickness)},
        {CFrame.new(position.X, position.Y - halfSize, position.Z + halfSize), Vector3.new(size, edgeThickness, edgeThickness)},
        {CFrame.new(position.X - halfSize, position.Y - halfSize, position.Z), Vector3.new(edgeThickness, edgeThickness, size)},
        {CFrame.new(position.X + halfSize, position.Y - halfSize, position.Z), Vector3.new(edgeThickness, edgeThickness, size)},
        
        -- Các cạnh đỉnh
        {CFrame.new(position.X, position.Y + halfSize, position.Z - halfSize), Vector3.new(size, edgeThickness, edgeThickness)},
        {CFrame.new(position.X, position.Y + halfSize, position.Z + halfSize), Vector3.new(size, edgeThickness, edgeThickness)},
        {CFrame.new(position.X - halfSize, position.Y + halfSize, position.Z), Vector3.new(edgeThickness, edgeThickness, size)},
        {CFrame.new(position.X + halfSize, position.Y + halfSize, position.Z), Vector3.new(edgeThickness, edgeThickness, size)},
        
        -- Các cạnh dọc
        {CFrame.new(position.X - halfSize, position.Y, position.Z - halfSize), Vector3.new(edgeThickness, size, edgeThickness)},
        {CFrame.new(position.X + halfSize, position.Y, position.Z - halfSize), Vector3.new(edgeThickness, size, edgeThickness)},
        {CFrame.new(position.X - halfSize, position.Y, position.Z + halfSize), Vector3.new(edgeThickness, size, edgeThickness)},
        {CFrame.new(position.X + halfSize, position.Y, position.Z + halfSize), Vector3.new(edgeThickness, size, edgeThickness)}
    }
    
    for _, edgeData in pairs(edges) do
        local edge = Instance.new("Part")
        edge.Size = edgeData[2]
        edge.CFrame = edgeData[1]
        edge.Material = Enum.Material.Neon
        edge.BrickColor = BrickColor.new("Bright blue")
        edge.Transparency = 0.3
        edge.CanCollide = false
        edge.Anchored = true
        edge.Parent = workspace
        table.insert(shieldParts, edge)
    end
end

-- Cập nhật kích thước shield
function updateShieldSize()
    for _, part in pairs(shieldParts) do
        if part then
            part:Destroy()
        end
    end
    shieldParts = {}
    
    -- Tạo lại shield với kích thước mới
    if shieldActive then
        createShield()
    end
end

-- Kích hoạt shield
function activateShield()
    if shieldActive then return end
    
    shieldActive = true
    local shield = createShield()
    
    -- Bắt đầu thu thập NPC
    collectNPCs()
    
    -- Kết nối để cập nhật vị trí shield và đẩy NPC
    shieldConnection = RunService.Heartbeat:Connect(function()
        if character and humanoidRootPart and shield then
            shield.Position = humanoidRootPart.Position
            
            -- Đẩy NPC ra xa
            pushNPCsAway()
        else
            -- Nếu character không tồn tại, thử lấy lại
            character = player.Character
            if character then
                humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
            end
        end
    end)
    
    -- Thông báo
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "KÍNH BẢO VỆ HÌNH VUÔNG",
        Text = "Đã kích hoạt lá chắn! NPC sẽ bị chặn.",
        Duration = 3,
        Icon = "rbxassetid://4483345998"
    })
end

-- Tắt shield
function deactivateShield()
    shieldActive = false
    
    -- Ngắt kết nối cập nhật vị trí
    if shieldConnection then
        shieldConnection:Disconnect()
        shieldConnection = nil
    end
    
    -- Xóa shield
    for _, part in pairs(shieldParts) do
        if part then
            part:Destroy()
        end
    end
    shieldParts = {}
    
    -- Thông báo
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "KÍNH BẢO VỆ",
        Text = "Đã tắt lá chắn bảo vệ!",
        Duration = 3,
        Icon = "rbxassetid://4483345998"
    })
end

-- Xử lý khi character chết/respawn
player.CharacterAdded:Connect(function(newCharacter)
    character = newCharacter
    humanoidRootPart = newCharacter:WaitForChild("HumanoidRootPart")
    
    -- Nếu shield đang bật, tạo lại shield mới
    if shieldActive then
        wait(1) -- Đợi character load hoàn toàn
        activateShield()
    end
end)

-- Khởi tạo GUI
wait(1) -- Đợi game load
gui = createControlGUI()

-- Thông báo script đã sẵn sàng
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "KÍNH BẢO VỆ HÌNH VUÔNG",
    Text = "Script đã sẵn sàng! Nhập kích thước 1-200 và bật kính.",
    Duration = 5,
    Icon = "rbxassetid://4483345998"
})

print("=== KÍNH BẢO VỆ HÌNH VUÔNG - DEAD RAIL ===")
print("Script by KRNL User")
print("Nhấn nút Mở Menu để điều khiển")
print("Nhập kích thước: 1-200")
print("Lá chắn sẽ chặn: Zombie, Sói, Ma cà rồng, Tesla, và tất cả NPC")
print("BẬT KÍNH: Tạo lá chắn hình vuông bảo vệ")
print("TẮT KÍNH: Xóa lá chắn bảo vệ")
