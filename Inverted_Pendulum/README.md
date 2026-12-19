# Inverted Pendulum on a Cart: Modelling and LQR Control

![LQR-balanced inverted pendulum](media/inverted_pendulum.gif)

A pendulum hinged on a cart, balanced upright by pushing the cart. This is a classic unstable, underactuated control problem.

## What the notebook does

1. Derives the **nonlinear equations of motion** with Lagrangian mechanics.
2. Linearises about upright and **checks the A and B matrices against a numerical Jacobian** of the nonlinear model (they agree to 10⁻¹¹).
3. Uses closed-loop eigenvalues and simulation to show why **P-only** control on the angle is unstable, and why **PD** on the angle balances the pendulum but lets the cart run away.
4. Designs a full-state **LQR** controller (`scipy.linalg.solve_continuous_are`) and tests it on the **nonlinear** model with a ±20 N actuator limit, position commands and a disturbance tap.
5. Sweeps the initial tilt to find how far the controller can recover from.

![LQR response](media/lqr_response.png)

## Key results (M = 0.5 kg, m = 0.2 kg, l = 0.3 m)

* Open-loop unstable pole at +5.6 s⁻¹: a small tilt doubles about every 0.12 s.
* LQR closed-loop poles are −12.3 ± 0.9j and −1.35 ± 1.05j.
* It moves the cart 1 m and back, rejects a tap, and peaks at 15.5 N (under the 20 N limit).
* It recovers from initial tilts of up to **57°** on the nonlinear model, far outside the small-angle range of the linear design.

| Controller | Angle | Cart | Works? |
|---|---|---|---|
| P on angle | lightly damped swing, slowly unstable | uncontrolled | ✗ |
| PD on angle | settles | runs away | ✗ |
| LQR (full state) | settles | tracks the reference | ✓ |

## Run

```bash
pip install -r ../requirements.txt
jupyter lab Inverted_Pendulum.ipynb
```
