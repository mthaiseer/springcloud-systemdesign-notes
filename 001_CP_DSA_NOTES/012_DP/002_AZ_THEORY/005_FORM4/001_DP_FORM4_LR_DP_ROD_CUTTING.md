# Form 4 — LR DP
## Minimum-Cost Rod Cutting

> **Core idea:** When the problem is defined on a **contiguous interval** and choosing one point `P` splits that interval into **two independent subintervals**, think `dp(L,R)`.

# Table of Contents

- [0. Prerequisites](#0-prerequisites)
- [1. Understand the Problem](#1-understand-the-problem)
- [2. Decide the Form](#2-decide-the-form)
- [3. State Space Formulation](#3-state-space-formulation)
- [4. Transition Design](#4-transition-design)
- [5. Base Case](#5-base-case)
- [6. Memoization](#6-memoization)
- [7. Full Recurrence](#7-full-recurrence)
- [8. Step-by-Step Dry Run](#8-step-by-step-dry-run)
- [9. Time Complexity](#9-time-complexity)
- [10. C++17 Code](#10-c17-code)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Recognition Checklist](#12-recognition-checklist)
- [13. Final Mental Model](#13-final-mental-model)

---

# 0. Prerequisites

Before Form 4, know these ideas.

## 0.1 Recursion on a range

Instead of solving:

```text
from index i onward
```

we solve:

```text
between two boundaries L and R
```

So the state has two endpoints:

```text
dp(L,R)
```

## 0.2 Contiguous interval

Suppose cut positions are:

```text
x[0], x[1], x[2], ... , x[n]
```

The current rod segment is:

```text
[x[L], x[R]]
```

Its physical length is:

```text
x[R] - x[L]
```

ASCII:

```text
x[L]                         x[R]
  |----------------------------|
          current rod

length = x[R] - x[L]
```

## 0.3 Splitting at one point

If we cut at position:

```text
P
```

where:

```text
L < P < R
```

then:

```text
[L,R]
```

becomes:

```text
[L,P]
+
[P,R]
```

ASCII:

```text
x[L]           x[P]            x[R]
  |--------------|---------------|
       left             right
```

The two sides can now be solved independently.

## 0.4 Minimization DP

The goal is:

```text
minimum total cutting cost
```

So initialize:

```text
ans = INF
```

and use:

```text
min(...)
```

## 0.5 Memoization

The same interval `(L,R)` may be created through different cutting orders.

```text
first visit
    |
    v
compute dp[L][R]
    |
    v
store answer

later visit
    |
    v
reuse answer
```

---

# 1. Understand the Problem

We have one rod with required cut positions.

Whenever we cut a current rod segment, the cost is:

```text
length of that current rod
```

The goal is:

```text
perform all required cuts
with minimum total cost
```

## 1.1 Why cutting order matters

Suppose the full rod length is `10`.

```text
0 -------------------------- 10
        2      5       8
```

If we first cut at `2`:

```text
0 ---- 2 ------------------- 10

cost = 10
```

The remaining large piece has length:

```text
10 - 2 = 8
```

If we instead cut at `5`:

```text
0 ----------- 5 ------------ 10

cost = 10
```

we get two pieces of length `5`.

So:

```text
different first cut
=
different future subproblems
=
different total cost
```

---

# 2. Decide the Form

The Form-4 mental picture is:

```text
one interval
     |
     v
choose a split point
     |
     v
two smaller intervals
```

ASCII:

```text
L ----------------------------- R
               P
               |
               v

L ------------- P ------------- R
      left             right
```

Both parameters describe the same interval:

```text
dp(L,R)
```

This is **LR DP / Interval DP**.

---

# 3. State Space Formulation

Define:

```text
dp(L,R)
=
minimum total cost
to perform all required cuts
strictly between x[L] and x[R]
```

Current segment:

```text
x[L] ------------------------ x[R]
```

The answer to the whole problem is:

```text
dp(0,n)
```

with:

```text
x[0] = 0
x[n] = rod endpoint
```

and:

```text
x[1] ... x[n-1]
```

as internal cut positions.

## 3.1 Why the endpoints are enough

Once we know `L` and `R`, the current rod is fully determined:

```text
[x[L], x[R]]
```

Everything outside this interval has already been handled.

So `(L,R)` completely describes the subproblem.

---

# 4. Transition Design

At:

```text
dp(L,R)
```

choose which cut happens **first** inside this interval.

Let that cut be:

```text
P
```

where:

```text
L < P < R
```

## 4.1 Current cut cost

Before the cut, the whole current rod length is:

```text
x[R] - x[L]
```

So the current cut costs:

```text
x[R] - x[L]
```

This cost is the same for every `P` inside the same state `(L,R)`.

## 4.2 Future subproblems

After cutting at `P`:

```text
[L,R]
```

splits into:

```text
[L,P]
and
[P,R]
```

So future cost is:

```text
dp(L,P) + dp(P,R)
```

## 4.3 One transition

For a fixed `P`:

```text
cost
=
(x[R] - x[L])
+
dp(L,P)
+
dp(P,R)
```

ASCII:

```text
x[L]                 x[P]                 x[R]
  |--------------------|--------------------|
           left                  right

current cost:
x[R] - x[L]

future:
dp(L,P) + dp(P,R)
```

## 4.4 Try all possible first cuts

```text
P = L+1
P = L+2
...
P = R-1
```

Take the minimum:

```text
                     dp(L,R)
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
      P=L+1           P=L+2           ...
        |               |
        v               v
 current + left     current + left
       + right           + right
        \               /
         \             /
          +-----+-----+
                |
                v
               MIN
```

---

# 5. Base Case

When:

```text
L + 1 == R
```

there is no cut index strictly between them.

ASCII:

```text
x[L] -------- x[R]

no internal cut
```

So:

```text
dp(L,R) = 0
```

---

# 6. Memoization

Use the recursive order:

```text
1. Pruning
2. Base Case
3. Cache Check
4. Compute / Transition
5. Save and Return
```

For this problem:

```text
Pruning
-> none

Base Case
-> L+1 == R

Cache Check
-> dp[L][R] != -1

Compute
-> try every P in (L,R)

Save and Return
-> dp[L][R] = ans
```

---

# 7. Full Recurrence

Base:

```text
dp(L,R) = 0
if L+1 == R
```

Transition:

```text
dp(L,R)
=
min over L<P<R of

(x[R] - x[L])
+
dp(L,P)
+
dp(P,R)
```

Compactly:

```text
dp(L,R)
=
min(
    (x[R]-x[L]) + dp(L,P) + dp(P,R)
)
```

for every:

```text
P in [L+1, R-1]
```

---

# 8. Step-by-Step Dry Run

Use:

```text
x = [0, 2, 5, 10]
```

So:

```text
rod length = 10
required cuts = 2 and 5
```

We need:

```text
dp(0,3)
```

ASCII:

```text
0 ------ 2 -------- 5 ---------------- 10
x[0]    x[1]      x[2]               x[3]
```

Possible first cuts:

```text
P = 1 -> cut at 2
P = 2 -> cut at 5
```

## 8.1 First cut at 2

Current cost:

```text
10 - 0 = 10
```

Subproblems:

```text
dp(0,1) + dp(1,3)
```

Since:

```text
dp(0,1) = 0
```

and:

```text
dp(1,3)
```

contains one cut at `5`:

```text
cost = 10 - 2 = 8
```

So:

```text
total = 10 + 0 + 8 = 18
```

## 8.2 First cut at 5

Current cost:

```text
10 - 0 = 10
```

Subproblems:

```text
dp(0,2) + dp(2,3)
```

Here:

```text
dp(2,3) = 0
```

and:

```text
dp(0,2)
```

contains one cut at `2`:

```text
cost = 5 - 0 = 5
```

So:

```text
total = 10 + 5 + 0 = 15
```

## 8.3 Take minimum

```text
cut at 2 -> 18
cut at 5 -> 15
```

Therefore:

```text
dp(0,3) = 15
```

ASCII:

```text
                        [0,10]
                       cost 10
                     /         \
                    /           \
              cut at 2        cut at 5
                 |               |
                 v               v
              [2,10]           [0,5]
              cost 8            cost 5
                 |               |
                 v               v
              total 18        total 15

                    answer = 15
```

---

# 9. Time Complexity

## 9.1 Number of states

State:

```text
dp(L,R)
```

There are at most:

```text
O(N²)
```

interval states.

## 9.2 Work per state

For each `(L,R)`, try every pivot:

```text
P = L+1 ... R-1
```

Worst case:

```text
O(N)
```

## 9.3 Total

```text
O(N²) states
×
O(N) transitions
=
O(N³)
```

Space:

```text
O(N²)
```

for memoization.

The lecture also poses:

```text
Can you solve it better than O(N³)?
```

That optimization is beyond this basic Form-4 recurrence.

---

# 10. C++17 Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int n;
int x[1001];
int dp[1001][1001];

int rec(int l, int r) {
    // Pruning
    // None

    // Base Case
    if (l + 1 == r) {
        return 0;
    }

    // Cache Check
    if (dp[l][r] != -1) {
        return dp[l][r];
    }

    // Compute / Transition
    int ans = 1e9;

    for (int p = l + 1; p <= r - 1; p++) {
        ans = min(ans, x[r] - x[l] + rec(l, p) + rec(p, r));
    }

    // Save and Return
    return dp[l][r] = ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n;

    for (int i = 1; i <= n; i++) {
        cin >> x[i];
    }

    x[0] = 0;

    memset(dp, -1, sizeof(dp));

    cout << rec(0, n) << '\n';
}
```

## 10.1 Input interpretation from the lecture code

The code reads:

```text
x[1] ... x[n]
```

sets:

```text
x[0] = 0
```

and solves:

```text
rec(0,n)
```

So conceptually:

```text
x[n]
```

is the right endpoint of the whole rod, and:

```text
x[1] ... x[n-1]
```

are the required internal cuts.

---

# 11. Common Mistakes

## 11.1 Using `dp(i)` instead of `dp(L,R)`

The cutting cost depends on both boundaries.

Correct:

```text
dp(L,R)
```

## 11.2 Using `x[P]` as current cost

Wrong.

The current cut costs the length of the current rod:

```text
x[R] - x[L]
```

## 11.3 Forgetting one recursive side

After cutting at `P`, both sides remain:

```text
dp(L,P) + dp(P,R)
```

## 11.4 Trying only one pivot

The best first cut is unknown.

Try every:

```text
L < P < R
```

and take the minimum.

## 11.5 Wrong base case

When:

```text
L+1 == R
```

there is no internal cut.

Return:

```text
0
```

## 11.6 Thinking current cost depends on P

For fixed `(L,R)`:

```text
x[R] - x[L]
```

is constant.

`P` only changes future subproblems.

---

# 12. Recognition Checklist

Think Form 4 / LR DP when you see:

```text
one interval
+
choose a split point
+
split into two independent intervals
```

Ask:

```text
1. Is the current subproblem a contiguous range?

2. Do I need both boundaries?
   -> dp(L,R)

3. Can I choose a pivot P inside?

4. Does choosing P split into:
   [L,P] and [P,R]?

5. Are the two sides independent afterward?

6. Is there a cost for the current whole interval?

7. Do I try every possible P?

8. Is the objective min or max?

9. Base case:
   no valid split remains?

10. Complexity:
    O(N²) states × O(N) pivots?
```

---

# 13. Final Mental Model

```text
                   INTERVAL [L,R]
                         |
                         v
                  choose pivot P
                         |
             +-----------+-----------+
             |                       |
             v                       v
          [L,P]                    [P,R]
             |                       |
             v                       v
         dp(L,P)                 dp(P,R)
             \                       /
              \                     /
               +---------+---------+
                         |
                         v
                  combine answers
```

For rod cutting:

```text
current cost
=
x[R] - x[L]

future
=
dp(L,P) + dp(P,R)
```

Therefore:

```text
dp(L,R)
=
min over P

(x[R]-x[L])
+
dp(L,P)
+
dp(P,R)
```

Complexity:

```text
states:
O(N²)

transitions/state:
O(N)

total:
O(N³)
```

The one sentence to remember:

```text
LR DP = choose a pivot inside [L,R],
pay/combine the current interval cost,
then solve the left and right intervals independently.
```
