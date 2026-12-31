---
tags: [problem, arrays, hashing]
lc: 169
difficulty: Easy
status: todo
link: https://leetcode.com/problems/majority-element/
---
# LC 169 - Majority Element

**Link:** [Majority Element](https://leetcode.com/problems/majority-element/) · [[Day 01]]
**Patterns:** [[Hashing]], [[Boyer-Moore Voting]], [[Frequency Counting]] · **DS:** [[Hash Map]]

## Problem
Return the element that appears **more than n/2** times. It's guaranteed to exist.

## One-line idea
> Votes cancel out, and the majority survives (Boyer-Moore). Or just count with a hash map.

## Approaches
| Approach | Time | Space |
|---|---|---|
| Hash map counts | O(n) | O(n) |
| Sort, return `nums[n//2]` | O(n log n) | O(1) |
| **Boyer-Moore** | O(n) | **O(1)** |

## Hash map
```cpp
int majorityElement(vector<int>& nums) {
    unordered_map<int, int> cnt;
    int n = nums.size();
    for (int x : nums)
        if (++cnt[x] > n / 2) return x;
    return -1;
}
```

## Optimal (Boyer-Moore)
```cpp
int majorityElement(vector<int>& nums) {
    int cand = 0, count = 0;
    for (int x : nums) {
        if (count == 0) cand = x;
        count += (x == cand) ? 1 : -1;
    }
    return cand;
}
```

## Why sorting works
An element with more than n/2 copies must cover the middle index after sorting.

## Traps
- Boyer-Moore relies on the guarantee. Without it, verify the candidate in a second pass.

## Related
- Majority Element II (LC 229, > n/3) → 2 candidates
