# Foundations & core mental model

[Course index](README.md) · [Next: 1D prefix sum →](001_1D_PREFIX_SUM.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [0. Prerequisites — Learn These First](#0-prerequisites--learn-these-first)
  - [0.1 Indexing and range length](#01-indexing-and-range-length)
  - [0.2 Running sum → Prefix sum](#02-running-sum--prefix-sum)
  - [0.3 Prefix cancellation](#03-prefix-cancellation)
  - [0.4 Difference-array boundary idea](#04-difference-array-boundary-idea)
  - [0.5 Arithmetic Progression prerequisite](#05-arithmetic-progression-prerequisite)
  - [0.6 Geometric Progression prerequisite](#06-geometric-progression-prerequisite)
  - [0.7 Prefix-state prerequisite](#07-prefix-state-prerequisite)
  - [0.8 Coordinate-compression prerequisite](#08-coordinate-compression-prerequisite)
  - [0.9 Numeric safety](#09-numeric-safety)
- [1. The Core Mental Model](#1-the-core-mental-model)
  - [Prerequisites](#prerequisites)
  - [Study method](#study-method)

---

# 0. Prerequisites — Learn These First

Learn these foundations once; each technique below lists only its immediate prerequisites.

## 0.1 Indexing and range length

Most algebra in this note uses **1-based indexing**.

```text
index:   1   2   3   4   5
A:      [8] [3] [6] [2] [7]
```

For an inclusive range `[L,R]`:

```text
length = R - L + 1
```

Example:

```text
L = 2
R = 4

index:  1 | 2   3   4 | 5
           <--------->
             [L,R]

length = 4 - 2 + 1 = 3
```

## 0.2 Running sum → Prefix sum

A running sum keeps everything seen so far.

```text
A:        2   5   3   4
running:  2   7  10  14
```

Step by step:

```text
2
2 + 5       = 7
2 + 5 + 3   = 10
2 + 5 + 3+4 = 14
```

Saving every running total gives a prefix-sum array.

## 0.3 Prefix cancellation

The central idea:

```text
P[R]   = [before L] + [L ........ R]
P[L-1] = [before L]

subtract

P[R] - P[L-1] = [L ........ R]
```

Remember:

```text
BIG PREFIX - UNWANTED PREFIX = WANTED RANGE
```

## 0.4 Difference-array boundary idea

Suppose an update says:

```text
add +5 to every index in [2,4]
```

Direct effect:

```text
index:   1   2   3   4   5
add:     0   5   5   5   0
```

Difference representation:

```text
index:   1   2   3   4   5
diff:    0  +5   0   0  -5
             ^           ^
           START        STOP
```

A prefix pass reconstructs the actual effect.

## 0.5 Arithmetic Progression prerequisite

An AP changes by a fixed difference.

```text
5, 7, 9, 11, ...
   +2 +2 +2
```

If the range starts at index `L`, then at index `i`:

```text
steps from L = i - L
```

So:

```text
AP value = a + (i-L)*d
```

This becomes important in both AP prefix queries and AP difference-array updates.

## 0.6 Geometric Progression prerequisite

A GP changes by multiplication.

```text
1, 2, 4, 8, 16, ...
   x2 x2 x2 x2
```

General local weights:

```text
1, r, r^2, r^3, ...
```

At global index `i` for a range starting at `L`:

```text
weight(i) = r^(i-L)
```

Know:

```text
r^(x-y) = r^x / r^y
```

For modular GP sections, also know binary exponentiation and modular inverse.

## 0.7 Prefix-state prerequisite

Prefix techniques can store a **state**, not only a sum.

```text
same prefix state at j and i
          |
          v

----- j ------------------------- i -----
        <----- middle part ----->

net change in the middle = 0
```

This is the core idea behind the Contiguous Array section.

## 0.8 Coordinate-compression prerequisite

You should know:

```text
sort
unique
lower_bound
```

Example:

```text
values:       1000000   5   900   5
sort+unique:  5   900   1000000
rank:         0    1       2
```

The huge coordinates are replaced by small ordered IDs.

## 0.9 Numeric safety

Use `long long` for:

```text
prefix sums
weighted sums
frequency * value
operation count * update value
large accumulated changes
```

[↑ Back to TOC](#table-of-contents)

---

# 1. The Core Mental Model

## Prerequisites

- [Section 0](#0-prerequisites--learn-these-first): indexing, running sum and boundary events.

Prefix sums and difference arrays are two sides of the same idea.

```text
Original values --prefix--> cumulative values
Changes/edges  --prefix--> actual values
```

### Prefix sum

Use it when many queries ask:

```text
"What is the total/state between L and R?"
```

### Difference array

Use it when many operations say:

```text
"Add/change something on every position from L to R"
```

but you only need the final array after all updates.

### Coordinate compression

Use it when positions are huge, for example `1 ... 10^9`, but only a small number of positions are important.

```text
Huge coordinate line:
1 ---------------------------------------------- 10^9

Only events:
      2      4         6               9
      ^      ^         ^               ^

Compress to:
      0      1         2               3
```

## Study method

```text
READ THE PROBLEM
      |
      v
WRITE THE DIRECT SOLUTION
      |
      v
FIND REPEATED WORK / BOUNDARY EVENTS
      |
      v
DERIVE THE FORMULA ON A SMALL EXAMPLE
      |
      v
VERIFY -> IMPLEMENT -> CHECK COMPLEXITY
```

[↑ Back to TOC](#table-of-contents)

[Course index](README.md) · [Next: 1D prefix sum →](001_1D_PREFIX_SUM.md)
