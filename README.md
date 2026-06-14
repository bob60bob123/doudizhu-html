# 🎴 Dou Dizhu (斗地主) — Fight the Landlord

> A luxurious, single-file HTML card game evoking the atmosphere of 1920s Shanghai casino parlors.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![No Dependencies](https://img.shields.io/badge/dependencies-none-success)](#)
[![GitHub Pages](https://img.shields.io/badge/play-online-brightgreen)](#-play-online)

**Languages:** [English](./README.md) · [简体中文](./README.zh-CN.md)

---

## 📖 About

**Dou Dizhu** (斗地主, literally "Fight the Landlord") is one of the most popular card games in China. This is a fully-featured, single-file HTML implementation with an **Art Deco Shanghai casino** aesthetic — gold, crimson, jade — packed with strategic AI opponents, sound effects, and Chinese voice announcements.

No build tools. No frameworks. Just open the HTML and play.

## ✨ Features

- 🎨 **Art Deco Shanghai Casino Theme** — Crimson, antique gold, and jade green palette
- 🃏 **Complete Game Logic** — Bidding, playing, scoring, all standard card combinations
- 🤖 **Strategic AI Opponents** — Card counting, team cooperation between farmers, smart bomb timing
- 🔊 **Audio Experience** — Procedural sound effects (Web Audio API) + Chinese voice announcements (SpeechSynthesis)
- 🎯 **Full Card Type Support** — Singles, Pairs, Triples, Straights, Pair Straights, Planes, Bombs, Rockets
- 💰 **Betting & Scoring** — Bid-based multipliers, bombs/rockets double the pot
- 📱 **Responsive Design** — Desktop-first with tablet/mobile support
- 🚀 **Zero Dependencies** — Pure HTML/CSS/JavaScript in a single file

## 🎮 Play Online

If you've deployed this via GitHub Pages (see [deployment](#-deployment) below), play it at:

```
https://<your-username>.github.io/<repo-name>/doudizhu-game.html
```

Or simply download `doudizhu-game.html` and open it in any modern browser.

## 🚀 Quick Start

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# Open doudizhu-game.html in your browser
```

That's it. No `npm install`, no build step.

## 🎯 How to Play

### Objective

Be the first to play all your cards. The **landlord** plays alone against two **farmers** who cooperate.

### Game Flow

1. **Deal** — Each player receives 17 cards; 3 extra cards are reserved for the landlord
2. **Bidding** — Players bid 1, 2, or 3 points (or pass). Highest bidder becomes the landlord and gets the 3 extra cards
3. **Play** — Landlord plays first; players take turns playing combinations that beat the previous play (or passing)
4. **Win** — Whoever empties their hand first wins. Landlord wins alone vs. both farmers winning together

### Card Combinations

| Type                      | Description                     | Example             |
| ------------------------- | ------------------------------- | ------------------- |
| **Single** (单)            | One card                        | `7`                 |
| **Pair** (对)              | Two of the same rank            | `8 8`               |
| **Triple** (三)            | Three of the same rank          | `9 9 9`             |
| **Triple + Single** (三带一) | Triple + any single             | `9 9 9 + 3`         |
| **Triple + Pair** (三带二)   | Triple + any pair               | `9 9 9 + 4 4`       |
| **Straight** (顺子)         | 5+ consecutive singles (3 to A) | `3 4 5 6 7`         |
| **Pair Straight** (连对)    | 3+ consecutive pairs            | `3 3 4 4 5 5`       |
| **Plane** (飞机)            | 2+ consecutive triples          | `7 7 7 8 8 8`       |
| **Plane + Wings** (飞机带翅膀) | Plane + singles/pairs attached  | `7 7 7 8 8 8 + 3 4` |
| **Bomb** (炸弹)             | Four of the same rank           | `K K K K`           |
| **Rocket** (王炸)           | Both jokers                     | `小王 大王`             |

**Rocket beats everything. Bombs beat everything except a Rocket or a higher Bomb.**

## 🏗️ Architecture

Everything lives in a single HTML file with three layers:

| Lines     | Layer          | Purpose                                    |
| --------- | -------------- | ------------------------------------------ |
| ~10–850   | **CSS**        | Art deco styling, card designs, animations |
| ~850–960  | **HTML**       | Game UI markup, action buttons             |
| ~960–2700 | **JavaScript** | Game classes, logic, AI                    |

### Core Classes

- **`Card`** — Suit, rank, value, ID, DOM element creation
- **`Player`** — Hand of cards, role (`landlord`/`farmer`), card removal
- **`Game`** — State machine, turn management, deck, AI, sound, card counting

### Game State Machine

```
IDLE → DEALING → BIDDING → PLAYING → ROUND_END
```

### AI Strategy Highlights

- **Card counting** — Tracks which values have been played to estimate opponents' hands
- **Smart first play** — Leads with low pairs/singles, saves strong cards
- **Beat detection** — Enumerates all valid plays that beat the last play
- **Strategic scoring** — Weighs hand strength, dead cards, bet size, game phase
- **Bomb/Rocket timing** — Holds bombs until they matter most
- **Team cooperation** — Farmers pass to save their teammate's bombs

See [`CLAUDE.md`](./CLAUDE.md) and [`SPEC.md`](./SPEC.md) for full technical details.

## 🌐 Deployment

This repo includes a GitHub Actions workflow that automatically deploys to **GitHub Pages** on every push to `main`.

### Enable GitHub Pages

1. Push your code to GitHub
2. Go to **Settings** → **Pages**
3. Under "Build and deployment", set **Source** to **GitHub Actions**
4. Push to `main` — the workflow at [`.github/workflows/deploy-pages.yml`](./.github/workflows/deploy-pages.yml) does the rest

Your game will be live at `https://<your-username>.github.io/<repo-name>/doudizhu-game.html`.

## 🌍 Browser Support

Works in any modern browser supporting:

- ES6+ JavaScript
- CSS Grid / Flexbox / Custom Properties
- Web Audio API (for sound effects)
- SpeechSynthesis API (for Chinese voice — optional, gracefully degrades)

**Tested on:** Chrome, Edge, Firefox, Safari (desktop & mobile).

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a PR.

A few quick rules:

- Keep it a **single HTML file** — no build step, no dependencies
- Match the existing **art deco style**
- Test all card type combinations after logic changes

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](./LICENSE) for details.

## 🙏 Acknowledgments

- Inspired by classic 1920s Shanghai art deco design
- Fonts: [Cinzel Decorative](https://fonts.google.com/specimen/Cinzel+Decorative), [Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC), [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [Libre Baskerville](https://fonts.google.com/specimen/Libre+Baskerville) — via Google Fonts
- Card game rules per standard 斗地主 conventions

---

<p align="center">
  <i>Made with ♠ ♥ ♦ ♣ — May your bombs always land at the right moment.</i>
</p>
