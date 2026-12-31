---
tags: [problem, intervals, sorting]
lc: 56
difficulty: Medium
status: todo
link: https://leetcode.com/problems/merge-intervals/
---
# LC 56 - Merge Intervals

**Link:** [Merge Intervals](https://leetcode.com/problems/merge-intervals/) · [[Day 05]]
**Patterns:** [[Intervals]], [[Sorting]] · **DS:** [[Array]]

## Problem
Merge all overlapping intervals and return the non-overlapping result. Touching intervals (`[1,4]` and `[4,5]`) **do** merge.

## One-line idea
> Sort by start. If the current interval starts at or before the last merged one's end, extend that end. Otherwise start a new interval.

## Brute force
Compare every pair and merge repeatedly: O(n²) or worse.

## Optimal
```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());          // by start (then end)
    vector<vector<int>> res;
    for (auto& in : intervals) {
        if (res.empty() || res.back()[1] < in[0])
            res.push_back(in);                          // gap → new interval
        else
            res.back()[1] = max(res.back()[1], in[1]);  // overlap → extend
    }
    return res;
}
```

## Complexity
- Time O(n log n) for the sort, Space O(n) for the output (plus the sort's own space)

## Traps
- Use **`max`** when extending: `[1,10]` and `[2,3]` should stay `[1,10]`, not shrink to `[1,3]`.
- The condition is `res.back()[1] < in[0]` (strict) for a **new** interval. Equal ends mean the intervals touch, so they merge.
- `sort` on `vector<vector<int>>` compares lexicographically, so the default sorts by start.

## Related
- [[LC 57 - Insert Interval]] · [[LC 435 - Non-overlapping Intervals]]
