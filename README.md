# ⚔ Shadow Clash — Mobile Fighting Game

> A complete 2D fighting game built for **Android browsers** using pure HTML5 Canvas and Vanilla JavaScript. Zero dependencies. One file. Full game.

![Shadow Clash Banner](https://img.shields.io/badge/Shadow%20Clash-v2.1-gold?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2Y1YzgzMiIgZD0iTTEyIDJMMiA3bDEwIDUgMTAtNS0xMC01ek0yIDE3bDEwIDUgMTAtNS0xMC01LTEwIDV6TTIgMTJsMTAgNSAxMC01LTEwLTUtMTAgNXoiLz48L3N2Zz4=)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Android](https://img.shields.io/badge/Platform-Android%20Browser-green)](https://www.android.com/)
[![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)](package.json)

---

## 🎮 Features

### Core Combat
- **6 unique fighters** — Shadow, Lynx, Hermit, Titan, Viper, Shogun
- **Fully animated characters** drawn with HTML5 Canvas API (no sprites)
- **11+ weapons** — Sword, Katana, Axe, Scythe, Staff, Claws, Spear, and more
- **Smooth analog joystick** — circle joystick with acceleration smoothing
- **5 attack types** — Punch, Kick, Weapon Strike, Special Move, Block
- **Combo system** — chain attacks for bonus damage multipliers
- **Projectile system** — ranged attacks, magic orbs, thrown weapons
- **Particle effects** — blood, sparks, explosions, trails

### Game Modes
| Mode | Description |
|------|-------------|
| ⚔ Story Mode | 6-boss story arc with pre-battle lore dialogues |
| 🥋 Training Room | 4 training drills: Dummy, Combo, Block, Special |
| 💀 Survival | Endless waves with increasing difficulty |
| 🏆 Tournament | Random opponent bracket mode |

### Story & Lore
- **Full dialogue system** with typewriter animation
- **7 story scripts** — pre/post battle conversations
- **Character-specific dialogue** — each boss has unique voice
- **Ending sequence** after defeating Shogun

### Progression
- **XP & leveling system** (10+ levels with upgrades)
- **Choose-your-upgrade** screen on level-up
- **15 achievements** — combos, perfect rounds, clutch wins, etc.
- **Armory shop** — buy and equip weapons, armor, magic, ranged items
- **Save system** — `localStorage` persistence across sessions

### Training Room
- 🥊 **Dummy Training** — immortal dummy, practice combos freely
- ⚡ **Combo Challenge** — earn bonus XP for 5+ hit combos  
- 🛡 **Block Drill** — successfully block 10 consecutive attacks
- ✦ **Special Practice** — unlimited energy, master your specials

---

## 📱 Controls (Android Touch)

| Input | Action |
|-------|--------|
| Left Joystick | Move left / right |
| Joystick UP swipe | Jump |
| ↑ Button | Jump |
| **HIT** button | Punch attack |
| **KICK** button | Kick attack |
| ⚔ Button | Weapon strike (long range) |
| ✦ SPEC button | Special move (costs energy) |
| 🛡 BLOCK button | Block (hold) |
| ⏸ Pause | Top-right corner |

## ⌨️ Keyboard (Desktop)

| Key | Action |
|-----|--------|
| `A` / `←` | Move left |
| `D` / `→` | Move right |
| `W` / `↑` | Jump |
| `J` | Punch |
| `K` | Kick |
| `L` | Weapon |
| `F` / `Space` | Special |
| `V` | Block |
| `Escape` | Pause |

---

## 🚀 Deployment

### Option 1: GitHub Pages (Recommended)

```bash
# 1. Fork or create a new repo
git init shadow-clash
cd shadow-clash

# 2. Copy shadow_clash.html → index.html
cp shadow_clash.html index.html

# 3. Commit and push
git add .
git commit -m "feat: initial Shadow Clash release v2.1"
git push origin main

# 4. Enable GitHub Pages
# Settings → Pages → Deploy from branch: main → / (root)
# Your game will be live at:
# https://yourusername.github.io/shadow-clash/
```

### Option 2: Local Development

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# Then open: http://localhost:8080/index.html
```

### Option 3: Direct File
Just open `index.html` in any modern browser — no server required.

---

## 📁 Repository Structure

```
shadow-clash/
├── index.html         ← Main game file (rename shadow_clash.html)
├── README.md          ← This file
├── LICENSE            ← MIT License
└── .gitignore         ← Standard web gitignore
```

### `.gitignore`
```gitignore
.DS_Store
Thumbs.db
node_modules/
*.log
.env
.vscode/
```

### `LICENSE`
```
MIT License

Copyright (c) 2026 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

---

## 🏗️ Architecture

```
Shadow Clash Engine
├── Constants (CFG)              Physics config, canvas size
├── Data Layer
│   ├── CHARS[]                  6 character definitions  
│   ├── WEPS[], ARMR[], MGIC[]   Equipment data (11+ weapons)
│   ├── BOSSES[]                 Boss node tree + lore pointers
│   └── LORE_SCRIPTS[]           7 dialogue scripts
├── Save System (SD)             localStorage persistence
├── Audio Engine (SFX)           Web Audio API, 15+ sound effects
├── Rendering
│   ├── drawChar()               Full humanoid character renderer
│   ├── drawBG()                 6 animated arena backgrounds
│   ├── Particles (PA[])         Blood, sparks, explosions
│   ├── Projectiles (PJ[])       Magic orbs, thrown blades
│   └── DamageNumbers (DN[])     Floating combat feedback
├── Input
│   ├── JOY                      Analog circle joystick
│   ├── Button bindings          Touch + mouse + keyboard
│   └── Keyboard fallback        Full keyboard support
├── Fighter class                Physics, AI, combat, animation
├── BattleManager (BM)           Game loop, round management
├── Systems
│   ├── XP / Leveling
│   ├── Achievements (ACH)
│   └── Lore / Dialogue (LORE)
└── Game Controller (G)          Screen routing, UI, shop
```

---

## 🎨 Characters

| Character | Role | Weapon | Special |
|-----------|------|--------|---------|
| Shadow | Balanced | Sword | Void Slash |
| Lynx | Speed | Claws | Claw Storm |
| Hermit | Magic | Staff | Thunder Wave |
| Titan | Tank | Axe | Carnage |
| Viper | Assassin | Sai | Venom Strike |
| Shogun | Warrior | Katana | Dragon Fury |

---

## 🛡 Equipment Tiers

### Weapons (11 total)
`Iron Fists` → `Shadow Knife` → `Blood Sword` → `Soul Katana` → `Demon Axe` → `Reaper Scythe`

### Armor (6 total)
`Shadow Rags` → `Leather Guard` → `Chain Mail` → `Shadow Plate` → `Void Armor` → `Dragon Scale`

### Magic (7 types)
`Fireball` · `Lightning` · `Shadow Orb` · `Frost Shard` · `Void Blast` · `Blood Nova`

---

## 🔧 Customization

### Change difficulty
In Settings → Difficulty: `EASY` / `NORMAL` / `HARD` / `HELL`

### Add a new weapon (code)
```javascript
// In WEPS array:
{id:'myweapon', n:'My Weapon', ico:'🗡', dmg:12, spd:0.95,
 price:1000, tier:3, d:'Description', st:'DMG+12'}

// In dWep() function, add a case:
case 'myweapon':
  // draw with ctx...
  break;
```

### Change boss difficulty multiplier
```javascript
// In BOSSES array, adjust df:
{id:5, n:'Shogun', lv:14, df: 2.5, ...}  // harder
```

---

## 📊 Technical Notes

- **Canvas size**: 380×210 logical pixels, scales to fill screen
- **Target FPS**: 60 (requestAnimationFrame)
- **Physics**: Custom gravity/knockback, floor collision, smooth interpolation
- **AI**: Phase-based (approach/attack/retreat/jump-attack), scales with difficulty
- **Save key**: `shadowclash_v4` in localStorage
- **Audio**: Web Audio API, procedurally generated sounds (no audio files needed)
- **Viewport**: `viewport-fit=cover` for notch/safe-area support
- **Touch**: `passive:false` listeners on game canvas, `pan-y` allowed in menus

---

## 🤝 Contributing

```bash
git fork https://github.com/yourusername/shadow-clash
git checkout -b feature/new-character
# Make changes to index.html
git commit -m "feat: add new character Reaper"
git push origin feature/new-character
# Open Pull Request
```

---

## 📜 License

MIT — use freely, modify freely, ship freely.

---

*Built with ❤️ for Android browsers. No frameworks. No build tools. Just code.*
