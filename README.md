--// Piter Admin (universal) - WindUI

local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local MarketplaceService = game:GetService("MarketplaceService")
local CoreGui = game:GetService("CoreGui")
local Debris = game:GetService("Debris")

local LocalPlayer = Players.LocalPlayer

--// ============ CONFIG (edite aqui) ============
local CONFIG = {
	Nome = "Piter Admin",
	Donos = { ["Barrettmariah2"] = true }, -- seu nick (quem pode mandar comandos)
	Prefixo = "/",
	-- URL do Firebase Realtime Database, sem barra no final. Ex: "https://meuprojeto-default-rtdb.firebaseio.com"
	DB_URL = "",
	-- Sua API key do Google AI Studio (Gemini)
	GEMINI_KEY = "AQ.Ab8RN6K0cT6LIUxgZLxBsd2WswbKn5EOaB4F3PqexEuVSQZB5g",
	GEMINI_MODEL = "gemini-3.1-flash-lite-preview",
	PresencaTimeout = 40,
}
--// =============================================

if getgenv then
	if getgenv().PiterAdminLoaded then return end
	getgenv().PiterAdminLoaded = true
end

local donosLower = {}
for n in pairs(CONFIG.Donos) do donosLower[n:lower()] = true end
local souDono = donosLower[LocalPlayer.Name:lower()] == true

local COR_FUNDO = Color3.fromRGB(20, 20, 26)
local COR_CARD = Color3.fromRGB(32, 32, 42)
local COR_DEST = Color3.fromRGB(130, 80, 255)

--// ---------- helpers ----------
local function new(classe, props, parent)
	local o = Instance.new(classe)
	for k, v in pairs(props or {}) do o[k] = v end
	if parent then o.Parent = parent end
	return o
end
local function canto(o, r) new("UICorner", { CornerRadius = UDim.new(0, r or 8) }, o) end
local function copiar(txt)
	local f = setclipboard or toclipboard
	if f then pcall(f, txt) end
end

local req = (syn and syn.request) or (http and http.request) or http_request or request
local function http(method, url, body)
	if not req then return nil, "sem função de request" end
	local ok, res = pcall(req, {
		Url = url,
		Method = method,
		Headers = { ["Content-Type"] = "application/json" },
		Body = body,
	})
	if not ok or not res then return nil, tostring(res) end
	if res.StatusCode and res.StatusCode >= 200 and res.StatusCode < 300 then
		return res.Body
	end
	return nil, res.Body
end

--// ---------- GUI de notificações / mensagens (canto da tela) ----------
local notifGui = new("ScreenGui", { Name = "PiterAdminNotif", ResetOnSpawn = false, DisplayOrder = 999 })
if not pcall(function() notifGui.Parent = (gethui and gethui()) or CoreGui end) then
	notifGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local pilha = new("Frame", {
	Size = UDim2.new(0, 270, 1, -20),
	Position = UDim2.new(1, -280, 0, 10),
	BackgroundTransparency = 1,
}, notifGui)
new("UIListLayout", {
	Padding = UDim.new(0, 6),
	SortOrder = Enum.SortOrder.LayoutOrder,
	HorizontalAlignment = Enum.HorizontalAlignment.Right,
}, pilha)

local function cartao()
	local f = new("Frame", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundColor3 = COR_FUNDO,
		BorderSizePixel = 0,
	}, pilha)
	canto(f, 10)
	new("UIStroke", { Color = COR_DEST, Thickness = 1.5 }, f)
	new("UIPadding", {
		PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8),
	}, f)
	new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, f)
	return f
end

local function rotulo(parent, txt, cor, fonte, tam, ordem)
	return new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		Text = txt,
		TextWrapped = true,
		TextColor3 = cor or Color3.new(1, 1, 1),
		Font = fonte or Enum.Font.Gotham,
		TextSize = tam or 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		LayoutOrder = ordem or 1,
	}, parent)
end

local function botao(parent, txt, cor, ordem)
	local b = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 28),
		BackgroundColor3 = cor or COR_DEST,
		Text = txt,
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 12,
		LayoutOrder = ordem or 1,
	}, parent)
	canto(b, 6)
	return b
end

local function toast(txt, dur)
	local f = cartao()
	rotulo(f, txt, Color3.new(1, 1, 1), Enum.Font.GothamBold, 13)
	Debris:AddItem(f, dur or 4)
end

