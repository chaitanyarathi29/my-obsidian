---
tags: [day]
date: 2026-12-16
---
# DSA — Day 3: Sliding Window

Back to [[00 Home]] · Plan: [[20-Day Plan]] · Previous: [[Day 02]]

## Warm-up (spaced revision)
Redo these using only their **one-line idea**:
- [ ] [[LC 15 - 3Sum]]: fix one index, then two pointers
- [ ] [[LC 42 - Trapping Rain Water]]: two-pointer version
- [ ] [[LC 560 - Subarray Sum Equals K]]: re-read the "all positive → sliding window" section. It leads straight into today.

## Concepts for today
- [[Sliding Window]]: fixed vs variable windows, **longest vs shortest templates**, the atMost trick, and when windows break (negatives)
- [[Frequency Counting]]: the window state for string problems

## Problems
- [ ] [[LC 643 - Maximum Average Subarray I]] — Fixed Window
- [ ] [[LC 3 - Longest Substring Without Repeating Characters]] — Variable (longest) / [[Hashing]]
- [ ] [[LC 209 - Minimum Size Subarray Sum]] — Variable (shortest)
- [ ] [[LC 1004 - Max Consecutive Ones III]] — Variable (longest)
- [ ] [[LC 424 - Longest Repeating Character Replacement]] — Variable + [[Frequency Counting]]
- [ ] [[LC 567 - Permutation in String]] — Fixed + [[Frequency Counting]]
- [ ] [[LC 76 - Minimum Window Substring]] — Variable (shortest) + [[Frequency Counting]]

Suggested order: 643 → 3 → 209 → 1004 → 424 → 567 → 76 (hardest)

## Day 3 takeaways
- Sliding window = [[Two Pointers]] moving in the **same direction**, with state updated in O(1) per step.
- **Longest:** `while (invalid) shrink;` then record. **Shortest:** `while (valid) { record; shrink; }`.
- Reframe "flip / replace at most k" as "**the longest window that needs ≤ k changes**" (#1004, #424).
- **Fixed window** = add the new element and drop the one `k` steps back (#643, #567).
- The window needs **monotonicity**. With negatives, switch to prefix sum + hash map (#560).

## My notes / doubts
-
