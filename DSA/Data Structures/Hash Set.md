---
tags: [data-structure]
---
# Hash Set

Back to [[00 Home]] · Concept: [[Hashing]]

A [[Hash Map]] with keys only. It answers "is X present?" in O(1) average time.

C++: `unordered_set<T>` (hash, O(1) avg) · `set<T>` (sorted tree, O(log n))

```cpp
unordered_set<int> s(nums.begin(), nums.end());  // build from a vector
s.insert(x); s.erase(x);
if (s.count(x)) { ... }                          // membership
bool isNew = s.insert(x).second;                 // insert + "was it new?"
```

## Typical uses
- Duplicate detection: [[LC 217 - Contains Duplicate]]
- O(1) membership checks that turn an O(n²) idea into O(n): [[LC 128 - Longest Consecutive Sequence]]

## Tricks
- `unordered_set<int>(nums.begin(), nums.end()).size() != nums.size()` is a one-line duplicate check
- Only **start** work from "beginnings", e.g. `x - 1 not in s` in #128, so each element is processed at most twice → O(n)
