# SOP: Tuning a New Filament

**Applies to:** H2C · H2D · P1S  
**Scope:** New exotic/engineering materials and new brands of known materials  
**Calibration method:** Bambu Studio built-in calibration first, then manual verification prints

---

## Overview

This SOP produces a dialled-in, named filament profile that lives in Bambu Studio and is version-controlled in this repo. Follow the phases in order. Do not skip Phase 2 manual verification — the built-in calibration tools are fast but not infallible.

| Phase | What you're doing | Output |
|---|---|---|
| 0 — Pre-flight | Set up printer, plate, nozzle | Ready to calibrate |
| 1 — Base profile | Clone and configure a starting point | Draft filament profile |
| 2 — Built-in calibration | Run Bambu Studio calibration tools | Tuned flow, temp, PA values |
| 3 — Manual verification | Print verification models | Confidence the profile is right |
| 4 — Finalize & commit | Name, export, commit to GitHub | Profile in repo |

---

## Phase 0 — Pre-flight

### 0.1 Printer selection

Choose the printer that best matches the material's requirements:

| Material | Recommended printer | Notes |
|---|---|---|
| PLA, PETG | Any | P1S is fine; H2C/H2D if you want dual-colour |
| ABS, ASA | Any (all enclosed) | H2D/H2C preferred for heat stability |
| PA12, PA12-CF | H2C or H2D | AMS HT required for nylon |
| PC | H2C or H2D | AMS HT required; highest enclosure temps |
| HT-PLA-GF | P1S or H2C/H2D | P1S is fine; AMS (standard) |

> **H2D note:** If calibrating for the H2D, decide which nozzle slot is being tuned (left or right). The firmware nozzle ID bug affects the right slot — confirm correct nozzle type is showing before starting. See repo issue tracker if this re-surfaces.

### 0.2 Nozzle check

- Hardened steel nozzle required for CF, GF, or abrasive-filled materials
- Brass nozzle is fine for unfilled PLA, PETG, ABS, ASA
- Confirm the nozzle size Bambu Studio shows matches what is physically installed
- If nozzle was recently changed, run 2–3 purge lines to clear the previous material

### 0.3 Plate and adhesive setup

Refer to [Build Plate & Adhesive Reference](build-plate-reference.md) for the correct plate and adhesive for this material. Clean the plate before starting.

### 0.4 Dry the filament

| Material | Drying temp | Minimum time |
|---|---|---|
| PLA | 45–50 °C | 4 h |
| PETG | 65 °C | 4 h |
| ABS / ASA | 60–65 °C | 4 h |
| PA12 / PA12-CF | 70 °C | 8–12 h |
| PC | 80 °C | 8–12 h |
| HT-PLA-GF | 50 °C | 4 h |

PA12-CF and PC are highly hygroscopic — never skip drying. If you see bubbling, popping, or inconsistent extrusion during calibration, re-dry and start over.

### 0.5 Gather manufacturer specs

Before opening Bambu Studio, collect from the filament's datasheet or packaging:

- [ ] Recommended nozzle temp range
- [ ] Recommended bed temp
- [ ] Recommended enclosure temp (if stated)
- [ ] Diameter (almost always 1.75 mm — confirm)
- [ ] Any special notes (e.g. requires hardened nozzle, dry before use, max volumetric flow)

---

## Phase 1 — Base Profile

### 1.1 Clone the closest existing profile

In Bambu Studio → **Filament** tab → find the closest matching generic or vendor profile:

| New material | Start from |
|---|---|
| New brand of PLA | Generic PLA or Bambu PLA Basic |
| New brand of PETG | Generic PETG |
| New brand of ABS/ASA | Generic ABS or Generic ASA |
| PA12 | Generic PA (Nylon) |
| PA12-CF | Generic PA-CF |
| PC | Generic PC |
| HT-PLA-GF | Generic PLA-CF (closest volumetric/flow behavior) |
| Completely unknown | Generic filament closest by print temp |

