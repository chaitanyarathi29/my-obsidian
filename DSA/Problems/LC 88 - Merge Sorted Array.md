---
tags: [problem, two-pointers, sorting]
lc: 88
difficulty: Easy
status: todo
link: https://leetcode.com/problems/merge-sorted-array/
---
# LC 88 - Merge Sorted Array

**Link:** [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) · [[Day 05]]
**Patterns:** [[Two Pointers]] (from the end), the merge step of [[Sorting|merge sort]] · **DS:** [[Array]]

## Problem
`nums1` has `m` real elements followed by `n` empty slots, and `nums2` has `n` elements. Both are sorted. Merge `nums2` into `nums1` **in place**.

## One-line idea
> Fill `nums1` from the **back**: put the larger of the two last elements at position `k`. The free space is at the end, so nothing gets overwritten.

## Brute force
Copy `nums2` into the tail and sort: O((m+n) log(m+n)).
Merging from the front would overwrite `nums1` values you haven't used yet, unless you copy them out first.

## Optimal
```cpp
void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;
    while (j >= 0) {
        if (i >= 0 && nums1[i] > nums2[j]) nums1[k--] = nums1[i--];
        else nums1[k--] = nums2[j--];
    }
}
```

## Why loop only while `j >= 0`?
Once `nums2` is used up, whatever is left of `nums1` is **already in its correct place**.

## Complexity
- Time O(m + n), Space O(1)

## Traps
- Check `i >= 0` before reading `nums1[i]`, for the case where `m = 0`.
- Writing from the back never overwrites an unread element, because `k >= i` always holds.

## Related
- [[LC 912 - Sort an Array]] (the merge step inside merge sort)
- [[LC 4 - Median of Two Sorted Arrays]] (the O(m+n) merge-based brute force)
- Merge Two Sorted Lists (LC 21, Day 8)
