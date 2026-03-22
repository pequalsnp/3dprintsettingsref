# Bambu Studio Profile Import / Export Guide

This document covers how to move filament profiles between Bambu Studio and this repo so that GitHub is always the source of truth.

---

## Where Bambu Studio Stores Profiles

Bambu Studio stores user-created profiles as JSON files on disk. Location by OS:

| OS | Path |
|---|---|
| **macOS** | `~/Library/Application Support/BambuStudio/user/<user-id>/filament/` |
| **Windows** | `%APPDATA%\BambuStudio\user\<user-id>\filament\` |
| **Linux** | `~/.config/BambuStudio/user/<user-id>/filament/` |

Each filament profile is a single `.json` file. The filename will be something like `Bambu PA12-CF Natural @0.4 H2C.json` — this is the profile name as set in Studio.

> **Find your `<user-id>` folder:** It's a short alphanumeric string. There's usually only one. If you have multiple Bambu accounts, pick the one you're actively signed in as.

---

## Exporting a Profile from Bambu Studio

### Option A — Export individual profile (recommended)

1. Open Bambu Studio → **Filament** tab in the prepare view
2. Select the filament profile you want to export from the dropdown
3. Click the **pencil icon** (Edit) to open the profile editor
4. In the profile editor, click **Export** (floppy disk icon, top-right area)
5. Save the `.json` file — name it using the repo naming convention (see [SOP Phase 4.1](SOP-new-filament.md#41-name-the-profile))

### Option B — Copy directly from disk

1. Navigate to the filament profile directory (see paths above)
2. Find the `.json` file matching your profile name
3. Copy it to `profiles/filament/[material-family]/` in this repo

Option B is faster once you know the layout. Option A is safer because Studio guarantees the file is up-to-date with your edits.

---

## Importing a Profile into Bambu Studio

### Option A — Import via Bambu Studio UI

1. Bambu Studio → **File** menu → **Import** → **Import Configs...**
2. Navigate to `profiles/filament/[material-family]/` in this repo
3. Select the `.json` file(s) you want to import
4. Click **Open** — Studio will import and make the profile available immediately

### Option B — Copy directly to disk

1. Copy the `.json` file from the repo into the filament profile directory (see paths above)
2. Restart Bambu Studio — it will pick up the new file on launch

Option B is useful for scripting or bulk imports. Option A is simpler for one-off imports.

---

## Repo Layout for Profiles

Profiles live in `profiles/filament/` organized by material family:

```
profiles/
└── filament/
    ├── abs/
    ├── asa/
    ├── pa12/
    ├── pa12-cf/
    ├── pc/
    ├── petg/
    ├── pla/
    └── ht-pla-gf/
```

File naming convention inside each folder:

```
[Brand]_[Material]_[Colour-Variant]_[Nozzle]_[Printer].json
```

Examples:
```
Bambu_PA12-CF_Natural_0.4HS_H2C.json
eSUN_ABS+_Black_0.4_P1S.json
Polymaker_PC-Max_White_0.4_H2D.json
Generic_ABS_Grey_0.4_All.json
```

Use underscores (not spaces) in filenames. Match the profile name inside the `.json` to the [naming convention in the SOP](SOP-new-filament.md#41-name-the-profile).

---

## Workflow: After Tuning a New Filament

```
Finish Phase 3 verification
        │
        ▼
Open profile editor in Bambu Studio
Add notes (temp, flow, PA, plate, date)
        │
        ▼
Export .json → profiles/filament/[family]/
        │
        ▼
git add profiles/filament/[family]/[filename].json
git commit -m "feat(profiles): add [Brand] [Material] profile"
git push
```

---

## Workflow: Setting Up a New Machine

When configuring a new printer or reinstalling Bambu Studio:

```
git clone https://github.com/pequalsnp/3dprintsettingsref
        │
        ▼
In Bambu Studio: File → Import → Import Configs...
Select all .json files from profiles/filament/
that apply to this printer
        │
        ▼
Verify profiles appear in the Filament dropdown
```

> **Tip:** Only import profiles tagged for your printer or `All`. Profiles tuned on a different printer model may need Phase 2 re-calibration before use — PA values in particular can differ between the H2C/H2D and P1S.

---

## Updating an Existing Profile

If you re-tune a profile (e.g. adjusted flow after a nozzle change):

1. Make changes in Bambu Studio
2. Export the updated `.json` — overwrite the existing file in the repo
3. Update the Notes field in the `.json` to reflect the new tuning date and what changed
4. Commit with a message like:

```
fix(profiles): re-tune flow for Bambu PA12-CF Natural @H2C

Post nozzle-change flow calibration. PA value unchanged.
Flow: 0.96 → 0.98
Tuned: YYYY-MM-DD
```

---

## Checking What Changed in a Profile

Since profiles are plain JSON, `git diff` is human-readable for most fields:

```bash
git diff profiles/filament/pa12-cf/Bambu_PA12-CF_Natural_0.4HS_H2C.json
```

Key fields to look for in diffs:

| JSON key | What it controls |
|---|---|
| `filament_flow_ratio` | Extrusion multiplier / flow rate |
| `nozzle_temperature` | Nozzle temp array (first layer, other layers) |
| `bed_temperature` | Bed temp array |
| `filament_pressure_advance` | Pressure advance value |
| `slow_down_min_speed` | Min print speed before cooling kicks in |
| `fan_cooling_layer_time` | Cooling fan trigger threshold |
| `filament_max_volumetric_speed` | Max volumetric flow rate |

---

## Troubleshooting

**Profile doesn't appear after import**
- Restart Bambu Studio fully (not just close the project)
- Confirm the `.json` is in the correct OS-specific filament directory if you used Option B

**Profile appears but settings look wrong**
- The profile may have been tuned for a different printer — check the Notes field inside the profile
- Re-run Phase 2 calibration on the new printer before trusting the values

**Export produces a `.zip` instead of `.json`**
- This happens when using **File → Export → Export Configs** (exports everything). Use the individual profile export (Option A above) or extract the filament `.json` from the zip manually

**Studio overwrote my profile with defaults after an update**
- This is a known Bambu Studio behaviour after major updates — always restore from the repo after a Studio version update
- Commit profiles to the repo immediately after tuning; never rely solely on Studio's internal storage
