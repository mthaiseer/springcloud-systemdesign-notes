# Prefix state — Contiguous Array

[← Previous: GP weighted prefix queries](004_GP_WEIGHTED_PREFIX_SUM.md) · [Course index](README.md) · [Next: Difference array — range addition →](006_DIFFERENCE_ARRAY.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [6. Prefix-State Pattern — Contiguous Array](#6-prefix-state-pattern--contiguous-array)
  - [Prerequisites](#prerequisites)
  - [Direct Problem](#direct-problem)
  - [Step 1 — Convert equal counts into zero sum](#step-1--convert-equal-counts-into-zero-sum)
  - [Step 2 — Derive the length and keep the earliest prefix](#step-2--derive-the-length-and-keep-the-earliest-prefix)
  - [Step 3 — Detailed dry run with 0 1 0 1](#step-3--detailed-dry-run-with-0-1-0-1)
  - [C++ O(N)](#c-on)
  - [Complexity and edge case](#complexity-and-edge-case)

---

# 6. Prefix-State Pattern — Contiguous Array

## Prerequisites

- Prefix sum identity.
- Hash map and first occurrence.
- Array index vs prefix boundary; zero-based indexing in this section.

## Direct Problem

Given a binary array, find the length of the longest contiguous subarray containing equal numbers of 0 and 1. Enumerating all subarrays with a running balance takes `O(N²)`.

## Step 1 — Convert equal counts into zero sum

We want equal numbers of `0` and `1`.

Convert:

```text
0 -> -1
1 -> +1
```

Then:

```text
equal number of 0 and 1
        |
        v
equal number of -1 and +1
        |
        v
subarray sum = 0
```

Now recall the prefix identity:

```text
sum(L..R) = prefix[R] - prefix[L-1]
```

For the subarray sum to be zero:

```text
prefix[R] - prefix[L-1] = 0
```

Therefore:

```text
prefix[R] = prefix[L-1]
```

That is why a repeated prefix value gives a zero-sum segment between the two prefix positions.

## Step 2 — Derive the length and keep the earliest prefix

Suppose the same prefix value was first seen at prefix index `j`, and appears again after processing array index `i`.

The balanced subarray is:

```text
          wanted subarray
        <----------------->
... [j] [j+1] [j+2] ... [i]
     ^
     old prefix ends here
```

The old prefix position `j` is NOT part of the subarray.

The actual subarray starts at:

```text
j + 1
```

and ends at:

```text
i
```

Normal inclusive length is:

```text
R-L+1
```

Substitute:

```text
R = i
L = j+1
```

Then:

```text
length
= i - (j+1) + 1
= i - j - 1 + 1
= i - j
```

Therefore:

```text
i - first[pref]
```

is correct.

There is no extra `+1`.

### Why store only the earliest index?

For a fixed current index `i`, we want the longest possible segment.

```text
length = i - oldIndex
```

To maximize this length, `oldIndex` should be as small as possible.

Therefore:

```text
if (!first.count(pref))
    first[pref] = i;
```

Store only the first occurrence.

## Step 3 — Detailed dry run with 0 1 0 1

Input:

```text
nums:     0    1    0    1
index:    0    1    2    3
```

Convert:

```text
mapped:  -1   +1   -1   +1
```

We also create an imaginary prefix position before the array:

```text
index -1
prefix = 0
```

ASCII:

```text
prefix position:   -1     0     1     2     3
                    |     |     |     |     |
array element:            0     1     0     1
mapped value:            -1    +1    -1    +1

prefix value:       0    -1     0    -1     0
```

Initialize:

```text
first[0] = -1;
```

### i = 0

```text
nums[0] = 0 -> -1
pref = 0 + (-1) = -1
```

`-1` has not been seen.

Store:

```text
first[-1] = 0
```

### i = 1

```text
nums[1] = 1 -> +1
pref = -1 + 1 = 0
```

`0` was seen at `-1`.

So the zero-sum subarray is:

```text
old prefix at -1
        |
        v
       -1 | 0   1
          |<---->
            0   1

length = 1 - (-1) = 2
```

### i = 2

```text
nums[2] = 0 -> -1
pref = 0 - 1 = -1
```

`-1` was first seen at `0`.

Balanced part is:

```text
prefix index 0
      |
      v
index 0 | 1   2
          <---->
           1   0

length = 2 - 0 = 2
```

Notice why index `0` itself is excluded: the segment begins at `0+1 = 1`.

### i = 3

```text
nums[3] = 1 -> +1
pref = -1 + 1 = 0
```

`0` was first seen at `-1`.

```text
-1 | 0   1   2   3
   |<-------------->
      0   1   0   1

length = 3 - (-1) = 4
```

So the answer is `4`.

## C++ O(N)

**Input / output contract**

Read `n`, followed by `n` binary values. Print the maximum balanced subarray length (0 if no such nonempty subarray exists). Internal indices are 0-based.

```cpp
#include <bits/stdc++.h>
using namespace std;

int findMaxLength(vector<int>& nums) {
    unordered_map<int, int> first;
    first[0] = -1;

    int pref = 0;
    int ans = 0;

    for (int i = 0; i < (int)nums.size(); ++i) {
        pref += (nums[i] == 0 ? -1 : 1);

        if (first.count(pref)) {
            ans = max(ans, i - first[pref]);
        } else {
            first[pref] = i; // keep earliest only
        }
    }

    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> nums(n);
    for (int& x : nums) cin >> x;
    cout << findMaxLength(nums) << '\n';
}
```

**Sample input**

```text
4
0 1 0 1
```

**Expected output**

```text
4
```

### General pattern

```text
condition on subarray
      |
      v
convert each element to a contribution
      |
      v
condition becomes subarray sum/state = X
      |
      v
use prefix state + hash map
```

## Complexity and edge case

Expected `O(N)` time with hash lookup; `O(N)` space. Initialize `first[0]=-1` to detect balanced subarrays starting at index 0. Do not overwrite an earlier occurrence.

[↑ Back to TOC](#table-of-contents)

[← Previous: GP weighted prefix queries](004_GP_WEIGHTED_PREFIX_SUM.md) · [Course index](README.md) · [Next: Difference array — range addition →](006_DIFFERENCE_ARRAY.md)
