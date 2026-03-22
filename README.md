# 3D Print Settings Reference

Printer fleet: **Bambu Lab H2C · H2D · P1S**
Materials: PLA · PETG · ABS · ASA · PA12 · PA12-CF · PC · HT-PLA-GF

This repo is the source of truth for all filament profiles, build plate / adhesive decisions, and calibration procedures.

---

## Contents

| Document | What it covers |
|---|---|
| [Build Plate & Adhesive Reference](docs/build-plate-reference.md) | Which plate + adhesive to use for every material |
| [SOP: Tuning a New Filament](docs/SOP-new-filament.md) | Step-by-step calibration workflow for a new filament or brand |
| [Profile Import / Export Guide](docs/bambu-profile-import-export.md) | How to get profiles out of Bambu Studio and into this repo (and back) |
| [Profiles](profiles/README.md) | Stored filament profiles, organized by material family |

---

## Quick Decision Guide

| Material | Plate | Adhesive |
|---|---|---|
| PLA | Glacier | None |
| PETG | Glacier | None — bed 60–65 °C (manual override) |
| ABS / ASA (small) | Glacier | None |
| ABS / ASA (large) | Glacier | JT17 |
| PA12 / PA12-CF | Engineering Plate | Magigoo PA or glue stick |
| PC | Engineering Plate | Magigoo PC — every print |

---

## Printer Notes

| Printer | AMS | Nozzle | Enclosure |
|---|---|---|---|
| H2C | AMS HT | 0.4 mm hardened steel | Negative pressure tent, vented outside |
| H2D | AMS HT | Dual nozzle (0.4 + configurable) | Negative pressure tent, vented outside |
| P1S | AMS | 0.4 mm hardened steel | Negative pressure tent, vented outside |

All three printers run enclosed. Engineering materials (ABS, ASA, PA12, PC) are printed with the enclosure sealed and aux fan off unless noted otherwise in the filament profile.
