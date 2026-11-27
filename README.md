# American options

American options priced by Monte Carlo with Longstaff-Schwartz, to find out when
exercising early actually pays.

## Why I built this

In class we learn that an American call on a stock that pays no dividend should
never be exercised early, even deep in the money: the option is always worth more
alive than the S - K you get by exercising it. For a put it is the opposite. Deep
in the money, exercising early can be the right move, but nobody gives you the
rule for when. I wanted a pricer that tells me.

![The backward pass, one exercise date per frame](figures/lsm_backward.gif)

Each frame is one date, walking back from expiry. The green dots are what holding
on paid on each simulated path, the dark curve is a regression through them (the
value of waiting), and the orange line is what exercising pays now. Where the
orange line is above the curve, you exercise.

## What it found

| Option | Answer |
|---|---|
| Call, no dividend | Almost never exercised (0.35% of paths, regression noise). Price 4.394 against 4.396 for the European. The class rule holds. |
| Call, 10% dividend yield | Exercised early on a third of the paths. Worth 2.470 against 2.262 for the European. |
| Put, S0 = 36, K = 40, 20% vol, 6% rate, 1 year | Exercise once the stock falls below 33.8 at the start of the year, 34.4 at mid-year, 36.0 one month before expiry. The early exercise right is worth 0.63. |

So for a put, the deeper in the money and the closer to expiry, the sooner you
take the money. Far from expiry there is still time for the stock to fall further,
so waiting is worth more.

> [!IMPORTANT]
> Checked on all 20 put cases of the original paper: every price lands within
> about one standard error of a binomial tree exercising on the same dates.
> Largest gap 0.012, against a standard error of 0.023. `python scripts/validate.py`
> rebuilds the table.

## How it works

```mermaid
flowchart LR
    A[Simulate 100,000 paths] --> B[At expiry, cash flow = payoff]
    B --> C[Step back one date]
    C --> D[Regress discounted cash flows on spot, in-the-money paths only]
    D --> E{Exercise value above the fit?}
    E -- yes --> F[Cash flow = exercise now]
    E -- no --> G[Keep the later cash flow]
    F --> H{Back at the first date?}
    G --> H
    H -- no --> C
    H -- yes --> I[Price = mean discounted cash flow]
    classDef sim fill:#2a9d8f,color:#fff,stroke:#264653
    classDef fit fill:#264653,color:#fff,stroke:#264653
    classDef out fill:#e76f51,color:#fff,stroke:#264653
    class A,B sim
    class C,D,E,F,G,H fit
    class I out
```

A simulated path only knows its own future, not the average over every future
starting from the same spot. The trick is to use the other paths: on each date,
the regression across all in-the-money paths estimates the value of waiting.

![LSM price against path count, and the exercise boundary](figures/lsm.png)

I price it twice. **In-sample**, the same paths fit the regressions and get
priced, which flatters the rule a little. **Out-of-sample**, the fitted rule runs
on 100,000 fresh paths, which gives a lower bound since no rule beats the optimal
one. Both land on the tree.

<details>
<summary><b>All the checks</b></summary>

| Check | Result |
|---|---|
| 20 put cases of the paper against a tree on the same dates | all within about one standard error |
| The paper's 8 path worked example | 0.1144, same exercise dates path by path |
| European payoff on the same paths | within its error bar of Black-Scholes |
| Out-of-sample across 10 seeds | does not average above the tree |
| Laguerre basis instead of powers | same price within 0.03 |
| 16 times the paths | standard error divided by 4 |

K = 40, r = 6%, 50 exercise dates per year, 100,000 paths, cubic in S / K.

