# Prefix Sums, Difference Arrays & Coordinate Compression

Topic-wise study notes split from the cleaned master note. Original section numbers are retained inside each file.

## Study order

### Foundations

- [000 — Foundations & core mental model](000_FOUNDATIONS.md)

### Prefix sums

- [001 — 1D prefix sum](001_1D_PREFIX_SUM.md)
- [002 — 2D prefix sum](002_2D_PREFIX_SUM.md)
- [003 — AP weighted prefix queries](003_AP_WEIGHTED_PREFIX_SUM.md)
- [004 — GP weighted prefix queries](004_GP_WEIGHTED_PREFIX_SUM.md)
- [005 — Prefix state — Contiguous Array](005_PREFIX_STATE_CONTIGUOUS_ARRAY.md)

### Difference arrays

- [006 — Difference array — range addition](006_DIFFERENCE_ARRAY.md)
- [007 — Greg and Array](007_GREG_AND_ARRAY.md)
- [008 — AP range updates](008_AP_RANGE_UPDATES.md)
- [009 — GP range updates](009_GP_RANGE_UPDATES.md)

### Compression and combined problems

- [010 — Coordinate compression](010_COORDINATE_COMPRESSION.md)
- [011 — Snuke Prime](011_SNUKE_PRIME.md)
- [012 — Kth Val](012_KTH_VALUE.md)

### Revision

- [013 — Revision, complexity, practice & sources](013_REVISION_AND_PRACTICE.md)

## How to study

Read prerequisites, solve the direct problem on paper, derive the formula, dry-run the ASCII example, implement independently, then check complexity and recognition.

All 12 technical notes now include complete standalone C++17 programs with input/output contracts and sample tests. The general AP weighted-query variant has its own runnable program. The input formats for generic techniques are teaching formats; adapt them to the judge statement when necessary. Foundations and revision are reference notes, so they do not have standalone solutions.

## Verification

All 13 programs were compiled with GNU C++17 and passed their documented sample input/output. Each also passed 25 randomized small-input comparisons with a direct/brute-force implementation (325 comparisons total), including negative values, overlap, duplicate ranks, and zero GP ratios where applicable. These are local tests, not online judge submissions.
