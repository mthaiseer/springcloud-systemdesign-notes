# Difference array — range addition

[← Previous: Prefix state — Contiguous Array](005_PREFIX_STATE_CONTIGUOUS_ARRAY.md) · [Course index](README.md) · [Next: Greg and Array →](007_GREG_AND_ARRAY.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [7. Ordinary Difference Array — Range Addition](#7-ordinary-difference-array--range-addition)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Turn an effect ON and OFF](#step-1--turn-an-effect-on-and-off)
  - [Step 2 — Apply multiple updates and recover the array](#step-2--apply-multiple-updates-and-recover-the-array)
  - [C++](#c)
  - [Recognition and common mistake](#recognition-and-common-mistake)

---

# 7. Ordinary Difference Array — Range Addition

## Prerequisites

- Prefix accumulation and inclusive ranges.
- Boundary/event thinking ([Section 0.4](000_FOUNDATIONS.md#04-difference-array-boundary-idea)).

## Direct Problem

Given an initial array and `Q` offline updates `[L,R] += X`, return the final array after all updates. Directly updating every index can take `O(NQ)`.

## Step 1 — Turn an effect ON and OFF

Suppose:

```text
add +3 to every index in [2,5]
```

Direct view:

```text
index:   1   2   3   4   5   6   7
add:     0   3   3   3   3   0   0
```

Instead of writing `+3` four times, record:

```text
at L=2:     turn +3 ON
at R+1=6:   turn +3 OFF
```

So:

```text
diff[2] += 3
diff[6] -= 3
```

ASCII:

```text
index:  1    2    3    4    5    6    7
             |----------------|
effect:      +3   +3   +3   +3
             ^                   ^
             ON                  OFF
             L                  R+1
```

Prefixing the difference array carries the active effect forward:

```text
running += diff[i]
```

Why `R+1`, not `R`?

Because index `R` must still receive the update.

The effect should stop only when we move one position after `R`.

```text
[L ........ R] [R+1]
 update ON      stop here
```

## Step 2 — Apply multiple updates and recover the array

Updates:

```text
[2,5] += 3
[3,6] += 2
```

Marks:

```text
index:  1   2   3   4   5   6   7   8
D:      0  +3  +2   0   0  -3  -2   0
```

Prefix:

```text
add:    0   3   5   5   5   2   0   0
```

Add the reconstructed changes to the original array. For example, with an initially zero array the resulting array is exactly the `add` row.

## C++

**Input / output contract**

Read `n q`, the initial array, then `q` updates `l r x`. Print the final array on one line. Ranges are 1-based inclusive; all accumulated values must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<long long> a(n + 1), diff(n + 2, 0);
    for (int i = 1; i <= n; i++) cin >> a[i];

    while (q--) {
        int l, r;
        long long x;
        cin >> l >> r >> x;
        diff[l] += x;
        diff[r + 1] -= x;
    }

    for (int i = 1; i <= n; i++) {
        diff[i] += diff[i - 1];
        a[i] += diff[i];
        cout << a[i] << (i == n ? '\n' : ' ');
    }
}
```

**Sample input**

```text
8 2
0 0 0 0 0 0 0 0
2 5 3
3 6 2
```

**Expected output**

```text
0 3 5 5 5 2 0 0
```

### Complexity

```text
Each update: O(1)
Recovery:    O(N)
Total:       O(N + Q)
```

## Recognition and common mistake

Many offline range additions, final array only → difference array. Stop at `R+1`, not `R`, and allocate an extra boundary slot.

[↑ Back to TOC](#table-of-contents)

[← Previous: Prefix state — Contiguous Array](005_PREFIX_STATE_CONTIGUOUS_ARRAY.md) · [Course index](README.md) · [Next: Greg and Array →](007_GREG_AND_ARRAY.md)
