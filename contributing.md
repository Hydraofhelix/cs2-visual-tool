
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2d1b00,50:ffb703,100:080500&height=200&section=header&text=CS2%20Skinchanger&fontSize=70&fontColor=ffffff&fontAlignY=35&desc=Cosmetic%20%E2%80%A2%20Free&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=FFB703&center=true&vCenter=true&width=620&lines=Every+knife+%2B+skin+%E2%80%94+client-side;No+card%2C+no+sub%2C+no+inventory+edits;Works+with+Steam+%E2%80%A2+Undetectable;Instant+weapon+swaps+in+match" alt="Typing SVG" />

<br/><br/>

![Status](https://img.shields.io/badge/STATUS-ONLINE-ffb703?style=for-the-badge&labelColor=080500)
![Version](https://img.shields.io/badge/VERSION-2.7.0-2d1b00?style=for-the-badge&labelColor=080500)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS%20STEAM-080500?style=for-the-badge&labelColor=2d1b00)

<br/>

<a href="https://y.gy/8ime">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20DOWNLOAD%20NOW-ffb703?style=for-the-badge&logo=icloud&logoColor=080500&labelColor=2d1b00" height="45" alt="Download Now"/>
</a>
&nbsp;&nbsp;
<a href="https://y.gy/8ime">
  <img src="https://img.shields.io/badge/%E2%9A%A1%20MIRROR%20LINK-080500?style=for-the-badge&logo=github&logoColor=ffb703&labelColor=ffb703" height="45" alt="Mirror Link"/>
</a>

</div>

---

## ✨ What is this?

**CS2 Cosmetic Skinchanger** is a lightweight overlay that lets you **equip any skin client-side** in Counter-Strike 2 — **no card, no subscription, no inventory edits**.

It injects a menu with a searchable skin catalog and hooks the game's weapon renderer client-side. Only you see the skins — nothing is sent to Valve's servers, nothing is written to your inventory.

> 🟡 **Live status:** working as of December 2026 — tested on 40+ accounts.

<img width="1280" height="720" alt="maxresdefault - 2026-12-30T015718 107" src="https://github.com/user-attachments/assets/fe0dbf4f-3577-42fd-a1e2-94be6f3360bd" />

---

## 🚀 Features

| | |
|---|---|
| 🔪 **All Knives** | Karambit, Butterfly, M9, Talon and more |
| 🎨 **All Skins** | Every weapon finish, case by case |
| 🌈 **Sticker Combos** | Full sticker placement and scrapes |
| 🧤 **Gloves** | Every glove model and wear |
| 💾 **Configs** | Save and load per-weapon loadouts |
| 🖥️ **Steam Build** | Works with the official Steam client |
| ⚡ **Instant Swap** | Change skins mid-match, no restart |
| 🛡️ **Undetectable** | Client-side render only, no telemetry |

---

## 📥 Download

<div align="center">

<a href="https://y.gy/8ime">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20DOWNLOAD%20%7C%20v2.7.0-ffb703?style=for-the-badge&logo=windows&logoColor=080500&labelColor=2d1b00" height="50" alt="Download v2.7.0"/>
</a>
&nbsp;&nbsp;
<a href="https://y.gy/8ime">
  <img src="https://img.shields.io/badge/%E2%9A%A1%20MIRROR%20%7C%20FAST-080500?style=for-the-badge&logo=cloudflare&logoColor=ffb703&labelColor=ffb703" height="50" alt="Mirror Fast"/>
</a>

<br/><br/>

![Size](https://img.shields.io/badge/SIZE-16.3%20MB-2d1b00?style=flat-square&labelColor=080500)
![Checksum](https://img.shields.io/badge/SHA256-verified-ffb703?style=flat-square&labelColor=080500)
![Downloads](https://img.shields.io/badge/DOWNLOADS-97.4k-080500?style=flat-square&labelColor=ffb703)

</div>

---

## ⚙️ Quick Start

```bash
# 1. Download the archive from the button above
# 2. Extract to any folder
unzip cs2-skinchanger.zip

# 3. Launch CS2 from Steam
# 4. Run the injector as administrator
./injector.exe --attach cs2.exe

# 5. The skin menu appears in-game (Insert key)
```

**Windows:** right-click `injector.exe` → *Run as administrator* → launch CS2 → press `Insert` to open the menu.

---

## 🔧 How it works

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   CS2 Client    │ ───▶ │  Memory Scanner  │ ───▶ │  Skin Hook      │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────┐
                                              │  Render override    │
                                              │  skin: selected     │
                                              │  inventory: intact  │
                                              └─────────────────────┘
```

The injector attaches to the CS2 process, scans for known memory signatures, and hooks the weapon render path to substitute the selected skin model and finish. Changes are visual only — the inventory and server state are untouched.

---

## ❓ FAQ

**Will I get banned?**
The mod is client-side render only and does not touch network traffic or inventory. No guarantees — use an alt account.

**Does it work on the latest patch?**
Yes — v2.7.0 targets the current build. The auto-updater re-applies after game updates.

**Can I change skins mid-match?**
Yes. The overlay stays on top and swaps apply instantly.

**Do the skins show to other players?**
No. Everything is rendered on your client only.

**Why is it free?**
Community project. Optional donations keep the mirrors alive.

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| Menu not appearing | Run the injector as administrator |
| Game crashes on launch | Disable other overlays, re-inject |
| Skins not showing | Re-open the menu, re-select the skin |
| Mirror is down | Use the second download button |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080500,50:ffb703,100:2d1b00&height=150&section=footer&text=Look%20Sharp%2C%20Play%20Sharp&fontSize=36&fontColor=ffffff&animation=fadeIn" width="100%"/>

**Built and maintained by our team** 🛠️

**⭐ Star this repo if it worked for you ⭐**

</div>
