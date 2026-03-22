# Build Plate & Adhesive Reference

Bambu Lab H2C / H2D / P1S — PLA · PETG · ABS · ASA · PA12 · PA12-CF · PC

---

## Plate Overview

| Plate | Bambu Studio Type | Best For | Clean With |
|---|---|---|---|
| **Glacier (CryoGrip)** | Cool Plate SuperTack (PLA/PETG) / Engineering Plate (ABS/ASA/PC) | Everything | Soap + water or IPA |
| **Textured PEI** | Textured PEI | All materials | Soap + water or IPA — **NO acetone** |
| **Engineering Plate** | Engineering Plate | ABS, ASA, PA12, PA12-CF, PC — always needs adhesive | Soap + water or IPA |

> **Bambu Studio note:** There is no native CryoGrip profile. Cool Plate SuperTack is the closest match for Glacier with PLA/PETG. Manually override bed temps as needed.

---

## Adhesive Guide

| Adhesive | Type | Best For | Apply To | Clean With |
|---|---|---|---|---|
| **JT17** | Liquid | PLA, PETG, ABS, ASA — general adhesion boost or warp insurance | Cool, clean plate | Warm water or damp cloth |
| **Glue stick** | Solid | ABS/ASA on Eng. Plate; PC release agent on Glacier/PEI | Cool, clean plate | Warm water |
| **Magigoo PC** | Specialty liquid | PC **only** | Cool, clean plate — then heat | Warm water (no detergent) |
| **Magigoo PA** | Specialty liquid | PA12, PA12-CF | Cool, clean plate — then heat | Warm water |

### Application Tips

- Always apply to a **cool, clean plate**
- Apply **thin** — over-application causes over-bonding and risks lifting the coating
- **Magigoo PC/PA:** apply to cold plate, then heat to print temp. Do not apply with a hot foam tip
- **Do not mix adhesives** without fully cleaning the plate first

---

## Per-Material Settings

### PLA

| | Glacier | Textured PEI | Engineering Plate |
|---|---|---|---|
| **Studio Type** | Cool Plate SuperTack | Textured PEI | Engineering Plate |
| **Bed Temp** | 45–50 °C | 55 °C | 55 °C |
| **Adhesive** | None | None | Glue stick or JT17 (mandatory) |
| **Verdict** | ✅ Best | Fine | ❌ Avoid |

---

### PETG

| | Glacier | Textured PEI | Engineering Plate |
|---|---|---|---|
| **Studio Type** | Cool Plate SuperTack | Textured PEI | Engineering Plate |
| **Bed Temp** | 60–65 °C | 70 °C | 70 °C |
| **Adhesive** | None | None | Glue stick or JT17 (mandatory) |
| **Verdict** | ✅ Best | Fine | ❌ Avoid |

> Override bed temp manually — Cool Plate SuperTack default is too low for PETG on Glacier.

---

### ABS

| | Glacier | Textured PEI | Engineering Plate |
|---|---|---|---|
| **Studio Type** | Engineering Plate | Engineering Plate | Engineering Plate |
| **Bed Temp** | 90–100 °C | 90–100 °C | 90–100 °C |
| **Adhesive** | None (JT17 for large parts) | Glue stick or JT17 | Glue stick or JT17 (mandatory) |
| **Verdict** | ✅ Best | Good | Good for large parts |

Enclosed chamber essential. Aux fan off.

---

### ASA

Identical settings to ABS. Keep enclosure sealed, aux fan off.

---

### PA12 / PA12-CF

| | Glacier | Engineering Plate |
|---|---|---|
| **Studio Type** | Engineering Plate | Engineering Plate |
| **Bed Temp** | 90–100 °C | 90–100 °C |
| **Adhesive** | Magigoo PA or glue stick | Magigoo PA (mandatory) |
| **Verdict** | Good | ✅ Best |

PA12-CF is hygroscopic — dry at 70 °C for 8–12 hours before printing. Enclosure sealed. Hardened nozzle required.

---

### PC

| | Glacier | Textured PEI | Engineering Plate |
|---|---|---|---|
| **Studio Type** | Engineering Plate | Engineering Plate | Engineering Plate |
| **Bed Temp** | 100–110 °C | 110–120 °C | 100–110 °C |
| **Adhesive** | Thin glue stick (release agent) | Glue stick (essential) | **Magigoo PC** (mandatory) |
| **Verdict** | Good | OK | ✅ Best |

Engineering Plate + Magigoo PC is the definitive combo. On Glacier, glue stick acts as a release agent (prevents over-bonding). Cool fully before removal — if stuck, 10 min in the freezer.

---

## Between-Print Cleaning Procedures

### Magigoo PC / PA (Engineering Plate)

Reapply every print.

1. Let bed cool fully — part should pop off cleanly
2. Wipe immediately with damp cloth and dry paper towel — don't leave Magigoo to harden
3. Do not use detergent for routine cleaning; if you do, rinse very thoroughly
4. IPA is fine for oil/contamination — rinse and dry after
5. Apply fresh Magigoo to the cold, clean plate, then heat to print temp

---

### Glue Stick (Engineering Plate, ABS/ASA)

| Situation | Action |
|---|---|
| Coat looks even and intact | Print over it or add a thin top-up |
| Coat looks thin or patchy | Add a thin top-up |
| Coat is uneven or lumpy | Full clean before reapplying |
| Failed first layer dragged through glue | Full clean before reapplying |
| Every 7–10 applications | Full clean regardless |

**Full clean:** warm plate under warm running water, scrape with damp cloth or plastic scraper, soap is fine, rinse well, dry completely before reapplying.

---

### JT17 (Glacier / Textured PEI)

| Situation | Action |
|---|---|
| Coat looks even | Print over it or add a thin top-up |
| Coat looks worn | Full clean and reapply |
| Every 2–4 prints | Inspect and top up or clean |

**Full clean:** warm water and damp cloth. IPA also fine for a deeper degrease. Dry fully before reapplying.

---

## Plate Cleaning Rules

| Plate | Soap OK? | IPA OK? | Never Use |
|---|---|---|---|
| **Glacier** | ✅ | ✅ | — |
| **Textured PEI** | ✅ | ✅ | Acetone |
| **Engineering Plate** | ✅ | ✅ | — |

> **Water sheet test:** After cleaning, run water over the surface. If it beads, oils remain. If it sheets into a thin film, it's clean.

> **Soap tip:** Use plain dishwashing detergent (e.g. Dawn). Avoid body soap — moisturisers and fragrances kill adhesion.

---

## General Tips

- Handle all plates by the edges — skin oils reduce adhesion on every surface
- Glacier self-recovers — if adhesion drops, rinse with water and let dry
- Print removal: flex the plate once cooled. Stubborn prints → 10 min in the freezer
- Engineering Plate always needs adhesive — the coating is optimised for use with adhesive
- Glacier is your workhorse — handles PLA through PC with minimal fuss

---

## AR Code Sticker Setup (Glacier Plate)

| You mostly print | Use this sticker |
|---|---|
| PLA / PETG | Cool Plate sticker |
| ABS / ASA / PA12 / PC | High Temp / Engineering sticker |

> If the scanner throws errors, disable **Build Plate Recognition** in printer settings and select the plate type manually in Bambu Studio — no functional difference.
