<div align="center">

<img src="Img/HoangDuc.png" width="128" alt="Hoàng Đức" />

# Hoàng Đức

**Software Developer · Vietnamese Game Localizer · Electronics Manufacturing Technician**

I build tools that turn repetitive work into a single click — from game-asset pipelines and dedicated-server management to a complete Linux desktop.

<sub>📍 Ho Chi Minh City, Vietnam &nbsp;·&nbsp; 🏭 Saigon Hi-Tech Park &nbsp;·&nbsp; 🇻🇳 Tiếng Việt · 🇬🇧 English · 🇨🇳 中文</sub>

<br />

<a href="https://github.com/hoangducdt?tab=followers"><img src="https://img.shields.io/github/followers/hoangducdt?label=Followers&logo=github&style=flat-square&color=0891b2&labelColor=1c1917" alt="Followers" /></a>
<img src="https://komarev.com/ghpvc/?username=hoangducdt&label=Profile%20views&color=0891b2&style=flat-square" alt="Profile views" />
<a href="mailto:hoangduc.dt@hotmail.com"><img src="https://img.shields.io/badge/Email-hoangduc.dt%40hotmail.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white&labelColor=1c1917" alt="Email" /></a>
<a href="https://www.youtube.com/@hoangduc-dt"><img src="https://img.shields.io/badge/YouTube-@hoangduc--dt-FF0000?style=flat-square&logo=youtube&logoColor=white&labelColor=1c1917" alt="YouTube" /></a>
<a href="https://www.facebook.com/hoangduc.dtdl"><img src="https://img.shields.io/badge/Facebook-hoangduc.dtdl-1877F2?style=flat-square&logo=facebook&logoColor=white&labelColor=1c1917" alt="Facebook" /></a>
<a href="https://discord.com/users/hoangducdt"><img src="https://img.shields.io/badge/Discord-hoangducdt-5865F2?style=flat-square&logo=discord&logoColor=white&labelColor=1c1917" alt="Discord" /></a>

<br /><br />

<table>
  <tr>
    <td align="center" width="25%"><h2>92</h2><sub>Vietnamese translations<br />released as <b>HoangDuc</b></sub></td>
    <td align="center" width="25%"><h2>105</h2><sub>titles in the MultiTools<br />localization catalog</sub></td>
    <td align="center" width="25%"><h2>22</h2><sub>dedicated-server titles<br />managed end to end</sub></td>
    <td align="center" width="25%"><h2>6</h2><sub>release targets<br />Windows · Linux · macOS × x64/ARM</sub></td>
  </tr>
</table>

</div>

---

## 📌 Contents

