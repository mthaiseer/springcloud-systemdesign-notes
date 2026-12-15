# Kth Val

[← Previous: Snuke Prime](011_SNUKE_PRIME.md) · [Course index](README.md) · [Next: Revision, complexity, practice & sources →](013_REVISION_AND_PRACTICE.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [13. Kth Val — Difference Array + Sorting + Frequency Prefix](#13-kth-val--difference-array--sorting--frequency-prefix)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Slow approach and key observation](#slow-approach-and-key-observation)
  - [Full example from start to finish](#full-example-from-start-to-finish)
  - [Correct C++ solution](#correct-c-solution)
  - [Why `long long` is required](#why-long-long-is-required)
  - [Complexity](#complexity)
  - [Recognition and common mistakes](#recognition-and-common-mistakes)

---

# 13. Kth Val — Difference Array + Sorting + Frequency Prefix

## Prerequisites

- Ordinary difference arrays.
- Sorting `(value, frequency)` pairs and merging duplicates.
- Cumulative counts and `lower_bound`.

## Direct Problem

You have array:

```text
A[1], A[2], ..., A[N]
```

and `M` ranges `[l_i,r_i]`.

For each range, put every `A[l_i..r_i]` into a big multiset `S`.

Then sort `S`.

For each query `K`, return the K-th smallest value, or `-1` if `S` has fewer than `K` elements.

Constraints are large:

```text
N, M, Q <= 1e5
K <= 1e18
```

We can never build `S` explicitly.

## Slow approach and key observation

Every range `[L,R]` says:

```text
take A[L], A[L+1], ..., A[R]
and put those values into S
```

If many ranges overlap, the same original index may be inserted many times.

So instead of asking:

```text
"What does the enormous multiset S look like?"
```

ask:

```text
"How many times is each original index selected?"
```

That is the decisive simplification.

Explicit construction may require `10^10` elements; even counting ranges by visiting each position costs `O(NM)`. Store coverage counts instead.

## Full example from start to finish

Use:

```text
index:   1   2   3   4   5
A:       8   3   5   3  10
```

Ranges:

```text
[1,3]
[2,4]
[2,2]
```

### Step 1 — Imagine the ranges directly

Range `[1,3]` selects:

```text
index 1,2,3
values 8,3,5
```

Range `[2,4]` selects:

```text
index 2,3,4
values 3,5,3
```

Range `[2,2]` selects:

```text
index 2
value 3
```

So if we built `S` directly:

```text
S =
[8,3,5] + [3,5,3] + [3]

=
8,3,5,3,5,3,3
```

Sorted:

```text
3,3,3,3,5,5,8
```

This tiny example is easy, but the real constraints make explicit construction impossible.

### Step 2 — Count how many ranges cover each index

Coverage:

```text
index 1:
covered by [1,3]
count = 1

index 2:
covered by [1,3], [2,4], [2,2]
count = 3

index 3:
covered by [1,3], [2,4]
count = 2

index 4:
covered by [2,4]
count = 1

index 5:
covered by none
count = 0
```

So:

```text
freq:    1   3   2   1   0
index:   1   2   3   4   5
```

Meaning:

```text
A[1]=8   appears 1 time
A[2]=3   appears 3 times
A[3]=5   appears 2 times
A[4]=3   appears 1 time
A[5]=10  appears 0 times
```

### Step 3 — Obtain `freq` efficiently with difference array

For each range `[L,R]`:

```text
diff[L]     += 1
diff[R+1]   -= 1
```

Process `[1,3]`:

```text
+1 at 1
-1 at 4
```

Process `[2,4]`:

```text
+1 at 2
-1 at 5
```

Process `[2,2]`:

```text
+1 at 2
-1 at 3
```

Combine all marks:

```text
index:   1    2    3    4    5    6
diff:   +1   +2   -1   -1   -1    0
```

Prefix:

```text
running at 1 = 1
running at 2 = 1+2  = 3
running at 3 = 3-1  = 2
running at 4 = 2-1  = 1
running at 5 = 1-1  = 0
```

Thus:

```text
freq = [1,3,2,1,0]
```

### Step 4 — Turn index frequencies into value frequencies

Pairs:

```text
(index 1) value 8  -> frequency 1
(index 2) value 3  -> frequency 3
(index 3) value 5  -> frequency 2
(index 4) value 3  -> frequency 1
(index 5) value 10 -> frequency 0
```

As pairs:

```text
(8,1)
(3,3)
(5,2)
(3,1)
(10,0)
```

Sort by value:

```text
(3,3)
(3,1)
(5,2)
(8,1)
(10,0)
```

Merge equal values:

```text
value 3 -> 3+1 = 4 copies
value 5 -> 2 copies
value 8 -> 1 copy
```

Now:

```text
value:       3   5   8
frequency:   4   2   1
```

### Step 5 — Build cumulative frequency

```text
value 3:
there are 4 elements <= 3

value 5:
there are 4+2 = 6 elements <= 5

value 8:
there are 4+2+1 = 7 elements <= 8
```

So:

```text
value:       3   5   8
cumFreq:     4   6   7
```

Interpret it as positions in sorted `S`:

```text
positions:  1  2  3  4 | 5  6 | 7
values:     3  3  3  3 | 5  5 | 8
                         ^
```

Hence:

```text
K=1 -> 3
K=4 -> 3
K=5 -> 5
K=6 -> 5
K=7 -> 8
K=8 -> -1
```

### Why `lower_bound(cumulative, K)`?

We need the first value whose cumulative frequency reaches position `K`.

For:

```text
cum = [4,6,7]
K = 5
```

Check:

```text
4 < 5       -> not enough elements yet
6 >= 5      -> position 5 belongs here
```

The corresponding value is `5`.

So we need:

```text
lower_bound(cumulative.begin(), cumulative.end(), K)
```

because `lower_bound` finds the first element `>= K`.

## Correct C++ solution

**Input / output contract**

Read `T`. For each test case read `N M Q`, then `N` integers, `M` inclusive ranges `l r`, then `Q` positive ranks `K` (1-based). Print the answers on one line per test case, using `-1` for a rank greater than the multiset size.

```cpp
#include <bits/stdc++.h>
using namespace std;

using int64 = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;

    while (T--) {
        int N, M, Q;
        cin >> N >> M >> Q;

        vector<int64> A(N + 1);
        for (int i = 1; i <= N; ++i) cin >> A[i];

        // Step 1: coverage count of every original index.
        vector<int64> diff(N + 2, 0);

        for (int i = 0; i < M; ++i) {
            int l, r;
            cin >> l >> r;
            diff[l] += 1;
            diff[r + 1] -= 1;
        }

        vector<int64> freq(N + 1, 0);
        for (int i = 1; i <= N; ++i) {
            freq[i] = freq[i - 1] + diff[i];
        }

        // Step 2: value + multiplicity.
        vector<pair<int64, int64>> items;
        items.reserve(N);

        for (int i = 1; i <= N; ++i) {
            if (freq[i] > 0) {
                items.push_back({A[i], freq[i]});
            }
        }

        sort(items.begin(), items.end());

        // Step 3: merge equal values and build cumulative frequencies.
        vector<int64> values;
        vector<int64> cumulative;

        for (auto [value, count] : items) {
            if (values.empty() || values.back() != value) {
                values.push_back(value);
                cumulative.push_back(count);
            } else {
                cumulative.back() += count;
            }
        }

        for (int i = 1; i < (int)cumulative.size(); ++i) {
            cumulative[i] += cumulative[i - 1];
        }

        // Step 4: answer each K-th query.
        for (int qi = 0; qi < Q; ++qi) {
            int64 K;
            cin >> K;

            int64 answer = -1;

            if (!cumulative.empty() && K <= cumulative.back()) {
                int pos = lower_bound(cumulative.begin(), cumulative.end(), K)
                        - cumulative.begin();
                answer = values[pos];
            }

            cout << answer << (qi + 1 == Q ? '\n' : ' ');
        }
    }
}
```

**Sample input**

```text
1
5 3 6
8 3 5 3 10
1 3
2 4
2 2
1 4 5 6 7 8
```

**Expected output**

```text
3 3 5 5 8 -1
```

## Why `long long` is required

Maximum total size of conceptual `S` can be roughly:

```text
M * N = 10^5 * 10^5 = 10^10
```

So 32-bit `int` is unsafe for cumulative frequency.

`long long` is enough for these stated `N,M` limits, and queries themselves can be up to `10^18`.

## Complexity

For each test case:

```text
Read ranges + diff marks:   O(M)
Coverage prefix:            O(N)
Sort values/frequencies:    O(N log N)
Merge/prefix frequencies:   O(N)
Q lower_bound queries:      O(Q log N)

Total: O(M + N log N + Q log N)
Space: O(N)
```

## Recognition and common mistakes

Repeated ranges → index coverage → sort by value → cumulative frequencies → K-th query. Do not ignore multiplicities. Exclude zero-frequency values and return `-1` when K exceeds the total count. K is a 1-based position.

[↑ Back to TOC](#table-of-contents)

[← Previous: Snuke Prime](011_SNUKE_PRIME.md) · [Course index](README.md) · [Next: Revision, complexity, practice & sources →](013_REVISION_AND_PRACTICE.md)
