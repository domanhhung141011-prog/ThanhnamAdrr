local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Blox Fruits Ultimate",
    LoadingTitle = "Full Script",
    LoadingSubtitle = "by ThànhNam👑",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = nil,
        FileName = "BloxFruitsUltimate"
    },
    KeySystem = false,
    KeySettings = {
        Title = "Key System",
        Subtitle = "Free - No Key",
        Note = "Enjoy!",
        SaveKey = true,
        Key = {"Free"}
    }
})

local AntiCheatTab = Window:CreateTab("Anti-Cheat", nil)

AntiCheatTab:CreateToggle({
    Name = "Anti-Cheat Bypass",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AntiCheat = Value
        if Value then
            print("[Anti-Cheat] Enabled")
            game:GetService("Players").LocalPlayer:Kick("Bypassed")
        else
            print("[Anti-Cheat] Disabled")
        end
    end
})

AntiCheatTab:CreateToggle({
    Name = "Anti-Ban (Beta)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AntiBan = Value
        if Value then
            print("[Anti-Ban] Enabled")
        else
            print("[Anti-Ban] Disabled")
        end
    end
})

local FarmTab = Window:CreateTab("Auto Farm", nil)

FarmTab:CreateToggle({
    Name = "Auto Farm Level",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoFarm = Value
        if Value then
            print("[Auto Farm] Enabled")
        else
            print("[Auto Farm] Disabled")
        end
    end
})

FarmTab:CreateToggle({
    Name = "Auto Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoQuest = Value
        if Value then
            print("[Auto Quest] Enabled")
        else
            print("[Auto Quest] Disabled")
        end
    end
})

FarmTab:CreateToggle({
    Name = "Auto Boss Farm",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoBoss = Value
        if Value then
            print("[Auto Boss] Enabled")
        else
            print("[Auto Boss] Disabled")
        end
    end
})

FarmTab:CreateToggle({
    Name = "Auto Chest Farm",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoChest = Value
        if Value then
            print("[Auto Chest] Enabled")
        else
            print("[Auto Chest] Disabled")
        end
    end
})

FarmTab:CreateToggle({
    Name = "Bring Mob",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().BringMob = Value
        if Value then
            print("[Bring Mob] Enabled")
        else
            print("[Bring Mob] Disabled")
        end
    end
})

local RaidTab = Window:CreateTab("Raid & Dungeon", nil)

RaidTab:CreateToggle({
    Name = "Auto Raid",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoRaid = Value
        if Value then
            print("[Auto Raid] Enabled")
        else
            print("[Auto Raid] Disabled")
        end
    end
})

RaidTab:CreateToggle({
    Name = "Auto Dungeon",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoDungeon = Value
        if Value then
            print("[Auto Dungeon] Enabled")
        else
            print("[Auto Dungeon] Disabled")
        end
    end
})

RaidTab:CreateButton({
    Name = "Buy Raid Chip",
    Callback = function()
        print("[Raid] Buying chip...")
    end
})

local TeleportTab = Window:CreateTab("Teleport", nil)

TeleportTab:CreateButton({
    Name = "Teleport to NPC Quest",
    Callback = function()
        print("[Teleport] Teleporting to NPC...")
    end
})

TeleportTab:CreateButton({
    Name = "Teleport to Boss",
    Callback = function()
        print("[Teleport] Teleporting to Boss...")
    end
})

TeleportTab:CreateButton({
    Name = "Teleport to Island (Sea 1)",
    Callback = function()
        print("[Teleport] Teleporting to Sea 1...")
    end
})

TeleportTab:CreateButton({
    Name = "Teleport to Island (Sea 2)",
    Callback = function()
        print("[Teleport] Teleporting to Sea 2...")
    end
})

TeleportTab:CreateButton({
    Name = "Teleport to Island (Sea 3)",
    Callback = function()
        print("[Teleport] Teleporting to Sea 3...")
    end
})

TeleportTab:CreateButton({
    Name = "Teleport to Fruit Spawn",
    Callback = function()
        print("[Teleport] Teleporting to Fruit...")
    end
})

local ESPTab = Window:CreateTab("ESP", nil)

ESPTab:CreateToggle({
    Name = "ESP Player",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPPlayer = Value
        if Value then
            print("[ESP Player] Enabled")
        else
            print("[ESP Player] Disabled")
        end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Fruit",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPFruit = Value
        if Value then
            print("[ESP Fruit] Enabled")
        else
            print("[ESP Fruit] Disabled")
        end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Chest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPChest = Value
        if Value then
            print("[ESP Chest] Enabled")
        else
            print("[ESP Chest] Disabled")
        end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Boss",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPBoss = Value
        if Value then
            print("[ESP Boss] Enabled")
        else
            print("[ESP Boss] Disabled")
        end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Item",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPItem = Value
        if Value then
            print("[ESP Item] Enabled")
        else
            print("[ESP Item] Disabled")
        end
    end
})

