# How quickly does an average settle down?

A fair coin has a 50% chance of heads. If you flip it 100 times, how close should the observed proportion be to 50%? What changes when the outcome you care about occurs only once in a hundred trials?

I explored these questions in a mathematical inquiry project at Memorial University of Newfoundland. I used Monte Carlo simulation in Python to compare repeated trials with the predictions of probability theory.

**[Read the study](Project_1.pdf)** · [Simulation code in the appendix](Project_1.pdf#page=13) · [Rare-event example](3.5.png)

## What the simulations show

For independent trials with success probability *p*, the standard deviation of the sample proportion is √(p(1 − p)/n). **Halving that uncertainty takes four times as many observations.** For a fair coin, the standard deviation falls from 5 percentage points at 100 flips to 2.5 points at 400 flips.

![The simulated standard deviation closely follows the theoretical inverse square root curve.](r32.png)

| Question | What to look for |
| --- | --- |
| [Does the average settle near 0.5?](r3.1.png) | Early swings become smaller as the sample grows. |
| [What does the error look like?](r3.3.png) | The normalized errors approach a bell-shaped distribution. |
| [How often do 95% intervals cover the true value?](r34.png) | Coverage varies with sample size and approaches the nominal rate. |
| [What if the event is rare?](3.5.png) | At a 1% event rate, a few early observations can move the estimate considerably relative to the true rate. |
| [When can averaging fail?](r36.png) | The Cauchy distribution has no finite mean. Even a long run can show large jumps. |

## Why this matters

A rate based on a small sample can move sharply even when the underlying process is stable. When comparing two rates, I would show the sample sizes and uncertainty alongside the percentages.

The [final report](Project_1.pdf) contains the derivations and NumPy examples. The earlier proposal records the original questions. The completed study focuses on convergence and uncertainty.

[More projects by Ayman Azad](https://github.com/aymanazad600)
