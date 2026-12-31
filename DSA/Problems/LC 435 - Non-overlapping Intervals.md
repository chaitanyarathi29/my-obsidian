---
tags: [problem, intervals, greedy]
lc: 435
difficulty: Medium
status: todo
link: https://leetcode.com/problems/non-overlapping-intervals/
---
# LC 435 - Non-overlapping Intervals

**Link:** [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) · [[Day 05]]
**Patterns:** [[Intervals]], [[Greedy]] · **DS:** [[Array]]

## Problem
Return the **minimum number of intervals to remove** so the rest don't overlap. Touching (`[1,2]` and `[2,3]`) is **not** an overlap.

## One-line idea
> Minimum removals = n − the maximum number you can keep. Sort by **end**, and keep each interval that starts at or after the last kept end (activity selection).

## Optimal
```cpp
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(),
         [](const vector<int>& a, const vector<int>& b) { return a[1] < b[1]; });
    int removed = 0, lastEnd = INT_MIN;
    for (auto& in : intervals) {
        if (in[0] >= lastEnd) lastEnd = in[1];   // no overlap → keep
        else removed++;                          // overlaps → remove it
    }
    return removed;
}
```

## Why sort by end? (exchange argument)
The interval that **ends first** leaves the most room for everything after it. Take any optimal solution: swapping its first interval for the earliest-ending one never causes a new overlap. So picking the earliest end is always safe.
Sorting by **start** fails on `[1,100], [2,3], [4,5]`: it keeps `[1,100]` and blocks the other two.

## Complexity
- Time O(n log n), Space O(1) extra

## Traps
- `>=`, not `>`, because touching intervals are allowed here.
- Comparator: `a[1] < b[1]` with `const&` parameters, never `<=`.
- Alternative: sort by start, and on an overlap keep the one with the **smaller end** (`lastEnd = min(lastEnd, end)`).

## Related
- [[LC 56 - Merge Intervals]]
- Minimum Number of Arrows to Burst Balloons (LC 452): the same greedy, but there touching **does** overlap
