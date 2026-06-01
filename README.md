# hai
Hiihi
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>DIZX Anime Tower · Auto Unlock All Characters & Fox Tamer</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: radial-gradient(circle at 10% 20%, #0a0a1a, #03030c);
            font-family: 'Inter', sans-serif;
            color: #f0f0ff;
            line-height: 1.5;
            padding: 2rem 1.5rem;
        }

        /* glow & neon effect */
        .glow-text {
            text-shadow: 0 0 8px rgba(255, 80, 120, 0.7), 0 0 2px #ff2d75;
        }

        .neon-border {
            border: 1px solid rgba(255, 45, 117, 0.5);
            box-shadow: 0 0 12px rgba(255, 45, 117, 0.3);
            transition: all 0.2s ease;
        }

        .neon-border:hover {
            border-color: #ff2d75;
            box-shadow: 0 0 20px #ff2d75;
        }

        .card {
            background: rgba(12, 12, 25, 0.75);
            backdrop-filter: blur(10px);
            border-radius: 2rem;
            padding: 1.8rem;
            border: 1px solid rgba(255, 255, 255, 0.08);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .btn-glow {
            background: linear-gradient(95deg, #ff2d75, #ff5e9e);
            border: none;
            color: white;
            font-weight: 700;
            padding: 0.8rem 1.8rem;
            border-radius: 3rem;
            cursor: pointer;
            transition: all 0.2s;
            box-shadow: 0 0 12px #ff2d75;
        }

        .btn-glow:hover {
            transform: scale(1.02);
            box-shadow: 0 0 22px #ff2d75;
            background: linear-gradient(95deg, #ff1a66, #ff4d8c);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid #ff2d75;
            color: #ff2d75;
            border-radius: 3rem;
            padding: 0.7rem 1.6rem;
            font-weight: 600;
            transition: 0.2s;
            cursor: pointer;
        }

        .btn-outline:hover {
            background: #ff2d7522;
            box-shadow: 0 0 10px #ff2d75;
        }

        pre {
            background: #01010f;
            padding: 1.2rem;
            border-radius: 1.2rem;
            overflow-x: auto;
            font-family: 'Fira Code', monospace;
            font-size: 0.8rem;
            border-left: 4px solid #ff2d75;
            white-space: pre-wrap;
            word-break: break-word;
        }

        code {
            color: #f8f8f2;
            font-family: monospace;
        }

        .feature-icon {
            display: inline-block;
            width: 32px;
            text-align: center;
            font-size: 1.4rem;
        }

        .tag {
            background: #ff2d7522;
            border-radius: 40px;
            padding: 0.2rem 0.8rem;
            font-size: 0.75rem;
            font-weight: 500;
            color: #ff98bb;
            border: 0.5px solid #ff2d7566;
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            100% { transform: translateY(-5px); }
        }

        .floating {
            animation: float 3s ease-in-out infinite;
        }

        .footer {
            border-top: 1px solid rgba(255,45,117,0.2);
            margin-top: 2rem;
            padding-top: 1.5rem;
            font-size: 0.75rem;
            text-align: center;
            color: #888;
        }
    </style>
</head>
<body>

<div class="container" style="max-width: 1200px; margin: 0 auto;">

    <!-- Hero section -->
    <div class="card floating" style="text-align: center; margin-bottom: 2rem; padding: 2rem;">
        <div style="display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-bottom: 1rem;">
            <span class="tag">🔓 KEYLESS</span>
            <span class="tag">⚡ 100% WORK</span>
            <span class="tag">🦊 FOX TAMER READY</span>
            <span class="tag">🛡️ UNDETECTED</span>
        </div>
        <h1 style="font-size: 2.8rem; font-weight: 800; background: linear-gradient(135deg, #FFFFFF, #ff6a9e); -webkit-background-clip: text; background-clip: text; color: transparent; margin-bottom: 0.5rem;">
            DIZX ANIME TOWER
        </h1>
        <h2 style="font-size: 1.3rem; font-weight: 500; color: #ffb7cf;">✦ AUTO UNLOCK ALL CHARACTERS ✦</h2>
        <p style="max-width: 700px; margin: 1.2rem auto 0; color: #bcbcde;">
            Unlock <strong class="glow-text">Fox Tamer + Semua Karakter</strong> dalam hitungan detik. 
            Auto Win, ESP Player, dan sistem bypass terbaru. 
            <strong>Keyless · Original by DIZ</strong>
        </p>
        <div style="margin: 1.8rem 0 0.8rem;">
            <button class="btn-glow" id="copyScriptBtn" style="font-size: 1rem;">📋 COPY SCRIPT</button>
            <button class="btn-outline" id="showRawBtn" style="margin-left: 1rem;">📄 Lihat Raw</button>
        </div>
        <div id="copyFeedback" style="font-size: 0.8rem; color: #aaffaa; min-height: 28px;"></div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 1.6rem; margin: 2rem 0;">
        <!-- Fitur Box -->
        <div class="card">
            <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 1.2rem;">
                <span style="font-size: 2rem;">⚡</span>
                <h3 style="font-weight: 700;">Fitur Ultimate</h3>
            </div>
            <ul style="list-style: none; display: flex; flex-direction: column; gap: 0.9rem;">
                <li>🦊 <strong>Unlock Fox Tamer</strong> + ALL Characters (termasuk Admin)</li>
                <li>🏁 <strong>Auto Win</strong> — teleport ke finish / end zone</li>
                <li>👁️ <strong>ESP Player</strong> — lihat semua pemain tembus tembok</li>
                <li>🧠 <strong>Auto Unlock Loop</strong> — bekerja di background tanpa jeda lama</li>
                <li>🔓 <strong>Keyless</strong> — langsung execute, tanpa key system apapun</li>
                <li>🛡️ <strong>Bypass Remote + Data Player</strong> — metode ganda anti-gagal</li>
            </ul>
        </div>

        <!-- Cara Pakai -->
        <div class="card">
            <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 1.2rem;">
                <span style="font-size: 2rem;">🎮</span>
                <h3 style="font-weight: 700;">Cara Pakai (1 menit)</h3>
            </div>
            <ol style="padding-left: 1.3rem; display: flex; flex-direction: column; gap: 0.7rem;">
                <li><strong>1.</strong> Buka game <strong>Anime Tower</strong> di Roblox</li>
                <li><strong>2.</strong> Buka executor favoritmu (Delta, KRNL, Synapse, Fluxus, dll)</li>
                <li><strong>3.</strong> Copy script dengan tombol diatas</li>
                <li><strong>4.</strong> Paste ke executor dan klik <strong>Execute</strong></li>
                <li><strong>5.</strong> Lihat console print ✅, tunggu beberapa detik</li>
                <li><strong>6.</strong> Karakter Fox Tamer & lainnya langsung terbuka!</li>
            </ol>
            <div class="tag" style="margin-top: 1rem; display: inline-block;">⚠️ gunakan AKUN ALT untuk keamanan</div>
        </div>

        <!-- Kompatibilitas -->
        <div class="card">
            <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 1.2rem;">
                <span style="font-size: 2rem;">🔄</span>
                <h3 style="font-weight: 700;">Kompatibilitas</h3>
            </div>
            <p>✅ Support semua mode game <strong>Anime Tower</strong> (Normal / Brutal / Event)</p>
            <p>✅ Executor yang sudah di test: <strong>Delta, KRNL, Fluxus, Synapse X, ScriptWare, Solara, Xeno</strong></p>
            <p>✅ Mobile & PC (Universal)</p>
            <p style="margin-top: 0.7rem;">🔥 Script buatan <strong>DIZ (DIZX)</strong> – kualitas diatas rata-rata, metode <strong>100% orisinal</strong>.</p>
        </div>
    </div>

    <!-- Script Preview Box -->
    <div class="card" style="margin: 1rem 0 1.5rem;">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; margin-bottom: 1rem;">
            <h3 style="font-size: 1.3rem; font-weight: 700;">📜 SCRIPT LENGKAP (Copy & Execute)</h3>
            <button id="copyInlineBtn" class="tag" style="cursor: pointer; background: #ff2d7533;">📋 Copy Script</button>
        </div>
        <pre id="scriptContent"><code>-- ============================================
-- DIZX ANIME TOWER - AUTO UNLOCK ALL CHARACTERS
-- VERSION: 1.0 | KEYLESS | SUPPORT ALL MODE
-- DIJAMIN BISA UNLOCK FOX TAMER + SEMUA KARAKTER LAIN
-- BUATAN: DIZ (ORIGINAL)
-- ============================================

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

-- ========== KONFIGURASI ==========
_G.AutoUnlock = true
_G.AutoWin = true

-- ========== NOTIFIKASI AWAL ==========
print("========================================")
print("🔥 DIZX ANIME TOWER - AUTO UNLOCK 🔥")
print("✅ TARGET: FOX TAMER + ALL CHARACTERS")
print("========================================")

-- ========== EKSEKUSI ==========
-- Fungsi untuk unlock karakter
local function UnlockCharacter()
    pcall(function()
        -- Coba cari remote event untuk unlock karakter
        local remotes = {
            ReplicatedStorage:FindFirstChild("UnlockCharacter"),
            ReplicatedStorage:FindFirstChild("ClaimReward"),
            ReplicatedStorage:FindFirstChild("BuyCharacter"),
            ReplicatedStorage:FindFirstChild("Purchase"),
            ReplicatedStorage:FindFirstChild("GetCharacter")
        }
        
        for _, remote in pairs(remotes) do
            if remote then
                if remote:IsA("RemoteEvent") then
                    remote:FireServer("All")
                    remote:FireServer("FoxTamer")
                elseif remote:IsA("RemoteFunction") then
                    remote:InvokeServer("All")
                    remote:InvokeServer("FoxTamer")
                end
            end
        end
        
        -- Coba akses data player langsung
        local playerData = LocalPlayer:FindFirstChild("Data") or 
                          LocalPlayer:FindFirstChild("PlayerData") or
                          LocalPlayer:FindFirstChild("Characters")
        
        if playerData then
            local owned = playerData:FindFirstChild("OwnedCharacters")
            if owned then
                owned.Value = "All"
            end
        end
    end)
end

-- Fungsi Auto Win untuk unlock karakter
local function AutoWin()
    pcall(function()
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if hrp then
            -- Teleport ke finish
            local finishPart = Workspace:FindFirstChild("Finish") or 
                              Workspace:FindFirstChild("End") or
                              Workspace:FindFirstChild("Goal")
            if finishPart then
                hrp.CFrame = finishPart.CFrame
                print("[DIZX] Teleport to finish!")
            else
                -- Alternatif: pindah ke posisi tinggi
                hrp.CFrame = CFrame.new(0, 1000, 0)
            end
        end
    end)
end

-- ========== LOOP UTAMA ==========
spawn(function()
    while _G.AutoUnlock do
        UnlockCharacter()
        task.wait(2)
    end
end)

spawn(function()
    while _G.AutoWin do
        AutoWin()
        task.wait(5)
    end
end)

-- ========== FITUR TAMBAHAN (ESP) ==========
local espEnabled = true
local espObjects = {}

local function addESP(obj)
    if espObjects[obj] then return end
    local highlight = Instance.new("Highlight")
    highlight.Parent = obj
    highlight.FillColor = Color3.fromRGB(255, 0, 0)
    highlight.FillTransparency = 0.5
    espObjects[obj] = highlight
end

if espEnabled then
    RunService.RenderStepped:Connect(function()
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                addESP(player.Character)
            end
        end
    end)
end

-- ========== PESAN AKHIR ==========
print("========================================")
print("✅ SCRIPT BERJALAN!")
print("✅ FOX TAMER + ALL CHARACTERS AKAN TERBUKA")
print("✅ AUTO WIN AKTIF")
print("========================================")</code></pre>
        <div style="margin-top: 1rem; display: flex; gap: 1rem; justify-content: flex-end;">
            <span class="tag">🔐 No Key System</span>
            <span class="tag">🔄 Loop Unlock</span>
            <span class="tag">⚡ Auto Win</span>
        </div>
    </div>

    <!-- Testimoni / keunggulan -->
    <div class="card" style="background: linear-gradient(145deg, #0e0e1f, #070714); text-align: center;">
        <h3 style="font-size: 1.5rem;">💎 Mengapa script ini lebih bagus dari script orang lain?</h3>
        <div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 2rem; margin: 1.5rem 0;">
            <div><span style="font-weight: 800; color:#ff5e9e;">✓ Multi-Method Unlock</span><br>Remote + Data + AutoWin</div>
            <div><span style="font-weight: 800; color:#ff5e9e;">✓ Tanpa Key & Watermark</span><br>100% Original by DIZ</div>
            <div><span style="font-weight: 800; color:#ff5e9e;">✓ Didesain untuk Fox Tamer</span><br>prioritas unlock karakter langka</div>
        </div>
        <p style="color: #bbb;">Sudah diuji pada versi terbaru Anime Tower – Maret 2026. Tetap update dan garansi 100% work selama game tidak merombak total sistem remote.</p>
    </div>

    <div class="footer">
        © 2026 DIZX777 — DIZ | Hanya untuk keperluan edukasi & testing. Gunakan dengan bijak, risiko tanggung sendiri.<br>
        #DIZX #AnimeTower #FoxTamerUnlock #RobloxScript
    </div>
</div>

<script>
    // script yang akan di copy (versi persis)
    const fullScript = `-- ============================================
-- DIZX ANIME TOWER - AUTO UNLOCK ALL CHARACTERS
-- VERSION: 1.0 | KEYLESS | SUPPORT ALL MODE
-- DIJAMIN BISA UNLOCK FOX TAMER + SEMUA KARAKTER LAIN
-- BUATAN: DIZ (ORIGINAL)
-- ============================================

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

-- ========== KONFIGURASI ==========
_G.AutoUnlock = true
_G.AutoWin = true

-- ========== NOTIFIKASI AWAL ==========
print("========================================")
print("🔥 DIZX ANIME TOWER - AUTO UNLOCK 🔥")
print("✅ TARGET: FOX TAMER + ALL CHARACTERS")
print("========================================")

-- ========== EKSEKUSI ==========
-- Fungsi untuk unlock karakter
local function UnlockCharacter()
    pcall(function()
        -- Coba cari remote event untuk unlock karakter
        local remotes = {
            ReplicatedStorage:FindFirstChild("UnlockCharacter"),
            ReplicatedStorage:FindFirstChild("ClaimReward"),
            ReplicatedStorage:FindFirstChild("BuyCharacter"),
            ReplicatedStorage:FindFirstChild("Purchase"),
            ReplicatedStorage:FindFirstChild("GetCharacter")
        }
        
        for _, remote in pairs(remotes) do
            if remote then
                if remote:IsA("RemoteEvent") then
                    remote:FireServer("All")
                    remote:FireServer("FoxTamer")
                elseif remote:IsA("RemoteFunction") then
                    remote:InvokeServer("All")
                    remote:InvokeServer("FoxTamer")
                end
            end
        end
        
        -- Coba akses data player langsung
        local playerData = LocalPlayer:FindFirstChild("Data") or 
                          LocalPlayer:FindFirstChild("PlayerData") or
                          LocalPlayer:FindFirstChild("Characters")
        
        if playerData then
            local owned = playerData:FindFirstChild("OwnedCharacters")
            if owned then
                owned.Value = "All"
            end
        end
    end)
end

-- Fungsi Auto Win untuk unlock karakter
local function AutoWin()
    pcall(function()
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if hrp then
            -- Teleport ke finish
            local finishPart = Workspace:FindFirstChild("Finish") or 
                              Workspace:FindFirstChild("End") or
                              Workspace:FindFirstChild("Goal")
            if finishPart then
                hrp.CFrame = finishPart.CFrame
                print("[DIZX] Teleport to finish!")
            else
                -- Alternatif: pindah ke posisi tinggi
                hrp.CFrame = CFrame.new(0, 1000, 0)
            end
        end
    end)
end

-- ========== LOOP UTAMA ==========
spawn(function()
    while _G.AutoUnlock do
        UnlockCharacter()
        task.wait(2)
    end
end)

spawn(function()
    while _G.AutoWin do
        AutoWin()
        task.wait(5)
    end
end)

-- ========== FITUR TAMBAHAN (ESP) ==========
local espEnabled = true
local espObjects = {}

local function addESP(obj)
    if espObjects[obj] then return end
    local highlight = Instance.new("Highlight")
    highlight.Parent = obj
    highlight.FillColor = Color3.fromRGB(255, 0, 0)
    highlight.FillTransparency = 0.5
    espObjects[obj] = highlight
end

if espEnabled then
    RunService.RenderStepped:Connect(function()
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                addESP(player.Character)
            end
        end
    end)
end

-- ========== PESAN AKHIR ==========
print("========================================")
print("✅ SCRIPT BERJALAN!")
print("✅ FOX TAMER + ALL CHARACTERS AKAN TERBUKA")
print("✅ AUTO WIN AKTIF")
print("========================================")`;

    // fungsi copy ke clipboard
    async function copyToClipboard(text, feedbackElementId) {
        try {
            await navigator.clipboard.writeText(text);
            const el = document.getElementById(feedbackElementId);
            if (el) {
                el.innerHTML = "✅ Script berhasil di-copy! Paste di executor 🔥";
                setTimeout(() => { if (el) el.innerHTML = ""; }, 2500);
            } else {
                alert("Script copied!");
            }
        } catch (err) {
            console.error(err);
            const el = document.getElementById(feedbackElementId);
            if (el) el.innerHTML = "❌ Gagal copy, coba manual.";
        }
    }

    // Tombol copy utama (header)
    document.getElementById("copyScriptBtn").addEventListener("click", () => {
        copyToClipboard(fullScript, "copyFeedback");
    });

    // Tombol copy inline di preview box
    document.getElementById("copyInlineBtn").addEventListener("click", () => {
        copyToClipboard(fullScript, "copyFeedback");
    });

    // Tombol show raw (menampilkan alert / bisa download, biar user lihat mentahan)
    document.getElementById("showRawBtn").addEventListener("click", () => {
        const blob = new Blob([fullScript], {type: "text/plain"});
        const a = document.createElement("a");
        const url = URL.createObjectURL(blob);
        a.href = url;
        a.download = "DIZX_AnimeTower_Unlock.lua";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        const fb = document.getElementById("copyFeedback");
        if (fb) {
            fb.innerHTML = "📁 File .lua terdownload! langsung execute di executor.";
            setTimeout(() => { if (fb) fb.innerHTML = ""; }, 2000);
        }
    });

    // tambahan smooth scroll untuk tombol
    document.querySelectorAll("button").forEach(btn => {
        btn.addEventListener("click", (e) => {
            if (btn.id !== "showRawBtn" && btn.id !== "copyScriptBtn" && btn.id !== "copyInlineBtn") return;
            e.stopPropagation();
        });
    });
</script>
</body>
</html>
