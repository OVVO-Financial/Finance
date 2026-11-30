# Black-Scholes in Partial Moments

Traditionally, the Black-Scholes formula relies on a dual-measure framework. While $N(d_2)$ represents the probability that an option expires in-the-money under the standard risk-neutral measure $\mathbb{Q}$ (using cash as the numeraire), $N(d_1)$ represents that exact same probability under the "share measure" (using the underlying asset as the numeraire).

The partial moments approach eliminates this measure change, grounding the entire framework in a single risk-neutral distribution of terminal prices ($S_T$):
* $N(d_2)$ emerges naturally as the degree-0 upper partial moment; the raw risk-neutral probability that $S_T > K$.
* $N(d_1)$ is reconstructed without changing the numeraire, using a combination of the degree-1 and degree-0 moments to capture the asset's conditional expectation. When you combine these components to price an option, the degree-0 terms neatly cancel out. This reduces the final call and put prices to simply the discounted degree-1 upper and lower partial moments ($UPM_1$ and $LPM_1$).

The primary advantage of this single-measure formulation is its universality. Because it relies purely on the mathematical definition of partial moments rather than a specific stochastic process, no symmetry, lognormality, or constant volatility is required for these pricing identities to hold. They apply to any arbitrary terminal distribution. (The lognormal distribution generated in the Python example below is used solely to replicate and benchmark against standard Black-Scholes).


## Installation

```bash
pip install ovvo-nns numpy
```

## Python Example

```python
"""Black-Scholes in partial moments, with ovvo-nns.

Under the risk-neutral measure Q, with forward F0 = S0 * exp((r - q) * T):

    N(d2) = upm(0, K, S_T)
    N(d1) = (upm(1, K, S_T) + K * upm(0, K, S_T)) / F0
    C0    = exp(-r T) * upm(1, K, S_T)
    P0    = exp(-r T) * lpm(1, K, S_T)
    Delta = exp(-r T) * (upm(1, K, S_T) + K * upm(0, K, S_T)) / S0 = exp(-q T) * N(d1)

S_T is the Black-Scholes risk-neutral lognormal on a fine quantile grid, so the
output is the same on every run.

Requires: pip install ovvo-nns numpy
"""

from statistics import NormalDist

import numpy as np
from nns import lpm, upm

N = NormalDist()


def risk_neutral_terminal_prices(S0, r, q, sigma, T, n=400_000):
    """Black-Scholes S_T under Q on a midpoint grid (population mean = F0)."""
    F0 = S0 * np.exp((r - q) * T)
    z = np.array([N.inv_cdf((i - 0.5) / n) for i in range(1, n + 1)])
    return F0 * np.exp(-0.5 * sigma**2 * T + sigma * np.sqrt(T) * z)


def black_scholes(S0, K, r, q, sigma, T):
    d1 = (np.log(S0 / K) + (r - q + 0.5 * sigma**2) * T) / (sigma * np.sqrt(T))
    d2 = d1 - sigma * np.sqrt(T)
    call = S0 * np.exp(-q * T) * N.cdf(d1) - K * np.exp(-r * T) * N.cdf(d2)
    put = K * np.exp(-r * T) * N.cdf(-d2) - S0 * np.exp(-q * T) * N.cdf(-d1)
    return d1, d2, call, put


def check(S0, K, r, q, sigma, T):
    F0 = S0 * np.exp((r - q) * T)
    disc_r, disc_q = np.exp(-r * T), np.exp(-q * T)
    d1, d2, bs_call, bs_put = black_scholes(S0, K, r, q, sigma, T)

    S = risk_neutral_terminal_prices(S0, r, q, sigma, T)
    upm0, upm1, lpm1 = upm(0, K, S), upm(1, K, S), lpm(1, K, S)

    rows = [
        ("N(d2)  vs upm(0,K,S)", N.cdf(d2), upm0),
        ("N(d1)  vs (upm(1,K,S) + K*upm(0,K,S)) / F0", N.cdf(d1), (upm1 + K * upm0) / F0),
        ("call   vs exp(-rT)*upm(1,K,S)", bs_call, disc_r * upm1),
        ("put    vs exp(-rT)*lpm(1,K,S)", bs_put, disc_r * lpm1),
        ("parity vs S0*exp(-qT) - K*exp(-rT)", S0 * disc_q - K * disc_r, disc_r * (upm1 - lpm1)),
        ("delta  vs exp(-rT)*(upm(1)+K*upm(0))/S0", disc_q * N.cdf(d1), disc_r * (upm1 + K * upm0) / S0),
    ]

    print(f"S0={S0} K={K} r={r} q={q} sigma={sigma} T={T}   (F0 = {F0:.4f})")
    print(f"  {'':<46} {'B-S':>9}  {'NNS':>9}")
    for name, bs, pm in rows:
        print(f"  {name:<46} {bs:9.4f}  {pm:9.4f}")
        assert abs(bs - pm) < 1e-3, f"{name}: {bs} != {pm}"
    print()
    return S


def strike_ladder(S, S0, r, q, sigma, T, strikes):
    """Price a whole strike ladder with one upm/lpm call each (vector of targets)."""
    disc_r = np.exp(-r * T)
    calls = disc_r * np.asarray(upm(1, strikes, S))
    puts = disc_r * np.asarray(lpm(1, strikes, S))
    print(f"Strike ladder, S0={S0} r={r} q={q} sigma={sigma} T={T}")
    print(f"  {'K':>6}  {'B-S call':>9}  {'NNS call':>9}  {'B-S put':>9}  {'NNS put':>9}")
    for K, c, p in zip(strikes, calls, puts):
        _, _, bs_call, bs_put = black_scholes(S0, K, r, q, sigma, T)
        print(f"  {K:6.0f}  {bs_call:9.4f}  {c:9.4f}  {bs_put:9.4f}  {p:9.4f}")
        assert abs(bs_call - c) < 1e-3 and abs(bs_put - p) < 1e-3
    print()


if __name__ == "__main__":
    S = check(S0=100, K=100, r=0.05, q=0.00, sigma=0.50, T=1.0)
    check(S0=100, K=110, r=0.05, q=0.02, sigma=0.30, T=0.75)
    strike_ladder(S, S0=100, r=0.05, q=0.00, sigma=0.50, T=1.0,
                  strikes=np.arange(70.0, 140.0, 10.0))
    print("All identities hold to 1e-3.")
```