--// ---------- bloqueios ----------
local bloqueados = {}
local ARQ_BLOQ = "PiterAdmin_bloqueios.json"
pcall(function()
	if isfile and isfile(ARQ_BLOQ) then
		for _, id in ipairs(HttpService:JSONDecode(readfile(ARQ_BLOQ))) do bloqueados[id] = true end
	end
end)
local function listaBloqueios()
	local l = {}
	for id in pairs(bloqueados) do table.insert(l, id) end
	return l
end
local function salvarBloqueios()
	pcall(function()
		if writefile then writefile(ARQ_BLOQ, HttpService:JSONEncode(listaBloqueios())) end
	end)
end

--// ---------- presença (quem usa o painel, em qualquer jogo) ----------
local nomeJogo = "Jogo " .. tostring(game.PlaceId)
task.spawn(function()
	local ok, info = pcall(MarketplaceService.GetProductInfo, MarketplaceService, game.PlaceId)
	if ok and info and info.Name then nomeJogo = info.Name end
end)

local function dbUrl(caminho)
	return CONFIG.DB_URL .. "/piter_admin/" .. caminho .. ".json"
end

local function enviarPresenca()
	if CONFIG.DB_URL == "" then return end
	http("PUT", dbUrl("users/" .. LocalPlayer.UserId), HttpService:JSONEncode({
		name = LocalPlayer.Name,
		display = LocalPlayer.DisplayName,
		userId = LocalPlayer.UserId,
		placeId = game.PlaceId,
		jobId = game.JobId,
		game = nomeJogo,
		blocked = listaBloqueios(),
		ts = os.time(),
	}))
end

task.spawn(function()
	while true do
		pcall(enviarPresenca)
		task.wait(15)
	end
end)

-- retorna lista de usuários online (inclui você). nil = DB não configurado.
local function buscarUsuarios()
	if CONFIG.DB_URL == "" then return nil end
	local corpo = http("GET", dbUrl("users"))
	if not corpo or corpo == "null" then return {} end
	local ok, dados = pcall(HttpService.JSONDecode, HttpService, corpo)
	if not ok or type(dados) ~= "table" then return {} end
	local lista, agora = {}, os.time()
	for _, u in pairs(dados) do
		if type(u) == "table" and u.ts and (agora - u.ts) <= CONFIG.PresencaTimeout then
			local meBloqueou = false
			if type(u.blocked) == "table" then
				for _, id in pairs(u.blocked) do
					if id == LocalPlayer.UserId then meBloqueou = true end
				end
			end
			if u.userId == LocalPlayer.UserId or (not meBloqueou and not bloqueados[u.userId]) then
				table.insert(lista, u)
			end
		end
	end
	table.sort(lista, function(a, b) return tostring(a.name):lower() < tostring(b.name):lower() end)
	return lista
end

--// ---------- mensagens globais ----------
local function enviarMensagem(destId, texto)
	if CONFIG.DB_URL == "" then toast("Configure o DB_URL no script.") return false end
	if not texto or texto:gsub("%s", "") == "" then toast("Escreva uma mensagem.") return false end
	local chave = tostring(os.time()) .. tostring(math.random(1000, 9999))
	local ok = http("PUT", dbUrl("msgs/" .. destId .. "/" .. chave), HttpService:JSONEncode({
		from = LocalPlayer.Name,
		fromId = LocalPlayer.UserId,
		game = nomeJogo,
		text = texto,
		ts = os.time(),
	}))
	if ok then toast("Mensagem enviada.", 2.5) else toast("Falha ao enviar.", 3) end
	return ok ~= nil
end

local function mostrarMensagem(m)
	local f = cartao()
	rotulo(f, tostring(m.from) .. "  •  " .. tostring(m.game or "?"), Color3.fromRGB(170, 140, 255), Enum.Font.GothamBold, 13, 1)
	rotulo(f, tostring(m.text), Color3.new(1, 1, 1), Enum.Font.Gotham, 13, 2)

	local resp = new("Frame", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		Visible = false,
		LayoutOrder = 3,
	}, f)
	new("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, resp)
	local caixa = new("TextBox", {
		Size = UDim2.new(1, 0, 0, 28),
		BackgroundColor3 = COR_CARD,
		TextColor3 = Color3.new(1, 1, 1),
		PlaceholderText = "Sua resposta...",
		Text = "",
		ClearTextOnFocus = false,
		Font = Enum.Font.Gotham,
		TextSize = 13,
		LayoutOrder = 1,
	}, resp)
	canto(caixa, 6)
	local env = botao(resp, "Enviar resposta", COR_DEST, 2)

	local linha = new("Frame", { Size = UDim2.new(1, 0, 0, 28), BackgroundTransparency = 1, LayoutOrder = 4 }, f)
	new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 6) }, linha)
	local bResp = botao(linha, "Responder", COR_DEST)
	local bIgn = botao(linha, "Ignorar", Color3.fromRGB(80, 80, 95))
	local bBloq = botao(linha, "Bloquear", Color3.fromRGB(200, 60, 60))
	for _, b in ipairs({ bResp, bIgn, bBloq }) do b.Size = UDim2.new(0.333, -4, 1, 0) end

	bResp.MouseButton1Click:Connect(function() resp.Visible = not resp.Visible end)
	bIgn.MouseButton1Click:Connect(function() f:Destroy() end)
	bBloq.MouseButton1Click:Connect(function()
		bloqueados[m.fromId] = true
		salvarBloqueios()
		task.spawn(function() pcall(enviarPresenca) end)
		f:Destroy()
		toast("Bloqueado: " .. tostring(m.from), 3)
	end)
	env.MouseButton1Click:Connect(function()
		if enviarMensagem(m.fromId, caixa.Text) then f:Destroy() end
	end)