[About](#-about) · [Featured projects](#-featured-projects) · [Currently building](#-currently-building) · [Localization portfolio](#-game-localization-portfolio) · [Dedicated servers](#%EF%B8%8F-dedicated-servers) · [Tech stack](#-tech-stack) · [Stats](#-github-statistics) · [Contact](#-contact) · [Support](#-support)

---

## 👤 About

Electronics manufacturing technician by day, software developer and **Vietnamese game localizer** by passion.
My work sits where reverse engineering, automation and good UX meet: tear a game's assets apart, translate them with AI and people, and put them back together so players only have to click *Install*.

| Area | Focus |
|:--|:--|
| 🎮 **Game localization** | Asset extraction &amp; repacking across Unreal, RE Engine, FromSoftware, REDengine, Dunia, RAGE, 4A…; Unicode font injection; text-in-texture atlases; AI translation and voice-dubbing pipelines |
| 🖥️ **Desktop software** | Cross-platform C# / .NET 10 / Avalonia 12 (MVVM), embedded ASP.NET Core web panel, Discord bot, RSA-signed licensing |
| 🖧 **Game servers &amp; self-hosting** | Steam dedicated servers (SteamKit2, RCON, live maps), Docker Compose homelab behind Cloudflare Tunnel + Caddy |
| 🐧 **Linux desktop** | A complete niri (Wayland) desktop: my own Quickshell shell, a one-command CachyOS installer and a curated wallpaper set |
| ⚡ **Electronics manufacturing** | Test-interface hardware repair, fail-channel analysis, pinmap tooling |

> 💡 *"Don't work hard — work smart!"*

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧰 MultiTools &nbsp;<img src="https://img.shields.io/badge/repo-private-555555?style=flat-square&logo=github" alt="private" />

All-in-one desktop suite for **game translators** and **game-server hosts** — used locally or remotely through a built-in web panel.

- **Localization pipeline:** game list → text extraction → shared dictionary → AI / manual translation → automatic **repack** (pak, locres, IoStore, RE pak, BND/DCX, FAT/DAT, RPF, VFX…) → player-side installer
- **105 catalogued titles across 26 engine pipelines**; mandatory font generation injects the full Unicode range of a target TTF into game fonts
- **AI translation:** Gemini, Claude, OpenAI, DeepSeek, Groq, OpenRouter, DeepL, Azure, Google · local LM Studio, Ollama and in-app GGUF models
- **Server manager for 22 titles:** install/update via SteamKit2 (no steamcmd), scheduling, auto-restart, backups, RCON, mods, live maps
- **Web panel** (ASP.NET Core minimal API, TypeScript + Preact, SSE, 14 granular permissions, audit log) and **Discord bot** on one shared service layer
- **Companion apps:** `HoangDucVietHoa` (player installer), `LicenseTools` (RSA licensing), Cloudflare Worker license proxy

<sub>C# 12 · .NET 10 · Avalonia 12 · ASP.NET Core · Preact · Discord.Net · SteamKit2 · C (native loaders) · GitHub Actions · Windows / Linux / macOS (x64 &amp; ARM64)</sub>

</td>
<td width="50%" valign="top">

### 🪟 [Hoàng Đức Sell](https://github.com/hoangducdt/hoangducdt-sell) &nbsp;<img src="https://img.shields.io/badge/repo-public-2ea44f?style=flat-square&logo=github" alt="public" />

A desktop shell for the **niri** Wayland compositor, written in plain **Quickshell / QML** — no C++ plugin.

- **Bar &amp; dock:** 6 styles, any screen edge, auto-hide, drag-to-arrange modules, magnifying dock
- **Panels:** dashboard (media, lyrics, equalizer, performance, weather), control centre, launcher, AI chat (Ollama, Claude Code, Codex CLI), wallpaper picker, power menu
- **Desktop widgets, lock screen and SDDM login** in one visual style, edited in a full-screen layout editor
- **Everything configured visually** in Settings — displays, input, niri shortcuts, themes, fonts, Plymouth; colours from the wallpaper (matugen)
- Logic covered by `node --test`, QML lint and CodeQL in CI; UI in Vietnamese, English, 中文

<sub>QML · JavaScript · Quickshell 0.3.2 · niri · PipeWire · PAM · AGPL-3.0</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐧 [Hoàng Đức Dot](https://github.com/hoangducdt/hoangducdt-dot) &nbsp;<img src="https://img.shields.io/badge/repo-public-2ea44f?style=flat-square&logo=github" alt="public" />

Installs **a whole system** on CachyOS *No Desktop* with one command: niri + Hoàng Đức Sell, kitty, fish, fonts, Vietnamese input, apps, login and lock screen.

- Step-by-step **graphical installer** (text fallback) that detects drives, network cards and GPUs by itself
- Modular, idempotent installs with backups of every file it touches; `--restore` rolls the system back
- Root steps hardened against symlink races; supply-chain checks for everything it downloads
- ShellCheck, tests and markdown lint in CI; docs in 🇻🇳 · 🇬🇧 · 🇨🇳

<sub>Bash · systemd · pacman / paru · niri · SDDM · Plymouth · AGPL-3.0</sub>

</td>
<td width="50%" valign="top">

### 🔬 [TRB Helper](https://github.com/hoangducdt/CMT-TRB) &nbsp;<img src="https://img.shields.io/badge/repo-public-2ea44f?style=flat-square&logo=github" alt="public" />

Web + desktop utility for **test-interface-unit (TIU) repair** in semiconductor manufacturing.

- Parse raw test data to locate **failing channels** → pin → component → HiFix position, with product / TIU / site filters
- Interactive **pinmap viewer**: highlight, rotate, flip, zoom, annotate, draw; import `.cfg`, `.xlsx`, `.pinmap`; export PNG
- Channel / pin / IPN lookup tables, module map and team quick links
- Offline desktop build — single window, no install (WebView2)

<sub>Rust → WebAssembly · JavaScript · Rust desktop shell · WebView2</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏠 Homelab &nbsp;<img src="https://img.shields.io/badge/repo-private-555555?style=flat-square&logo=github" alt="private" />

Personal self-hosted ecosystem orchestrated with **Docker Compose**, exposed via **Cloudflare Tunnel** (no open ports) and fronted by **Caddy**.

- Gaming hub site — localization releases, game servers, modding tools, live uptime
- PocketBase API with nightly backups · Open WebUI + Ollama for local LLMs
- Hardening: Docker socket proxy, Fail2Ban on Caddy logs, obfuscated JS
- Operations: Watchtower, Autoheal, Uptime Kuma + Telegram alerts, Cloudflare DDNS; CI with Gitleaks and linters

<sub>Docker Compose · Caddy · Cloudflare Tunnel · PocketBase · Ollama · Uptime Kuma · Fail2Ban · WSL2</sub>

</td>
<td width="50%" valign="top">

### 🖼️ [Wallpapers](https://github.com/hoangducdt/hoangducdt-wallpapers) &nbsp;<img src="https://img.shields.io/badge/repo-public-2ea44f?style=flat-square&logo=github" alt="public" />

Curated wallpaper collection for Hoàng Đức Dot / Sell — **2,600+ images and 440+ live wallpapers**, sorted by theme (nature, illustration, tech, city, anime, minimal, abstract).

- Consistent numbering per theme, ready for the shell's wallpaper picker
- Helper scripts to renumber files and convert `.mlw` live wallpapers to `.mp4`

<sub>Shell · CI-checked layout · images &amp; MP4</sub>

</td>
</tr>
</table>

---

## 🛠️ Currently building

- **MultiTools** — AI **voice dubbing** for game dialogue (speaker-aware lines, batch generation, Desktop ↔ Web panel parity)
- **Hoàng Đức Sell** — window and wallpaper transition effects with live, looping previews in Settings
- **Release quality** — every release passes a five-reviewer audit (code, security, compatibility, UX, performance) with real-machine measurements

---

## 🎮 Game Localization Portfolio

Vietnamese translations (**Việt hóa**) released under the **HoangDuc** brand — **92 titles**, grouped by engine / asset pipeline.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Unreal%20Engine-(35)-0E1128?style=for-the-badge&logo=UnrealEngine&logoColor=white&color=0891b2&labelColor=0E1128" alt="Unreal Engine" />
    </td>
    <td width="50%" valign="top">
      <sub>UE3 / UE4 / UE5 · <code>.pak</code> · <code>.locres</code> · IoStore (<code>.utoc/.ucas</code>)</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/BlackMythWukong.png" width="60" height="60" alt="Black Myth: Wukong" title="Black Myth: Wukong" />
      <img src="Img/WuchangFallenFeathers.png" width="60" height="60" alt="Wuchang: Fallen Feathers" title="Wuchang: Fallen Feathers" />
      <img src="Img/ClairObscurExpedition33.png" width="60" height="60" alt="Clair Obscur: Expedition 33" title="Clair Obscur: Expedition 33" />
      <img src="Img/StellarBlade.png" width="60" height="60" alt="Stellar Blade" title="Stellar Blade" />
      <img src="Img/StellarBladeBloodRain.png" width="60" height="60" alt="Stellar Blade: Blood Rain" title="Stellar Blade: Blood Rain" />
      <img src="Img/LiesofP.png" width="60" height="60" alt="Lies of P" title="Lies of P" />
      <img src="Img/PhantomBladeZero.png" width="60" height="60" alt="Phantom Blade Zero" title="Phantom Blade Zero" />
      <img src="Img/SwordandFairy7.png" width="60" height="60" alt="Sword and Fairy 7" title="Sword and Fairy 7" />
      <img src="Img/SwordsOfLegends.png" width="60" height="60" alt="Swords of Legends" title="Swords of Legends" />
      <img src="Img/AWhisperOfFallJinyiwei.png" width="60" height="60" alt="A Whisper of Fall: Jinyiwei" title="A Whisper of Fall: Jinyiwei" />
      <img src="Img/TheBloodOfDawnwalker.png" width="60" height="60" alt="The Blood of Dawnwalker" title="The Blood of Dawnwalker" />
      <img src="Img/GuardiansoftheWildSky.png" width="60" height="60" alt="Guardians of the Wild Sky" title="Guardians of the Wild Sky" />
      <img src="Img/WutheringWaves.png" width="60" height="60" alt="Wuthering Waves" title="Wuthering Waves" />
      <img src="Img/THRONEANDLIBERTY.png" width="60" height="60" alt="Throne and Liberty" title="Throne and Liberty" />
      <img src="Img/FinalFantasy7RemakeIntergrade.png" width="60" height="60" alt="Final Fantasy VII Remake Intergrade" title="Final Fantasy VII Remake Intergrade" />
      <img src="Img/FinalFantasy7Rebirth.png" width="60" height="60" alt="Final Fantasy VII Rebirth" title="Final Fantasy VII Rebirth" />
      <img src="Img/HogwartsLegacy.png" width="60" height="60" alt="Hogwarts Legacy" title="Hogwarts Legacy" />
      <img src="Img/AtomicHeart.png" width="60" height="60" alt="Atomic Heart" title="Atomic Heart" />
      <img src="Img/DaysGone.png" width="60" height="60" alt="Days Gone" title="Days Gone" />
      <img src="Img/DeadIsland2.png" width="60" height="60" alt="Dead Island 2" title="Dead Island 2" />
      <img src="Img/StateofDecay2.png" width="60" height="60" alt="State of Decay 2" title="State of Decay 2" />
      <img src="Img/RemnantII.png" width="60" height="60" alt="Remnant II" title="Remnant II" />
      <img src="Img/CommandosOrigins.png" width="60" height="60" alt="Commandos: Origins" title="Commandos: Origins" />
      <img src="Img/DarksidersIII.png" width="60" height="60" alt="Darksiders III" title="Darksiders III" />
      <img src="Img/DarksidersGenesis.png" width="60" height="60" alt="Darksiders Genesis" title="Darksiders Genesis" />
      <img src="Img/Ghostrunner.png" width="60" height="60" alt="Ghostrunner" title="Ghostrunner" />
      <img src="Img/Ghostrunner2.png" width="60" height="60" alt="Ghostrunner 2" title="Ghostrunner 2" />
      <img src="Img/Palworld.png" width="60" height="60" alt="Palworld" title="Palworld" />
      <img src="Img/ConanExiles.png" width="60" height="60" alt="Conan Exiles" title="Conan Exiles" />
      <img src="Img/SCUM.png" width="60" height="60" alt="SCUM" title="SCUM" />
      <img src="Img/ARKSurvivalEvolved.png" width="60" height="60" alt="ARK: Survival Evolved" title="ARK: Survival Evolved" />
      <img src="Img/ARKSurvivalAscended.png" width="60" height="60" alt="ARK: Survival Ascended" title="ARK: Survival Ascended" />
      <img src="Img/KillingFloor.png" width="60" height="60" alt="Killing Floor" title="Killing Floor" />
      <img src="Img/KillingFloor2.png" width="60" height="60" alt="Killing Floor 2" title="Killing Floor 2" />
      <img src="Img/MirrorIsEdge.png" width="60" height="60" alt="Mirror's Edge" title="Mirror's Edge" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Capcom%20RE%20Engine%20/%20MT%20Framework-(10)-0E1128?style=for-the-badge&color=0891b2&labelColor=0E1128" alt="Capcom" />
    </td>
    <td width="50%" valign="top">
      <sub><code>.pak</code> · <code>.msg</code> · custom font injection</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/ResidentEvil7Biohazard.png" width="60" height="60" alt="Resident Evil 7: Biohazard" title="Resident Evil 7: Biohazard" />
      <img src="Img/ResidentEvilVillage.png" width="60" height="60" alt="Resident Evil Village" title="Resident Evil Village" />
      <img src="Img/ResidentEvilRequiem.png" width="60" height="60" alt="Resident Evil Requiem" title="Resident Evil Requiem" />
      <img src="Img/ResidentEvilVeronica.png" width="60" height="60" alt="Resident Evil Code: Veronica" title="Resident Evil Code: Veronica" />
      <img src="Img/DevilMayCry5.png" width="60" height="60" alt="Devil May Cry 5" title="Devil May Cry 5" />
      <img src="Img/MonsterHunterWorld.png" width="60" height="60" alt="Monster Hunter: World" title="Monster Hunter: World" />
      <img src="Img/MonsterHunterRise.png" width="60" height="60" alt="Monster Hunter Rise" title="Monster Hunter Rise" />
      <img src="Img/MonsterHunterWilds.png" width="60" height="60" alt="Monster Hunter Wilds" title="Monster Hunter Wilds" />
      <img src="Img/PRAGMATA.png" width="60" height="60" alt="PRAGMATA" title="PRAGMATA" />
      <img src="Img/OnimushaWayOfTheSword.png" width="60" height="60" alt="Onimusha: Way of the Sword" title="Onimusha: Way of the Sword" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/FromSoftware-(5)-0E1128?style=for-the-badge&color=0891b2&labelColor=0E1128" alt="FromSoftware" />
    </td>
    <td width="50%" valign="top">
      <sub>BHD5 · DCX · BND · FMG · Scaleform / CCM fonts</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/DarkSouls.png" width="60" height="60" alt="Dark Souls" title="Dark Souls" />
      <img src="Img/DarkSoulsII.png" width="60" height="60" alt="Dark Souls II" title="Dark Souls II" />
      <img src="Img/DarkSoulsIII.png" width="60" height="60" alt="Dark Souls III" title="Dark Souls III" />
      <img src="Img/SekiroShadowsDieTwice.png" width="60" height="60" alt="Sekiro: Shadows Die Twice" title="Sekiro: Shadows Die Twice" />
      <img src="Img/EldenRing.png" width="60" height="60" alt="Elden Ring" title="Elden Ring" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/CD%20Projekt%20RED%20—%20REDengine-(2)-DC0D15?style=for-the-badge&logo=CDProjekt&logoColor=white&color=0891b2&labelColor=DC0D15" alt="CD Projekt RED — REDengine" />
    </td>
    <td width="50%" valign="top">
      <sub>REDengine 3 · REDengine 4 <code>.archive</code></sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/TheWitcher3.png" width="60" height="60" alt="The Witcher 3: Wild Hunt" title="The Witcher 3: Wild Hunt" />
      <img src="Img/Cyberpunk2077.png" width="60" height="60" alt="Cyberpunk 2077" title="Cyberpunk 2077" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Ubisoft-(8)-000000?style=for-the-badge&logo=Ubisoft&logoColor=white&color=0891b2&labelColor=000000" alt="Ubisoft — Dunia / AnvilNext / Disrupt" />
    </td>
    <td width="50%" valign="top">
      <sub><code>.fat/.dat</code> archives (FAT v9–v11) · oasis string tables · <code>.ffd</code> + SDF atlas fonts</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/FarCry3.png" width="60" height="60" alt="Far Cry 3" title="Far Cry 3" />
      <img src="Img/FarCry4.png" width="60" height="60" alt="Far Cry 4" title="Far Cry 4" />
      <img src="Img/FarCryPrimal.png" width="60" height="60" alt="Far Cry Primal" title="Far Cry Primal" />
      <img src="Img/FarCry5.png" width="60" height="60" alt="Far Cry 5" title="Far Cry 5" />
      <img src="Img/FarCry6.png" width="60" height="60" alt="Far Cry 6" title="Far Cry 6" />
      <img src="Img/AssassinsCreedSValhalla.png" width="60" height="60" alt="Assassin's Creed Valhalla" title="Assassin's Creed Valhalla" />
      <img src="Img/WatchDogs1.png" width="60" height="60" alt="Watch Dogs" title="Watch Dogs" />
      <img src="Img/WatchDogs2.png" width="60" height="60" alt="Watch Dogs 2" title="Watch Dogs 2" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Rockstar%20Games-(4)-F74843?style=for-the-badge&logo=RockstarGames&logoColor=white&color=0891b2&labelColor=F74843" alt="Rockstar Games — RAGE" />
    </td>
    <td width="50%" valign="top">
      <sub>RAGE · <code>.rpf</code> (RPF7) · <code>.gxt2</code> · text in <code>.ytd</code> textures</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/GrandTheftAutoIV.png" width="60" height="60" alt="Grand Theft Auto IV" title="Grand Theft Auto IV" />
      <img src="Img/GrandTheftAutoV.png" width="60" height="60" alt="Grand Theft Auto V" title="Grand Theft Auto V" />
      <img src="Img/GrandTheftAutoVI.png" width="60" height="60" alt="Grand Theft Auto VI" title="Grand Theft Auto VI" />
      <img src="Img/RedDeadRedemptionII.png" width="60" height="60" alt="Red Dead Redemption 2" title="Red Dead Redemption 2" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/4A%20Engine%20·%20Valve%20Source-(4)-F74843?style=for-the-badge&logo=Valve&logoColor=white&color=0891b2&labelColor=F74843" alt="4A Engine · Valve Source" />
    </td>
    <td width="50%" valign="top">
      <sub>4A <code>.vfx/.vfs</code> · <code>.lng</code> · Valve Source</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/MetroLastLightRedux.png" width="60" height="60" alt="Metro: Last Light Redux" title="Metro: Last Light Redux" />
      <img src="Img/MetroExodus.png" width="60" height="60" alt="Metro Exodus" title="Metro Exodus" />
      <img src="Img/Left4Dead2.png" width="60" height="60" alt="Left 4 Dead 2" title="Left 4 Dead 2" />
      <img src="Img/CSGO.png" width="60" height="60" alt="Counter-Strike: Global Offensive" title="Counter-Strike: Global Offensive" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Other%20Engines-(24)-FFFFFF?style=for-the-badge&logo=Unity&logoColor=black&color=0891b2&labelColor=FFFFFF" alt="Other engines (proprietary / Unity)" />
    </td>
    <td width="50%" valign="top">
      <sub>Larian Divinity · BlackSpace (PAZ/paloc) · id Tech · Decima · Unity CSV · …</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="Img/Baldur'sGate3.png" width="60" height="60" alt="Baldur's Gate 3" title="Baldur's Gate 3" />
      <img src="Img/CrimsonDesert.png" width="60" height="60" alt="Crimson Desert" title="Crimson Desert" />
      <img src="Img/WhereWindsMeet.png" width="60" height="60" alt="Where Winds Meet" title="Where Winds Meet" />
      <img src="Img/TheNextStopJianghuII.png" width="60" height="60" alt="The Next Stop: Jianghu II" title="The Next Stop: Jianghu II" />
      <img src="Img/AgeOfWushu.png" width="60" height="60" alt="Age of Wushu" title="Age of Wushu" />
      <img src="Img/7DaysToDie.png" width="60" height="60" alt="7 Days to Die" title="7 Days to Die" />
      <img src="Img/GodOfWar.png" width="60" height="60" alt="God of War" title="God of War" />
      <img src="Img/HorizonZeroDawn.png" width="60" height="60" alt="Horizon Zero Dawn" title="Horizon Zero Dawn" />
      <img src="Img/SpiderManMilesMorales.png" width="60" height="60" alt="Marvel's Spider-Man: Miles Morales" title="Marvel's Spider-Man: Miles Morales" />
      <img src="Img/DoomEternal.png" width="60" height="60" alt="DOOM Eternal" title="DOOM Eternal" />
      <img src="Img/RiseOfTheTombRaider.png" width="60" height="60" alt="Rise of the Tomb Raider" title="Rise of the Tomb Raider" />
      <img src="Img/Mafia.png" width="60" height="60" alt="Mafia" title="Mafia" />
      <img src="Img/MafiaII.png" width="60" height="60" alt="Mafia II" title="Mafia II" />
      <img src="Img/MafiaIII.png" width="60" height="60" alt="Mafia III" title="Mafia III" />
      <img src="Img/Darksiders.png" width="60" height="60" alt="Darksiders" title="Darksiders" />
      <img src="Img/DarksidersII.png" width="60" height="60" alt="Darksiders II" title="Darksiders II" />
      <img src="Img/Payday2.png" width="60" height="60" alt="PAYDAY 2" title="PAYDAY 2" />
      <img src="Img/ShadowWarrior2.png" width="60" height="60" alt="Shadow Warrior 2" title="Shadow Warrior 2" />
      <img src="Img/WorldWarZ.png" width="60" height="60" alt="World War Z" title="World War Z" />
      <img src="Img/GrimDawn.png" width="60" height="60" alt="Grim Dawn" title="Grim Dawn" />
      <img src="Img/TorchlightI.png" width="60" height="60" alt="Torchlight" title="Torchlight" />
      <img src="Img/TorchlightII.png" width="60" height="60" alt="Torchlight II" title="Torchlight II" />
      <img src="Img/TorchlightIII.png" width="60" height="60" alt="Torchlight III" title="Torchlight III" />
      <img src="Img/CivilizationVI.png" width="60" height="60" alt="Sid Meier's Civilization VI" title="Sid Meier's Civilization VI" />
    </td>
  </tr>
</table>

---

## 🖧 Dedicated Servers

Install, configure, schedule, back up and moderate from the desktop app, the web panel or Discord — **22 titles** supported by the MultiTools server manager.

<p>
<img src="https://img.shields.io/badge/Palworld-0891b2?style=flat-square" alt="Palworld" />
<img src="https://img.shields.io/badge/7%20Days%20to%20Die-0891b2?style=flat-square" alt="7 Days to Die" />
<img src="https://img.shields.io/badge/ARK%3A%20Survival%20Evolved-0891b2?style=flat-square" alt="ARK: Survival Evolved" />
<img src="https://img.shields.io/badge/ARK%3A%20Survival%20Ascended-0891b2?style=flat-square" alt="ARK: Survival Ascended" />
<img src="https://img.shields.io/badge/Conan%20Exiles-0891b2?style=flat-square" alt="Conan Exiles" />
<img src="https://img.shields.io/badge/Rust-0891b2?style=flat-square" alt="Rust" />
<img src="https://img.shields.io/badge/Arma%203-0891b2?style=flat-square" alt="Arma 3" />
<img src="https://img.shields.io/badge/SCUM-0891b2?style=flat-square" alt="SCUM" />
<img src="https://img.shields.io/badge/DayZ-0891b2?style=flat-square" alt="DayZ" />
<img src="https://img.shields.io/badge/Valheim-0891b2?style=flat-square" alt="Valheim" />
<img src="https://img.shields.io/badge/Project%20Zomboid-0891b2?style=flat-square" alt="Project Zomboid" />
<img src="https://img.shields.io/badge/The%20Forest-0891b2?style=flat-square" alt="The Forest" />
<img src="https://img.shields.io/badge/Sons%20of%20the%20Forest-0891b2?style=flat-square" alt="Sons of the Forest" />
<img src="https://img.shields.io/badge/The%20Isle-0891b2?style=flat-square" alt="The Isle" />
<img src="https://img.shields.io/badge/Don%27t%20Starve%20Together-0891b2?style=flat-square" alt="Don't Starve Together" />
<img src="https://img.shields.io/badge/Counter--Strike%202-0891b2?style=flat-square" alt="Counter-Strike 2" />
<img src="https://img.shields.io/badge/Left%204%20Dead-0891b2?style=flat-square" alt="Left 4 Dead" />
<img src="https://img.shields.io/badge/Left%204%20Dead%202-0891b2?style=flat-square" alt="Left 4 Dead 2" />
<img src="https://img.shields.io/badge/Killing%20Floor-0891b2?style=flat-square" alt="Killing Floor" />
<img src="https://img.shields.io/badge/Killing%20Floor%202-0891b2?style=flat-square" alt="Killing Floor 2" />
<img src="https://img.shields.io/badge/Just%20Cause%202-0891b2?style=flat-square" alt="Just Cause 2" />
<img src="https://img.shields.io/badge/Just%20Cause%203-0891b2?style=flat-square" alt="Just Cause 3" />
</p>

<sub>SteamKit2 install &amp; update (no steamcmd) · scheduled restarts · auto-restart on crash / idle · backups &amp; restore · RCON players, kick / ban / whitelist · mods · live player maps (Palworld, 7 Days to Die)</sub>

---

## 🧰 Tech Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
      <img src="https://img.shields.io/badge/QML-41CD52?style=flat-square&logo=qt&logoColor=white" alt="QML" />
      <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
      <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
      <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" alt="PowerShell" />
      <img src="https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white" alt="Lua" />
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
      <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS" />
    </td>
  </tr>
  <tr>
    <td><b>Frameworks &amp; Runtime</b></td>
    <td>
      <img src="https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10" />
      <img src="https://img.shields.io/badge/Avalonia%20UI%2012-8B44AC?style=flat-square" alt="Avalonia UI 12" />
      <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
      <img src="https://img.shields.io/badge/CommunityToolkit.Mvvm-68217A?style=flat-square" alt="CommunityToolkit.Mvvm" />
      <img src="https://img.shields.io/badge/Preact-673AB8?style=flat-square&logo=preact&logoColor=white" alt="Preact" />
      <img src="https://img.shields.io/badge/Quickshell-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Quickshell" />
      <img src="https://img.shields.io/badge/Discord.Net-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord.Net" />
      <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
      <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly" />
      <img src="https://img.shields.io/badge/WebView2-0078D4?style=flat-square" alt="WebView2" />
      <img src="https://img.shields.io/badge/FiveM-F40552?style=flat-square" alt="FiveM" />
    </td>
  </tr>
  <tr>
    <td><b>Data &amp; Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/PocketBase-B8DBE4?style=flat-square&logo=pocketbase&logoColor=black" alt="PocketBase" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/REST%20%2F%20SSE-555555?style=flat-square" alt="REST / SSE" />
      <img src="https://img.shields.io/badge/SteamKit2-171A21?style=flat-square&logo=steam&logoColor=white" alt="SteamKit2" />
    </td>
  </tr>
  <tr>
    <td><b>Infrastructure &amp; DevOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
      <img src="https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white" alt="Caddy" />
      <img src="https://img.shields.io/badge/Cloudflare%20Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Tunnel" />
      <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
      <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/systemd-30D475?style=flat-square&logo=linux&logoColor=black" alt="systemd" />
      <img src="https://img.shields.io/badge/Fail2Ban-CC0000?style=flat-square" alt="Fail2Ban" />
      <img src="https://img.shields.io/badge/Uptime%20Kuma-5CDD8B?style=flat-square&logo=uptimekuma&logoColor=black" alt="Uptime Kuma" />
      <img src="https://img.shields.io/badge/WSL2-FCC624?style=flat-square&logo=linux&logoColor=black" alt="WSL2" />
    </td>
  </tr>
  <tr>
    <td><b>AI / LLM</b></td>
    <td>
      <img src="https://img.shields.io/badge/Claude%20%26%20Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude and Claude Code" />
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
      <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square" alt="OpenAI API" />
      <img src="https://img.shields.io/badge/DeepL-0F2B46?style=flat-square&logo=deepl&logoColor=white" alt="DeepL" />
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
      <img src="https://img.shields.io/badge/LM%20Studio-4B32C3?style=flat-square" alt="LM Studio" />
      <img src="https://img.shields.io/badge/Open%20WebUI-000000?style=flat-square" alt="Open WebUI" />
      <img src="https://img.shields.io/badge/GGUF%20%2F%20ONNX-555555?style=flat-square" alt="GGUF / ONNX" />
    </td>
  </tr>
  <tr>
    <td><b>OS &amp; Desktop</b></td>
    <td>
      <img src="https://img.shields.io/badge/CachyOS%20%2F%20Arch%20Linux-00AA88?style=flat-square&logo=archlinux&logoColor=white" alt="CachyOS / Arch Linux" />
      <img src="https://img.shields.io/badge/niri%20(Wayland)-D55C44?style=flat-square" alt="niri (Wayland)" />
      <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square" alt="Windows" />
      <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
      <img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" alt="Debian" />
    </td>
  </tr>
  <tr>
    <td><b>Tools</b></td>
    <td>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square" alt="Visual Studio" />
      <img src="https://img.shields.io/badge/JetBrains%20Rider-000000?style=flat-square&logo=rider&logoColor=white" alt="JetBrains Rider" />
      <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square" alt="VS Code" />
      <img src="https://img.shields.io/badge/kitty%20%2B%20fish-555555?style=flat-square" alt="kitty + fish" />
      <img src="https://img.shields.io/badge/Photoshop-31A8FF?style=flat-square" alt="Photoshop" />
      <img src="https://img.shields.io/badge/Illustrator-FF9A00?style=flat-square" alt="Illustrator" />
      <img src="https://img.shields.io/badge/Premiere%20Pro-9999FF?style=flat-square" alt="Premiere Pro" />
      <img src="https://img.shields.io/badge/Microsoft%20365-D83B01?style=flat-square" alt="Microsoft 365" />
    </td>
  </tr>
</table>

---

## 📊 GitHub Statistics

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=hoangducdt&theme=radical" width="32%" alt="Stats" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=hoangducdt&theme=radical" width="32%" alt="Repos per language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=hoangducdt&theme=radical" width="32%" alt="Most commit language" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hoangducdt&theme=radical" width="100%" alt="Contribution details" />

</div>

---

## 📬 Contact

Open to collaboration in **game localization**, **desktop &amp; Linux software**, **self-hosting** and **electronics test tooling**.

<p>
  <a href="https://github.com/hoangducdt" target="_blank" rel="noreferrer"><img src="Img/github-logo.png" width="36" height="36" alt="GitHub" title="GitHub" /></a>
  <a href="https://www.facebook.com/hoangduc.dtdl" target="_blank" rel="noreferrer"><img src="Img/facebook-logo.png" width="36" height="36" alt="Facebook" title="Facebook" /></a>
  <a href="https://www.youtube.com/@hoangduc-dt" target="_blank" rel="noreferrer"><img src="Img/youtube-logo.png" width="36" height="36" alt="YouTube" title="YouTube" /></a>
  <a href="https://discord.com/users/hoangducdt" target="_blank" rel="noreferrer"><img src="Img/discord-logo.png" width="36" height="36" alt="Discord" title="Discord" /></a>
  <a href="mailto:hoangduc.dt@hotmail.com" target="_blank" rel="noreferrer"><img src="Img/outlook-logo.png" width="36" height="36" alt="Email" title="Email" /></a>
</p>

---

## ☕ Support

If my translations or tools help you, consider supporting further work:

<table>
  <tr>
    <th align="center">Bank transfer (VietQR)</th>
    <th align="center">MoMo</th>
    <th align="center">Buy Me a Coffee</th>
  </tr>
  <tr>
    <td align="center"><img src="Img/viet-qr.png" width="200" alt="VietQR" /></td>
    <td align="center"><img src="Img/momo-qr.png" width="200" alt="MoMo" /></td>
    <td align="center"><a href="https://www.buymeacoffee.com/hoangducdt" target="_blank" rel="noreferrer"><img src="Img/buy-me-a-coffee.png" width="200" alt="Buy Me a Coffee" /></a></td>
  </tr>
</table>
