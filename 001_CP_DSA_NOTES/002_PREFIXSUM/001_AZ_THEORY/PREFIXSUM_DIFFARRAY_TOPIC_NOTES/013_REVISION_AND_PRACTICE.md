# Revision, complexity, practice & sources

[← Previous: Kth Val](012_KTH_VALUE.md) · [Course index](README.md)

> Indexing convention: most algebra uses 1-based indexing; code explicitly states its indexing.

## Table of Contents

- [14. Pattern Recognition Cheat Sheet](#14-pattern-recognition-cheat-sheet)
  - [Prefix-sum patterns](#prefix-sum-patterns)
  - [Difference-array patterns](#difference-array-patterns)
  - [The 60-second decoding checklist](#the-60-second-decoding-checklist)
- [15. Complexity Cheat Sheet](#15-complexity-cheat-sheet)
- [16. Practice Checklist](#16-practice-checklist)
- [Source / Lecture Mapping](#source--lecture-mapping)

---

# 14. Pattern Recognition Cheat Sheet

## Prefix-sum patterns

| Signal in statement | Transformation | Data to precompute |
|---|---|---|
| many `sum(L,R)` | subtract prefixes | `ΣA[i]` |
| weighted `1,2,3,...` | `i-L+1 = i-(L-1)` | `ΣA[i]`, `ΣiA[i]` |
| AP weights `a+(i-L)d` | `di + (a-dL)` | `ΣA[i]`, `ΣiA[i]` |
| GP weights `r^(i-L)` | `r^i * r^-L` | `ΣA[i]r^i` |
| equal counts of two categories | map to `+1/-1` | prefix state + first occurrence |
| rectangle sums | inclusion-exclusion | 2D prefix |

## Difference-array patterns

| Signal in statement | Technique |
|---|---|
| many `[L,R] += X` updates | `diff[L]+=X`, `diff[R+1]-=X` |
| queries activate ranges of operations | difference array over operations, then another over array |
| add AP on a range | range-add linear coefficients `C*i+B` |
| add GP on a range | recurrence difference `D[i]=x[i]-r*x[i-1]` |
| huge coordinates, few changes | event points + compression/sweep |
| K-th value after repeated ranges | coverage diff + sort by value + cumulative frequency |

## The 60-second decoding checklist

When you read a problem, ask in this order:

```text
1. What is repeated?
   - queries?
   - range updates?
   - range selections?

2. Can I replace a whole range by two boundary events?
   YES -> difference array candidate

3. Can I replace a range answer by total-to-R minus total-before-L?
   YES -> prefix sum candidate

4. Are weights based on position inside [L,R]?
   Write local position = i-L+1
   Then algebraically expand.

5. Does the same prefix/state repeating imply something about the middle?
   YES -> prefix-state + map

6. Are coordinates huge but only boundaries matter?
   YES -> coordinate compression / sweep line

7. Is the answer asking for K-th after multiplicities?
   Convert to value + frequency, cumulative counts, lower_bound.
```

[↑ Back to TOC](#table-of-contents)

---

# 15. Complexity Cheat Sheet

```text
1D prefix build                      O(N)
1D range query                      O(1)
2D prefix build                     O(NM)
2D rectangle query                  O(1)
Weighted AP prefix build            O(N)
Weighted AP query                   O(1)
Weighted GP prefix build            O(N + log MOD)
Weighted GP query                   O(1)
Contiguous Array                    O(N) expected
Difference update                   O(1)
Recover diff array                  O(N)
AP / GP range updates (all)          O(N + Q)
Greg and Array                      O(N + M + K)
Coordinate compression              O(N log N)
Snuke Prime                         O(N log N)
Kth Val                             O(M + N log N + Q log N)
```

[↑ Back to TOC](#table-of-contents)

---

# 16. Practice Checklist

After studying this notebook, you should be able to derive these without memorizing code:

- [ ] `sum(L,R) = P[R]-P[L-1]`
- [ ] 2D rectangle inclusion-exclusion formula
- [ ] Why weighted local index is `i-L+1`
- [ ] Why `i-L+1 = i-(L-1)` creates two prefix sums
- [ ] General AP query formula `d*Σ(iA[i]) + (a-dL)*ΣA[i]`
- [ ] GP exponent shifting `r^(i-L)=r^i*r^-L`
- [ ] Convert equal 0/1 counts to zero-sum using `0 -> -1`, `1 -> +1`
- [ ] Boundary update `diff[L]+=X`, `diff[R+1]-=X`
- [ ] Two-layer difference arrays in Greg and Array
- [ ] AP range update as linear function `C*i+B`
- [ ] GP range update via recurrence difference
- [ ] Why interval compression keeps `L` and `R+1`
- [ ] Why compressed spans must multiply by coordinate distance
- [ ] Kth Val: ranges -> coverage frequency -> sort -> cumulative -> lower_bound

[↑ Back to TOC](#table-of-contents)

---

# Source / Lecture Mapping

This tutorial was organized around the materials you supplied:

- **TLE Level 2 — Prefix Sums**: 1D prefix sums, O(1) subarray queries, 2D prefix sums, rectangle inclusion-exclusion, Forest Queries.
- **TLE Level 2 — Prefix Sums Problem Solving & Difference Arrays**: weighted prefix query, Contiguous Array, ordinary difference arrays, Greg and Array.
- **TLE Level 2 — Coordinate Compression**: compression principles and Snuke Prime.
- **GitHub — `PriyamTLE/Level-2-Lecture-Codes`, Module 01**: lecture implementations for 1D prefix sums, weighted prefix sums, 2D prefix sums, Contiguous Array, range-add difference arrays, and Snuke Prime.
- **Requested extensions**: AP/GP weighted prefix queries, AP/GP deferred range updates, and the full **Kth Val** derivation/solution.

GitHub module:
`https://github.com/PriyamTLE/Level-2-Lecture-Codes/tree/main/Module%2001%20-%20Prefix%20Sums%20%26%20Difference%20Arrays`

[← Previous: Kth Val](012_KTH_VALUE.md) · [Course index](README.md)
