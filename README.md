# 🎲 Family Board Game Ledger

A lightweight, offline-ready web app for tracking family board game scores, stats, and match history—built into a **single HTML file** with zero dependencies.

All data is saved privately in your browser (`localStorage`) and can be exported or imported anytime as JSON or CSV.

## ✨ Features

- **Zero Setup:** Just open the `.html` file in any browser on PC or mobile (works completely offline).
- **Player Management:** Add, edit, archive, or remove players with custom emojis and chart colors.
- **Game-Specific Rules & Validation:** Built-in calculators, tie-breakers, expansion toggles, and live rulebook error/warning checks.
- **Interactive Charts & Analytics:**
  - Win rate leaderboard & cumulative wins race
  - Game popularity breakdown
  - Score trends & per-game category breakdowns
  - Head-to-head rivalry & team synergy matrices
- **Quality-of-Life Extras:** Dark/Light theme, match edit & quick rematch, copyable match recaps, achievements, and a first-player / team randomizer.
- **Backup & Portability:** Export/import `.json` backups (merge or replace) and export match logs to `.csv`.

## 🕹️ Supported Games

| Game | Highlights |
| :--- | :--- |
| **Codenames** | Classic Red vs. Blue, Spymaster/Operative roles, Duet co-op, team randomizer |
| **7 Wonders** | 1st & 2nd Edition, Leaders, Cities, Armada, Edifice, Babel, Wonder Pack, Science calculator, Cities team mode |
| **Belot** | Bulgarian Bridge-Belot live deal scorepad & quick mode (Suit, All/No Trumps, Valat/Капо, Hanging/Виси, Contra/Recontra) |
| **Catan** | Base, 5–6 Player Extension, Seafarers, Cities & Knights, exclusive bonuses & turn-winner tracking |
| **Splendor** | Base, The Cities, Orient, Trading Posts, Strongholds, official card-count tie-breakers |
| **Project L** | Base, Ghost Piece, Finesse, Ambassador, Line Clear, Finishing Touches & Solo vs. AI mode |

## 🚀 Usage

1. Download or clone the repository.
2. Open `boardgame-ledger.html` (or `index.html`) in Chrome, Safari, Firefox, or Edge—or host it directly with **GitHub Pages**.
3. Add your family players under **Family & Data** (or load the built-in demo data to try it out).

## 💾 Data & Privacy

- Everything stays locally in your browser's `localStorage`—no accounts, tracking, or servers involved.
- Use **Family & Data → Export Backup (.json)** to transfer your family's history between PC and mobile or keep a safe backup.