end

task.spawn(function()
	while true do
		task.wait(3)
		if CONFIG.DB_URL ~= "" then
			pcall(function()
				local corpo = http("GET", dbUrl("msgs/" .. LocalPlayer.UserId))
				if corpo and corpo ~= "null" then
					local dados = HttpService:JSONDecode(corpo)
					for chave, m in pairs(dados) do
						http("DELETE", dbUrl("msgs/" .. LocalPlayer.UserId .. "/" .. chave))
						if type(m) == "table" and m.fromId and not bloqueados[m.fromId] then
							mostrarMensagem(m)
						end
					end
				end
			end)
		end
	end
end)

--// ---------- ESP + verifique ----------
local function espLigar(p, dur)
	local char = p.Character
	if not char then return end
	local hl = new("Highlight", {
		Adornee = char,
		FillColor = COR_DEST,
		OutlineColor = Color3.new(1, 1, 1),
		FillTransparency = 0.5,
		DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
	}, notifGui)
	Debris:AddItem(hl, dur)
	local head = char:FindFirstChild("Head")
	if head then
		local bb = new("BillboardGui", {
			Adornee = head,
			AlwaysOnTop = true,
			Size = UDim2.fromOffset(140, 24),
			StudsOffset = Vector3.new(0, 2.5, 0),
		}, notifGui)
		new("TextLabel", {
			Size = UDim2.fromScale(1, 1),
			BackgroundTransparency = 1,
			Text = p.Name .. " (Piter Admin)",
			TextColor3 = Color3.new(1, 1, 1),
			TextStrokeTransparency = 0.3,
			Font = Enum.Font.GothamBold,
			TextSize = 14,
		}, bb)
		Debris:AddItem(bb, dur)
	end
end

