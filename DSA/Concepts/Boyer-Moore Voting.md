---
tags: [concept]
---
# Boyer-Moore Voting

Back to [[00 Home]] · Alternative to [[Hashing]] counts

## Core idea
Finds the **majority element (> n/2 occurrences)** in O(n) time and **O(1) space**.
Keep one `candidate` and a `count`. Matching elements vote for it (+1) and others vote against (−1). When count hits 0, pick a new candidate.

Why it works: each "cancellation" removes one majority and one non-majority element at most. The majority has more than half, so it can't be cancelled out completely.

```cpp
int cand = 0, count = 0;
for (int x : nums) {
    if (count == 0) cand = x;
    count += (x == cand) ? 1 : -1;
}
return cand;
```

## Traps
- It only works if a majority is **guaranteed**. Otherwise make a second pass to verify `count(nums.begin(), nums.end(), cand) > n / 2`.
- The n/3 version (LC 229) keeps 2 candidates.

## Problems
- [[LC 169 - Majority Element]]
