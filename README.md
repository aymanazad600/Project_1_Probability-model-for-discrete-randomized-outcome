# How quickly does an average settle down?

**Halving the uncertainty in the estimated probability of heads takes four times as many flips.** I tested that prediction in Python, then compared it with a case where even 200,000 observations can leave the average unsettled.

[MATH 3030 research paper and Python appendix](Project_1.pdf) · Memorial University of Newfoundland

## One run of 10,000 flips

I simulated a fair coin and recalculated the fraction of heads after each flip. The first few flips moved the estimate sharply. By the end of the run, the line was close to 50%.

![The running proportion of heads approaches the dashed line at 0.5 over 10,000 trials.](r3.1.png)

*Figure 1. The blue line shows the estimate after each flip. The red line marks the true probability.*

## How many more flips?

A single run tells us little about how much the result varies from one experiment to the next. I repeated the simulation at several sample sizes and measured the spread of the estimates.

![Measured standard deviations align with the theoretical curve on logarithmic axes.](r32.png)

*Figure 2. The simulated spread closely follows the theoretical curve.*

For a fair coin, the standard deviation of the estimated proportion is 0.5 divided by the square root of the number of flips. At 100 flips it is **5 percentage points**. At 400 flips it falls to **2.5 points**. Doubling the number of flips would only bring it down to about 3.5 points.

## When the average keeps moving

I repeated the calculation with draws from a Cauchy distribution. Look just past 125,000 observations. After a long stretch near zero, the running average jumps again.

![A running average of 200,000 Cauchy draws shows abrupt changes even late in the experiment.](r36.png)

*Figure 3. A long, nearly flat stretch can give a false impression of stability.*

The Cauchy distribution has no finite mean. The guarantee that explains the coin experiment no longer applies. Before reporting an average, I need to understand what generated the data as well as how much I collected.

[One-in-a-hundred events](3.5.png) · [Distribution of errors](r3.3.png) · [Confidence interval coverage](r34.png)

[Ayman Azad · All projects](https://github.com/aymanazad600)
