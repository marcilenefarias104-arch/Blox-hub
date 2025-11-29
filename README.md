-- AdminServer (Script em ServerScriptService)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerStorage = game:GetService("ServerStorage")
local Players = game:GetService("Players")

local RequestOpenAdmin = ReplicatedStorage:WaitForChild("RequestOpenAdmin")
local RequestSpawnFruit = ReplicatedStorage:WaitForChild("RequestSpawnFruit")

-- Lista de admins (pode usar UserIds ou nomes)
local AdminUserIds = {
    12345678, -- substitua pelo seu UserId
    87654321, -- outro admin
}

local function isAdmin(userId)
    for _, id in ipairs(AdminUserIds) do
        if id == userId then return true end
    end
    return false
end

-- Quando o cliente pede para abrir painel, confirmamos se é admin
RequestOpenAdmin.OnServerEvent:Connect(function(player)
    if not isAdmin(player.UserId) then
        -- opcional: log ou aviso
        return
    end
    -- se for admin, mandamos de volta um sinal para o cliente para mostrar a GUI
    -- (poderíamos usar um RemoteFunction; para simplicidade usamos o mesmo evento com reply)
    RequestOpenAdmin:FireClient(player, true)
end)

-- Spawna uma fruta do ServerStorage.Fruits e dá para o jogador alvo (ou para quem pediu)
-- payload = { fruitName = string, target = string (player name) or nil, giveToRequester = boolean }
RequestSpawnFruit.OnServerEvent:Connect(function(player, payload)
    if not isAdmin(player.UserId) then
        return
    end

    local fruitName = payload.fruitName
    local targetName = payload.targetName
    local giveToRequester = payload.giveToRequester

    if not fruitName or fruitName == "" then
        RequestSpawnFruit:FireClient(player, false, "Nome da fruta vazio.")
        return
    end

    local fruitsFolder = ServerStorage:FindFirstChild("Fruits")
    if not fruitsFolder then
        RequestSpawnFruit:FireClient(player, false, "Pasta 'Fruits' não encontrada no ServerStorage.")
        return
    end

    local fruitModel = fruitsFolder:FindFirstChild(fruitName)
    if not fruitModel then
        RequestSpawnFruit:FireClient(player, false, "Fruta '"..fruitName.."' não encontrada.")
        return
    end

    -- Determine jogador alvo
    local targetPlayer = nil
    if targetName and targetName ~= "" and not giveToRequester then
        targetPlayer = Players:FindFirstChild(targetName)
        if not targetPlayer then
            RequestSpawnFruit:FireClient(player, false, "Jogador alvo não encontrado.")
            return
        end
    else
        targetPlayer = player
    end

    -- Clone e spawn (pode ajustar a posição)
    local clone = fruitModel:Clone()
    clone.Parent = workspace
    -- posiciona próximo do jogador alvo (5 studs à frente)
    if targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = targetPlayer.Character.HumanoidRootPart
        clone:SetPrimaryPartCFrame(hrp.CFrame * CFrame.new(0, 0, -5))
    else
        -- se não houver character, deixa em posição padrão
        clone:SetPrimaryPartCFrame(CFrame.new(0, 5, 0))
    end

    -- opcional: se quiser "dar" a fruta ao jogador (mover para backpack ou caracter)
    -- isso depende de como seu sistema de frutas funciona; aqui apenas spawnamos no mapa
    RequestSpawnFruit:FireClient(player, true, "Fruta spawnada: "..fruitName)
end)
