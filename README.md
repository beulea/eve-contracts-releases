<img src="https://images.evetech.net/characters/210307238/portrait?size=128" align="right" width="112" height="112" alt="Beulea" />

# Beulea's EVE Contracts — downloads & updates

**A desktop search for EVE Online's public contracts — by what's actually *inside* them.**

The in-game finder only matches the constants: name, price, location. It can't look inside a contract — so a T2 BPO at the ME/TE you want, an abyssal module with the roll you need, or a fair multi-item pack are all invisible until you open them one by one. This app pulls **every public contract in New Eden**, indexes their contents, and lets you search that: blueprint ME/TE, abyssal rolled stats, pack appraisal. Runs on your machine, works offline. This repository hosts the **downloads**, the **auto-update feed**, and **support** (Issues + Wiki); the source lives in a separate repository.

**[⬇ Download the latest release](../../releases/latest)** · macOS (Apple Silicon), Windows (x64) & Linux (x86_64)

---

## Why this exists

I'm **Beulea** — a solo high-sec player in The Forge who trawls contracts like everyone else. The in-game contract search always bit me the same way:

- **It can't read the contents.** You can filter by name and price, but not by a blueprint's ME/TE, an abyssal module's *rolled* stats, or what a "pack" is really worth. ESI can't content-search contracts either — so the only honest way to compare was to open them one at a time and trust the seller's title.
- **The good deals hide in the noise.** A sharp abyssal roll or a genuine T2 BPO sits in the same undifferentiated list as a thousand scams and dreamers' prices.

So I built the tool I wanted: index every public contract locally, **search by what's inside**, judge each deal against Jita, flag the classic scam shapes, and compare abyssal rolls side by side — with a value estimate from **MutaMarket** on each mutated module.

## What it does

- **Content search** — every public contract in New Eden, by title, contained item, region, kind and price.
- **Blueprints the game never let you find** — filter BPO/BPC, set minimum ME/TE, narrow to T1/T2, sort by cheapest ISK-per-run.
- **Abyssal (mutated) modules** — search a class by its *rolled* stats (e.g. "Large Cap Battery, Capacitor Bonus ≥ 2300"), sort by any roll, see each roll against the mutaplasmid's theoretical range, and a **MutaMarket** value estimate on the detail.
- **Appraisal & scam guards** — Jita value + net per contract; contracts that also *demand* items are flagged, and single items always show their real game name, not the title.
- **Compare** — line up abyssal rolls side by side with a quality bar per stat.

## Download

Get the latest build from the [**Releases**](../../releases/latest) page:

- **macOS** (Apple Silicon): `.dmg`
- **Windows** (x64): `…-setup.exe` (NSIS installer)
- **Linux** (x86_64): `.AppImage` — `chmod +x` it and run (some distros need FUSE)

Once installed, the app checks here for updates and installs them in place — a one-click "Update & restart".

## First launch

Builds are unsigned (no paid Apple/Windows certificate yet), so the OS shows a one-time warning. This is expected for fan tools and it's safe to proceed:

- **macOS** — Gatekeeper says the app "Not Opened" / can't be verified:
  1. Click **Done** (not "Move to Bin"), then open **System Settings → Privacy & Security**, scroll to Security, and click **Open Anyway** → confirm. *(On macOS 14 Sonoma and older, right-clicking the app → **Open** → **Open** also works — macOS 15 removed that shortcut.)*
  2. Or, in Terminal (Tab-complete the name — it has a typographic apostrophe):
  ```sh
  xattr -dr com.apple.quarantine "/Applications/Beulea’s EVE Contracts.app"
  ```
- **Windows** — SmartScreen ("Windows protected your PC"): click **More info** → **Run anyway**.
- **Linux** — no signing/Gatekeeper equivalent: `chmod +x Beulea*.AppImage` and run it. If it won't start, install FUSE (`sudo apt install libfuse2` on Debian/Ubuntu) or run with `--appimage-extract-and-run`.

One-time for a fresh download; after that it launches normally, and auto-updates never re-trigger the warning.

## Found it useful? Send ISK — o7

This is **free** and always will be. If it helped you spot a deal (or dodge a scam) and you feel like giving back, in-game donations to **Beulea** are very welcome. **ISK only — no real money.**

→ In-game: search **Beulea** in *People & Places*, or right-click the name → **Give Money**.
→ Character info: [Beulea on EVE Who](https://evewho.com/character/210307238)

## Feedback

- 🐞 Bugs / feature requests → [**Issues**](../../issues). Say what you were searching for and what you expected vs. what you saw.
- 📖 Docs / FAQ → [**Wiki**](../../wiki)

## Legal & data

- **EVE Online** and all related logos and trademarks are the intellectual property of **CCP hf.** This is an **unofficial** fan tool, **not affiliated with, sponsored, or endorsed by CCP hf.** It is distributed **free of charge and non-commercially**, in line with CCP's fan-tool / IP policy.
- Public-contract snapshots courtesy of **[EVE Ref](https://everef.net/)** — the backbone that makes local contract search possible. Static data (the SDE) from **[Fuzzwork](https://www.fuzzwork.co.uk/)** (Steve Ronuken); live prices from Fuzzwork aggregates and the **EVE Swagger Interface (ESI)**; abyssal value estimates referenced from **[MutaMarket](https://mutamarket.com/)**. Huge thanks to all of them — they keep New Eden's tooling alive.
- All other trademarks are the property of their respective owners.

*Fly safe. o7*
