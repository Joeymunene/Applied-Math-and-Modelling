# Antenna Radiation Patterns: Dipoles and Phased Arrays

![Phased array beam steering](media/beam_steering.gif)

Far-field radiation patterns computed from antenna theory and checked against textbook values.

## What the notebook does

* **Dipoles of any length:** pattern $F(\theta)=\dfrac{\cos(\tfrac{kL}{2}\cos\theta)-\cos(\tfrac{kL}{2})}{\sin\theta}$, directivity by numerical integration, half-power beamwidth, and radiation resistance (both at the current maximum and at the feed).
* **Phased arrays** of half-wave dipoles: pattern multiplication (element × array factor), electronic beam steering with a progressive phase shift, and grating lobes.
* An animation of an 8-element array scanning its beam.

## Checks (all pass)

| Quantity | Textbook | Computed |
|---|---|---|
| Short dipole directivity | 1.5 (1.76 dBi) | 1.500 |
| Half-wave dipole directivity | 1.64 (2.15 dBi) | 1.641 |
| Half-wave radiation resistance | 73.1 Ω | 73.13 Ω |
| Half-wave beamwidth | 78° | 78.1° |
| Short dipole feed resistance | 20π²(L/λ)² | matches to < 1 % |

![Dipole patterns](media/dipole_patterns.png)
![Array patterns](media/array_patterns.png)

## Findings

* The most directive single dipole is L ≈ 1.25λ (5.2 dBi). Longer dipoles split into several lobes.
* Each time the number of array elements doubles, directivity rises by about 3 dB: 6.0 → 9.2 → 12.4 → 15.4 dBi for N = 2, 4, 8 and 16.
* Once the spacing is too large, so that d(1 + |cos φ₀|) ≥ λ, a second full-size beam (a grating lobe) appears. That is why arrays use d ≈ λ/2.

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Antenna_Radiation_Patterns.ipynb
```
