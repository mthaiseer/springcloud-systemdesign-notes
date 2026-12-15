# Coordinate compression

[← Previous: GP range updates](009_GP_RANGE_UPDATES.md) · [Course index](README.md) · [Next: Snuke Prime →](011_SNUKE_PRIME.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [11. Coordinate Compression](#11-coordinate-compression)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Sort, deduplicate and assign ranks](#step-1--sort-deduplicate-and-assign-ranks)
  - [Standard implementation](#standard-implementation)
  - [Step 2 — Keep interval boundaries and real distances](#step-2--keep-interval-boundaries-and-real-distances)
  - [Complexity and recognition](#complexity-and-recognition)

---

# 11. Coordinate Compression

## Prerequisites

- Sorting, removing duplicates and `lower_bound`.
- Inclusive interval boundaries and sweep-line events.

## Direct Problem

Given values or event coordinates as large as `10^12`, with only about `2e5` relevant coordinates, map each relevant coordinate to a compact ordered rank. Avoid allocating an array proportional to the largest coordinate. For interval problems, preserve original coordinates so physical lengths can be recovered.

## Step 1 — Sort, deduplicate and assign ranks

Example:

```text
original = [40, 2, 10^11, 40, 2]
```

Unique sorted values:

```text
[2, 40, 10^11]
```

Ranks:

```text
2      -> 0
40     -> 1
10^11  -> 2
```

Compressed array:

```text
[1, 0, 2, 1, 0]
```

## Standard implementation

**Input / output contract**

Read `n`, followed by `n` integers. Print the zero-based compressed rank for each value in original order. `vals[rank]` recovers the original coordinate.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<long long> a(n);
    for (long long& x : a) cin >> x;

    vector<long long> vals = a;
    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());

    for (int i = 0; i < n; i++) {
        int rank = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin();
        cout << rank << (i == n - 1 ? '\n' : ' ');
    }
}
```

**Sample input**

```text
5
40 2 100000000000 40 2
```

**Expected output**

```text
1 0 2 1 0
```

## Step 2 — Keep interval boundaries and real distances

For interval-add problems, common important points are:

```text
L
R+1
```

Why `R+1`?

Because `[L,R]` is active starting at `L` and stops starting at `R+1`.

### Event-line diagram

```text
service active on [2,5]

coordinate:  1   2   3   4   5   6   7
                 +-----------+
                 active

important points:
                 2           6 (=5+1)
```

The lecture summarizes coordinate-compression use as:

```text
1. Find important points.
2. Map important points.
3. Solve only on those points.
4. Recover/contribute the spans between points.
```

The last step is crucial. If compressed coordinates are `[2,4,6,9]`, the segment between 6 and 9 represents **three original coordinate units**, not one.

## Complexity and recognition

For N input values, sorting and rank lookup take `O(N log N)` time and `O(N)` space. Compression preserves **order and equality**, not physical distance.

[↑ Back to TOC](#table-of-contents)

[← Previous: GP range updates](009_GP_RANGE_UPDATES.md) · [Course index](README.md) · [Next: Snuke Prime →](011_SNUKE_PRIME.md)
