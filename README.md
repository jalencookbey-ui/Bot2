-- Orion X Loader
OrionLib = loadstring(game:HttpGet("http://raw.githubusercontent.com/BlizTBr/scripts/main/Orion%20X"))()

local Window = OrionLib:MakeWindow({
    Name = "Bot Controls",
    HidePremium = false,
    SaveConfig = true,
    ConfigFolder = "BotArmy"
})

local Tab = Window:MakeTab({
    Name = "Main",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

local RS = game:GetService("ReplicatedStorage")
local InputAction = RS:WaitForChild("Gameplay"):WaitForChild("Network"):WaitForChild("Input_Action")
local ColorRemote = RS:WaitForChild("Gameplay"):WaitForChild("Network"):WaitForChild("UpdateColorEvent")

getgenv().BotInterval = getgenv().BotInterval or {
    Enabled = false,
    FreezeTime = 6,
    UnfreezeTime = 14
}

getgenv().SpamSplit = false          -- Bots
getgenv().PlayerSpamSplit = false    -- Yourself
getgenv().AutoFeed = true
getgenv().Rainbow = false

-- === Rainbow Function ===
local function StartRainbow()
    local colors = {}
    for i = 0, 59 do
        table.insert(colors, Color3.fromHSV(i / 60, 1, 1))
    end

    local extras = {
        Color3.fromRGB(255,0,0), Color3.fromRGB(255,80,0), Color3.fromRGB(255,150,0),
        Color3.fromRGB(255,255,0), Color3.fromRGB(150,255,0), Color3.fromRGB(0,255,0),
        Color3.fromRGB(0,255,120), Color3.fromRGB(0,255,255), Color3.fromRGB(0,150,255),
        Color3.fromRGB(0,0,255), Color3.fromRGB(120,0,255), Color3.fromRGB(255,0,255),
        Color3.fromRGB(255,0,120), Color3.fromRGB(255,255,255)
    }

    for _, c in ipairs(extras) do table.insert(colors, c) end

    task.spawn(function()
        while getgenv().Rainbow do
            for _, color in ipairs(colors) do
                if not getgenv().Rainbow then break end
                ColorRemote:FireServer(color)
                task.wait(0.012)
            end
        end
    end)
end

-- === UI ===

Tab:AddToggle({
    Name = "Interval Freeze (Safe)",
    Default = false,
    Callback = function(Value)
        getgenv().BotInterval.Enabled = Value
    end
})

Tab:AddSlider({
    Name = "Freeze Time", Min = 3, Max = 12, Default = 6, Increment = 1,
    Callback = function(Value) getgenv().BotInterval.FreezeTime = Value end
})

Tab:AddSlider({
    Name = "Unfreeze Time", Min = 8, Max = 25, Default = 14, Increment = 1,
    Callback = function(Value) getgenv().BotInterval.UnfreezeTime = Value end
})

Tab:AddToggle({
    Name = "Rainbow Color",
    Default = false,
    Callback = function(Value)
        getgenv().Rainbow = Value
        if Value then StartRainbow() end
    end
})

Tab:AddToggle({
    Name = "Spam Split (Bots)",
    Default = false,
    Callback = function(Value)
        getgenv().SpamSplit = Value
    end
})

Tab:AddToggle({
    Name = "Spam Split (Self)",
    Default = false,
    Callback = function(Value)
        getgenv().PlayerSpamSplit = Value
    end
})

Tab:AddToggle({
    Name = "Auto Feed (Bots)",
    Default = true,
    Callback = function(Value)
        getgenv().AutoFeed = Value
    end
})

Tab:AddButton({
    Name = "Triple Split (Bots)",
    Callback = function()
        InputAction:FireServer("BotSplit")
        task.wait(0.1)
        InputAction:FireServer("BotSplit")
        task.wait(0.1)
        InputAction:FireServer("BotSplit")
    end
})

Tab:AddButton({
    Name = "Unfreeze All",
    Callback = function()
        InputAction:FireServer("BotFreeze")
    end
})

-- === Loops ===

-- Interval Freeze
task.spawn(function()
    while true do
        if not getgenv().BotInterval.Enabled then
            task.wait(0.2)
            continue
        end

        InputAction:FireServer("BotFreeze")
        task.wait(getgenv().BotInterval.FreezeTime)

        if getgenv().BotInterval.Enabled then
            InputAction:FireServer("BotFreeze")
            task.wait(getgenv().BotInterval.UnfreezeTime)
        end
    end
end)

-- Bot Spam Split
task.spawn(function()
    while task.wait(0.65) do
        if getgenv().SpamSplit then
            InputAction:FireServer("BotSplit")
        end
    end
end)

-- Player Spam Split (Yourself)
task.spawn(function()
    while task.wait(0.5) do
        if getgenv().PlayerSpamSplit then
            InputAction:FireServer("Split")
        end
    end
end)

-- Auto Feed (Bots)
task.spawn(function()
    while task.wait(0.85) do
        if getgenv().AutoFeed then
            InputAction:FireServer("BotEject_Start")
        end
    end
end)

OrionLib:Init()
print("[Orion X] Bot Controls loaded with Self Spam Split.")
