---
tags: [day]
date: 2026-12-17
---
# DSA — Day 4: Binary Search

Back to [[00 Home]] · Plan: [[20-Day Plan]] · Previous: [[Day 03]]

## Warm-up (spaced revision)
Redo these using only their **one-line idea**:
- [ ] [[LC 3 - Longest Substring Without Repeating Characters]]: longest-window template
- [ ] [[LC 76 - Minimum Window Substring]]: shortest-window template plus `need` / `missing`
- [ ] [[LC 238 - Product of Array Except Self]]: from Day 1, prefix / suffix

## Concepts for today
- [[Binary Search]]: the monotonic predicate, 3 templates, lower/upper bound, the STL functions
- [[Binary Search on Answer]]: search the **range of answers** with a greedy `feasible()` check

## Problems
- [ ] [[LC 704 - Binary Search]] — [[Binary Search]]
- [ ] [[LC 34 - Find First and Last Position of Element in Sorted Array]] — Lower / Upper Bound
- [ ] [[LC 33 - Search in Rotated Sorted Array]] — Modified Binary Search
- [ ] [[LC 153 - Find Minimum in Rotated Sorted Array]] — Modified Binary Search
- [ ] [[LC 74 - Search a 2D Matrix]] — Binary Search on a flattened 2D matrix
- [ ] [[LC 875 - Koko Eating Bananas]] — [[Binary Search on Answer]]
- [ ] [[LC 1011 - Capacity To Ship Packages Within D Days]] — [[Binary Search on Answer]]
- [ ] [[LC 4 - Median of Two Sorted Arrays]] — Binary Search on a partition

Suggested order: 704 → 34 → 153 → 33 → 74 → 875 → 1011 → 4 (hardest)

## Day 4 takeaways
- Binary search needs a **monotonic yes/no question**, not necessarily a sorted array.
- `mid = lo + (hi - lo) / 2`. Use the `ans` variable template to find boundaries without off-by-one errors.
- **Rotated array:** one half is always sorted. Check whether the target lies inside it.
- **Search on answer:** "min X such that …" or "minimise the max". Pick `lo`/`hi`, write a greedy `feasible(x)`, then binary search. That's O(n log range).
- **Median of two arrays:** binary search on *how many elements to take from the smaller array*.

## My notes / doubts
-
