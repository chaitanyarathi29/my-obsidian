---
tags: [concept]
---
# Intervals

Back to [[00 Home]] · Uses [[Sorting]], [[Greedy]] · Day: [[Day 05]]

## Core idea
Interval problems become easy once the intervals are **sorted**. The question is which key to sort by:

| Goal | Sort by | Why |
|---|---|---|
| **Merge** overlapping intervals | **start** | overlapping ones end up next to each other |
| **Insert** into sorted intervals | already sorted | three phases: before / overlap / after |
| **Max non-overlapping** / min removals / min arrows | **end** | the earliest end leaves the most room (activity selection) |
| Min meeting rooms | start (+ min-heap of ends) | Day 15 |

## Overlap test
Intervals `a = [s1, e1]` and `b = [s2, e2]` overlap iff **`s1 <= e2 && s2 <= e1`**.
After sorting by start (`s1 <= s2`), this simplifies to **`s2 <= e1`**.
> Check whether **touching** (`[1,2]` and `[2,3]`) counts as overlapping. In LC 56 it does (they merge); in LC 435 it doesn't.

## Template: merge (sorted by start)
```cpp
sort(iv.begin(), iv.end());
vector<vector<int>> res;
for (auto& in : iv) {
    if (res.empty() || res.back()[1] < in[0]) res.push_back(in);   // no overlap
    else res.back()[1] = max(res.back()[1], in[1]);                // extend
}
```

## Template: greedy keep (sorted by end)
```cpp
sort by end;
int lastEnd = INT_MIN, kept = 0;
for (auto& in : iv)
    if (in[0] >= lastEnd) { kept++; lastEnd = in[1]; }
// removals = n - kept
```

## Traps
- `max(res.back()[1], in[1])` matters: one interval may sit **completely inside** another (`[1,10]` and `[2,3]`).
- Know whether the boundaries are inclusive and whether touching counts.

## Problems
- [[LC 56 - Merge Intervals]]
- [[LC 57 - Insert Interval]]
- [[LC 435 - Non-overlapping Intervals]]
- Extra: Minimum Number of Arrows to Burst Balloons (LC 452), Meeting Rooms II (LC 253, Day 15)
