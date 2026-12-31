---
tags: [problem, two-pointers, greedy]
lc: 11
difficulty: Medium
status: todo
link: https://leetcode.com/problems/container-with-most-water/
---
# LC 11 - Container With Most Water

**Link:** [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) · [[Day 02]]
**Patterns:** [[Two Pointers]], [[Greedy]] · **DS:** [[Array]]

## Problem
`height[i]` is a vertical line at x = i. Pick two lines that, together with the x-axis, hold the most water.
Area = `(r - l) * min(height[l], height[r])`.

## One-line idea
> Start at maximum width, then always move the **shorter** wall inward. It's the bottleneck and can't do any better.

## Brute force
All pairs: O(n²).

## Optimal
```cpp
int maxArea(vector<int>& height) {
    int l = 0, r = (int)height.size() - 1, best = 0;
    while (l < r) {
        best = max(best, (r - l) * min(height[l], height[r]));
        if (height[l] < height[r]) l++;
        else r--;
    }
    return best;
}
```

## Why moving the shorter wall is safe
Say `height[l] < height[r]`. Pair `l` with any inner `r' < r`:
- the width shrinks: `r' - l < r - l`
- the height is still at most `height[l]`, because `l` is the cap

So every container that uses `l` is **no better** than the current one, and `l` can be dropped.
Moving the taller wall instead could skip the best answer.

## Complexity
- Time O(n), Space O(1)

## Traps
- It's **not** [[LC 42 - Trapping Rain Water]]. Only the two chosen walls matter here, and the bars between them are ignored.
- When the walls are equal, moving either one is fine.

## Related
- [[LC 42 - Trapping Rain Water]]
- [[LC 167 - Two Sum II]] (same "discard one end" argument)
