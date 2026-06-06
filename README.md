
--[[
    Script Name: CoolKid FE Killer
    Description: Mencekik & dash dengan efek FE
    Executor: Delta (Mobile/PC)
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- GUI Library (gunakan LinoriaLib atau library lain)
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/wally-rblx/LinoriaLib/main/Library.lua"))()

-- Toggle settings
local Toggles = {}
local Window = Library:CreateWindow("MY DELTA SCRIPT")
local MainTab = Window:AddTab("MAIN")

Toggles["Kill Mode"] = MainTab:AddToggle("Kill Mode", false)

-- Fungsi Kill
local function KillPlayer(target)
    -- logika kill disini
end

-- Deteksi input
UserInputService.InputBegan:Connect(function(input)
    if Toggles["Kill Mode"].Value and input.KeyCode == Enum.KeyCode.E then
        -- cari player terdekat dan kill
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                KillPlayer(plr)
                break
            end
        end
    end
end)

print("Script loaded successfully!")
