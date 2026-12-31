---
tags: [problem, two-pointers, arrays]
lc: 167
difficulty: Medium
status: todo
link: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/
---
# LC 167 - Two Sum II (Input Array Is Sorted)

**Link:** [Two Sum II — Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) · [[Day 02]]
**Patterns:** [[Two Pointers]] (opposite ends) · **DS:** [[Array]]

## Problem
The array is **sorted** in non-decreasing order. Return the **1-indexed** positions of the two numbers that add up to `target`. Exactly one answer exists, and you must use **O(1) extra space**.

## One-line idea
> Sum too small → move `l` right (bigger). Sum too big → move `r` left (smaller).

## 💡 Hint: where do the pointers start?
> Put `l` at the **first** index (smallest value) and `r` at the **last** index (largest value).

Starting at opposite ends means every move has exactly **one** clear direction:
- sum too small → only `l++` can make it bigger
- sum too big → only `r--` can make it smaller

If both started at the left, then when the sum is too small you couldn't tell which pointer to move, because both moves make it bigger.

## Brute force
Every pair is O(n²). For each element, binary-searching its complement is O(n log n).
The hash map from [[LC 1 - Two Sum]] is O(n) but uses O(n) space, which this problem forbids.

## Optimal
```cpp
vector<int> twoSum(vector<int>& numbers, int target) {
    int l = 0, r = (int)numbers.size() - 1;
    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target) return {l + 1, r + 1};   // 1-indexed
        if (sum < target) l++;
        else r--;
    }
    return {};
}
```

## Why it's correct
If `numbers[l] + numbers[r] < target`, then `numbers[l]` plus anything at or left of `r` is also `< target` (sorted). So `numbers[l]` can't be in the answer → discard it.
The `> target` case is symmetric for `numbers[r]`. So the real answer pair can never be skipped.

## Complexity
- Time O(n), Space O(1)

## Traps
- The output is **1-indexed**.
- `numbers[l] + numbers[r]` can overflow `int` when values are near ±2·10⁹. In this problem they're ≤ 1000, but use `long long` when unsure.

## Related
- [[LC 1 - Two Sum]]: unsorted, so use a hash map
- [[LC 15 - 3Sum]]: this exact loop runs inside 3Sum