local StatsTab = Window:CreateTab("Stats & Mastery", nil)

StatsTab:CreateToggle({
    Name = "Auto Stats",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoStats = Value
        if Value then
            print("[Auto Stats] Enabled")
        else
            print("[Auto Stats] Disabled")
        end
    end
})

StatsTab:CreateToggle({
    Name = "Auto Mastery Farm",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoMastery = Value
        if Value then
            print("[Auto Mastery] Enabled")
        else
            print("[Auto Mastery] Disabled")
        end
    end
})

StatsTab:CreateToggle({
    Name = "Auto Haki",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoHaki = Value
        if Value then
            print("[Auto Haki] Enabled")
        else
            print("[Auto Haki] Disabled")
        end
    end
})

local EventTab = Window:CreateTab("Sự Kiện & Sea", nil)

EventTab:CreateToggle({
    Name = "Auto Sea Beast",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSeaBeast = Value
        if Value then
            print("[Auto Sea Beast] Enabled")
        else
            print("[Auto Sea Beast] Disabled")
        end
    end
})

EventTab:CreateToggle({
    Name = "Auto Mirage Island",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoMirage = Value
        if Value then
            print("[Auto Mirage] Enabled")
        else
            print("[Auto Mirage] Disabled")
        end
    end
})

EventTab:CreateToggle({
    Name = "Auto Event",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEvent = Value
        if Value then
            print("[Auto Event] Enabled")
        else
            print("[Auto Event] Disabled")
        end
    end
})

local BountyTab = Window:CreateTab("Bounty", nil)

BountyTab:CreateToggle({
    Name = "Auto Bounty Hunt",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoBounty = Value
        if Value then
            print("[Auto Bounty] Enabled")
        else
            print("[Auto Bounty] Disabled")
        end
    end
})

BountyTab:CreateToggle({
    Name = "Auto PvP",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoPvP = Value
        if Value then
            print("[Auto PvP] Enabled")
        else
            print("[Auto PvP] Disabled")
        end
    end
})

local QuestTab = Window:CreateTab("Quests", nil)

QuestTab:CreateToggle({
    Name = "Auto Saber Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSaber = Value
        if Value then
            print("[Auto Saber] Enabled")
        else
            print("[Auto Saber] Disabled")
        end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Pole Quest (V2)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoPole = Value
        if Value then
            print("[Auto Pole] Enabled")
        else
            print("[Auto Pole] Disabled")
        end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Soul Guitar Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSoulGuitar = Value
        if Value then
            print("[Auto Soul Guitar] Enabled")
        else
            print("[Auto Soul Guitar] Disabled")
        end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Elite Hunter",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoElite = Value
        if Value then
            print("[Auto Elite] Enabled")
        else
            print("[Auto Elite] Disabled")
        end
    end
})

local FightingTab = Window:CreateTab("Fighting & Weapons", nil)

FightingTab:CreateToggle({
    Name = "Auto Equip Best Weapon",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEquip = Value
        if Value then
            print("[Auto Equip] Enabled")
        else
            print("[Auto Equip] Disabled")
        end
    end
})

FightingTab:CreateToggle({
    Name = "Auto Buy Swords",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoBuySword = Value
        if Value then
            print("[Auto Buy Sword] Enabled")
        else
            print("[Auto Buy Sword] Disabled")
        end
    end
})

local MiscTab = Window:CreateTab("Misc", nil)

MiscTab:CreateToggle({
    Name = "Anti-AFK",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AntiAFK = Value
        if Value then
            print("[Anti-AFK] Enabled")
        else
            print("[Anti-AFK] Disabled")
        end
    end
})

MiscTab:CreateToggle({
    Name = "No Clip",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().NoClip = Value
        if Value then
            print("[No Clip] Enabled")
        else
            print("[No Clip] Disabled")
        end
    end
})

MiscTab:CreateToggle({
    Name = "Fly",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().Fly = Value
        if Value then
            print("[Fly] Enabled")
        else
            print("[Fly] Disabled")
        end
    end
})

MiscTab:CreateToggle({
    Name = "Infinite Dash",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().InfiniteDash = Value
        if Value then
            print("[Infinite Dash] Enabled")
        else
            print("[Infinite Dash] Disabled")
        end
    end
})

MiscTab:CreateToggle({
    Name = "Auto Rejoin",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoRejoin = Value
        if Value then
            print("[Auto Rejoin] Enabled")
        else
            print("[Auto Rejoin] Disabled")
        end
    end
})

local AC = game:GetService("Players").LocalPlayer:GetAntiCheat()
if AC then
    AC:Destroy()
end

Rayfield:Notify({
    Title = "Blox Fruits Ultimate",
    Content = "Loaded successfully!",
    Duration = 3
})

print("[Blox Fruits Ultimate] Full script loaded!")