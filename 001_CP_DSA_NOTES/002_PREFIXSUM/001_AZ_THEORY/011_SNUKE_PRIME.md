# Snuke Prime

[← Previous: Coordinate compression](010_COORDINATE_COMPRESSION.md) · [Course index](README.md) · [Next: Kth Val →](012_KTH_VALUE.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [12. Difference Array Problem 2 — Snuke Prime](#12-difference-array-problem-2--snuke-prime)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Identify change points](#step-1--identify-change-points)
  - [Step 2 — Sweep and cap the active cost](#step-2--sweep-and-cap-the-active-cost)
  - [Sweep-line interpretation](#sweep-line-interpretation)
  - [C++](#c)
  - [Common mistake](#common-mistake)

---

# 12. Difference Array Problem 2 — Snuke Prime

## Prerequisites

- Difference arrays and coordinate compression.
- Sorted events, active cost, and original span lengths.

## Direct Problem

Each service `i` is active on days `[a_i,b_i]` and costs `c_i` per day.

You can instead pay a daily cap `C`.

For each day:

```text
cost(day) = min(C, sum of c[i] over all active services)
```

Find the minimum total cost over all days. Coordinates can be very large, so iterating every day is too slow.

## Step 1 — Identify change points

The total active service cost changes only at:

```text
a_i
b_i + 1
```

Therefore those are the important coordinates.

```text
event[a]   += c
event[b+1] -= c
```

Between consecutive event coordinates, active cost is constant.

## Step 2 — Sweep and cap the active cost

Suppose:

```text
C = 10
service 1: [2,4], cost 6
service 2: [4,5], cost 5
```

Events:

```text
2: +6
5: -6       (4+1)
4: +5
6: -5       (5+1)
```

Sorted important coordinates:

```text
2, 4, 5, 6
```

Running cost on spans:

```text
[2,4): cost 6  -> days 2,3 -> 2 days
[4,5): cost 11 -> day 4    -> cap to 10
[5,6): cost 5  -> day 5
```

Total:

```text
2*6 + 1*10 + 1*5 = 27
```

```text
day:           2       4       5       6
               |-------|-------|-------|
active cost:       6       11      5
charged/day:      6       10      5
span length:      2        1      1
contribution:    12       10      5

answer = 27
```

## Sweep-line interpretation

You do not even need an explicit rank map. A sorted event map is enough:

```text
(time, change)
```

Between two event times, active cost is constant.

## C++

**Input / output contract**

Read `n C`, then `n` lines `a b c` (inclusive service days and daily cost). Print the minimum total cost. Assume nonnegative costs and that `b+1` and total costs fit in `long long`.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    long long C;
    cin >> n >> C;

    map<long long, long long> event;

    for (int i = 0; i < n; ++i) {
        long long a, b, c;
        cin >> a >> b >> c;
        event[a] += c;
        event[b + 1] -= c;
    }

    long long ans = 0;
    long long active = 0;
    long long prev = 0;
    bool first = true;

    for (auto [day, delta] : event) {
        if (!first) {
            long long len = day - prev;
            ans += len * min(active, C);
        }

        active += delta;
        prev = day;
        first = false;
    }

    cout << ans << '\n';
}
```

**Sample input**

```text
2 10
2 4 6
4 5 5
```

**Expected output**

```text
27
```

### Complexity

```text
2N event points
Sorting/map: O(N log N)
Sweep:       O(N)
```

## Common mistake

Charge the span `[prev, day)` using the active cost **before** applying the event at `day`. Multiply by the original distance, not compressed rank difference.

[↑ Back to TOC](#table-of-contents)

[← Previous: Coordinate compression](010_COORDINATE_COMPRESSION.md) · [Course index](README.md) · [Next: Kth Val →](012_KTH_VALUE.md)
