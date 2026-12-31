---
tags: [day]
date: 2026-12-12
---
# DSA — Day 2: Two Pointers

Back to [[00 Home]] · Plan: [[20-Day Plan]] · Previous: [[Day 01]]

## Warm-up (spaced revision from Day 1)
Redo these using only their **one-line idea**:
- [ ] [[LC 1 - Two Sum]]: compare it with today's #167, where the array is sorted
- [ ] [[LC 283 - Move Zeroes]]: the read/write pointer pattern
- [ ] [[LC 560 - Subarray Sum Equals K]]

## Concepts for today
- [[Two Pointers]]: the opposite-ends variant and **why moving one pointer is safe**
- [[Dutch National Flag]]: 3-way partition with three pointers

## Problems
- [ ] [[LC 125 - Valid Palindrome]] — [[Two Pointers]] / [[String]]
- [ ] [[LC 167 - Two Sum II]] — [[Two Pointers]]
- [ ] [[LC 15 - 3Sum]] — Sorting + [[Two Pointers]]
- [ ] [[LC 11 - Container With Most Water]] — [[Two Pointers]] / [[Greedy]]
- [ ] [[LC 75 - Sort Colors]] — [[Dutch National Flag]]
- [ ] [[LC 42 - Trapping Rain Water]] — [[Two Pointers]] / [[Prefix Sum|Prefix Max]]

Suggested order: 125 → 167 → 15 (builds on 167) → 11 → 75 → 42 (hardest)

## Day 2 takeaways
- Opposite-end pointers work when each comparison lets you **rule out one end for good**. Always be able to say *why* the discarded element can't be part of the answer.
- **Sorted + pair sum → two pointers** (O(1) space). **Unsorted + pair sum + need indices → hash map** (Day 1, #1).
- **k-Sum** = sort + fix (k−2) elements + two pointers. Skip duplicates at every level.
- **Container vs Trapping Water**: container uses only the 2 chosen walls, while trapping water adds up the water above **every** bar.
- **Dutch flag**: never advance `mid` after swapping with `high`.

## My notes / doubts
-
