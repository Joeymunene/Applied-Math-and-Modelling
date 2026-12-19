# Magnetic Levitation: Modelling and PID Control

![Maglev animation](media/maglev.gif)

A steel ball held in mid-air below an electromagnet. The magnet's pull grows as the gap shrinks, so the system is **open-loop unstable** and needs feedback control.

## What the notebook does

1. Models the force $F = C\,I^2/y^2$ and the ball dynamics $m\ddot y = mg - C I^2/y^2$.
2. Linearises about a 10 mm gap and finds open-loop poles at ±44 rad/s. Simulation confirms that a 0.05 mm error makes the ball snap to the magnet or fall within a fraction of a second.
3. Designs a **PID controller analytically by pole placement** (all three closed-loop poles at −60 rad/s) and checks the poles.
4. Tests it on the **nonlinear** model with a 0–2.5 A current limit and anti-windup: set-point steps, an upward tap, and an unexpected +10 g load.
5. Compares it with PD control. Without the integral term the ball sags by 0.66 mm under the extra load, while the PID returns to the set-point exactly.

| Open loop (unstable) | PID vs PD on the nonlinear model |
|---|---|
| ![](media/open_loop.png) | ![](media/pid_response.png) |

## Note on the earlier version

The earlier model had the coil force pushing *up* on a ball above the coil, with the force weakening as the ball rose. That arrangement behaves like a spring and is stable even without a controller, so the PID wasn't really needed. This version models a real attraction levitator, which is unstable on its own.

## Assumptions

The coil current is set directly by a fast amplifier (inductance neglected), the position sensor is ideal, and core saturation is ignored.

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Magnetic_Levitation.ipynb
```
