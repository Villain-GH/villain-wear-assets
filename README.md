<p align="right"><a href="https://ko-fi.com/villaininthisgame"><img src="https://img.shields.io/badge/support%20me-1f1f2e?style=for-the-badge&logo=kofi&logoColor=ff5e5b" alt="Support me on Ko-fi"></a></p>

# Villain Wear Assets

Drop-in asset pack for **Villain Wear** (PengVIn & Vodka):
- `villain-wear-meshpatch/` — mesh retargeting pack
- `villain-wear-styles.tsv` — wear styles
- `villain-wear-captures-cutout/`: 14,436 SFW background-stripped card captures across 13 characters, in two parts (`cards.pack`, `cards.1.pack`) under GitHub's file limit

## Install (PengVIn / Linux)

Drop `villain-wear-meshpatch/`, `villain-wear-styles.tsv`, and `villain-wear-captures-cutout/` straight into your PengVIn `/mods` folder (`~/.local/share/PengVIn/mods/`):

```bash
mkdir -p ~/.local/share/PengVIn/mods
cp -r villain-wear-meshpatch villain-wear-styles.tsv villain-wear-captures-cutout ~/.local/share/PengVIn/mods/
```

(Also works if placed in `~/.local/share/PengVIn/saves/villain-wear/` or your custom `title.mods` / `title.villain_wear_dir` folder.)

## Install (Vodka / Windows)

Run `download-assets.bat` from [Vodka-Villain-Wear](https://github.com/Villain-GH/Vodka-Villain-Wear) — or copy `villain-wear-meshpatch/`, `villain-wear-styles.tsv`, and `villain-wear-captures-cutout/` beside `winmm.dll` in your Vodka `bin/` folder.
