# Build Plate & Material Reference
### Bambu Lab H2C / H2D — PLA · PETG · ABS · ASA · PC

---

## Quick Decision Guide

| Material | Go-to Setup |
|----------|-------------|
| **PLA** | Frostbite, no glue — or Glacier if you want one plate for everything |
| **PETG** | Glacier, no glue, bed 60–65°C (manual override in Studio) |
| **ABS / ASA** (small parts) | Glacier, no glue |
| **ABS / ASA** (large parts) | Glacier + JT17, or Engineering Plate + JT17 / glue stick |
| **PC** | Engineering Plate + Magigoo PC, every time |

---

## Plate Overview

| Plate | Bambu Studio Type | Best For | Clean With |
|-------|-------------------|----------|------------|
| **Frostbite** | Cool Plate SuperTack | PLA only | Soap + water — **NO IPA ever** |
| **Glacier** | Cool Plate SuperTack (PLA/PETG) / Engineering Plate (ABS/ASA/PC) | Everything | Soap + water or IPA |
| **Textured PEI** | Textured PEI | All materials | Soap + water or IPA — **NO acetone** |
| **Engineering Plate** | Engineering Plate | ABS, ASA, PC — always needs adhesive | Soap + water or IPA |

> **Bambu Studio note:** There is no native CryoGrip profile. Cool Plate SuperTack is the closest match for Frostbite and Glacier. Manually override bed temps as needed — the defaults are tuned for Bambu's own cool plate, not CryoGrip surfaces.

---

## Adhesive Guide

| Adhesive | Type | Best For | Apply To | Clean With |
|----------|------|----------|----------|------------|
| **JT17** | Liquid | PLA, PETG, ABS, ASA — general adhesion boost or warp insurance | Cool, clean plate | Warm water or damp cloth |
| **Glue stick** | Solid | ABS/ASA on Eng. Plate; PC as release agent on Glacier/PEI | Cool, clean plate | Warm water |
| **Magigoo PC** | Specialty liquid | PC **only** — do not substitute | Cool, clean plate — then heat | Warm water (no detergent) |

### Application Tips
- Always apply to a **cool, clean plate** — all three adhesives bond better and apply more evenly this way
- Apply **thin** — over-application causes parts to bond too hard and risks lifting the plate coating on removal
- **Magigoo PC:** apply to cold plate, heat to print temp — the adhesive activates as it warms. Do not apply with a hot foam tip (damages the applicator)
- **Do not mix adhesives** without fully cleaning the plate first

---

## AR Code Sticker Setup (Glacier Plate)

The Glacier ships with a sheet of AR stickers. The Frostbite has a built-in code. Apply the Glacier sticker matching your most-used material:

| You mostly print | Use this sticker |
|-----------------|-----------------|
| PLA / PETG | Cool Plate sticker |
| ABS / ASA / PC | High Temp / Engineering sticker |

> If the scanner throws errors regardless, disable **Build Plate Recognition** in the printer settings and select the plate type manually in Bambu Studio — no functional difference.

---

## Per-Material Settings

### PLA

| | Frostbite | Glacier | Textured PEI | Engineering Plate |
|-|-----------|---------|--------------|-------------------|
| **Studio Type** | Cool Plate SuperTack | Cool Plate SuperTack | Textured PEI | Engineering Plate |
| **Bed Temp** | 35–45°C | 45–50°C | 55°C | 55°C |
| **Adhesive** | None | None | None | Glue stick or JT17 (mandatory) |
| **Verdict** | ✅ Best — cold printing saves energy | Great | Fine | ❌ Avoid — wasteful |

Frostbite is the star for PLA. Cold printing (bed off or minimal heat) saves ~50W/h vs PEI and eliminates warping risk.

---

### PETG

| | Frostbite | Glacier | Textured PEI | Engineering Plate |
|-|-----------|---------|--------------|-------------------|
| **Studio Type** | Cool Plate SuperTack | Cool Plate SuperTack | Textured PEI | Engineering Plate |
| **Bed Temp** | 55–60°C (manual override) | 60–65°C | 70°C | 70°C |
| **Adhesive** | None | None | None | Glue stick or JT17 (mandatory) |
| **Verdict** | OK | ✅ Best | Fine | ❌ Avoid — wasteful |

> **Important:** The Cool Plate SuperTack default bed temp in Studio is too low for PETG on CryoGrip surfaces. Manually override to 55–65°C in the filament settings.

---

### ABS

| | Frostbite | Glacier | Textured PEI | Engineering Plate |
|-|-----------|---------|--------------|-------------------|
| **Studio Type** | ❌ Don't use | Engineering Plate | Engineering Plate | Engineering Plate |
| **Bed Temp** | — | 90–100°C | 90–100°C | 90–100°C |
| **Adhesive** | — | None (JT17 for large parts) | Glue stick or JT17 | Glue stick or JT17 (mandatory) |
| **Verdict** | — | ✅ Best (no glue needed) | Good | Good for large parts |

Enclosed chamber essential. Aux fan off. JT17 is the cleanest option for extra warp insurance on large parts.

---

### ASA

