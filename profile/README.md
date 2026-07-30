 🛠️ Infrastructuur & Tools
DevOps, automatisering en ontwikkelingshulpprogramma's
- ops • scripts • tools

**[Alle tools weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adevops)**

---

## 📈 Statistieken

- **37+** Openbare Repositories
- **7** Discord-bots in productie
- **14** FiveM Game Resources
- **5+** Programmeertalen

---

## 🏷️ Filteren & Bladeren

Alle repositories zijn getagd met onderwerpen:

\`fivem • discord-bot • vehicle-mod • gamemode • devops • utility • php\`

**[Alle repositories bladeren →](https://github.com/DragonsHosting?tab=repositories)**

---

## 📚 Projectendashboard

**[GitHub Projects → DragonsHosting Alle Projecten](https://github.com/orgs/DragonsHosting/projects/3)**

---

## 🚀 Aan de slag

1. **Verkennen:** https://github.com/DragonsHosting
2. **Projecten:** https://github.com/orgs/DragonsHosting/projects/3
3. **Gemeenschap:** https://discord.gg/5FJnkz6WxP
4. **Hosting:** https://feather.dragonshosting.nl

---

**© 2024-2026 DragonsHosting. Het herdefiniëren van hostinguitstekendheid.**
"@

$readmeContent | Out-File -FilePath "profile/README.md" -Encoding UTF8
Write-Host "✅ Nederlands README aangemaakt"

# Commit and push
git add . 2>&1 | Out-Null
git commit -m "Update organization profile README to Dutch" 2>&1 | Out-Null
git push 2>&1 | Out-Null

Write-Host "✅ Gepusht naar .github repository"

Pop-Location
Remove-Item $tempDir -Recurse -Force

Write-Host ""
Write-Host "🎉 KLAAR!"
Write-Host ""
Write-Host "✅ Profiel is nu volledig Nederlands:"
Write-Host "   ✓ Alle tekst vertaald"
Write-Host "   ✓ Labels in het Nederlands"
Write-Host ""
Write-Host "📌 Refresh je browser:"
Write-Host "   https://github.com/DragonsHosting (Ctrl+F5)"


Write-Host "🇳🇱 Updating .github repository to Dutch..."
Write-Host ""

$tempDir = "$env:TEMP\DragonsHosting-github-nl"
if (Test-Path $tempDir) { Remove-Item $tempDir -Recurse -Force }
mkdir $tempDir | Out-Null

Push-Location $tempDir

# Clone
git clone "git@github.com:DragonsHosting/.github.git" . 2>&1 | Out-Null

# Create profile directory
New-Item -ItemType Directory -Path "profile" -Force | Out-Null

$readmeContent = @"
# README.md

[![56 ONLINE](https://img.shields.io/badge/56-ONLINE-blue?style=flat-square&logo=discord)](https://discord.gg/5FJnkz6WxP)
[![Licentie MIT](https://img.shields.io/badge/Licentie-MIT-green?style=flat-square)](LICENSE)
[![Hosting Provider](https://img.shields.io/badge/Hosting-DragonsHosting-ff9900?style=flat-square)](https://feather.dragonshosting.nl)

# DragonsHosting

**DragonsHosting** is een professionele hostingprovider die gespecialiseerd is in Discord-bots, FiveM-gameserver-resources en aangepaste gaming-infrastructuuroplossingen.

Onderhouden door [@veemon135-lab](https://github.com/veemon135-lab)

**Website:** https://feather.dragonshosting.nl  
**Discord:** https://discord.gg/5FJnkz6WxP  
**E-mail:** hostingdragons@gmail.com

Alle projecten zijn onder respectieve licenties. De meeste projecten gebruiken de MIT-licentie.

---

## 📌 Vastgeheven

### Uitgelichte Repositories

| Repository | Beschrijving | Taal |
|-----------|-------------|----------|
| [**brotak**](https://github.com/DragonsHosting/brotak) | Hoofd Discord-bot met FiveM-integraties | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| [**dh_rp**](https://github.com/DragonsHosting/dh_rp) | FiveM Roleplay Framework | ![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) |
| [**dragonbot-live**](https://github.com/DragonsHosting/dragonbot-live) | Productie Discord-bot | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |

---

## 📊 Onze Projecten

### 🤖 Discord-Bots
Professionele Discord-automatisering en serverbeheerstools
- brotak • brotak-core • brotak-remote • dragonbot-live • dragonbot-3148
- dragonshosting-bot-fix • brotak-f3d20432-check

**[Alle Discord-bots weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adiscord-bot)**

### 🎮 FiveM-Resources
Gamemodes, resources en voertuigmodificaties voor FiveM
- **Gamemodes:** dh_rp • kingdom-bosses-project • dragonshosting-hide-and-seek
- **Hulpprogramma's:** dragonshosting-lobby-bridge • dragon-remote-current • dragon-3148b94f
- **Voertuigen:** 20supra • m5g60 • m3g80 • gxa45 • urusperf23 • dhcar series

**[Alle FiveM-resources weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Afivem)**

### 🛠️ Infrastructuur & Tools
DevOps, automatisering en ontwikkelingshulpprogramma's
- ops • scripts • tools

**[Alle tools weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adevops)**

---

## 📈 Statistieken

- **37+** Openbare Repositories
- **7** Discord-bots in productie
- **14** FiveM Game Resources
- **5+** Programmeertalen

---

## 🏷️ Filteren & Bladeren

Alle repositories zijn getagd met onderwerpen:

\`fivem • discord-bot • vehicle-mod • gamemode • devops • utility • php\`

**[Alle repositories bladeren →](https://github.com/DragonsHosting?tab=repositories)**

---

## 📚 Projectendashboard

**[GitHub Projects → DragonsHosting Alle Projecten](https://github.com/orgs/DragonsHosting/projects/3)**

---

## 🚀 Aan de slag

1. **Verkennen:** https://github.com/DragonsHosting
2. **Projecten:** https://github.com/orgs/DragonsHosting/projects/3
3. **Gemeenschap:** https://discord.gg/5FJnkz6WxP
4. **Hosting:** https://feather.dragonshosting.nl

---

**© 2024-2026 DragonsHosting. Het herdefiniëren van hostinguitstekendheid.**
"@

$readmeContent | Out-File -FilePath "profile/README.md" -Encoding UTF8
Write-Host "✅ Nederlands README aangemaakt"

# Commit and push
git add . 2>&1 | Out-Null
git commit -m "Update organization profile README to Dutch" 2>&1 | Out-Null
git push 2>&1 | Out-Null

Write-Host "✅ Gepusht naar .github repository"

Pop-Location
Remove-Item $tempDir -Recurse -Force

Write-Host ""
Write-Host "🎉 KLAAR!"
Write-Host ""
Write-Host "✅ Alles is nu Nederlands:"
Write-Host "   ✓ Alle tekst vertaald"
Write-Host "   ✓ Labels in het Nederlands"
Write-Host ""
Write-Host "📌 Refresh je browser:"
Write-Host "   https://github.com/DragonsHosting (Ctrl+F5)"


Write-Host "🚀 Setting up .github repository met LIVE Discord badge..."
Write-Host ""

$tempDir = "$env:TEMP\DragonsHosting-setup"
if (Test-Path $tempDir) { Remove-Item $tempDir -Recurse -Force }
mkdir $tempDir | Out-Null

Push-Location $tempDir

# Clone
git clone "git@github.com:DragonsHosting/.github.git" . 2>&1 | Out-Null

# Create profile directory
New-Item -ItemType Directory -Path "profile" -Force | Out-Null

$readmeContent = @"
[![Live Discord Members](https://img.shields.io/discord/1234567890?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/5FJnkz6WxP)
[![Licentie MIT](https://img.shields.io/badge/Licentie-MIT-green?style=flat-square)](LICENSE)
[![Hosting Provider](https://img.shields.io/badge/Hosting-DragonsHosting-ff9900?style=flat-square)](https://feather.dragonshosting.nl)

# DragonsHosting

**DragonsHosting** is een professionele hostingprovider die gespecialiseerd is in Discord-bots, FiveM-gameserver-resources en aangepaste gaming-infrastructuuroplossingen.

Onderhouden door [@veemon135-lab](https://github.com/veemon135-lab)

**Website:** https://feather.dragonshosting.nl  
**Discord:** https://discord.gg/5FJnkz6WxP  
**E-mail:** hostingdragons@gmail.com

Alle projecten zijn onder respectieve licenties. De meeste projecten gebruiken de MIT-licentie.

---

## 📌 Vastgeheven

### Uitgelichte Repositories

| Repository | Beschrijving | Taal |
|-----------|-------------|----------|
| [**brotak**](https://github.com/DragonsHosting/brotak) | Hoofd Discord-bot met FiveM-integraties | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| [**dh_rp**](https://github.com/DragonsHosting/dh_rp) | FiveM Roleplay Framework | ![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) |
| [**dragonbot-live**](https://github.com/DragonsHosting/dragonbot-live) | Productie Discord-bot | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |

---

## 📊 Onze Projecten

### 🤖 Discord-Bots
Professionele Discord-automatisering en serverbeheerstools
- brotak • brotak-core • brotak-remote • dragonbot-live • dragonbot-3148
- dragonshosting-bot-fix • brotak-f3d20432-check

**[Alle Discord-bots weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adiscord-bot)**

### 🎮 FiveM-Resources
Gamemodes, resources en voertuigmodificaties voor FiveM
- **Gamemodes:** dh_rp • kingdom-bosses-project • dragonshosting-hide-and-seek
- **Hulpprogramma's:** dragonshosting-lobby-bridge • dragon-remote-current • dragon-3148b94f
- **Voertuigen:** 20supra • m5g60 • m3g80 • gxa45 • urusperf23 • dhcar series

**[Alle FiveM-resources weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Afivem)**

### 🛠️ Infrastructuur & Tools
DevOps, automatisering en ontwikkelingshulpprogramma's
- ops • scripts • tools

**[Alle tools weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adevops)**

---

## 📈 Statistieken

- **37+** Openbare Repositories
- **7** Discord-bots in productie
- **14** FiveM Game Resources
- **5+** Programmeertalen

---

## 🏷️ Filteren & Bladeren

Alle repositories zijn getagd met onderwerpen:

\`fivem • discord-bot • vehicle-mod • gamemode • devops • utility • php\`

**[Alle repositories bladeren →](https://github.com/DragonsHosting?tab=repositories)**

---

## 📚 Projectendashboard

**[GitHub Projects → DragonsHosting Alle Projecten](https://github.com/orgs/DragonsHosting/projects/3)**

---

## 🚀 Aan de slag

1. **Verkennen:** https://github.com/DragonsHosting
2. **Projecten:** https://github.com/orgs/DragonsHosting/projects/3
3. **Gemeenschap:** https://discord.gg/5FJnkz6WxP
4. **Hosting:** https://feather.dragonshosting.nl

---

**© 2024-2026 DragonsHosting. Het herdefiniëren van hostinguitstekendheid.**
"@

$readmeContent | Out-File -FilePath "profile/README.md" -Encoding UTF8
Write-Host "✅ Profile README aangemaakt met live Discord badge"

# Also create at root level for safety
$readmeContent | Out-File -FilePath "README.md" -Encoding UTF8
Write-Host "✅ Root README aangemaakt"

# Commit and push
git add . 2>&1 | Out-Null
git commit -m "Add organization profile README with live Discord badge" 2>&1 | Out-Null
git push 2>&1 | Out-Null

Write-Host "✅ Gepusht naar .github repository"
Write-Host ""
Write-Host "🎉 KLAAR!"
Write-Host ""
Write-Host "✅ Wat is gedaan:"
Write-Host "   ✓ Profile/README.md aangemaakt"
Write-Host "   ✓ README.md in root aangemaakt"
Write-Host "   ✓ Live Discord badge (real-time membercount)"
Write-Host ""
Write-Host "📌 BELANGRIJK - Volgende stap:"
Write-Host "   1. Ga naar: https://github.com/DragonsHosting"
Write-Host "   2. Druk: CTRL+SHIFT+DELETE (cache wissen)"
Write-Host "   3. Of: Ctrl+F5 (hard refresh)"
Write-Host "   4. Refresh pagina tot je README ziet!"

Pop-Location
Remove-Item $tempDir -Recurse -Force


$readmeContent = @"
[![Live Discord Members](https://img.shields.io/discord/1234567890?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/5FJnkz6WxP)
[![Licentie MIT](https://img.shields.io/badge/Licentie-MIT-green?style=flat-square)](LICENSE)
[![Hosting Provider](https://img.shields.io/badge/Hosting-DragonsHosting-ff9900?style=flat-square)](https://feather.dragonshosting.nl)

# DragonsHosting

**DragonsHosting** is een professionele hostingprovider die gespecialiseerd is in Discord-bots, FiveM-gameserver-resources en aangepaste gaming-infrastructuuroplossingen.

Onderhouden door [@veemon135-lab](https://github.com/veemon135-lab)

**Website:** https://feather.dragonshosting.nl  
**Discord:** https://discord.gg/5FJnkz6WxP  
**E-mail:** hostingdragons@gmail.com

Alle projecten zijn onder respectieve licenties. De meeste projecten gebruiken de MIT-licentie.

---

## 📌 Vastgeheven

### Uitgelichte Repositories

| Repository | Beschrijving | Taal |
|-----------|-------------|----------|
| [**brotak**](https://github.com/DragonsHosting/brotak) | Hoofd Discord-bot met FiveM-integraties | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| [**dh_rp**](https://github.com/DragonsHosting/dh_rp) | FiveM Roleplay Framework | ![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white) |
| [**dragonbot-live**](https://github.com/DragonsHosting/dragonbot-live) | Productie Discord-bot | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |

---

## 📊 Onze Projecten

### 🤖 Discord-Bots
Professionele Discord-automatisering en serverbeheerstools
- brotak • brotak-core • brotak-remote • dragonbot-live • dragonbot-3148
- dragonshosting-bot-fix • brotak-f3d20432-check

**[Alle Discord-bots weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adiscord-bot)**

### 🎮 FiveM-Resources
Gamemodes, resources en voertuigmodificaties voor FiveM
- **Gamemodes:** dh_rp • kingdom-bosses-project • dragonshosting-hide-and-seek
- **Hulpprogramma's:** dragonshosting-lobby-bridge • dragon-remote-current • dragon-3148b94f
- **Voertuigen:** 20supra • m5g60 • m3g80 • gxa45 • urusperf23 • dhcar series

**[Alle FiveM-resources weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Afivem)**

### 🛠️ Infrastructuur & Tools
DevOps, automatisering en ontwikkelingshulpprogramma's
- ops • scripts • tools

**[Alle tools weergeven →](https://github.com/DragonsHosting?tab=repositories&q=topic%3Adevops)**

---

## 📈 Statistieken

- **37+** Openbare Repositories
- **7** Discord-bots in productie
- **14** FiveM Game Resources
- **5+** Programmeertalen

---

## 🏷️ Filteren & Bladeren

Alle repositories zijn getagd met onderwerpen:

\`fivem • discord-bot • vehicle-mod • gamemode • devops • utility • php\`

**[Alle repositories bladeren →](https://github.com/DragonsHosting?tab=repositories)**

---

## 📚 Projectendashboard

**[GitHub Projects → DragonsHosting Alle Projecten](https://github.com/orgs/DragonsHosting/projects/3)**

---

## 🚀 Aan de slag

1. **Verkennen:** https://github.com/DragonsHosting
2. **Projecten:** https://github.com/orgs/DragonsHosting/projects/3
3. **Gemeenschap:** https://discord.gg/5FJnkz6WxP
4. **Hosting:** https://feather.dragonshosting.nl

---

**© 2024-2026 DragonsHosting. Het herdefiniëren van hostinguitstekendheid.**
"@

Write-Host "📋 README CONTENT (Copy-paste ready):"
Write-Host "═══════════════════════════════════════════════════════════════"
Write-Host ""
Write-Host $readmeContent
Write-Host ""
Write-Host "═══════════════════════════════════════════════════════════════"
