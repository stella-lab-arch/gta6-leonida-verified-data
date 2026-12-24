# GTA 6 Leonida Verified Open Dataset (`gta6-leonida-verified-data`)

An open, source-checked JSON & CSV dataset documenting **Grand Theft Auto VI (Leonida)** official regions, poster grid labels, Florida town checks, and two-source verified PS5 / Xbox Series X|S cheat codes — maintained by [**GTA6 Mapper**](https://gta6mapper.com/).

> **Interactive web tools (100% free, zero ads, zero login):**
> - **Interactive Leonida Map (A–M × 1–9 grid & free personal pins):** https://gta6mapper.com/
> - **Florida Town Checker (46 checked entries):** https://gta6mapper.com/florida-town-checker
> - **61 Verified Cheat Codes Console (PS5 / Xbox D-pad toggle):** https://gta6mapper.com/gta-6-cheat-codes
> - **100% Completion Checklist & Cross-Device Sync:** https://gta6mapper.com/gta-6-100-percent-checklist
> - **GTA 6 Endings Branch Simulator (8 core paths / 12–14+ variants):** https://gta6mapper.com/gta-6-endings
> - **Official Leonida Counties & Poster Grids:** https://gta6mapper.com/leonida-counties
> - **GTA 6 PC Port & Community Compatibility Tracker (no downloads):** https://gta6mapper.com/gta-6-pc-port

---

## Included Datasets

| File | Entries | Description |
| --- | --- | --- |
| [`leonida-regions-counties.json`](leonida-regions-counties.json) | 6 regions + 5 counties | Official Rockstar *Only in Leonida* regions and official map poster counties (`Lummox`, `Kelly`, `Leonard`, `Vice-Dale`, `Mariana`) with grid references (`A–M × 1–9`). |
| [`florida-towns-leonida.json`](florida-towns-leonida.json) / [`.csv`](florida-towns-leonida.csv) | 46 entries | Structured verification separating Rockstar official regions, official poster labels (`Vespucci Island G8`, `Waxman Island G8`, `Belpoint H2`, `VCIA H5–H6`), in-game verified hubs, and real Florida towns not named by Rockstar (`Siesta Key`, `Doral`, `Sarasota`, `Dry Tortugas`, `Lake Worth`, `Bonita Springs`, `Lee County`, etc.). |
| [`gta6-cheat-codes-verified.json`](gta6-cheat-codes-verified.json) / [`.csv`](gta6-cheat-codes-verified.csv) | 61 codes | All 61 two-source verified GTA 6 D-pad cheat sequences for PlayStation 5 (`L1+R1`) and Xbox Series X\|S (`LB+RB`), grouped by category with unlock conditions. |

---

## Evidence & Sourcing Standard

Every record distinguishes clearly between:
1. **Official Rockstar Games material** — Rockstar's GTA VI site, *Only in Leonida*, and the official *Leonida Map Poster*.
2. **Two-source launch guide verification** — gameplay specifics (such as D-pad cheat sequences or post-launch mission locations) verified across at least two independent published walkthroughs.
3. **Not named / Unconfirmed** — explicitly labelled rather than guessed when Rockstar has not used a real-world Florida town name.

---

## Quick Usage Example (Node.js)

```js
import fs from "node:fs";

const towns = JSON.parse(fs.readFileSync("./florida-towns-leonida.json", "utf8"));
const posterLabels = towns.entries.filter((e) => e.tier === "poster");
console.log(posterLabels.map((e) => `${e.name} (${e.poster_grid})`));
```

---

## Disclaimer & License

- **Unofficial fan dataset:** Not affiliated with, endorsed by, or sponsored by Rockstar Games or Take-Two Interactive Software, Inc. *Grand Theft Auto*, *GTA*, and all related marks are trademarks of Take-Two Interactive Software, Inc.
- **Zero game files / zero piracy:** This repository contains plain-text structured metadata (JSON/CSV/Markdown) only — no copyrighted assets, game binaries, or downloads.
- Dataset schema & documentation are released under **CC-BY-4.0** (attribution link to [gta6mapper.com](https://gta6mapper.com/) appreciated).
