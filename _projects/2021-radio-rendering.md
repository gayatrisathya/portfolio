---
layout: project
title: Ithaca Pedestrian Bridge Truss
description: A lightweight 12 m aluminium truss footbridge designed to carry 30 kN of pedestrians with a safety factor of 2 while using as little material as possible.
technologies: [Statics, Method of joints, Unit-load method, Excel]
featured: true
image: /assets/images/image1.png
imagealt: Line drawing of the final bridge truss with its two tube sizes labelled
---

## 1. Summary and objectives

- **Goal:** a light truss that spans 12 m, holds 30 kN of people with a safety factor of 2, and sags no more than 25 mm.
- **Method:** the load is split between the two trusses (15 kN each). I found the force in every bar by balancing forces at each joint. Then I chose one tube for all tensile bars and one for all pushed bars, each sized for the worst bar in its group.
- **Result:** two aluminium tube sizes, 25.4 × 1.6 mm and 73 × 2 mm, giving 72.0 kg for both trusses.


---

## 2. Initial sketches

![All of the bridge options]({{ "/assets/images/image1.png" | relative_url }})

I chose **Option A** because compressed bars can buckle (bend sideways and collapse), and long bars buckle much more easily than short ones. In Option A the long bars are in tension, and a tensile bar cannot buckle.

---

## 3. Dimensioned drawing

![dimentions]({{ "/assets/images/image2.png" | relative_url }})

- Dimensions in mm.
- 6 panels × 2.0 m = 12.0 m span; height 2.5 m.
- Diagonal length = √(2.0² + 2.5²) = **3.20 m**, at **51.3°** (sin θ = 0.781, cos θ = 0.625).

---

## 4. Free-body diagram

![fbd]({{ "/assets/images/image3.png" | relative_url }})

By symmetry each support takes half:

```
Ay = By = (15 + 0.35) / 2 = 7.68 kN
Ax = 0   (no sideways load)
```

---

## 5. Force in every bar
### Calculator spreadsheet

All the numbers on this page can be checked with the spreadsheet calculator: https://docs.google.com/spreadsheets/d/1fkba_G2yRhCXPwgIssBlDGoFCRX7nVlK/edit?usp=sharing&ouid=117207939373022005049&rtpof=true&sd=true



- Change the yellow cells (span, height, load, tube sizes) and every bar force, safety factor, sag and mass updates automatically.
- The **Bars** tab shows the force, safety factor, sag share and mass of every bar.

At every joint, forces must balance up–down and left–right. Assume each unknown bar is in tension; a negative answer means it is compression. Using only the people load:

```
Joint L0, up–down:     7.50 − 1.25 + F(L0U1)(0.781) = 0   →  F(L0U1) = −8.00 kN  (compression)
Joint L0, left–right:  F(L0L1) + (−8.00)(0.625) = 0        →  F(L0L1) = +5.00 kN  (tension)
Joint L1, up–down:     F(L1U1) − 2.50 = 0                   →  F(L1U1) = +2.50 kN  (tension)
Joint U1, up–down:     8.00(0.781) − 2.50 − F(U1L2)(0.781) = 0  →  F(U1L2) = +4.80 kN  (tension)
```

Repeating this joint by joint gives every bar; the right half mirrors the left. The last column adds the bars' own weight (about +2%).

| Bar | Type | Length (m) | People only (kN) | With self-weight (kN) | |
|---|---|--:|--:|--:|---|
| L0–L1 | Bottom bar | 2.00 | +5.00 | +5.12 | Tension |
| L1–L2 | Bottom bar | 2.00 | +5.00 | +5.12 | Tension |
| L2–L3 | Bottom bar | 2.00 | +8.00 | +8.21 | Tension |
| L3–L4 | Bottom bar | 2.00 | +8.00 | +8.21 | Tension |
| L4–L5 | Bottom bar | 2.00 | +5.00 | +5.12 | Tension |
| L5–L6 | Bottom bar | 2.00 | +5.00 | +5.12 | Tension |
| U1–U2 | Top bar | 2.00 | -8.00 | -8.21 | Compression |
| U2–U3 | Top bar | 2.00 | -9.00 | -9.24 | Compression |
| U3–U4 | Top bar | 2.00 | -9.00 | -9.24 | Compression |
| U4–U5 | Top bar | 2.00 | -8.00 | -8.21 | Compression |
| L0–U1 | Sloped end bar | 3.20 | -8.00 | -8.20 | Compression |
| L6–U5 | Sloped end bar | 3.20 | -8.00 | -8.20 | Compression |
| L1–U1 | Vertical | 2.50 | +2.50 | +2.51 | Tension |
| L2–U2 | Vertical | 2.50 | -1.25 | -1.33 | Compression |
| L3–U3 | Vertical | 2.50 | +0.00 | -0.04 | No force |
| L4–U4 | Vertical | 2.50 | -1.25 | -1.33 | Compression |
| L5–U5 | Vertical | 2.50 | +2.50 | +2.51 | Tension |
| U1–L2 | Diagonal | 3.20 | +4.80 | +4.94 | Tension |
| U2–L3 | Diagonal | 3.20 | +1.60 | +1.65 | Tension |
| L3–U4 | Diagonal | 3.20 | +1.60 | +1.65 | Tension |
| L4–U5 | Diagonal | 3.20 | +4.80 | +4.94 | Tension |

