---
tags: [day]
date: 2026-12-19
---
# DSA — Day 5: Sorting, Intervals & Matrix

Back to [[00 Home]] · Plan: [[20-Day Plan]] · Previous: [[Day 04]]

## Warm-up (spaced revision)
Redo these using only their **one-line idea**:
- [ ] [[LC 33 - Search in Rotated Sorted Array]]: one half is always sorted
- [ ] [[LC 1011 - Capacity To Ship Packages Within D Days]]: search on answer + greedy check
- [ ] [[LC 75 - Sort Colors]]: from Day 2, the Dutch flag. Today's 3-way quicksort reuses it.

## Concepts for today
- [[Sorting]]: merge sort, quick sort, counting sort, stability, C++ comparators
- [[Intervals]]: sort by start to merge, sort by end to keep the most
- [[Matrix Tricks]]: transpose + reverse, spiral boundaries, in-place markers

## Problems
- [ ] [[LC 912 - Sort an Array]] — Implement Merge Sort + Quick Sort
- [ ] [[LC 88 - Merge Sorted Array]] — Two Pointers from the End
- [ ] [[LC 56 - Merge Intervals]] — [[Sorting]] / [[Intervals]]
- [ ] [[LC 57 - Insert Interval]] — [[Intervals]]
- [ ] [[LC 435 - Non-overlapping Intervals]] — [[Intervals]] / [[Greedy]]
- [ ] [[LC 48 - Rotate Image]] — [[Matrix Tricks]] (transpose + reverse)
- [ ] [[LC 54 - Spiral Matrix]] — [[Matrix Tricks]] (boundaries)
- [ ] [[LC 73 - Set Matrix Zeroes]] — [[Matrix Tricks]] (in-place markers)

Suggested order: 88 → 912 → 56 → 57 → 435 → 48 → 54 → 73

## Day 5 takeaways
- **Merge sort:** stable, always O(n log n), O(n) space. The **merge step** shows up everywhere (#88, inversion count, k lists).
- **Quick sort:** in-place and fast on average. Use a **random pivot** plus a **3-way partition**, or sorted / duplicate-heavy inputs make it O(n²).
- **Comparators:** return `a < b`, never `<=`, and take arguments by `const&`.
- **Intervals:** to merge, sort by **start**. To remove the fewest / keep the most, sort by **end**.
- **Matrix:** rotate = transpose + reverse rows. Spiral = 4 boundaries with re-checks. O(1)-space flags go in row 0 / column 0.

## My notes / doubts
-