Right-click the profile → **Create new filament based on this** → name it using the convention in Phase 4.

### 1.2 Set manufacturer specs as your starting point

In the new filament profile, update:

- **Nozzle temp** — set to the midpoint of the manufacturer range (e.g. 230 °C for a 220–240 °C range)
- **Bed temp** — set first layer and other layers separately; use manufacturer recommendation
- **Part cooling fan** — start at 0 % for engineering materials, 50 % for PLA, 30–50 % for PETG
- **Max volumetric speed** — leave at the parent profile's default until Phase 2

Do not chase perfect settings yet — this is just your calibration starting point.

---

## Phase 2 — Bambu Studio Built-in Calibration

Run these in order. Each one feeds into the next.

> **Navigation:** Bambu Studio top menu → **Calibration**

### 2.1 Temp Tower

**Why:** Finds the best nozzle temp for layer adhesion vs. stringing vs. surface quality. Skip if the manufacturer range is very narrow (±5 °C) and you're using a well-known material family.

1. Calibration → **Temperature Calibration**
2. Set range to manufacturer min–max (e.g. 220–250 °C in 5 °C steps)
3. Print and inspect each tier:
   - Best **layer adhesion** (squeeze tiers, snap test if possible)
   - Lowest **stringing** (inspect the bridges between tiers)
   - Best **surface quality** (smooth walls, no blobbing)
4. Pick the temp that best balances all three. Record it.

> **Typical result for engineering materials:** Higher end of the range tends to win on adhesion. For PLA, the lower-mid usually wins on quality.

### 2.2 Flow Rate Calibration

**Why:** Ensures the extrusion multiplier matches the actual filament's diameter consistency and melt behavior.

1. Calibration → **Flow Rate** → run **Coarse** calibration first
2. Print the flow test squares; examine top surfaces
   - Too low: gaps between lines, rough top surface
   - Too high: ridges, bulging, squished lines
3. Set the flow rate Bambu Studio suggests, then run **Fine** calibration to narrow it down
4. Record the final flow rate value. Note: this value is relative to the parent profile — document both the absolute value and the delta from the base

### 2.3 Pressure Advance (PA) / Linear Advance

**Why:** Eliminates corner ringing and blobs by compensating for extruder pressure lag.

1. Calibration → **Pressure Advance**
2. Print the PA pattern
3. Find the line where corners are sharpest without overshooting or under-extruding
4. Record the PA value

> PA values vary significantly by material and extruder — PA12-CF will be different from PLA even on the same printer. Don't carry over values from other profiles.

### 2.4 Update the profile

After Phase 2, go back into the filament profile and update:

- Nozzle temp (from temp tower result)
- Flow rate / extrusion multiplier (from flow calibration result)
- Pressure advance value (from PA calibration result)

Save the profile. You're now ready to verify.

---

## Phase 3 — Manual Verification

Run these prints in order. Each one tests something the built-in calibration doesn't fully cover.

### 3.1 Single-wall cube / flow cube

**Purpose:** Visual check on wall thickness, layer adhesion, and surface finish.

- Print a 20 mm cube with 1 perimeter, 0 % infill, 0 top/bottom layers
- Measure wall thickness with calipers at multiple points
- Target: within ±0.05 mm of your nozzle diameter
- If walls are thick → flow too high. If thin → flow too low
- Adjust extrusion multiplier in small increments (0.01–0.02) and reprint

### 3.2 Overhang / bridge test

**Purpose:** Validates part cooling settings. Critical for complex geometry.

