# Intro to PK Modeling in Python: Hands-On Mini Lab

## Goal
Estimate a simple one-compartment elimination model from synthetic concentration-time data.

## Model
For IV bolus:
C(t) = C0 * exp(-k * t)
Half-life:
t_half = ln(2) / k

```python
import numpy as np
from scipy.optimize import curve_fit

t = np.array([0, 1, 2, 4, 6, 8, 12], dtype=float)
obs = np.array([12.0, 9.8, 8.1, 5.9, 4.3, 3.2, 1.8])

def one_comp(t, C0, k):
    return C0 * np.exp(-k*t)

params, _ = curve_fit(one_comp, t, obs, p0=[12, 0.2])
C0_hat, k_hat = params
half_life = np.log(2) / k_hat

print({"C0": C0_hat, "k": k_hat, "half_life_h": half_life})
```

## Practical readout
- A single parameter k provides a transparent first-pass elimination view.
- Use residual checks before applying to decision workflows.

## Caveats
- Real PK often needs multi-compartment models.
- Sampling schedule strongly affects parameter stability.

## Next step
Add bootstrap confidence intervals for k and half-life.

## Where to Learn Next
If you want to apply these methods in structured pharma projects, compare self-paced paths in [Capsule Courses](https://www.pharmaleap.in/courses) and cohort-based mentoring in [Live Courses](https://www.pharmaleap.in/live-classes).
