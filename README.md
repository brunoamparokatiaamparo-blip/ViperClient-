local P, R, W = game:GetService("Players"), game:GetService("RunService"), game:GetService("Workspace")
local LP, Cam = P.LocalPlayer, W.CurrentCamera
local Gui = Instance.new("ScreenGui", LP:WaitForChild("PlayerGui", 10))

local function round(p, r)
    local c = Instance.new("UICorner", p)
    c.CornerRadius = UDim.new(0, r or 12)
end

local Mini = Instance.new("TextButton", Gui)
Mini.Size, Mini.Position, Mini.BackgroundColor3 = UDim2.new(0, 140, 0, 45), UDim2.new(0.05, 0, 0.1, 0), Color3.fromRGB(145, 0, 255)
Mini.Text, Mini.TextColor3, Mini.Font, Mini.TextSize, Mini.Visible, Mini.Active, Mini.Draggable = "ViperClient", Color3.new(1,1,1), 4, 18, false, true, true
round(Mini, 10)

local Main = Instance.new("Frame", Gui)
Main.Size, Main.Position, Main.BackgroundColor3 = UDim2.new(0, 340, 0, 480), UDim2.new(0.5, -170, 0.5, -240), Color3.fromRGB(145, 0, 255)
Main.Active, Main.Draggable = true, true
round(Main, 15)

local Stroke = Instance.new("UIStroke", Main)
Stroke.Color, Stroke.Thickness = Color3.fromRGB(220, 100, 255), 4

local function createText(txt, pos, parent, size)
    local l = Instance.new("TextLabel", parent)
    l.Size, l.Position, l.Text, l.TextColor3, l.Font, l.TextSize = UDim2.new(1, 0, 0, 30), pos, txt, Color3.new(1,1,1), 4, size or 16
    l.BackgroundTransparency, l.TextXAlignment = 1, 0 return l
end

local function createBox(val, pos, parent, cb)
    local b = Instance.new("TextBox", parent)
    b.Size, b.Position, b.Text, b.BackgroundColor3, b.TextColor3, b.TextSize = UDim2.new(0.9, 0, 0, 40), pos, tostring(val), Color3.fromRGB(110, 0, 210), Color3.new(1,1,1), 20
    round(b, 8) b.FocusLost:Connect(function() cb(tonumber(b.Text) or val) end) return b
end

local CloseBtn = Instance.new("TextButton", Main)
CloseBtn.Size, CloseBtn.Position, CloseBtn.BackgroundTransparency, CloseBtn.Text, CloseBtn.TextColor3, CloseBtn.Font, CloseBtn.TextSize = UDim2.new(0, 30, 0, 30), UDim2.new(1, -35, 0, 8), 1, "X", Color3.fromRGB(255, 80, 80), 4, 22

CloseBtn.MouseButton1Click:Connect(function() Main.Visible = false Mini.Visible = true end)
Mini.MouseButton1Click:Connect(function() Mini.Visible = false Main.Visible = true end)

local Info = Instance.new("Frame", Main)
Info.Size, Info.Position, Info.BackgroundColor3 = UDim2.new(0.9, 0, 0, 80), UDim2.new(0.05, 0, 0, 45), Color3.fromRGB(80, 0, 150)
round(Info, 10)

local Img = Instance.new("ImageLabel", Info)
Img.Size, Img.Position, Img.BackgroundColor3, Img.Image = UDim2.new(0, 70, 0, 70), UDim2.new(0, 5, 0, 5), Color3.fromRGB(50, 0, 100), P:GetUserThumbnailAsync(LP.UserId, 0, 0)
round(Img, 8)

local userL = createText(" Nick: " .. LP.Name, UDim2.new(0.25, 0, 0, 10), Info, 16)
local fpsL = createText(" FPS: ...", UDim2.new(0.25, 0, 0, 40), Info, 16)
createText("VIPER CLIENT V1", UDim2.new(0.05, 0, 0, 10), Main, 20)

local spd, fov, aim = 16, 100, false

local FOVCircle = Instance.new("Frame", Gui)
FOVCircle.AnchorPoint, FOVCircle.Position = Vector2.new(0.5, 0.5), UDim2.new(0.5, 0, 0.5, 0)
FOVCircle.Size = UDim2.new(0, fov * 2, 0, fov * 2)
FOVCircle.BackgroundColor3, FOVCircle.BackgroundTransparency, FOVCircle.BorderSizePixel, FOVCircle.BorderColor3, FOVCircle.Visible = Color3.fromRGB(0, 150, 255), 0.9, 2, Color3.fromRGB(0, 200, 255), false
round(FOVCircle, 9999)

createText("speed:", UDim2.new(0.05, 0, 0, 140), Main, 16)
createBox(spd, UDim2.new(0.05, 0, 0, 170), Main, function(v) spd = math.clamp(v, 0, 1500) end)

createText("Raio FOV:", UDim2.new(0.05, 0, 0, 220), Main, 16)
createBox(fov, UDim2.new(0.05, 0, 0, 250), Main, function(v) fov = math.clamp(v, 10, 800) FOVCircle.Size = UDim2.new(0, fov * 2, 0, fov * 2) end)

local Btn = Instance.new("TextButton", Main)
Btn.Size, Btn.Position, Btn.BackgroundColor3, Btn.Text, Btn.TextColor3, Btn.Font, Btn.TextSize = UDim2.new(0.9, 0, 0, 50), UDim2.new(0.05, 0, 0, 320), Color3.fromRGB(110, 0, 210), "AIMBOT: OFF", Color3.new(1,1,1), 4, 20
round(Btn, 10)

Btn.MouseButton1Click:Connect(function()
    aim = not aim
    Btn.Text = aim and "AIMBOT: ON" or "AIMBOT: OFF"
    Btn.BackgroundColor3 = aim and Color3.fromRGB(220, 50, 255) or Color3.fromRGB(110, 0, 210)
    FOVCircle.Visible = aim
end)

local frames, last = 0, os.clock()
R.RenderStepped:Connect(function()
    frames = frames + 1
    if os.clock() - last >= 1 then fpsL.Text = " FPS: " .. frames frames, last = 0, os.clock() end
    if LP.Character and LP.Character:FindFirstChildOfClass("Humanoid") then LP.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = spd end
    
    if aim then
        local target, close = nil, fov
        for _, p in pairs(P:GetPlayers()) do
            if p ~= LP and p.Character and p.Character:FindFirstChild("Head") and p.Character:FindFirstChildOfClass("Humanoid") and p.Character:FindFirstChildOfClass("Humanoid").Health > 0 then
                local pos, vis = Cam:WorldToViewportPoint(p.Character.Head.Position)
                if vis then
                    local dist = (Vector2.new(pos.X, pos.Y) - Vector2.new(Cam.ViewportSize.X/2, Cam.ViewportSize.Y/2)).Magnitude
                    if dist < close then close, target = dist, p.Character.Head end
                end
            end
        end
        if target then Cam.CFrame = CFrame.new(Cam.CFrame.Position, target.Position) end
    end
end)

