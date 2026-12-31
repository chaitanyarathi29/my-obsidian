---
tags: [problem, arrays, hashing]
lc: 1
difficulty: Easy
status: todo
link: https://leetcode.com/problems/two-sum/
---
# LC 1 - Two Sum

**Link:** [Two Sum](https://leetcode.com/problems/two-sum/) · [[Day 01]]
**Patterns:** [[Hashing]] · **DS:** [[Hash Map]], [[Array]]

## Problem
Return the indices of the two numbers that add up to `target`. There's exactly one answer, and you can't use the same element twice.

## One-line idea
> For each `x`, check whether `target - x` has already been seen. Store **value → index**.

## Brute force
Check every pair: O(n²) time, O(1) space.

## Optimal
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;          // value -> index
    for (int i = 0; i < nums.size(); i++) {
        auto it = seen.find(target - nums[i]);
        if (it != seen.end()) return {it->second, i};
        seen[nums[i]] = i;
    }
    return {};
}
```

## Complexity
- Time O(n), Space O(n)

## Traps
- **Look up before inserting**, so `x` can't pair with itself (e.g. `[3], target 6`).
- Duplicate values (`[3,3], 6`) work because you look up before overwriting.
- The array **isn't sorted**, so two pointers would need sorting first and you'd lose the indices.

## Related
- Sorted version → [[LC 167 - Two Sum II]] ([[Two Pointers]], O(1) space)
- [[LC 15 - 3Sum]]
- [[LC 560 - Subarray Sum Equals K]] **is Two Sum on prefix sums**: find two prefix values that differ by k (`pre[i] - pre[j] = k`), counting pairs instead of returning indices
