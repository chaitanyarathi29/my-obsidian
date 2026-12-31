---
tags: [problem, arrays, two-pointers]
lc: 283
difficulty: Easy
status: todo
link: https://leetcode.com/problems/move-zeroes/
---
# LC 283 - Move Zeroes

**Link:** [Move Zeroes](https://leetcode.com/problems/move-zeroes/) · [[Day 01]]
**Patterns:** [[Two Pointers]] (read/write) · **DS:** [[Array]]

## Problem
Move all 0s to the end **in place** and keep the non-zeros in their original order.

## One-line idea
> Swap each non-zero into position `write`. The zeros naturally drift to the end.

## Optimal (swap)
```cpp
void moveZeroes(vector<int>& nums) {
    int write = 0;
    for (int read = 0; read < nums.size(); read++) {
        if (nums[read] != 0)
            swap(nums[write++], nums[read]);
    }
}
```

## Alternative (two passes)
Copy the non-zeros forward, then fill the rest with 0. Same O(n), but more writes.

## Complexity
- Time O(n), Space O(1)

## Traps
- Order must be **stable**, so don't swap with the end (that's the trick for "remove element", where order doesn't matter).
- Swapping when `read == write` is harmless.

## Related
- [[LC 26 - Remove Duplicates from Sorted Array]]
- Remove Element (LC 27)
- [[LC 75 - Sort Colors]] (the 3-way partition version)
