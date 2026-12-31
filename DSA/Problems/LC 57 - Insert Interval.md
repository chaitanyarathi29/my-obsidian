---
tags: [problem, intervals]
lc: 57
difficulty: Medium
status: todo
link: https://leetcode.com/problems/insert-interval/
---
# LC 57 - Insert Interval

**Link:** [Insert Interval](https://leetcode.com/problems/insert-interval/) · [[Day 05]]
**Patterns:** [[Intervals]] · **DS:** [[Array]]

## Problem
The intervals are **already sorted and non-overlapping**. Insert `newInterval`, merging wherever needed.

## One-line idea
> Three phases: copy the intervals that end **before** the new one starts, merge every one that **overlaps**, then copy the rest.

## Optimal
```cpp
vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
    vector<vector<int>> res;
    int i = 0, n = intervals.size();
    // 1. entirely before
    while (i < n && intervals[i][1] < newInterval[0])
        res.push_back(intervals[i++]);
    // 2. overlapping → absorb into newInterval
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = min(newInterval[0], intervals[i][0]);
        newInterval[1] = max(newInterval[1], intervals[i][1]);
        i++;
    }
    res.push_back(newInterval);
    // 3. entirely after
    while (i < n) res.push_back(intervals[i++]);
    return res;
}
```

## Complexity
- Time O(n), with no sort needed. Space O(n) for the output.

## Traps
- Phase 1 condition: `end < newStart` (strict). Phase 2: `start <= newEnd` (touching counts as overlapping).
- An empty `intervals` → just `[newInterval]`, which the code handles.
- The lazy approach is to append the new interval and run [[LC 56 - Merge Intervals]]. That works but costs O(n log n).

## Related
- [[LC 56 - Merge Intervals]]