---

## 6. Material, tubes and safety check

**Material: aluminium 6061-T6**
- Stiffness E = 69 000 MPa
- Yield strength = 276 MPa
- Density = 2 700 kg/m³
- Light and does not rust. Round tubes are equally strong in every direction, so there is no weak side to buckle toward.

**Safety factor = what the bar can hold ÷ the force in it.** Bars in tension can hold *yield strength × area*. Bars in compression can hold the *buckling load P = π²EI/L²*.

### Tube for tensile bars

```
Worst tensile bar = 8.21 kN  →  needs 2 × 8.21 = 16.4 kN
Area needed ≥ 16414 N / 276 MPa = 59 mm²
```

→ **25.4 × 1.6 mm tube**, area = 120 mm² 

### Tube for compressed bars

```
Combine the biggest push (9.24 kN) with the longest bar (3.2 m):
I needed ≥ 2 × 9240 × 3202² / (π² × 69 000) = 278,225 mm⁴
```

→ **73 × 2 mm tube**, I = 281,326 mm⁴ 

The tightest bar is the sloped end bar: P = 18.7 kN against 8.20 kN, so the safety factor is **2.28**.

| Bar | Tube (mm) | Force (kN) | Stress (MPa) | Can hold (kN) | Safety factor | Fails by |
|---|---|--:|--:|--:|--:|---|
| L0–L1 | 25.4×1.6 | +5.12 | +42.8 | 33.0 | 6.44 | yielding |
| L1–L2 | 25.4×1.6 | +5.12 | +42.8 | 33.0 | 6.44 | yielding |
| L2–L3 | 25.4×1.6 | +8.21 | +68.6 | 33.0 | 4.02 | yielding |
| L3–L4 | 25.4×1.6 | +8.21 | +68.6 | 33.0 | 4.02 | yielding |
| L4–L5 | 25.4×1.6 | +5.12 | +42.8 | 33.0 | 6.44 | yielding |
| L5–L6 | 25.4×1.6 | +5.12 | +42.8 | 33.0 | 6.44 | yielding |
| U1–U2 | 73×2 | -8.21 | -18.4 | 47.9 | 5.84 | buckling |
| U2–U3 | 73×2 | -9.24 | -20.7 | 47.9 | 5.19 | buckling |
| U3–U4 | 73×2 | -9.24 | -20.7 | 47.9 | 5.19 | buckling |
| U4–U5 | 73×2 | -8.21 | -18.4 | 47.9 | 5.84 | buckling |
| L0–U1 | 73×2 | -8.20 | -18.4 | 18.7 | 2.28 | buckling |
| L6–U5 | 73×2 | -8.20 | -18.4 | 18.7 | 2.28 | buckling |
| L1–U1 | 25.4×1.6 | +2.51 | +21.0 | 33.0 | 13.15 | yielding |
| L2–U2 | 73×2 | -1.33 | -3.0 | 30.7 | 23.08 | buckling |
| L3–U3 | 73×2 | -0.04 | -0.1 | 30.7 | 798.22 | buckling |
| L4–U4 | 73×2 | -1.33 | -3.0 | 30.7 | 23.08 | buckling |
| L5–U5 | 25.4×1.6 | +2.51 | +21.0 | 33.0 | 13.15 | yielding |
| U1–L2 | 25.4×1.6 | +4.94 | +41.3 | 33.0 | 6.69 | yielding |
| U2–L3 | 25.4×1.6 | +1.65 | +13.8 | 33.0 | 20.07 | yielding |
| L3–U4 | 25.4×1.6 | +1.65 | +13.8 | 33.0 | 20.07 | yielding |
| L4–U5 | 25.4×1.6 | +4.94 | +41.3 | 33.0 | 6.69 | yielding |

---

## 7. The Unit Load Method

1. Use the real bar forces **N** from Section 5.
2. Remove the loads and put a load of **1** at the midspan joint L3. Find the force **n** in each bar the same way (each support takes 0.5).
3. For each bar compute **N × n × L / (A × E)**, then add them all up.

```
sag = Σ N·n·L / (A·E)
    = 8.4 mm (tensile bars) + 3.5 mm (compressed bars)
    = 11.9 mm  ≤ 25 mm  
```

Example, bar L2–L3: 8210 N × 0.8 × 2000 mm / (120 mm² × 69 000 MPa) = 1.59 mm

