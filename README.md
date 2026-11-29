# High-precision-axial-setup-design
Parametric Fusion design of a modular rotor test rig with a swappable 40–70 mm load, ±0.1 mm concentricity target, GD&amp;T drawings and STEP models.
**# Modular High-Precision Rotor Test Rig

A vertical test rig that holds a swappable load (40 to 70 mm in each direction) between two bearings and keeps the top and bottom axes within ±0.1 mm. I designed it in Autodesk Fusion as a parametric model: change three numbers and the whole assembly resizes.

![Section view of the assembly at 70 mm](images/section_70.png)

## What it does

The rig is built to study how mass and centre of gravity affect rotation. The rotor has three parts: Part 1 at the top, the Load in the middle and Part 2 at the bottom. Only the Load changes between tests. Everything else stays the same, and the alignment has to survive every swap.

## Key numbers

| | |
|---|---|
| Target concentricity | 0.2 mm total (±0.1 mm) |
| Predicted axis offset | about 0.06 mm statistical, 0.17 mm worst case |
| Load range | 40 to 70 mm in width, depth and height |
| Components | 12 (plus 16 screws) |
| Sizes checked in CAD | 40, 55 and 70 mm, no interference at any size |

The tolerance figures are predictions from the drawings. I have not built or measured a prototype.

## How the design works

1. **Part 1 and Part 2 are the same part.** Each has a Ø16 spigot on one side and a bearing seat and stub on the other, all turned in one setup, so the two diameters share one axis. The part is used twice, once flipped.
2. **One bore locates the Load.** A single Ø16 H7 bore runs through the Load and both spigots enter it. The M5 screws only clamp; they never locate.
3. **The frame is two plates and four ground posts.** The posts sit in Ø16 H7 pockets. The width is fixed for the biggest load, and only the post length changes with the load height.
4. **One bearing is fixed and one floats.** A wave spring preloads the top bearing, which removes clearance and takes up small length differences.
5. **Critical features are cut in one setup.** In each plate, the bearing pocket and the post pockets are machined together.

## The parametric model

| Parameter | Meaning |
|---|---|
| `Load_W`, `Load_D`, `Load_H` | Load width, depth and height (40 to 70 mm) |
| `Gap_G = Load_H + 24 mm` | Distance between the two plates' inner faces |
| `Post_L = Load_H + 30 mm` | Post length |

All 12 components are located with 11 rigid joints, with the bottom plate fixed. The Fusion file has three configurations (H_40, H_55 and H_70).

## Parts

| Part | Qty | Material | Notes |
|---|---|---|---|
| Rotor end (Part 1 and 2) | 2 | EN8 / C45 steel | Ø16 h6 spigot, Ø12 h6 seat, Ø10 h7 stub |
| Load | 1 | Al 6061-T6 | Ø16 H7 through-bore, M5 tapped holes at each end |
| Frame plate | 2 | Al 6061-T651 | 150 × 150 × 15 mm, bearing and post pockets |
| Post | 4 | EN8 / C45 ground bar | Ø16 h6, 70, 85 or 100 mm long |
| Bearing 6001-2Z | 2 | Bearing steel | 12 × 28 × 8 mm |
| Wave spring | 1 | Spring steel | about Ø27 × Ø22, 1.5 mm working height |

## Changing the load

1. Remove the four top screws.
2. Lift off the top plate (the top bearing stays on the stub).
3. Lift out the rotor.
4. Unscrew the eight rotor screws and swap the Load.
5. Reassemble in reverse order.

## Repository contents

```
cad/         STEP models of the assembly at 40, 55 and 70 mm
drawings/    PDF drawings: rotor end, Load, bottom plate, top plate, post
docs/        Design document
images/      Section views
```

## Assumptions and limits

- Maximum load 3 kg at 1500 rpm with a 5 mm centre-of-gravity offset (about 370 N of unbalance).
- The encoder (top) and the motor (bottom) are not modelled. Each shaft end protrudes 14 mm through its plate as the interface.
- The frame rests on its flat bottom face, and the table or motor mount is assumed to clear the bottom shaft end.
- The bearing and the wave spring are simple stand-in models in the CAD.
- No finite element analysis and no physical test yet.

## Author

Karthik Dulla**