local ultimaVerif = 0
local function verificarServidor()
	if os.clock() - ultimaVerif < 2 then return end
	ultimaVerif = os.clock()
	local lista = buscarUsuarios()
	if lista == nil then toast("Configure o DB_URL para o verifique funcionar.") return end
	local achados = {}
	for _, u in ipairs(lista) do
		if u.jobId == game.JobId and u.userId ~= LocalPlayer.UserId then
			local p = Players:GetPlayerByUserId(u.userId)
			if p then table.insert(achados, p) end
		end
	end
	toast("Piter Admin: " .. #achados .. " pessoa(s) identificada(s) neste servidor.", 5)
	for _, p in ipairs(achados) do espLigar(p, 10) end
end

--// ---------- chat ----------
local function enviarChat(txt)
	local ok = pcall(function()
		local canal = TextChatService.TextChannels:FindFirstChild("RBXGeneral")
		if not canal then error("sem canal") end
		canal:SendAsync(txt)
	end)
	if not ok then
		pcall(function()
			ReplicatedStorage.DefaultChatSystemChatEvents.SayMessageRequest:FireServer(txt, "All")
		end)
	end
end

--// ---------- comandos (executam em quem usa o painel) ----------
local jailFolder, jailConn
local loopKillAtivo = false

local function getChar()
	local c = LocalPlayer.Character
	return c, c and c:FindFirstChildOfClass("Humanoid"), c and c:FindFirstChild("HumanoidRootPart")
end

local Comandos = {}

function Comandos.kick()
	LocalPlayer:Kick("Você foi kickado pelo Piter Admin")
end

function Comandos.kill()
	local c, hum = getChar()
	if hum then hum.Health = 0 end
	if c then pcall(function() c:BreakJoints() end) end
end

local function limparJail()
	if jailConn then jailConn:Disconnect() jailConn = nil end
	if jailFolder then jailFolder:Destroy() jailFolder = nil end
end
function Comandos.unjail() limparJail() end

function Comandos.jail()
	local _, _, root = getChar()
	if not root then return end
	limparJail()
	local pos = root.Position
	jailFolder = Instance.new("Folder")
	jailFolder.Name = "PiterJail"
	jailFolder.Parent = workspace
	local function parede(off, size)
		new("Part", {
			Anchored = true, CanCollide = true,
			Material = Enum.Material.SmoothPlastic,
			Color = Color3.new(0, 0, 0),
			Size = size, CFrame = CFrame.new(pos + off),
		}, jailFolder)
	end
	parede(Vector3.new(6, 1.5, 0), Vector3.new(1, 12, 12))
	parede(Vector3.new(-6, 1.5, 0), Vector3.new(1, 12, 12))
	parede(Vector3.new(0, 1.5, 6), Vector3.new(12, 12, 1))
	parede(Vector3.new(0, 1.5, -6), Vector3.new(12, 12, 1))
	parede(Vector3.new(0, 7.5, 0), Vector3.new(12, 1, 12))
	parede(Vector3.new(0, -3.5, 0), Vector3.new(12, 1, 12))
	jailConn = RunService.Heartbeat:Connect(function()
		local _, _, r = getChar()
		if r and (r.Position - pos).Magnitude > 5 then r.CFrame = CFrame.new(pos) end
	end)
end
Comandos.jal = Comandos.jail

function Comandos.explode()
	local _, hum, root = getChar()
	if not root then return end
	new("Explosion", {
		Position = root.Position, BlastRadius = 12, BlastPressure = 500000, DestroyJointRadiusPercent = 1,
	}, workspace)
	if hum then hum.Health = 0 end
end

function Comandos.loopkill()
	loopKillAtivo = true
	Comandos.kill()
end
function Comandos.unloopkill() loopKillAtivo = false end

LocalPlayer.CharacterAdded:Connect(function(char)
	if loopKillAtivo then
		local hum = char:WaitForChild("Humanoid", 5)
		task.wait(0.5)
		if hum and loopKillAtivo then hum.Health = 0 end
	end
end)

--// ---------- detecção do chat (a cada 1s, últimas 3 mensagens) ----------
local log, contador = {}, 0
local function registrar(autor, texto, id)
	contador += 1
	table.insert(log, { id = id or (autor .. contador), autor = autor, texto = texto, feito = false })
	if #log > 60 then table.remove(log, 1) end
end

local function processar(m)
	local pre = CONFIG.Prefixo
	if m.texto:sub(1, #pre) ~= pre then return end
	if not donosLower[m.autor:lower()] then return end

	local partes = m.texto:sub(#pre + 1):split(" ")
	local cmd = (partes[1] or ""):lower()
	local alvo = (partes[2] or ""):lower()

	if cmd == "verifique" then
		if souDono then task.spawn(verificarServidor) end
		return
	end

	local fn = Comandos[cmd]
	if not fn or souDono then return end
	if alvo == LocalPlayer.Name:lower() or alvo == LocalPlayer.DisplayName:lower() then
		task.spawn(fn)
	end
end

if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
	local function conectarCanal(canal)
		if canal:IsA("TextChannel") then
			canal.MessageReceived:Connect(function(msg)
				local src = msg.TextSource
				if src then registrar(src.Name, msg.Text, msg.MessageId) end
			end)
		end
	end
	for _, ch in ipairs(TextChatService.TextChannels:GetChildren()) do conectarCanal(ch) end
	TextChatService.TextChannels.ChildAdded:Connect(conectarCanal)
else
	local function conectarPlayer(p) p.Chatted:Connect(function(t) registrar(p.Name, t) end) end
	for _, p in ipairs(Players:GetPlayers()) do conectarPlayer(p) end
	Players.PlayerAdded:Connect(conectarPlayer)
end

task.spawn(function()
	while true do
		task.wait(1)
		local n = #log
		for i = math.max(1, n - 2), n do
			local m = log[i]
			if m and not m.feito then
				m.feito = true
				pcall(processar, m)
			end
		end
	end
end)

--// ---------- Gemini ----------
local SISTEMA_IA = "Você é o assistente de IA do Piter Admin, especialista em Roblox e Luau. "
	.. "Responda em português. Quando o usuário pedir um script, entregue o código completo e funcional, "
	.. "sem cortar, resumir ou deixar partes pendentes. Para scripts grandes, escreva extenso e bem organizado "
	.. "(200 linhas ou mais quando o pedido justificar), com comentários curtos. Coloque o código em blocos de código."

local function gemini(contents, sistema)
	if CONFIG.GEMINI_KEY == "" then return nil, "Coloque sua API key em CONFIG.GEMINI_KEY no começo do script." end
	local url = ("https://generativelanguage.googleapis.com/v1beta/models/%s:generateContent?key=%s")
		:format(CONFIG.GEMINI_MODEL, CONFIG.GEMINI_KEY)
	local corpo = {
		systemInstruction = { parts = { { text = sistema } } },
		contents = contents,
		generationConfig = { maxOutputTokens = 16384, temperature = 0.7 },
	}
	local resp, erro = http("POST", url, HttpService:JSONEncode(corpo))
	if not resp then return nil, "Falha na requisição: " .. tostring(erro):sub(1, 200) end
	local ok, d = pcall(HttpService.JSONDecode, HttpService, resp)
	local partes = ok and d.candidates and d.candidates[1] and d.candidates[1].content and d.candidates[1].content.parts
	if not partes then return nil, "A IA não devolveu resposta." end
	local t = {}
	for _, p in ipairs(partes) do if p.text then table.insert(t, p.text) end end
	return table.concat(t)
end

--// ====================== UI (WindUI) ======================
local WindUILib = loadstring(game:HttpGet(
	"https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

local Window = WindUILib:CreateWindow({
	Title = CONFIG.Nome,
	Icon = "shield",
	Author = "by Piter",
	Folder = "PiterAdmin",
	Size = UDim2.fromOffset(580, 460),
	Transparent = true,
	Theme = nil,
	Resizable = false,
	SideBarWidth = 200,
	BackgroundImageTransparency = 0.42,
	HideSearchBar = true,
	ScrollBarEnabled = true,
})

local function atualizarDropdown(dd, valores)
	if #valores == 0 then valores = { "(ninguém)" } end
	pcall(function()
		if dd.Refresh then dd:Refresh(valores) else dd:SetValues(valores) end
	end)
end

--// ---- Aba Comandos ----
local TabCmd = Window:Tab({ Title = "Comandos", Icon = "terminal", Locked = false })
local SecCmd = TabCmd:Section({ Title = "Admin", Icon = "user-cog", Opened = true })

local function nomesServidor()
	local t = {}
	for _, p in ipairs(Players:GetPlayers()) do table.insert(t, p.Name) end
	return t
end

local alvoSel
local DdAlvo = SecCmd:Dropdown({
	Title = "Selecionar jogador",
	Values = nomesServidor(),
	Value = "",
	Callback = function(opt) alvoSel = opt end,
})
Players.PlayerAdded:Connect(function() atualizarDropdown(DdAlvo, nomesServidor()) end)
Players.PlayerRemoving:Connect(function() task.defer(function() atualizarDropdown(DdAlvo, nomesServidor()) end) end)

for _, nome in ipairs({ "kick", "kill", "jail", "unjail", "explode", "loopkill", "unloopkill", "verifique" }) do
	SecCmd:Button({
		Title = nome,
		Desc = nome == "verifique" and "Detecta quem usa o painel neste servidor (ESP 10s)" or ("Envia " .. CONFIG.Prefixo .. nome .. " no alvo"),
		Callback = function()
			if nome == "verifique" then
				verificarServidor()
			elseif alvoSel and alvoSel ~= "" then
				enviarChat(CONFIG.Prefixo .. nome .. " " .. alvoSel)
			else
				toast("Selecione um jogador.")
			end
		end,
	})
end

--// ---- Aba Servidores Admin ----
local TabSrv = Window:Tab({ Title = "Servidores Admin", Icon = "server", Locked = false })
local SecSrv = TabSrv:Section({ Title = "Usando o Piter Admin", Icon = "users", Opened = true })

local elementos, assinatura = {}, ""
local mapaServidor, mapaOutros = {}, {}

--// ---- Aba Mensagem Global ----
local TabMsg = Window:Tab({ Title = "Mensagem Global", Icon = "message-circle", Locked = false })
local SecMsg = TabMsg:Section({ Title = "Enviar mensagem", Icon = "send", Opened = true })

local destinoId, textoMsg = nil, ""
local DdServidor = SecMsg:Dropdown({
	Title = "Jogadores deste servidor",
	Values = { "(ninguém)" },
	Value = "",
	Callback = function(opt)
		if mapaServidor[opt] then destinoId = mapaServidor[opt] end
	end,
})
local DdOutros = SecMsg:Dropdown({
	Title = "Jogadores em outros jogos",
	Values = { "(ninguém)" },
	Value = "",
	Callback = fu
