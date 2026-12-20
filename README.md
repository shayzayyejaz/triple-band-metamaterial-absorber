# Triple-Band Metamaterial Absorber (CST)

Design and full-wave simulation of a **single meta-atom that absorbs strongly at three separate frequencies** in the 4–18 GHz band, using a toothed-wheel (slotted disk) resonator on FR-4. Modelled in CST Microwave Studio.

> Complex Engineering Problem for *Electromagnetic Waves (EE471)* at GIKI, Fall 2023. Team project.

| S-parameters | Absorbance |
|---|---|
| ![](images/s_parameters.png) | ![](images/absorbance.png) |

## Design

| Parameter | Value |
|---|---|
| Unit-cell period *p* | 19 mm |
| Disk radius *r* | 6.5 mm |
| Slot length *h* | 5.5 mm |
| Line width *w* | 0.8 mm |
| Substrate | FR-4, 0.8 mm (loss tangent 0.02) |
| Metal | Copper, 35 µm, both sides |

A copper ground plane stops transmission, so absorption is A = 1 − |S11|². The slotted disk supports three resonances, and each one shows up as a dip in S11 and a peak in absorbance.

## What's in the study

- Unit-cell simulation of the meta-atom
- Sweeps of the incidence angle θ, plotted as a colour map of S11 against angle
- Parametric study of radius, slot length and line width
- A modified design that evens out the three absorption peaks

Applications include multispectral imaging, sensing and energy harvesting.

## Files

| Path | What it is |
|---|---|
| `cst/absorber.cst` | CST Studio project (open with CST Studio Suite 2020 or later) |
| `docs/report.pdf` | Report |
| `docs/slides.pdf` | Presentation |

**Tools:** CST Microwave Studio
