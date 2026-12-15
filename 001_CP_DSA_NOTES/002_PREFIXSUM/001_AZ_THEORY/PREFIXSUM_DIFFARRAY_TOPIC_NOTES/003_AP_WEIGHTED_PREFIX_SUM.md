# AP weighted prefix queries

[← Previous: 2D prefix sum](002_2D_PREFIX_SUM.md) · [Course index](README.md) · [Next: GP weighted prefix queries →](004_GP_WEIGHTED_PREFIX_SUM.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [4. AP on Prefix Sum — Weighted Range Query](#4-ap-on-prefix-sum--weighted-range-query)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Identify the local weight](#step-1--identify-the-local-weight)
  - [Step 2 — Rewrite using the global index](#step-2--rewrite-using-the-global-index)
  - [Step 3 — Define the two prefixes and query formula](#step-3--define-the-two-prefixes-and-query-formula)
  - [Step 4 — Detailed dry run](#step-4--detailed-dry-run)
  - [General AP weights](#general-ap-weights)
  - [C++](#c)
  - [Complexity](#complexity)

---

# 4. AP on Prefix Sum — Weighted Range Query

## Prerequisites

- Ordinary prefix sums ([Section 2](001_1D_PREFIX_SUM.md#2-1d-prefix-sum--range-sum-in-o1)).
- Arithmetic progression and local index `i-L`.
- Algebra: distribute multiplication and factor out query constants.

## Direct Problem

Given a static array, answer many queries `[L,R]` with weights restarting at 1 for each query:

```text
1*A[L] + 2*A[L+1] + ... + (R-L+1)*A[R]
```

A direct loop costs `O(R-L+1)` per query. We want `O(1)` after preprocessing.

## Step 1 — Identify the local weight

At global index `i`, the local position inside `[L,R]` is:

```text
L      L+1    L+2             i
|       |      |              |
1       2      3        ...   ?
```

Distance from `L` is `i-L`.

Since `L` itself must have weight `1`:

```text
weight(i) = i - L + 1
```

Therefore:

```text
ans = Σ(i=L..R) A[i] * (i - L + 1)
```

## Step 2 — Rewrite using the global index

```text
A[i]*(i-L+1)
= A[i]*(i-(L-1))
= i*A[i] - (L-1)*A[i]

Sum over i=L..R:
ans = Σ(i*A[i]) - (L-1)*Σ(A[i])
```

`L-1` is constant for one query. Precompute two prefix arrays.

## Step 3 — Define the two prefixes and query formula

We need only two prefix arrays:

```text
P0[i] = Σ(j=1..i) A[j]
```

```text
P1[i] = Σ(j=1..i) j*A[j]
```

Then:

```text
S0 = P0[R] - P0[L-1]
```

```text
S1 = P1[R] - P1[L-1]
```

and:

```text
FINAL: ans = S1 - (L - 1) * S0
```

## Step 4 — Detailed dry run

Use:

```text
A:       2   4   3   6   9
index:   1   2   3   4   5

query [2,4]
```

### Step A — Write the answer directly

Inside `[2,4]`:

```text
global i:       2     3     4
A[i]:           4     3     6
local weight:   1     2     3
```

Therefore:

```text
answer
= 1*4 + 2*3 + 3*6
= 4   + 6   + 18
= 28
```

### Step B — Build the two prefix arrays

```text
i:          1    2    3    4    5
A[i]:       2    4    3    6    9
i*A[i]:     2    8    9   24   45
```

Prefix of `A[i]`:

```text
P0[0] = 0
P0[1] = 2
P0[2] = 2+4       = 6
P0[3] = 6+3       = 9
P0[4] = 9+6       = 15
P0[5] = 15+9      = 24
```

Prefix of `i*A[i]`:

```text
P1[0] = 0
P1[1] = 2
P1[2] = 2+8       = 10
P1[3] = 10+9      = 19
P1[4] = 19+24     = 43
P1[5] = 43+45     = 88
```

ASCII table:

```text
index:    0    1    2    3    4    5
P0:       0    2    6    9   15   24
P1:       0    2   10   19   43   88
```

### Step C — Extract only `[2,4]`

```text
ΣA[i]
= P0[4] - P0[1]
= 15 - 2
= 13
```

Check:

```text
4 + 3 + 6 = 13
```

And:

```text
Σi*A[i]
= P1[4] - P1[1]
= 43 - 2
= 41
```

Check:

```text
2*4 + 3*3 + 4*6
= 8 + 9 + 24
= 41
```

### Step D — Final formula

```text
answer
= S1 - (L-1)*S0
= 41 - (2-1)*13
= 41 - 13
= 28
```

Matches the direct calculation.

## General AP weights

```text
weights: a, a+d, a+2d, ...
a = first weight at L
d = common difference

w[i] = a + (i-L)*d
     = a + i*d - L*d
     = d*i + (a-d*L)

ans = Σ A[i]*w[i]
    = d*S1 + (a-d*L)*S0
```

Here `S0` and `S1` are the same two range sums from Step 3. For `a=d=1`, this reduces to `S1-(L-1)*S0`.

## C++

**Input / output contract**

Read `n q`, then `n` integers, then `q` queries `l r`. Each query restarts weights at 1. Print one weighted sum per line. All intermediate products and sums must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<long long> p0(n + 1, 0), p1(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        long long x;
        cin >> x;
        p0[i] = p0[i - 1] + x;
        p1[i] = p1[i - 1] + 1LL * i * x;
    }

    while (q--) {
        int l, r;
        cin >> l >> r;
        long long sumA = p0[r] - p0[l - 1];
        long long sumIA = p1[r] - p1[l - 1];
        cout << sumIA - 1LL * (l - 1) * sumA << '\n';
    }
}
```

**Sample input**

```text
5 3
2 4 3 6 9
2 4
1 5
3 3
```

**Expected output**

```text
28
88
3
```

**General AP weights — separate complete program**

**Input / output contract**

Read `n q`, then the array, then `q` queries `l r a d`. The first weight is `a` and the common difference is `d`. Print one sum per line. All intermediate arithmetic must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<long long> p0(n + 1, 0), p1(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        long long x;
        cin >> x;
        p0[i] = p0[i - 1] + x;
        p1[i] = p1[i - 1] + 1LL * i * x;
    }

    while (q--) {
        int l, r;
        long long a, d;
        cin >> l >> r >> a >> d;
        long long sumA = p0[r] - p0[l - 1];
        long long sumIA = p1[r] - p1[l - 1];
        cout << d * sumIA + (a - d * l) * sumA << '\n';
    }
}
```

**Sample input**

```text
5 3
2 4 3 6 9
2 4 1 1
2 4 5 2
3 3 -2 0
```

**Expected output**

```text
28
95
-6
```

### Pattern signal

Whenever the query has a weight that is a **linear expression in the index**:

```text
(c*i + d) * A[i]
```

think:

```text
prefix(A[i]) + prefix(i*A[i])
```

## Complexity

Build `O(N)`; query `O(1)`; total `O(N+Q)`; space `O(N)`. Use `long long` for weighted products when the constraints allow.

[↑ Back to TOC](#table-of-contents)

[← Previous: 2D prefix sum](002_2D_PREFIX_SUM.md) · [Course index](README.md) · [Next: GP weighted prefix queries →](004_GP_WEIGHTED_PREFIX_SUM.md)
