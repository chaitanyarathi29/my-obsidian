---
tags: [problem, sliding-window, strings, hashing]
lc: 3
difficulty: Medium
status: todo
link: https://leetcode.com/problems/longest-substring-without-repeating-characters/
---
# LC 3 - Longest Substring Without Repeating Characters

**Link:** [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (longest), [[Hashing]] · **DS:** [[String]], [[Hash Set]]

## Problem
Length of the longest substring with all characters distinct.

## One-line idea
> Expand `j`. If `s[j]` is already in the window, shrink `i` until it isn't. Record `j - i + 1`.

## Brute force
Check every substring for uniqueness: O(n³), or O(n²) with a set per start index.

## Approach 1: count array + shrink (the template)
```cpp
int lengthOfLongestSubstring(string s) {
    int cnt[128] = {0};                 // ASCII
    int i = 0, best = 0;
    for (int j = 0; j < s.size(); j++) {
        cnt[s[j]]++;
        while (cnt[s[j]] > 1) cnt[s[i++]]--;   // shrink until s[j] is unique
        best = max(best, j - i + 1);
    }
    return best;
}
```

## Approach 2: last-seen index, jumping `i` directly
```cpp
int lengthOfLongestSubstring(string s) {
    vector<int> last(128, -1);
    int i = 0, best = 0;
    for (int j = 0; j < s.size(); j++) {
        if (last[s[j]] >= i) i = last[s[j]] + 1;   // jump past the previous copy
        last[s[j]] = j;
        best = max(best, j - i + 1);
    }
    return best;
}
```

## Complexity
- Time O(n), Space O(1) (128-size array)

## Traps
- In Approach 2, **`i` must never move backwards**. A character last seen *before* `i` is outside the window and must be ignored, which is what the `>= i` check does. You can also write `i = max(i, last[s[j]] + 1)`.
- The string may contain spaces, digits and symbols, so use 128 (or 256) slots, not 26.
- An empty string → 0.

## Related
- [[LC 424 - Longest Repeating Character Replacement]]
- Longest Substring with At Most K Distinct Characters (LC 340)
