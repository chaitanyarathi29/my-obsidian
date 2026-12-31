---
tags: [problem, two-pointers, sorting]
lc: 75
difficulty: Medium
status: todo
link: https://leetcode.com/problems/sort-colors/
---
# LC 75 - Sort Colors

**Link:** [Sort Colors](https://leetcode.com/problems/sort-colors/) · [[Day 02]]
**Patterns:** [[Dutch National Flag]], [[Two Pointers]] · **DS:** [[Array]]

## Problem
The array holds only 0s, 1s and 2s. Sort it **in place** without calling a library sort. Follow-up: do it in **one pass** with O(1) space.

## One-line idea
> `low` marks where the next 0 goes, `high` where the next 2 goes, and `mid` scans. Swap 0s to the left and 2s to the right.

## Approaches
| Approach | Passes | Space |
|---|---|---|
| `sort()` | — | not allowed |
| Counting sort (count the 0s, 1s, 2s, then overwrite) | 2 | O(1) |
| **Dutch National Flag** | **1** | O(1) |

## Counting (two-pass)
```cpp
void sortColors(vector<int>& nums) {
    int cnt[3] = {0};
    for (int x : nums) cnt[x]++;
    int i = 0;
    for (int c = 0; c < 3; c++)
        while (cnt[c]--) nums[i++] = c;
}
```

## Optimal (one pass)
```cpp
void sortColors(vector<int>& nums) {
    int low = 0, mid = 0, high = (int)nums.size() - 1;
    while (mid <= high) {
        if (nums[mid] == 0)      swap(nums[low++], nums[mid++]);
        else if (nums[mid] == 1) mid++;
        else                     swap(nums[mid], nums[high--]);
    }
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- **Don't `mid++` after swapping with `high`.** The value that comes back hasn't been checked yet.
- The loop condition is `mid <= high` (inclusive), because `nums[high]` itself is still unknown.

## Related
- [[Dutch National Flag]]
- [[LC 283 - Move Zeroes]] (the 2-way partition version)
- 3-way quicksort → [[LC 912 - Sort an Array]]
