---
tags: [problem, arrays, hashing]
lc: 217
difficulty: Easy
status: todo
link: https://leetcode.com/problems/contains-duplicate/
---
# LC 217 - Contains Duplicate

**Link:** [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) · [[Day 01]]
**Patterns:** [[Hashing]] · **DS:** [[Hash Set]], [[Array]]

## Problem
Return `true` if any value appears at least twice.

## One-line idea
> Put elements into a set. If one is already there, you've found a duplicate.

## Approaches
| Approach | Time | Space |
|---|---|---|
| All pairs | O(n²) | O(1) |
| Sort, then compare neighbours | O(n log n) | O(1)* |
| Hash set | O(n) | O(n) |

## Optimal
```cpp
bool containsDuplicate(vector<int>& nums) {
    unordered_set<int> seen;
    for (int x : nums) {
        if (seen.count(x)) return true;
        seen.insert(x);
    }
    return false;
}

// one-liner
// return unordered_set<int>(nums.begin(), nums.end()).size() != nums.size();
```

> `insert` returns `{iterator, bool}`. `if (!seen.insert(x).second) return true;` does the check and the insert in one step.

## Traps
- The one-liner always builds the full set. The loop exits early, which is faster when duplicates show up early.
- If asked for O(1) space: sort, then check `nums[i] == nums[i-1]`.

## Related
- Contains Duplicate II (LC 219): duplicates within distance k → map of value → last index
