# Profiles

Filament profiles for Bambu Lab H2C · H2D · P1S, tuned and verified using the [filament tuning SOP](../docs/SOP-new-filament.md).

---

## Directory Structure

```
profiles/
└── filament/
    ├── abs/          ABS — all brands and variants
    ├── asa/          ASA — all brands and variants
    ├── ht-pla-gf/    HT-PLA-GF (glass-filled high-temp PLA)
    ├── pa12/         PA12 (unfilled nylon)
    ├── pa12-cf/      PA12-CF (carbon-fibre nylon)
    ├── pc/           Polycarbonate
    ├── petg/         PETG — all brands and variants
    └── pla/          PLA — all brands and variants
```

---

## File Naming Convention

```
[Brand]_[Material]_[Colour-Variant]_[Nozzle]_[Printer].json
```

| Token | Examples |
|---|---|
| Brand | `Bambu`, `eSUN`, `Polymaker`, `Generic` |
| Material | `ABS`, `ABS+`, `PA12-CF`, `PC-Max`, `PETG-HF`, `PLA-Matte` |
| Colour-Variant | `Black`, `Natural`, `White`, `Translucent-Red` |
| Nozzle | `0.4` (brass), `0.4HS` (hardened steel), `0.6HS` |
| Printer | `H2C`, `H2D`, `P1S`, `All` |

**Use underscores, not spaces.** No special characters except hyphens within tokens.

### Examples

```
Bambu_PA12-CF_Natural_0.4HS_H2C.json
eSUN_ABS+_Black_0.4_P1S.json
Polymaker_PC-Max_White_0.4HS_H2D.json
Generic_ABS_Grey_0.4_All.json
Bambu_PLA-Matte_Navy_0.4_All.json
```

---

## Profile Compatibility

| Printer suffix | Meaning |
|---|---|
| `H2C` | Tuned on H2C; safe to use on H2C only without re-calibrating PA |
| `H2D` | Tuned on H2D |
| `P1S` | Tuned on P1S |
| `All` | Tuned and verified on all three — PA and flow values confirmed consistent |

> **PA values are printer-specific.** A profile tuned on the P1S may need PA re-calibration before use on H2C/H2D even if it is otherwise identical. When in doubt, re-run Phase 2.3 on the target printer.

---

## Profile Metadata Template

Every profile should have a populated **Notes** field inside Bambu Studio before export. Use this template:

```
Tuned: YYYY-MM-DD
Printer: [H2C / H2D / P1S / All]
Nozzle: [0.4 mm brass / 0.4 mm hardened steel / 0.6 mm hardened steel]
Plate: [Glacier / Engineering Plate / Textured PEI]
Adhesive: [None / JT17 / Glue stick / Magigoo PC / Magigoo PA]

--- Calibration results ---
Nozzle temp: [X] °C
Bed temp (first layer): [X] °C
Bed temp (other layers): [X] °C
Flow rate: [X] (extrusion multiplier)
Pressure advance: [X]
Part cooling fan: [X] %
Max volumetric speed: [X] mm³/s

--- Verification ---
Flow cube: [pass / fail / notes]
Overhang test: [pass / fail / notes]
Warp test: [pass / fail / N/A]
Adhesion test: [pass / fail / N/A]
Layer adhesion (snap/bend): [pass / fail / N/A]

Notes: [anything else worth knowing]
```

---

## Index of Stored Profiles

Update this table when adding or updating a profile.

| File | Material | Brand | Printer | Nozzle | Tuned |
|---|---|---|---|---|---|
| *(none yet — add your first profile after running the SOP)* | | | | | |