| Bar | N (kN) | n | L (m) | A (mm²) | Sag share (mm) |
|---|--:|--:|--:|--:|--:|
| L0–L1 | +5.12 | +0.40 | 2.00 | 120 | 0.50 |
| L1–L2 | +5.12 | +0.40 | 2.00 | 120 | 0.50 |
| L2–L3 | +8.21 | +0.80 | 2.00 | 120 | 1.59 |
| L3–L4 | +8.21 | +0.80 | 2.00 | 120 | 1.59 |
| L4–L5 | +5.12 | +0.40 | 2.00 | 120 | 0.50 |
| L5–L6 | +5.12 | +0.40 | 2.00 | 120 | 0.50 |
| U1–U2 | -8.21 | -0.80 | 2.00 | 446 | 0.43 |
| U2–U3 | -9.24 | -1.20 | 2.00 | 446 | 0.72 |
| U3–U4 | -9.24 | -1.20 | 2.00 | 446 | 0.72 |
| U4–U5 | -8.21 | -0.80 | 2.00 | 446 | 0.43 |
| L0–U1 | -8.20 | -0.64 | 3.20 | 446 | 0.55 |
| L6–U5 | -8.20 | -0.64 | 3.20 | 446 | 0.55 |
| L1–U1 | +2.51 | +0.00 | 2.50 | 120 | 0.00 |
| L2–U2 | -1.33 | -0.50 | 2.50 | 446 | 0.05 |
| L3–U3 | -0.04 | +0.00 | 2.50 | 446 | 0.00 |
| L4–U4 | -1.33 | -0.50 | 2.50 | 446 | 0.05 |
| L5–U5 | +2.51 | +0.00 | 2.50 | 120 | 0.00 |
| U1–L2 | +4.94 | +0.64 | 3.20 | 120 | 1.23 |
| U2–L3 | +1.65 | +0.64 | 3.20 | 120 | 0.41 |
| L3–U4 | +1.65 | +0.64 | 3.20 | 120 | 0.41 |
| L4–U5 | +4.94 | +0.64 | 3.20 | 120 | 1.23 |
| **Total** | | | | | **11.93** |

---

## 8. Total mass

Mass = density × area × length

```
Tensile bars:   29.8 m × 0.323 kg/m = 9.6 kg
Compressed bars:   21.9 m × 1.204 kg/m = 26.4 kg
One truss:     36.0 kg
Both trusses:  2 × 36.0 = 72.0 kg
```

- Self-weight is 0.35 kN per truss, about 2.4% of the people load.
- The deck, cross-beams and bolts are not included.

---

## 9. Design iterations

| # | What changed | Tubes (mm) | Mass (kg) | Sag (mm) | Safety factor |
|---|---|---|--:|--:|--:|
| 1 | Steel, one tube size for every bar | 60.3×1.6 | 239.5 | 3.2 | 2.82 |
| 2 | Aluminium, one tube size for every bar | 73×2 | 124.6 | 5.9 | 2.24 |
| 3 | Aluminium, one tube for tensile bars and one for compressed bars | 25.4×1.6, 73×2 | 72.0 | 11.9 | 2.28 |

- Switching to aluminium halved the weight.
- Using a small tube for the tensile bars (they only need a little area) cut it nearly in half again.

### Other shapes checked with the same two-tube method (2.5 m tall)

| Shape | Bars | Mass (kg) | Sag (mm) | Safety factor |
|---|--:|--:|--:|--:|
| A: diagonals slope down to the middle, 6 panels (chosen) | 21 | 72.0 | 11.9 | 2.28 |
| A: same shape, 4 panels of 3 m | 13 | 64.1 | 11.5 | 2.56 |
| B: diagonals slope up to the middle, 6 panels | 21 | 81.4 | 16.5 | 2.27 |
| C: zig-zag, no verticals, 6 panels | 23 | 62.1 | 15.0 | 2.04 |

Two shapes came out a little lighter. I kept **Option A with 6 panels** because:
- cross-beams every 2 m (instead of 3 m) mean a lighter deck,
- the zig-zag shape has almost no safety margin left (2.04),
- Option A's forces are easy to check by hand.

---

## 10. Final design and recommendations

![Final design]({{ "/assets/images/final.svg" | relative_url }})

| Tag | Tube | Used for |
|---|---|---|
| A | 25.4 × 1.6 mm, aluminium 6061-T6 | All tensile bars |
| B | 73 × 2 mm, aluminium 6061-T6 | All compressed bars |

Two identical trusses, 2 m apart.

**Recommendations**
- Use bolt for connencting joints rather than welding them together as the welding will weaken the aluminium.
- Add cross-bars between the two trusses at the top joints so the compressed top bars can't bend sideways.
- Re-check the design once the deck weight is known.
- The long 25.4 mm diagonals are thin for their length; a slightly bigger tube would make them sturdier for a small weight increase.

---

