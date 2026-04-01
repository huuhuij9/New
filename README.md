-- GHOST DATA SPITTER (Minimalist)
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")

RunService.RenderStepped:Connect(function()
    local data = {}
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= game.Players.LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local pos = p.Character.HumanoidRootPart.Position
            table.insert(data, {n = p.Name, x = pos.X, y = pos.Y, z = pos.Z})
        end
    end
    -- Escreve as posições em um arquivo local (O Overlay vai ler daqui)
    writefile("ghost_pos.json", HttpService:JSONEncode(data))
end)