- Print a standard overhang test (20–70° stepped overhangs + bridge section)
- Recommended: [Overhang Test on Printables](https://www.printables.com) — any standard stepped overhang model
- Evaluate:
  - At what overhang angle do edges start to droop?
  - Does the bridge sag?
- Adjust cooling fan speed and/or print speed if needed
- Engineering materials (ABS, ASA, PA12) — drooping at 60–65° is acceptable; these can't run high fan speeds

### 3.3 Warp / adhesion test (engineering materials only — ABS, ASA, PA12-CF, PC)

**Purpose:** Confirm the plate/adhesive setup holds for real-world parts.

- Print a large flat-ish part (at least 80–100 mm on one side) or a thin-walled box
- Watch the first layer live — it should be evenly squished with no lifting at corners
- Let it print through to completion — warping usually shows up mid-print, not just at start
- If lifting occurs: check enclosure temp, add brim, check adhesive coverage, verify bed temp

### 3.4 Strength / layer adhesion test (engineering materials)

**Purpose:** Ensures the temperature setting produces real inter-layer bond strength.

- Print a small dogbone or tensile bar in the Z direction (i.e. the stress is across layers)
- Snap or bend it and assess the break:
  - Clean layer-line fracture = temp too low, poor adhesion
  - Fracture through material (not just at layers) = good
- If layer adhesion is poor: raise temp by 5 °C, reprint the test, recheck

### 3.5 Record observations

Fill in the [profile metadata template](../profiles/README.md#profile-metadata-template) with your observations from Phase 3 before moving on.

---

## Phase 4 — Finalize and Commit

### 4.1 Name the profile

Use this naming convention:

```
[Brand] [Material] [Colour/Variant] - [Nozzle size] - [Printer]
```

Examples:
```
Bambu PA12-CF Natural - 0.4 HS - H2C
eSUN ABS+ Black - 0.4 - P1S
Polymaker PC-Max White - 0.4 - H2D
Generic ABS Grey - 0.4 - All
```

Use `All` as the printer suffix only if the profile has been verified on all three printers and no per-printer overrides are needed.

### 4.2 Add profile notes

In Bambu Studio, use the **Notes** field in the filament profile to record:

```
Tuned: YYYY-MM-DD
Nozzle: [type and size]
Plate: [plate used]
Adhesive: [adhesive used, or None]
Temp tower result: [winning temp] °C
Flow calibration: [final multiplier]
Pressure advance: [PA value]
Verification prints: passed / partial / notes
```

### 4.3 Export the profile

See [Profile Import / Export Guide](bambu-profile-import-export.md) for the exact export steps.

### 4.4 Commit to GitHub

1. Place the exported `.json` file in the correct `profiles/filament/[material-family]/` folder — see [profiles/README.md](../profiles/README.md)
2. Commit with a message following this format:

```
feat(profiles): add [Brand] [Material] [Variant] profile

Printer: H2C / H2D / P1S / All
Nozzle: 0.4 mm hardened steel
Plate: Glacier / Engineering Plate
Nozzle temp: X °C
Flow rate: X
Pressure advance: X
Verified: temp tower, flow cube, overhang test, warp test
```

---

## Quick Reference: What to Record

Keep this as a checklist for each tuning session:

| Parameter | Source | Value |
|---|---|---|
| Nozzle temp | Phase 2.1 temp tower | |
| Bed temp (first layer) | Manufacturer / adjusted | |
| Bed temp (other layers) | Manufacturer / adjusted | |
| Flow rate / extrusion multiplier | Phase 2.2 flow calibration | |
| Pressure advance | Phase 2.3 PA calibration | |
| Part cooling fan | Phase 3.2 overhang test | |
| Max volumetric speed | Manufacturer / tested | |
| Plate used | Phase 0.3 | |
| Adhesive used | Phase 0.3 | |
| Drying: time + temp | Phase 0.4 | |
| Verification prints: pass/fail | Phase 3 | |

---

## When to Re-Tune

| Trigger | Action |
|---|---|
| New brand of a known material | Full Phase 0–4 |
| New colour from a same brand (same material code) | Phase 2.2 (flow only) + 3.1 verification |
| New roll, same brand and colour | Skip if last roll was good; run 3.1 if in doubt |
| After a nozzle change (same size) | Phase 2.2 + 2.3 |
| After a nozzle size change | Full Phase 2–3 |
| Print quality degraded unexpectedly | Phase 2.2 + 2.3, check filament moisture |
