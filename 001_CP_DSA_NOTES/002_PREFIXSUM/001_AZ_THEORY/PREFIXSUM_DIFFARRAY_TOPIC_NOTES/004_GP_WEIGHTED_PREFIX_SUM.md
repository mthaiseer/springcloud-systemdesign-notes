# GP weighted prefix queries

[← Previous: AP weighted prefix queries](003_AP_WEIGHTED_PREFIX_SUM.md) · [Course index](README.md) · [Next: Prefix state — Contiguous Array →](005_PREFIX_STATE_CONTIGUOUS_ARRAY.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [5. GP on Prefix Sum — Geometric Weighted Query](#5-gp-on-prefix-sum--geometric-weighted-query)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Shift the exponent](#step-1--shift-the-exponent)
  - [Step 2 — Precompute the transformed prefix](#step-2--precompute-the-transformed-prefix)
  - [Important modular condition](#important-modular-condition)
  - [Step 3 — Dry run](#step-3--dry-run)
  - [C++ modulo prime](#c-modulo-prime)
  - [Complexity](#complexity)

---

# 5. GP on Prefix Sum — Geometric Weighted Query

## Prerequisites

- Ordinary prefix sums.
- GP weights and exponent rules.
- Binary exponentiation and modular inverse for modular queries.

## Direct Problem

Given a static array and a fixed ratio `r`, answer many range queries:

```text
ans = A[L] + r*A[L+1] + r^2*A[L+2] + ... + r^(R-L)*A[R]
```

Weights restart at 1 for every query. A direct scan takes `O(R-L+1)`.

## Step 1 — Shift the exponent

For a query starting at `L`, the first local weight must be `1`.

Therefore:

```text
global index:   L    L+1    L+2    L+3
distance:       0     1      2      3
weight:        r^0   r^1    r^2    r^3
```

So at global index `i`:

```text
distance from L = i-L
weight(i)       = r^(i-L)
```

### Why `r^(i-L) = r^i * r^(-L)`?

Use the exponent rule:

```text
r^(x-y) = r^x / r^y
```

So:

```text
r^(i-L)
=
r^i / r^L
=
r^i * r^(-L)
```

The important part is:

```text
r^(-L)
```

does not depend on `i`.

For one fixed query `[L,R]`, `L` is constant, so we can pull `r^(-L)` outside the sum.

## Step 2 — Precompute the transformed prefix

Define:

```text
G[i] = Σ(j=1..i) A[j] * r^j
```

Then:

```text
Σ(i=L..R) A[i] * r^i = G[R] - G[L-1]
```

So:

```text
FINAL: ans = (G[R] - G[L-1]) * r^(-L)
```

Build `powR[i]=r^i`, `invPowR[i]=r^(-i)` and `G[i]=G[i-1]+A[i]*powR[i]` (modulo `MOD` when required). The ratio must stay fixed across queries.

## Important modular condition

In CP this is usually done modulo a prime `MOD`.

`r^{-L}` means modular inverse:

```text
r^(-L) = (r^(-1))^L mod MOD
```

This requires `gcd(r,MOD)=1`.

For prime MOD and `r % MOD != 0`:

```text
r^(-1) = r^(MOD-2) mod MOD   (when MOD is prime)
```

## Step 3 — Dry run

Let:

```text
A = [3, 5, 2, 4]
r = 2
query [2,4]
```

Local picture:

```text
global i:       2     3      4
A[i]:           5     2      4
distance i-L:   0     1      2
weight:         1     2      4
```

Direct answer:

```text
5*1 + 2*2 + 4*4
= 5 + 4 + 16
= 25
```

Now convert local powers into global powers:

```text
2^(i-L) = 2^i * 2^(-L)
```

Here `L=2`, so:

```text
2^(-L) = 2^-2 = 1/4
```

Build global transformed values:

```text
i:            1    2    3    4
A[i]:         3    5    2    4
2^i:          2    4    8   16
A[i]*2^i:     6   20   16   64
```

```text
i:             0   1   2   3    4
G[i]:          0   6  26  42  106

G[4] - G[1] = 106 - 6 = 100
ans = 100 * 2^(-2) = 100/4 = 25
```

In modular arithmetic, division by 4 uses its modular inverse.

## C++ modulo prime

```cpp
long long modPow(long long a, long long e, long long mod) {
    long long ans = 1;
    while (e) {
        if (e & 1) ans = ans * a % mod;
        a = a * a % mod;
        e >>= 1;
    }
    return ans;
}

// Precompute powR[i] = r^i and invPowR[i] = r^(-i)
// G[i] = G[i-1] + A[i] * powR[i]

long long gpQuery(int l, int r,
                  const vector<long long>& G,
                  const vector<long long>& invPowR,
                  long long MOD) {
    long long transformed = (G[r] - G[l - 1] + MOD) % MOD;
    return transformed * invPowR[l] % MOD;
}
```

### Recognition signal

```text
Weights depend on r^(i-L)
        |
        v
Shift exponent to global i
        |
        v
prefix(A[i] * r^i)
```

## Complexity

Precompute powers and prefix in `O(N)` after one modular inverse (`O(log MOD)` for prime MOD). Each query is `O(1)`; space `O(N)`. The inverse-based formula requires `gcd(r,MOD)=1`; it does not apply when the ratio is zero modulo MOD.

[↑ Back to TOC](#table-of-contents)

[← Previous: AP weighted prefix queries](003_AP_WEIGHTED_PREFIX_SUM.md) · [Course index](README.md) · [Next: Prefix state — Contiguous Array →](005_PREFIX_STATE_CONTIGUOUS_ARRAY.md)
