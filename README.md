<h1 align="center">n0way Plugins — Unified FFXIV Dalamud Repository</h1>

<p align="center">
  <strong>One single custom repository URL for all n0way02 Final Fantasy XIV (Dalamud API 15) plugins.</strong><br/>
  Auto-synced hourly via GitHub Actions with live download tracking and instant updates.
</p>

<p align="center">
  <a href="https://n0wayplugins.discloud.app"><img src="https://img.shields.io/badge/Website-n0way_Plugins_Hub-6410C9?style=for-the-badge" alt="n0way Plugins Hub" /></a>
  <img src="https://img.shields.io/badge/Dalamud-API_15-FFE600?style=for-the-badge" alt="API 15" />
  <a href="https://discord.gg/GPPtXCNzDT"><img src="https://img.shields.io/badge/Discord-Frenzy_Plugins-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://ko-fi.com/n0way02"><img src="https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi" /></a>
  <a href="https://www.patreon.com/cw/n0way02"><img src="https://img.shields.io/badge/Support-Patreon-FF424D?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon" /></a>
</p>

---

## Quick Installation

1. In-game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste:
   ```
   https://n0wayplugins.discloud.app/repo.json
   ```
   *(Direct GitHub fallback: `https://raw.githubusercontent.com/n0way02/DalamudPlugins/main/pluginmaster.json`)*
3. Click **`+`** and **Save**.
4. Open `/xlplugins` and install any plugin below!

---

## Included Plugins

| Icon | Plugin | Description | Command | Repository |
| :---: | --- | --- | --- | :---: |
| <img src="https://raw.githubusercontent.com/n0way02/FateFrenzy/main/FateFrenzy/Images/Icon.png" width="44" /> | **FateFrenzy** | Automated FATE farming, Bicolor Gemstone vouchers, mount exchange & live web GPS telemetry. | `/ff` | [GitHub ↗](https://github.com/n0way02/FateFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/PetFrenzy/main/images/icon.png" width="44" /> | **PetFrenzy** | Animated Eorzea Tamagotchi with turn-based Job PvP, 52 achievements (all 7 Ultimates!), Cloud Save & 8-player Mini-Bosses. | `/pet` | [GitHub ↗](https://github.com/n0way02/PetFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/FrenzyTweaks/main/images/icon.png" width="44" /> | **FrenzyTweaks** | All-in-one QoL & performance suite: RAM/VRAM Ultra-Potato Optimizer (PS1 textures + tiny background window), Allied Societies & Keybound Brawler. | `/ftweaks` | [GitHub ↗](https://github.com/n0way02/FrenzyTweaks) |
| <img src="https://raw.githubusercontent.com/n0way02/HousingFrenzy/main/images/icon.png" width="44" /> | **HousingFrenzy** | MakePlace `.list.txt`/`.json` shopping list, ownership scan, NPC vs. Universalis DC-wide comparison & Auto-Buyer. | `/hf` | [GitHub ↗](https://github.com/n0way02/HousingFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/TexFrenzy/main/images/icon.png" width="44" /> | **TexFrenzy** | In-game Photoshop-style Texture Studio & Mod Merger — combine tattoos, Au Ra scales & body mods with live Penumbra preview. | `/texfrenzy` | [GitHub ↗](https://github.com/n0way02/TexFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/SubFrenzy/main/images/icon.png" width="44" /> | **SubFrenzy** | Automatic Submarine Gil & Salvaged accessories tracker by day, month, year & character with AutoRetainer Multi-Mode support. | `/sf` | [GitHub ↗](https://github.com/n0way02/SubFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/FriendListFrenzy/main/images/icon.png" width="44" /> | **FriendList Frenzy** | Enhanced Friend List with native in-game Friend Groups bulk sync, nicknames, notes, Last Seen & safe Bulk Removal. | `/flf` | [GitHub ↗](https://github.com/n0way02/FriendListFrenzy) |
| <img src="https://raw.githubusercontent.com/n0way02/DigitasAutomatizados/main/images/icon.png" width="44" /> | **Digitas Automatizados** | Smart auto-typer and Auto-Loop MGP farmer for the Gold Saucer Keybound Brawler minigame. | `/kbtyper` | [GitHub ↗](https://github.com/n0way02/DigitasAutomatizados) |

---

## How Sync Works

`pluginmaster.json` is automatically aggregated every hour from each plugin's manifest defined in [`sources.json`](sources.json) via GitHub Actions ([`sync-plugins.yml`](.github/workflows/sync-plugins.yml)).

---

## Support

Visit **[n0way Plugins Hub](https://n0wayplugins.discloud.app)**, join our **[Frenzy Plugins Discord](https://discord.gg/GPPtXCNzDT)**, or support ongoing development on **[Ko-fi](https://ko-fi.com/n0way02)** or **[Patreon](https://www.patreon.com/cw/n0way02)**!
