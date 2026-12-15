# AP range updates

[← Previous: Greg and Array](007_GREG_AND_ARRAY.md) · [Course index](README.md) · [Next: GP range updates →](009_GP_RANGE_UPDATES.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [9. AP on Partial Sum / Difference Array — AP Range Updates](#9-ap-on-partial-sum--difference-array--ap-range-updates)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Rewrite the AP as a linear function](#step-1--rewrite-the-ap-as-a-linear-function)
  - [Step 2 — Calculate coefficients for the example](#step-2--calculate-coefficients-for-the-example)
  - [Step 3 — Maintain two difference arrays](#step-3--maintain-two-difference-arrays)
  - [C++](#c)
  - [Complexity and recognition](#complexity-and-recognition)

---

# 9. AP on Partial Sum / Difference Array — AP Range Updates

## Prerequisites

- Ordinary difference arrays.
- AP formula `a+(i-L)*d`.
- Linear expressions in the global index.

## Direct Problem

For update `[L,R]`, add an arithmetic progression:

```text
A[L]     += a
A[L+1]   += a+d
A[L+2]   += a+2d
...
A[R]     += a+(R-L)d
```

Doing this directly is O(length).

Process all updates and recover the final array. A direct update touches every element in the range.

## Step 1 — Rewrite the AP as a linear function

Suppose one update says:

```text
on [L,R], add:
a, a+d, a+2d, a+3d, ...
```

Example:

```text
L=3, R=6
a=5
d=2
```

Then:

```text
index:     1   2 | 3   4   5   6 | 7
distance:         | 0   1   2   3 |
add:        0   0 | 5   7   9  11 | 0
```

Here:

```text
a = 5     first added value at index L
d = 2     increase per step
```

At an arbitrary index `i` inside the range:

```text
number of steps from L = i-L
```

Each step contributes another `d`, so:

```text
add(i)
=
a + (i-L)*d
```

### Expand it slowly

Start:

```text
a + (i-L)*d
```

Distribute `d`:

```text
= a + i*d - L*d
```

Reorder:

```text
= d*i + a - d*L
```

Group the constant:

```text
= d*i + (a-dL)
```

Now define:

```text
C = d
B = a-dL
```

Then:

```text
add(i) = C*i + B
```

This is the key observation.

An AP range update is simply a linear function of global index `i`.

## Step 2 — Calculate coefficients for the example

For:

```text
L=3
R=6
a=5
d=2
```

Compute:

```text
C = d = 2

B = a - dL
  = 5 - 2*3
  = 5 - 6
  = -1
```

Therefore:

```text
add(i) = 2*i - 1
```

Check every position:

```text
i=3 -> 2*3 - 1 = 5
i=4 -> 2*4 - 1 = 7
i=5 -> 2*5 - 1 = 9
i=6 -> 2*6 - 1 = 11
```

Exactly the desired AP.

## Step 3 — Maintain two difference arrays

We need to add, throughout `[L,R]`:

```text
C*i + B
```

There are two independently changing pieces:

```text
C = coefficient multiplying i
B = constant
```

So maintain:

```text
diffC -> range-add C
diffB -> range-add B
```

Boundary updates:

```text
diffC[L]     += C
diffC[R+1]   -= C

diffB[L]     += B
diffB[R+1]   -= B
```

After prefixing both:

```text
C[i] = active coefficient at i
B[i] = active constant at i
```

and finally:

```text
addition[i] = C[i]*i + B[i]
```

### Full boundary picture

For the example:

```text
C = 2
B = -1
range [3,6]
```

Marks:

```text
index:     1   2   3   4   5   6   7
diffC:     0   0  +2   0   0   0  -2
diffB:     0   0  -1   0   0   0  +1
```

Prefix them:

```text
index:     1   2   3   4   5   6   7
C[i]:      0   0   2   2   2   2   0
B[i]:      0   0  -1  -1  -1  -1   0
```

Reconstruct:

```text
i=1 -> 0*1 + 0  = 0
i=2 -> 0*2 + 0  = 0
i=3 -> 2*3 - 1  = 5
i=4 -> 2*4 - 1  = 7
i=5 -> 2*5 - 1  = 9
i=6 -> 2*6 - 1  = 11
i=7 -> 0*7 + 0  = 0
```

Final:

```text
0 0 5 7 9 11 0
```

## C++

**Input / output contract**

Read `n q`, the initial array, then `q` updates `l r first step`. Add `first` at `l`, `first+step` at `l+1`, and so on. Print the final array. Ranges are 1-based inclusive. All coefficient products and sums must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<long long> a(n + 1), diffC(n + 2, 0), diffB(n + 2, 0);
    for (int i = 1; i <= n; i++) cin >> a[i];

    while (q--) {
        int l, r;
        long long first, step;
        cin >> l >> r >> first >> step;

        long long C = step;
        long long B = first - step * l;
        diffC[l] += C;
        diffC[r + 1] -= C;
        diffB[l] += B;
        diffB[r + 1] -= B;
    }

    long long C = 0, B = 0;
    for (int i = 1; i <= n; i++) {
        C += diffC[i];
        B += diffB[i];
        a[i] += C * i + B;
        cout << a[i] << (i == n ? '\n' : ' ');
    }
}
```

**Sample input**

```text
7 1
0 0 0 0 0 0 0
3 6 5 2
```

**Expected output**

```text
0 0 5 7 9 11 0
```

## Complexity and recognition

Each update `O(1)`; recovery `O(N)`; total `O(N+Q)`; space `O(N)`. A linear-in-index update needs separate coefficient and constant accumulators. This idea extends to polynomial updates by maintaining their coefficients.

[↑ Back to TOC](#table-of-contents)

[← Previous: Greg and Array](007_GREG_AND_ARRAY.md) · [Course index](README.md) · [Next: GP range updates →](009_GP_RANGE_UPDATES.md)