## Results

```text
S0=100 K=100 r=0.05 q=0.0 sigma=0.5 T=1.0   (F0 = 105.1271)
                                                       B-S        NNS
  N(d2)  vs upm(0,K,S)                              0.4404     0.4404
  N(d1)  vs (upm(1,K,S) + K*upm(0,K,S)) / F0        0.6368     0.6368
  call   vs exp(-rT)*upm(1,K,S)                    21.7926    21.7925
  put    vs exp(-rT)*lpm(1,K,S)                    16.9155    16.9155
  parity vs S0*exp(-qT) - K*exp(-rT)                4.8771     4.8770
  delta  vs exp(-rT)*(upm(1)+K*upm(0))/S0           0.6368     0.6368

S0=100 K=110 r=0.05 q=0.02 sigma=0.3 T=0.75   (F0 = 102.2755)
                                                       B-S        NNS
  N(d2)  vs upm(0,K,S)                              0.3408     0.3408
  N(d1)  vs (upm(1,K,S) + K*upm(0,K,S)) / F0        0.4402     0.4402
  call   vs exp(-rT)*upm(1,K,S)                     7.2560     7.2560
  put    vs exp(-rT)*lpm(1,K,S)                    14.6962    14.6962
  parity vs S0*exp(-qT) - K*exp(-rT)               -7.4402    -7.4402
  delta  vs exp(-rT)*(upm(1)+K*upm(0))/S0           0.4337     0.4337

Strike ladder, S0=100 r=0.05 q=0.0 sigma=0.5 T=1.0
       K   B-S call   NNS call    B-S put    NNS put
      70    38.1162    38.1161     4.7023     4.7023
      80    31.7925    31.7924     7.8909     7.8909
      90    26.3727    26.3726    11.9834    11.9834
     100    21.7926    21.7925    16.9155    16.9155
     110    17.9623    17.9622    22.5976    22.5976
     120    14.7833    14.7833    28.9309    28.9309
     130    12.1591    12.1590    35.8189    35.8189

All identities hold to 1e-3.
```
