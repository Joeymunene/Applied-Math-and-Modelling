# Damped, Driven Harmonic Oscillator

![Spring–mass animation](media/oscillator.gif)

A mass on a spring with a damper, pushed by a sinusoidal force:

$$m\ddot x + b\dot x + kx = F_0\cos\omega t$$

## What the notebook does

* Derives the equation of motion and its exact solution (transient + steady state, with the correct phase *lag*).
* Solves it numerically (`scipy.integrate.solve_ivp`) and **checks the numerical result against the exact solution**. The maximum error is 6 × 10⁻¹¹ m.
* Plots resonance curves (amplitude and phase vs driving frequency) for damping ratios from 0.05 to 1, and confirms them by simulating 23 different driving frequencies.
* Checks the **energy balance**: work done by the drive = change in stored energy + energy dissipated by the damper.
* Animates the spring, the mass and the forces acting on it.

| Response (transient + steady state) | Resonance curves |
|---|---|
| ![](media/response.png) | ![](media/resonance.png) |

## Key results (m = 1 kg, k = 9 N/m, b = 0.5 N·s/m, F₀ = 1.5 N, ω = 2.5 rad/s)

* ω₀ = 3 rad/s, damping ratio ζ = 0.083 (lightly damped), transient time constant 1/γ = 4 s.
* Steady-state amplitude X = 0.497 m, lagging the drive by 24.4°. That is about 3× the static deflection F₀/k.

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Damped_Forced_Oscillator.ipynb
```