| | Frostbite | Glacier | Textured PEI | Engineering Plate |
|-|-----------|---------|--------------|-------------------|
| **Studio Type** | ❌ Don't use | Engineering Plate | Engineering Plate | Engineering Plate |
| **Bed Temp** | — | 90–100°C | 90–100°C | 90–100°C |
| **Adhesive** | — | None (JT17 for large parts) | Glue stick or JT17 | Glue stick or JT17 (mandatory) |
| **Verdict** | — | ✅ Best (no glue needed) | Good | Good for large parts |

Identical to ABS in practice. Keep enclosure sealed, aux fan off.

---

### PC

| | Frostbite | Glacier | Textured PEI | Engineering Plate |
|-|-----------|---------|--------------|-------------------|
| **Studio Type** | ❌ Don't use | Engineering Plate | Engineering Plate | Engineering Plate |
| **Bed Temp** | — | 100–110°C | 110–120°C | 100–110°C |
| **Adhesive** | — | Thin glue stick (release agent) | Glue stick (essential) | **Magigoo PC** (mandatory) |
| **Verdict** | — | Good | OK | ✅ Best |

Engineering Plate + Magigoo PC is the definitive PC combo. On Glacier, the glue stick acts as a **release agent** (prevents over-bonding), not an adhesion booster. Cool fully before removal — if still stuck, 10 min in the freezer.

---

## Between-Print Cleaning Procedures

### Magigoo PC (Engineering Plate, PC)

Reapply **every print** — PC is expensive and a failed print costs more than a drop of Magigoo.

1. Let bed cool fully — PC should pop off cleanly once cold
2. **Immediately** wipe with a damp cloth followed by a dry paper towel — don't leave Magigoo on the plate long as it hardens over time
3. **Do not use detergent** for routine cleaning — it can interfere with future Magigoo adhesion. If you do use soap for a deeper clean, rinse very thoroughly and dry completely before reapplying
4. IPA is fine if there are oils or contamination to remove — rinse and dry after
5. Apply fresh Magigoo PC to the **cold, clean plate**, then heat to print temp

---

### Glue Stick (Engineering Plate, ABS/ASA)

You don't need to fully clean between every print:

| Situation | Action |
|-----------|--------|
| Coat looks even and intact | Print straight over it, or add a thin top-up layer |
| Coat looks thin or patchy | Add a thin top-up layer |
| Coat is uneven, lumpy, or dragged | Full clean before reapplying |
| Failed first layer dragged through glue | Full clean before reapplying |
| Every 7–10 applications | Full clean regardless |

**Full clean procedure:**
1. Warm plate under warm running water for a few seconds
2. Wipe or scrape glue off with a damp cloth or plastic scraper
3. Soap (plain dishwashing detergent) is fine — rinse well
4. Dry completely before reapplying
5. Apply fresh coat to cool, clean plate

---

### JT17 (Glacier / Textured PEI, ABS/ASA)

| Situation | Action |
|-----------|--------|
| Coat looks even | Print over it or add a thin top-up |
| Coat looks worn or uneven | Full clean and reapply |
| Every 2–4 prints | Inspect and top up or clean as needed |

**Full clean:** warm water and damp cloth. On Glacier and Textured PEI, IPA is also fine for a deeper degrease. Dry fully before reapplying.

---

### Summary: Reapply Frequency

| Adhesive | Top-up interval | Full clean |
|----------|----------------|------------|
| **Magigoo PC** | Every print | Every print |
| **Glue stick** | Every 1–3 prints | Every 7–10 applications |
| **JT17** | Every 2–4 prints | When layer looks uneven |

---

## Plate Cleaning Rules

| Plate | Soap OK? | IPA OK? | Never Use |
|-------|----------|---------|-----------|
| **Frostbite** | ✅ Yes | ❌ No — damages coating permanently | IPA, alcohol of any kind |
| **Glacier** | ✅ Yes | ✅ Yes | — |
| **Textured PEI** | ✅ Yes | ✅ Yes | Acetone |
| **Engineering Plate** | ✅ Yes | ✅ Yes (for degreasing) | — |

> **Soap tip:** Use plain dishwashing detergent (e.g. Dawn). Avoid body soap — it contains moisturisers and fragrances designed to stay on surfaces, which kills adhesion.

> **Water test (Textured PEI):** After cleaning, run water over the surface. If it beads into droplets, the plate still has oils/contamination and needs more cleaning. If it sheets into a thin film, it's clean and ready.

---

## General Tips

- **Handle all plates by the edges** — skin oils reduce adhesion on every surface
- **Frostbite self-recovers** — if adhesion drops, rinse with water and let dry. No need to replace or re-coat
- **Glacier self-recovers** — same as Frostbite, water rinse restores the surface
- **Print removal:** flex the plate once cooled. Stubborn prints → 10 min in the freezer
- **Engineering Plate:** always needs adhesive regardless of material — the coating is optimised for release with adhesive, not bare adhesion
- **Glacier for PC:** always use a thin glue stick layer as a release agent — without it PC can bond so hard it risks damaging the plate surface on removal
- **Glacier is your workhorse** — if you only want to think about one plate day-to-day, Glacier handles PLA through PC with minimal fuss
