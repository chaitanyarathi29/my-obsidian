---
tags: [problem, two-pointers, prefix-sum]
lc: 42
difficulty: Hard
status: todo
link: https://leetcode.com/problems/trapping-rain-water/
---
# LC 42 - Trapping Rain Water

**Link:** [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) · [[Day 02]]
**Patterns:** [[Two Pointers]], [[Prefix Sum|Prefix Max]] (Monotonic Stack on Day 7) · **DS:** [[Array]]

## Problem
Bars of width 1 with heights `height[i]`. How much rainwater is trapped between them?

## Key formula
Water above bar `i` = `min(maxLeft[i], maxRight[i]) - height[i]`
where `maxLeft[i]` is the tallest bar in `0..i` and `maxRight[i]` the tallest in `i..n-1`.

## One-line idea
> Move inward from the side with the **smaller** wall. That side's water level is its own running max, because a taller wall is guaranteed on the other side.

## Approaches
| Approach | Time | Space |
|---|---|---|
| For each bar, scan left and right for maxes | O(n²) | O(1) |
| Precompute `maxLeft[]`, `maxRight[]` | O(n) | O(n) |
| **Two pointers** | **O(n)** | **O(1)** |
| Monotonic stack (fills water layer by layer) | O(n) | O(n) |

## Prefix max (easiest to explain first)
```cpp
int trap(vector<int>& height) {
    int n = height.size();
    vector<int> L(n), R(n);
    L[0] = height[0];
    for (int i = 1; i < n; i++) L[i] = max(L[i - 1], height[i]);
    R[n - 1] = height[n - 1];
    for (int i = n - 2; i >= 0; i--) R[i] = max(R[i + 1], height[i]);
    int water = 0;
    for (int i = 0; i < n; i++) water += min(L[i], R[i]) - height[i];
    return water;
}
```

## Optimal: two pointers
```cpp
int trap(vector<int>& height) {
    int l = 0, r = (int)height.size() - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    while (l < r) {
        if (height[l] < height[r]) {
            leftMax = max(leftMax, height[l]);
            water += leftMax - height[l];
            l++;
        } else {
            rightMax = max(rightMax, height[r]);
            water += rightMax - height[r];
            r--;
        }
    }
    return water;
}
```

## Why the two-pointer version works
We only process `l` when `height[l] < height[r]`. Each bar that ever set `leftMax` was processed under that same rule, so it was shorter than some bar still at or right of the current `r`.
→ `leftMax ≤ (true max to the right of l)`, so `min(maxLeft, maxRight) = leftMax`.
We can count bar `l` **without knowing the exact right max**. The same holds for `r` the other way round.

## Traps
- `leftMax` is updated **before** adding water, so the amount is never negative (it's 0 when the bar is a new max).
- Don't confuse it with [[LC 11 - Container With Most Water]], which uses only two walls and ignores the bars between them.

## Related
- [[LC 11 - Container With Most Water]]
- [[LC 238 - Product of Array Except Self]] (same left-pass / right-pass idea)
- Trapping Rain Water II (LC 407): a 2D version using a heap
