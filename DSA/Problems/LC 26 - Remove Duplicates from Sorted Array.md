---
tags: [problem, arrays, two-pointers]
lc: 26
difficulty: Easy
status: todo
link: https://leetcode.com/problems/remove-duplicates-from-sorted-array/
---
# LC 26 - Remove Duplicates from Sorted Array

**Link:** [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) · [[Day 01]]
**Patterns:** [[Two Pointers]] (read/write) · **DS:** [[Array]]

## Problem
The array is sorted. Remove duplicates **in place** so each value appears once, and return `k`, the number of unique values. The first `k` slots must hold them.

## One-line idea
> `write` points at where the next unique value goes. Copy `nums[read]` only when it differs from the last value kept.

## Optimal
```cpp
int removeDuplicates(vector<int>& nums) {
    int write = 1;
    for (int read = 1; read < nums.size(); read++) {
        if (nums[read] != nums[write - 1])
            nums[write++] = nums[read];
    }
    return write;
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- Compare with `nums[write-1]` (the last value **kept**). `nums[read-1]` also works here because the array is sorted, but the `write-1` form generalises.
- It only works because the array is **sorted**, so duplicates sit next to each other.

## Generalisation
"At most k copies" (LC 80): compare `nums[read] != nums[write - k]`.

## Related
- [[LC 283 - Move Zeroes]] — same read/write skeleton
