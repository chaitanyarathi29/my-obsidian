---
tags: [problem, hashing, arrays]
lc: 128
difficulty: Medium
status: todo
link: https://leetcode.com/problems/longest-consecutive-sequence/
---
# LC 128 - Longest Consecutive Sequence

**Link:** [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) · [[Day 01]]
**Patterns:** [[Hashing]] · **DS:** [[Hash Set]], [[Array]]

## Problem
Length of the longest run of consecutive integers (in any order in the array). Must be **O(n)**.

## One-line idea
> Put everything in a set. Start counting only from numbers where `x - 1` is **not** in the set, i.e. the start of a run.

## Approaches
| Approach | Time |
|---|---|
| Sort, then scan (skip duplicates) | O(n log n) |
| Hash set + count only from run starts | **O(n)** |

## Optimal
```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> s(nums.begin(), nums.end());
    int best = 0;
    for (int x : s) {                 // iterate the set, which skips duplicates
        if (!s.count(x - 1)) {        // x starts a run
            int length = 1;
            while (s.count(x + length)) length++;
            best = max(best, length);
        }
    }
    return best;
}
```

## Why it's O(n)
The inner `while` only runs from run starts, so each number is walked at most once in total across all runs.

## Traps
- Iterate the **set**, not `nums`. Many duplicates of a run start would otherwise repeat the walk and degrade to O(n²).
- Empty input → 0.

## Related
- Union-Find is another (more complex) solution
- [[LC 217 - Contains Duplicate]] (basic set usage)