| S0 | sigma | T | European | American tree | Bermudan tree | LSM in | LSM out | s.e. |
|---|---|---|---|---|---|---|---|---|
| 36 | 0.2 | 1 | 3.844 | 4.487 | 4.478 | 4.483 | 4.472 | 0.009 |
| 36 | 0.2 | 2 | 3.763 | 4.848 | 4.840 | 4.831 | 4.839 | 0.011 |
| 36 | 0.4 | 1 | 6.711 | 7.109 | 7.101 | 7.120 | 7.094 | 0.019 |
| 36 | 0.4 | 2 | 7.700 | 8.514 | 8.507 | 8.511 | 8.519 | 0.023 |
| 38 | 0.2 | 1 | 2.852 | 3.257 | 3.250 | 3.254 | 3.241 | 0.009 |
| 38 | 0.2 | 2 | 2.991 | 3.751 | 3.745 | 3.745 | 3.742 | 0.011 |
| 38 | 0.4 | 1 | 5.834 | 6.155 | 6.148 | 6.161 | 6.149 | 0.019 |
| 38 | 0.4 | 2 | 6.979 | 7.675 | 7.668 | 7.678 | 7.671 | 0.022 |
| 40 | 0.2 | 1 | 2.066 | 2.320 | 2.314 | 2.317 | 2.314 | 0.009 |
| 40 | 0.2 | 2 | 2.356 | 2.890 | 2.885 | 2.885 | 2.880 | 0.011 |
| 40 | 0.4 | 1 | 5.060 | 5.318 | 5.312 | 5.323 | 5.316 | 0.018 |
| 40 | 0.4 | 2 | 6.326 | 6.923 | 6.917 | 6.922 | 6.920 | 0.022 |
| 42 | 0.2 | 1 | 1.465 | 1.621 | 1.617 | 1.618 | 1.622 | 0.008 |
| 42 | 0.2 | 2 | 1.841 | 2.217 | 2.213 | 2.215 | 2.204 | 0.010 |
| 42 | 0.4 | 1 | 4.379 | 4.588 | 4.583 | 4.592 | 4.588 | 0.017 |
| 42 | 0.4 | 2 | 5.736 | 6.250 | 6.245 | 6.255 | 6.246 | 0.021 |
| 44 | 0.2 | 1 | 1.017 | 1.113 | 1.110 | 1.111 | 1.114 | 0.007 |
| 44 | 0.2 | 2 | 1.429 | 1.693 | 1.690 | 1.687 | 1.683 | 0.009 |
| 44 | 0.4 | 1 | 3.783 | 3.953 | 3.948 | 3.955 | 3.959 | 0.016 |
| 44 | 0.4 | 2 | 5.202 | 5.647 | 5.642 | 5.647 | 5.638 | 0.021 |

The target is the Bermudan tree, since both exercise on the same 50 dates a year.
The American tree is 0.003 to 0.009 higher: that is the value of exercising
between dates, not an error in the simulation.

</details>

<details>
<summary><b>The maths, step by step</b></summary>

The stock follows geometric Brownian motion under the risk neutral measure,
simulated exactly between dates:

```
S(t + dt) = S(t) * exp((r - q - sigma^2 / 2) * dt + sigma * sqrt(dt) * Z),   Z ~ N(0, 1)
```

With M exercise dates t_k = k * T / M:

```
cash flow at T          = payoff(S_T)
for k = M-1 down to 1:
    cash flow          <- cash flow * e^(-r * dt)            now valued at t_k
    on in-the-money paths, fit  cash flow ~ b0 + b1 x + b2 x^2 + b3 x^3,   x = S(t_k) / K
    continuation(S)     = b0 + b1 x + b2 x^2 + b3 x^3
    if payoff(S(t_k)) > continuation(S(t_k)):  cash flow <- payoff(S(t_k))
price                   = mean(cash flow * e^(-r * dt))
```

- Only in-the-money paths go in the regression: they are the only ones with a
  decision to make.
- The target is the realised cash flow, not the previous fit, so one date's
  error does not pile into the next.
- Working in S / K keeps x^3 near 1 instead of 64,000, so the least squares stay
  well conditioned.

</details>

## Layout

```
src/american_options/   lsm.py (the pricer), tree.py (the reference), black_scholes.py
tests/                  16 checks
scripts/                the validation table, the figure and the animation
figures/                the images shown here
```

## Run it

```bash
pip install -e ".[test]"
python -m pytest -q                  # 16 checks
python scripts/validate.py           # the 20 case table
python scripts/plot_lsm.py           # figures/lsm.png
python scripts/animate_lsm.py        # figures/lsm_backward.gif
```

```python
from american_options.lsm import price_american

res = price_american(S0=36, K=40, T=1, r=0.06, sigma=0.2, kind="put")
res.out_of_sample.price      # about 4.47
```

Longstaff, F. and Schwartz, E. (2001), Valuing American Options by Simulation: A
Simple Least-Squares Approach, Review of Financial Studies 14(1).

---

Author: Georges Al Haddad
