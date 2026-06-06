loadstring([[
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local UserInputService = game:GetService("UserInputService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local Workspace = game:GetService("Workspace")
    local TweenService = game:GetService("TweenService")
    local Debris = game:GetService("Debris")
    local SoundService = game:GetService("SoundService")
    local LocalPlayer = Players.LocalPlayer
    
    local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/wally-rblx/LinoriaLib/main/Library.lua"))()
    local Toggles = {}
    local sliders = {}
    
    local Window = Library:CreateWindow("COOLKID FE KILLER [NDS 2026]")
    local MainTab = Window:AddTab("COMBAT")
    
    local CombatBox = MainTab:AddLeftGroupbox("KILL SYSTEM")
    local DashBox = MainTab:AddRightGroupbox("DASH SYSTEM")
    
    Toggles["Kill Mode"] = CombatBox:AddToggle("Kill Mode (Tekan Tombol)", false)
    Toggles["Dash Mode"] = DashBox:AddToggle("Dash Mode (Tekan Tombol)", false)
    
    sliders["Kill Range"] = CombatBox:AddSlider("Jarak Kill", 5, 1, 25, 1)
    sliders["Dash Distance"] = DashBox:AddSlider("Jarak Dash", 20, 5, 50, 1)
    
    local isAttacking = false
    local lastKillTime = 0
    local lastDashTime = 0
    local dashCooldown = 1.5
    
    local function GetClosestPlayer()
        local closest = nil
        local minDist = math.huge
        local localChar = LocalPlayer.Character
        if not localChar then return nil end
        local localRoot = localChar:FindFirstChild("HumanoidRootPart")
        if not localRoot then return nil end
        
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local char = plr.Character
                if char and char.Parent then
                    local hrp = char:FindFirstChild("HumanoidRootPart")
                    local hum = char:FindFirstChild("Humanoid")
                    if hrp and hum and hum.Health > 0 then
                        local dist = (localRoot.Position - hrp.Position).Magnitude
                        if dist < minDist and dist <= sliders["Kill Range"].Value then
                            minDist = dist
                            closest = plr
                        end
                    end
                end
            end
        end
        return closest, minDist
    end
    
    local function PlaySoundForOthers(soundId, position)
        local soundPart = Instance.new("Part")
        soundPart.Size = Vector3.new(1,1,1)
        soundPart.Anchored = true
        soundPart.CanCollide = false
        soundPart.Transparency = 1
        soundPart.Position = position
        soundPart.Parent = Workspace
        
        local sound = Instance.new("Sound")
        sound.SoundId = soundId
        sound.Volume = 1
        sound.MaxDistance = 100
        sound.Parent = soundPart
        sound:Play()
        
        Debris:AddItem(soundPart, 2)
    end
    
    local function CreateChokeEffectForOthers(targetChar, targetHumanoid)
        local localChar = LocalPlayer.Character
        if not localChar then return end
        
        local localRoot = localChar:FindFirstChild("HumanoidRootPart")
        local targetRoot = targetChar:FindFirstChild("HumanoidRootPart")
        if not localRoot or not targetRoot then return end
        
        local ropePart = Instance.new("Part")
        ropePart.Size = Vector3.new(0.2, 2, 0.2)
        ropePart.BrickColor = BrickColor.new("Brown")
        ropePart.Material = Enum.Material.Neon
        ropePart.Anchored = false
        ropePart.CanCollide = false
        ropePart.Parent = Workspace
        
        local attachment1 = Instance.new("Attachment")
        attachment1.Parent = localRoot
        local attachment2 = Instance.new("Attachment")
        attachment2.Parent = targetRoot
        
        local rope = Instance.new("RopeConstraint")
        rope.Parent = ropePart
        rope.Attachment0 = attachment1
        rope.Attachment1 = attachment2
        rope.Length = (localRoot.Position - targetRoot.Position).Magnitude
        rope.Thickness = 0.3
        rope.Color = Color3.fromRGB(139, 69, 19)
        
        Debris:AddItem(ropePart, 1.5)
        Debris:AddItem(attachment1, 1.5)
        Debris:AddItem(attachment2, 1.5)
        
        local bloodDecal = Instance.new("Decal")
        bloodDecal.Texture = "rbxassetid://10448530138"
        bloodDecal.Face = Enum.NormalId.Front
        bloodDecal.Parent = targetChar:FindFirstChild("Head") or targetChar.PrimaryPart or targetChar
        Debris:AddItem(bloodDecal, 2)
        
        for i = 1, 15 do
            local particle = Instance.new("Part")
            particle.Size = Vector3.new(0.4, 0.4, 0.4)
            particle.BrickColor = BrickColor.new("Really red")
            particle.Material = Enum.Material.Neon
            particle.CFrame = targetRoot.CFrame * CFrame.new(math.random(-2,2), math.random(0,3), math.random(-2,2))
            particle.Anchored = true
            particle.CanCollide = false
            particle.Parent = Workspace
            local bodyVel = Instance.new("BodyVelocity")
            bodyVel.Velocity = Vector3.new(math.random(-25,25), math.random(15,40), math.random(-25,25))
            bodyVel.MaxForce = Vector3.new(100000, 100000, 100000)
            bodyVel.Parent = particle
            Debris:AddItem(particle, 0.8)
            Debris:AddItem(bodyVel, 0.8)
        end
        
        PlaySoundForOthers("rbxassetid://9120386436", targetRoot.Position)
    end
    
    local function KillTarget(target)
        local targetChar = target.Character
        if not targetChar then return false end
        
        local humanoid = targetChar:FindFirstChild("Humanoid")
        if not humanoid then return false end
        
        if humanoid.Health <= 0 then return false end
        
        local remoteHits = {
            ReplicatedStorage:FindFirstChild("Damage"),
            ReplicatedStorage:FindFirstChild("TakeDamage"),
            ReplicatedStorage:FindFirstChild("Hit"),
            ReplicatedStorage:FindFirstChild("Attack"),
            ReplicatedStorage:FindFirstChild("DealDamage"),
            ReplicatedStorage:FindFirstChild("RemoteEvent"),
            ReplicatedStorage:FindFirstChild("Kill"),
        }
        
        for _, remote in pairs(remoteHits) do
            if remote then
                pcall(function()
                    remote:FireServer(targetChar, 9999)
                    remote:FireServer(target, 9999)
                    remote:FireServer(humanoid, 9999)
                end)
            end
        end
        
        local remoteFunctions = {
            ReplicatedStorage:FindFirstChild("DamageRequest"),
            ReplicatedStorage:FindFirstChild("HitRequest"),
        }
        
        for _, remote in pairs(remoteFunctions) do
            if remote then
                pcall(function()
                    remote:InvokeServer(targetChar, 9999)
                end)
            end
        end
        
        humanoid.Health = 0
        humanoid:BreakJoints()
        
        local hrp = targetChar:FindFirstChild("HumanoidRootPart")
        if hrp then
            local launchForce = Instance.new("BodyVelocity")
            launchForce.Velocity = Vector3.new(0, 70, 0)
            launchForce.MaxForce = Vector3.new(100000, 100000, 100000)
            launchForce.Parent = hrp
            Debris:AddItem(launchForce, 1)
        end
        
        local forceKill = Instance.new("NumberValue")
        forceKill.Name = "ForceKill"
        forceKill.Value = 1
        forceKill.Parent = targetChar
        Debris:AddItem(forceKill, 2)
        
        PlaySoundForOthers("rbxassetid://169697523", hrp and hrp.Position or targetChar.PrimaryPart.Position)
        
        return true
    end
    
    local function PerformKillSequence()
        if isAttacking then return false end
        if tick() - lastKillTime < 2 then return false end
        
        local target, dist = GetClosestPlayer()
        if not target then return false end
        
        local targetChar = target.Character
        if not targetChar then return false end
        
        local targetHumanoid = targetChar:FindFirstChild("Humanoid")
        if not targetHumanoid or targetHumanoid.Health <= 0 then return false end
        
        isAttacking = true
        
        local localChar = LocalPlayer.Character
        if localChar then
            local humanoid = localChar:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = 0
                humanoid.JumpPower = 0
            end
        end
        
        CreateChokeEffectForOthers(targetChar, targetHumanoid)
        
        task.wait(0.6)
        
        local success = KillTarget(target)
        
        if localChar then
            local humanoid = localChar:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = 16
                humanoid.JumpPower = 50
            end
        end
        
        if success then
            local deathMsg = Instance.new("Message")
            deathMsg.Text = "💀 " .. LocalPlayer.Name .. " mencekik " .. target.Name .. " sampai mati! 💀"
            deathMsg.Parent = Workspace
            Debris:AddItem(deathMsg, 3)
        end
        
        lastKillTime = tick()
        isAttacking = false
        
        return success
    end
    
    local function PerformDash()
        if tick() - lastDashTime < dashCooldown then return end
        
        local localChar = LocalPlayer.Character
        if not localChar then return end
        
        local hrp = localChar:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        local camera = Workspace.CurrentCamera
        local lookVector = camera.CFrame.LookVector
        
        local dashVector = lookVector * sliders["Dash Distance"].Value
        
        local targetPos = hrp.Position + dashVector
        
        local raycastParams = RaycastParams.new()
        raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
        raycastParams.FilterDescendantsInstances = {localChar}
        
        local rayResult = Workspace:Raycast(hrp.Position, dashVector, raycastParams)
        if rayResult then
            targetPos = rayResult.Position - lookVector * 2
        end
        
        local tweenInfo = TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        local tween = TweenService:Create(hrp, tweenInfo, {CFrame = CFrame.new(targetPos)})
        tween:Play()
        
        local humanoid = localChar:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = 0
            task.wait(0.15)
            humanoid.WalkSpeed = 16
        end
        
        PlaySoundForOthers("rbxassetid://9120386436", hrp.Position)
        
        lastDashTime = tick()
    end
    
    UserInputService.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then return end
        
        if Toggles["Kill Mode"].Value then
            local shouldKill = false
            if input.UserInputType == Enum.UserInputType.Keyboard then
                shouldKill = true
            elseif input.UserInputType == Enum.UserInputType.Touch then
                shouldKill = true
            elseif input.KeyCode == Enum.KeyCode.E then
                shouldKill = true
            elseif input.KeyCode == Enum.KeyCode.Q then
                shouldKill = true
            elseif input.KeyCode == Enum.KeyCode.F then
                shouldKill = true
            end
            if shouldKill then
                PerformKillSequence()
            end
        end
        
        if Toggles["Dash Mode"].Value then
            local shouldDash = false
            if input.KeyCode == Enum.KeyCode.LeftShift then
                shouldDash = true
            elseif input.KeyCode == Enum.KeyCode.R then
                shouldDash = true
            elseif input.UserInputType == Enum.UserInputType.Touch and input.Position.X > 500 then
                shouldDash = true
            end
            if shouldDash then
                PerformDash()
            end
        end
    end)
    
    local function ShowSuccessNotification()
        local notification = Instance.new("ScreenGui")
        notification.Name = "SuccessNotif"
        notification.Parent = LocalPlayer:WaitForChild("PlayerGui")
        
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(0, 350, 0, 80)
        frame.Position = UDim2.new(0.5, -175, 0.5, -40)
        frame.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
        frame.BackgroundTransparency = 0.1
        frame.BorderSizePixel = 2
        frame.BorderColor3 = Color3.fromRGB(255, 255, 0)
        frame.Parent = notification
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 10)
        corner.Parent = frame
        
        local text = Instance.new("TextLabel")
        text.Size = UDim2.new(1, 0, 1, 0)
        text.BackgroundTransparency = 1
        text.Text = "✨ script berhasil yayy kau menjadi vilain ✨"
        text.TextColor3 = Color3.fromRGB(255, 255, 0)
        text.TextScaled = true
        text.Font = Enum.Font.GothamBold
        text.TextWrapped = true
        text.Parent = frame
        
        local sound = Instance.new("Sound")
        sound.SoundId = "rbxassetid://138074122"
        sound.Volume = 0.5
        sound.Parent = notification
        sound:Play()
        
        local tweenInfo = TweenInfo.new(0.5, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out)
        local startPos = UDim2.new(0.5, -175, 0.5, -100)
        local endPos = UDim2.new(0.5, -175, 0.5, -40)
        frame.Position = startPos
        local tween = TweenService:Create(frame, tweenInfo, {Position = endPos})
        tween:Play()
        
        task.wait(3)
        local fadeOut = TweenService:Create(frame, TweenInfo.new(0.5), {BackgroundTransparency = 1, TextTransparency = 1})
        fadeOut:Play()
        task.wait(0.5)
        notification:Destroy()
    end
    
    local function ShowRobloxNotification()
        local StarterGui = game:GetService("StarterGui")
        StarterGui:SetCore("SendNotification", {
            Title = "SUCCESS",
            Text = "script berhasil yayy kau menjadi vilain",
            Duration = 5,
            Button1 = "OK",
            Icon = "rbxassetid://160306703"
        })
        
        local badge = Instance.new("BoolValue")
        badge.Name = "VillainStatus"
        badge.Value = true
        badge.Parent = LocalPlayer
        Debris:AddItem(badge, 30)
        
        local chatMessage = Instance.new("Message")
        chatMessage.Text = "[SYSTEM]: " .. LocalPlayer.Name .. " has become a VILLAIN!"
        chatMessage.Parent = Workspace
        Debris:AddItem(chatMessage, 5)
    end
    
    task.wait(1)
    ShowSuccessNotification()
    ShowRobloxNotification()
    
    Library:Notify("🔥 COOLKID FE KILLER 100% WORK | Tekan E/Q/F/Tap = Kill | Tekan Shift/R = Dash", 5)
    
    print("=== COOLKID FE KILLER LOADED ===")
    print("Kill Mode: Aktifkan di GUI")
    print("Dash Mode: Aktifkan di GUI")
    print("Tekan E/Q/F/Tap untuk kill player terdekat")
    print("Tekan Shift/R untuk dash")
]])()
