# GP range updates

[← Previous: AP range updates](008_AP_RANGE_UPDATES.md) · [Course index](README.md) · [Next: Coordinate compression →](010_COORDINATE_COMPRESSION.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [10. GP on Partial Sum / Difference Array — GP Range Updates](#10-gp-on-partial-sum--difference-array--gp-range-updates)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Derive a GP-aware difference](#step-1--derive-a-gp-aware-difference)
  - [Step 2 — Mark the start and stop](#step-2--mark-the-start-and-stop)
  - [Step 3 — Detailed dry run](#step-3--detailed-dry-run)
  - [Multiple GP updates](#multiple-gp-updates)
  - [C++ modulo MOD](#c-modulo-mod)
  - [Complexity and common mistake](#complexity-and-common-mistake)

---

# 10. GP on Partial Sum / Difference Array — GP Range Updates

## Prerequisites

- Ordinary difference arrays.
- GP and recurrence `x[i]=r*x[i-1]`.
- Modular arithmetic and precomputed powers.

## Direct Problem

Given an initial array and offline updates, add `a, a*r, a*r^2, ...` to positions `[L,R]` for each update, then return the final array. All updates use the same fixed ratio `r`. The contribution at `i` is `a*r^(i-L)`. A direct loop costs `O(R-L+1)` per update.

## Step 1 — Derive a GP-aware difference

For an AP such as:

```text
5, 7, 9, 11
```

the ordinary difference is constant:

```text
+2, +2, +2
```

For a GP such as:

```text
3, 6, 12, 24
```

ordinary differences are:

```text
3, 6, 12
```

not constant.

But a GP has another stable relationship:

```text
next = r * previous
```

For ratio `r=2`:

```text
6  = 2*3
12 = 2*6
24 = 2*12
```

So instead of measuring:

```text
x[i] - x[i-1]
```

measure the deviation from the GP recurrence:

```text
D[i] = x[i] - r*x[i-1]
```

Inside a perfect GP:

```text
x[i] = r*x[i-1]
```

therefore:

```text
D[i] = 0
```

That means, just like an ordinary difference array, only boundaries need non-zero marks.

## Step 2 — Mark the start and stop

For an update `[L,R]`:

```text
D[L]     += a
D[R + 1] -= a * r^(R-L+1)
```

Then reconstruct with:

```text
x[i] = D[i] + r*x[i-1]
```

## Step 3 — Detailed dry run

Want to add on `[2,5]`:

```text
3, 6, 12, 24
```

Here:

```text
a = 3
r = 2
L = 2
R = 5
```

Desired sequence:

```text
index:  1 | 2   3    4    5 | 6
x:      0 | 3   6   12   24 | 0
```

### Start boundary

At `L=2`, the GP starts with `a=3`:

```text
D[2] += 3
```

### Stop boundary

If the GP continued one more position, index `6` would receive:

```text
3 * 2^4 = 48
```

Why exponent `4`?

Range length:

```text
R-L+1
= 5-2+1
= 4
```

The generated terms are:

```text
2^0, 2^1, 2^2, 2^3
```

The next unwanted term is:

```text
2^4
```

So cancel it at `R+1`:

```text
D[6] -= 48
```

Difference representation:

```text
index:  1   2   3   4   5    6
D:      0  +3   0   0   0  -48
```

### Reconstruct using the recurrence

Use:

```text
x[i] = D[i] + r*x[i-1]
```

Step by step:

```text
x[1] = 0   + 2*0   = 0

x[2] = 3   + 2*0   = 3

x[3] = 0   + 2*3   = 6

x[4] = 0   + 2*6   = 12

x[5] = 0   + 2*12  = 24

x[6] = -48 + 2*24  = 0
```

The `-48` exactly cancels the value that would otherwise continue.

ASCII flow:

```text
D marks:
0   3   0   0   0  -48
    |
    v
reconstruct with cur = D[i] + 2*cur
    |
    v
0   3   6  12  24   0
```

## Multiple GP updates

Because recurrence is linear, the boundary marks from different updates can simply be added together.

## C++ modulo MOD

**Input / output contract**

Read `n q ratio`, the initial array, then `q` updates `l r first`. All updates share the input ratio. Print the final array modulo `1000000007` with nonnegative residues. Ranges are 1-based inclusive.

```cpp
#include <bits/stdc++.h>
using namespace std;

const long long MOD = 1000000007LL;

long long normalize(long long x) {
    x %= MOD;
    if (x < 0) x += MOD;
    return x;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    long long ratio;
    cin >> n >> q >> ratio;
    ratio = normalize(ratio);

    vector<long long> a(n + 1), d(n + 2, 0), powers(n + 1, 1);
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        a[i] = normalize(a[i]);
        powers[i] = powers[i - 1] * ratio % MOD;
    }

    while (q--) {
        int l, r;
        long long first;
        cin >> l >> r >> first;
        first = normalize(first);
        int len = r - l + 1;

        d[l] = normalize(d[l] + first);
        d[r + 1] = normalize(d[r + 1] - first * powers[len] % MOD);
    }

    long long cur = 0;
    for (int i = 1; i <= n; i++) {
        cur = (d[i] + ratio * cur) % MOD;
        a[i] = (a[i] + cur) % MOD;
        cout << a[i] << (i == n ? '\n' : ' ');
    }
}
```

**Sample input**

```text
6 1 2
0 0 0 0 0 0
2 5 3
```

**Expected output**

```text
0 3 6 12 24 0
```

This recurrence requires no modular inverse, so a zero ratio also works. Precompute powers up to `n` because the stop correction can use exponent `n`.

### Recognition signal

```text
sequence obeys x[i] = r*x[i-1]
               |
               v
store deviation from recurrence:
D[i] = x[i] - r*x[i-1]
```

This is the GP analogue of a difference array.

---

## Complexity and common mistake

With `r^k` precomputed, each update is `O(1)` and reconstruction is `O(N)`; total `O(N+Q)`, space `O(N)`. The stop correction uses exponent `R-L+1`, not `R-L`. The same recurrence cannot combine updates with different ratios in one difference array.

[↑ Back to TOC](#table-of-contents)

[← Previous: AP range updates](008_AP_RANGE_UPDATES.md) · [Course index](README.md) · [Next: Coordinate compression →](010_COORDINATE_COMPRESSION.md)
