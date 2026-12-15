# 1D prefix sum

[← Previous: Foundations & core mental model](000_FOUNDATIONS.md) · [Course index](README.md) · [Next: 2D prefix sum →](002_2D_PREFIX_SUM.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [2. 1D Prefix Sum — Range Sum in O(1)](#2-1d-prefix-sum--range-sum-in-o1)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Build cumulative sums](#step-1--build-cumulative-sums)
  - [Step 2 — Cancel the unwanted prefix](#step-2--cancel-the-unwanted-prefix)
  - [Step 3 — Dry run](#step-3--dry-run)
  - [C++](#c)
  - [Recognition and common mistake](#recognition-and-common-mistake)

---

# 2. 1D Prefix Sum — Range Sum in O(1)

## Prerequisites

- 1-based indexing, inclusive ranges and running sums.
- Prefix cancellation ([Section 0.3](000_FOUNDATIONS.md#03-prefix-cancellation)).

## Direct Problem

Given an array `A` and many queries `[L,R]`, return:

```text
A[L] + A[L+1] + ... + A[R]
```

A direct loop for every query is O(NQ), which is too slow when both are large.

## Step 1 — Build cumulative sums

For 1-based indexing define:

```text
P[i] = A[1] + A[2] + ... + A[i]
```

and `P[0]=0`.

Then:

```text
P[i] = P[i-1] + A[i]
```

## Step 2 — Cancel the unwanted prefix

The most important picture is:

```text
index:   1   2   3   ...   L-1 | L   L+1 ... R | R+1 ...
                                      <---------->

P[R] contains:
         [ everything before L ] + [ everything we want ]

P[L-1] contains:
         [ everything before L ]

Subtracting cancels the unwanted left part.
```

```text
P[R] = A[1] + ... + A[L-1] + A[L] + ... + A[R]
```

```text
P[L-1] = A[1] + ... + A[L-1]
```

Subtract:

```text
P[R] - P[L-1] = A[L] + ... + A[R]
```

## Step 3 — Dry run

```text
index:  1   2   3   4   5   6   7
A:      2   9   6   3   7   2   1

P[0] = 0
P[1] = 2
P[2] = 2 + 9     = 11
P[3] = 11 + 6    = 17
P[4] = 17 + 3    = 20
P[5] = 20 + 7    = 27
P[6] = 27 + 2    = 29
P[7] = 29 + 1    = 30

P:      0   2  11  17  20  27  29  30
index:  0   1   2   3   4   5   6   7
```

Suppose query is `[3,5]`.

```text
A = 2  9 | 6  3  7 | 2  1
            <------>

P[5] = 2+9+6+3+7 = 27
P[2] = 2+9         = 11

answer = P[5] - P[2]
       = 27 - 11
       = 16
```

## C++

**Input / output contract**

Read `n q`, then `n` integers, then `q` lines `l r` (1-based, inclusive). Print one range sum per line. All sums must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<long long> a(n + 1), pref(n + 1, 0);

    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        pref[i] = pref[i - 1] + a[i];
    }

    while (q--) {
        int l, r;
        cin >> l >> r;
        cout << pref[r] - pref[l - 1] << '\n';
    }
}
```

**Sample input**

```text
7 3
2 9 6 3 7 2 1
3 5
1 7
4 4
```

**Expected output**

```text
16
30
3
```

### Complexity

```text
Build:   O(N)
Query:   O(1)
Total:   O(N + Q)
Space:   O(N)
```

## Recognition and common mistake

Static array + many range sums → prefix sum. Use `P[L-1]`, not `P[L]`; initialize `P[0]=0`.

[↑ Back to TOC](#table-of-contents)

[← Previous: Foundations & core mental model](000_FOUNDATIONS.md) · [Course index](README.md) · [Next: 2D prefix sum →](002_2D_PREFIX_SUM.md)
