# Greg and Array

[← Previous: Difference array — range addition](006_DIFFERENCE_ARRAY.md) · [Course index](README.md) · [Next: AP range updates →](008_AP_RANGE_UPDATES.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [8. Difference Array Problem 1 — Greg and Array](#8-difference-array-problem-1--greg-and-array)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Layer 1 — How many times is each operation executed?](#layer-1--how-many-times-is-each-operation-executed)
  - [Layer 2 — Apply all operations to the actual array](#layer-2--apply-all-operations-to-the-actual-array)
  - [Step-by-step dry run](#step-by-step-dry-run)
  - [C++](#c)
  - [Complexity](#complexity)

---

# 8. Difference Array Problem 1 — Greg and Array

## Prerequisites

- Ordinary difference array ([Section 7](006_DIFFERENCE_ARRAY.md#7-ordinary-difference-array--range-addition)).
- Operation indices vs array indices.
- Scaling an update by its execution count.

## Direct Problem

You have:

1. An initial array `A`.
2. `M` operations. Operation `i` adds `d[i]` to array range `[l[i],r[i]]`.
3. `K` queries. Each query `[x,y]` says: execute operations `x..y` one more time.

Return the final array after all K queries. Naive simulation repeats both operations and array updates.

## Layer 1 — How many times is each operation executed?

Suppose operations are numbered:

```text
op:      1   2   3   4   5
```

Query `[2,4]` means:

```text
times:   0   1   1   1   0
```

So make a difference array over **operation indices**:

```text
opDiff[2] += 1
opDiff[5] -= 1
```

After all K queries, prefix it:

```text
cnt[i] = number of times operation i must run
```

## Layer 2 — Apply all operations to the actual array

Operation `i`:

```text
[l[i], r[i]] += d[i] * cnt[i]
```

Again, do not touch the whole interval.

```text
arrDiff[l[i]]     += d[i] * cnt[i]
arrDiff[r[i] + 1] -= d[i] * cnt[i]
```

Prefix `arrDiff` and add it to original `A`.

## Step-by-step dry run

Initial:

```text
A = [1, 2, 3, 4]
```

Operations:

```text
1: [1,2] += 10
2: [2,4] += 5
3: [3,3] += 7
```

Queries over operations:

```text
[1,2]
[2,3]
```

Operation counts:

```text
op 1 -> 1 time
op 2 -> 2 times
op 3 -> 1 time
```

Scaled operations:

```text
[1,2] += 10
[2,4] += 10
[3,3] += 7
```

Final added values:

```text
index:    1   2   3   4
change:  10  20  17  10
```

Final:

```text
[11, 22, 20, 14]
```

```text
Layer 1 marks (operation indices):
index:    1   2   3   4
opDiff:  +1  +1  -1  -1
count:    1   2   1

Layer 2 marks (array indices):
index:    1   2   3   4   5
arrDiff: 10  10  -3  -7 -10
change:  10  20  17  10
```

## C++

**Input / output contract**

Read `n m k`, the initial array, `m` operations `l r d`, and `k` operation-range queries `x y`. All ranges are 1-based and inclusive. Print the final array.

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Op {
    int l, r;
    long long d;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, k;
    cin >> n >> m >> k;

    vector<long long> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];

    vector<Op> ops(m + 1);
    for (int i = 1; i <= m; ++i) {
        cin >> ops[i].l >> ops[i].r >> ops[i].d;
    }

    // Difference over operation indices.
    vector<long long> opDiff(m + 2, 0);

    while (k--) {
        int x, y;
        cin >> x >> y;
        opDiff[x] += 1;
        opDiff[y + 1] -= 1;
    }

    vector<long long> cnt(m + 1, 0);
    for (int i = 1; i <= m; ++i) {
        cnt[i] = cnt[i - 1] + opDiff[i];
    }

    // Difference over actual array positions.
    vector<long long> arrDiff(n + 2, 0);

    for (int i = 1; i <= m; ++i) {
        long long add = ops[i].d * cnt[i];
        arrDiff[ops[i].l] += add;
        arrDiff[ops[i].r + 1] -= add;
    }

    long long running = 0;
    for (int i = 1; i <= n; ++i) {
        running += arrDiff[i];
        cout << a[i] + running << (i == n ? '\n' : ' ');
    }
}
```

**Sample input**

```text
4 3 2
1 2 3 4
1 2 10
2 4 5
3 3 7
1 2
2 3
```

**Expected output**

```text
11 22 20 14
```

### Recognition signal

```text
range queries choose ranges of range operations
                |
                v
       "difference of operations"
                +
       "difference of array"
```

## Complexity

`O(N+M+K)` time and `O(N+M)` space. Use `long long` for `count × update value`.

[↑ Back to TOC](#table-of-contents)

[← Previous: Difference array — range addition](006_DIFFERENCE_ARRAY.md) · [Course index](README.md) · [Next: AP range updates →](008_AP_RANGE_UPDATES.md)
