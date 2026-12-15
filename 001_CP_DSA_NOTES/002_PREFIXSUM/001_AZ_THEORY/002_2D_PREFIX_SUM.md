# 2D prefix sum

[← Previous: 1D prefix sum](001_1D_PREFIX_SUM.md) · [Course index](README.md) · [Next: AP weighted prefix queries →](003_AP_WEIGHTED_PREFIX_SUM.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [3. 2D Prefix Sum — Rectangle Sum in O(1)](#3-2d-prefix-sum--rectangle-sum-in-o1)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Build the 2D prefix table](#step-1--build-the-2d-prefix-table)
  - [Step 2 — Extract a rectangle](#step-2--extract-a-rectangle)
  - [Step 3 — Numerical dry run](#step-3--numerical-dry-run)
  - [C++](#c)
  - [Complexity](#complexity)

---

# 3. 2D Prefix Sum — Rectangle Sum in O(1)

## Prerequisites

- 1D prefix sum ([Section 2](001_1D_PREFIX_SUM.md#2-1d-prefix-sum--range-sum-in-o1)).
- Grid indexing and rectangle boundaries.
- Inclusion-exclusion: add back an overlap that was subtracted twice.

## Direct Problem

Given a static `N × M` grid and `Q` queries `(r1,c1,r2,c2)`, return the sum of each inclusive rectangle. Directly visiting every cell can cost `O(NM)` per query.

## Step 1 — Build the 2D prefix table

For a grid, define:

```text
P[i][j] = sum of rectangle from (1,1) to (i,j)
```

At `(i,j)`:

```text
             left area
       <------------------>
       +-------------------+
       |                   |
       |       overlap     | ^
       |                   | | upper area
       +--------------+----+ v
       |              | A[i][j]
       +--------------+----+
```

If we add the rectangle above and the rectangle left, the top-left overlap is counted twice. Therefore:

```text
P[i][j] = A[i][j] + P[i-1][j] + P[i][j-1] - P[i-1][j-1]
```

## Step 2 — Extract a rectangle

### Concrete 4 x 4 picture

Suppose we want rows `2..4`, columns `2..4`.

```text
                 columns
             1   2   3   4
           +---+---+---+---+
row 1      | X | X | X | X |  <- TOP: subtract
           +---+---+---+---+
row 2      | X | W | W | W |
           +---+---+---+---+
row 3      | X | W | W | W |  W = wanted
           +---+---+---+---+
row 4      | X | W | W | W |
           +---+---+---+---+
             ^
             LEFT: subtract
```

Start with the entire rectangle `(1,1) .. (4,4)`.

Then:

```text
1. subtract rows above r1
2. subtract columns left of c1
3. top-left corner was subtracted twice
4. add that top-left corner back once
```

Therefore:

```text
P[r2][c2]
- P[r1-1][c2]
- P[r2][c1-1]
+ P[r1-1][c1-1]
```

## Step 3 — Numerical dry run

```text
A:                 P (with zero border):
1  2  3             0   0   0   0
4  5  6             0   1   3   6
7  8  9             0   5  12  21
                    0  12  27  45

Query: rows 2..3, columns 2..3
Direct: 5 + 6 + 8 + 9 = 28
Prefix: P[3][3] - P[1][3] - P[3][1] + P[1][1]
      = 45 - 6 - 12 + 1 = 28
```

## C++

**Input / output contract**

Read `n m q`, then `n` rows of `m` integers, then `q` lines `r1 c1 r2 c2` (1-based inclusive rectangles). Print each sum on its own line. All intermediate sums must fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

long long rectangleSum(const vector<vector<long long>>& p, int r1, int c1, int r2, int c2) {
    return p[r2][c2] - p[r1 - 1][c2] - p[r2][c1 - 1] + p[r1 - 1][c1 - 1];
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, q;
    cin >> n >> m >> q;

    vector<vector<long long>> p(n + 1, vector<long long>(m + 1, 0));
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            long long x;
            cin >> x;
            p[i][j] = x + p[i - 1][j] + p[i][j - 1] - p[i - 1][j - 1];
        }
    }

    while (q--) {
        int r1, c1, r2, c2;
        cin >> r1 >> c1 >> r2 >> c2;
        cout << rectangleSum(p, r1, c1, r2, c2) << '\n';
    }
}
```

**Sample input**

```text
3 3 3
1 2 3
4 5 6
7 8 9
2 2 3 3
1 1 3 3
1 2 1 2
```

**Expected output**

```text
28
45
2
```

## Complexity

Build `O(NM)`; query `O(1)`; total `O(NM+Q)`; space `O(NM)`.

### Recognition signal

```text
static grid + many rectangle sum/count queries
                    |
                    v
              2D prefix sum
```

This is the exact pattern used in problems such as **CSES Forest Queries**.

[↑ Back to TOC](#table-of-contents)

[← Previous: 1D prefix sum](001_1D_PREFIX_SUM.md) · [Course index](README.md) · [Next: AP weighted prefix queries →](003_AP_WEIGHTED_PREFIX_SUM.md)
