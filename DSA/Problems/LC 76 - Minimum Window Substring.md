---
tags: [problem, sliding-window, strings, hashing]
lc: 76
difficulty: Hard
status: todo
link: https://leetcode.com/problems/minimum-window-substring/
---
# LC 76 - Minimum Window Substring

**Link:** [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (shortest), [[Frequency Counting]] · **DS:** [[String]]

## Problem
Return the smallest substring of `s` that contains **every character of `t`, duplicates included**, or `""` if there's none.

## One-line idea
> Expand `j` until the window covers all of `t` (`missing == 0`). Then shrink `i` while it still covers, recording the smallest window.

## The bookkeeping
- `need[c]` = how many more of `c` the window still needs. It can go **negative**, meaning a surplus.
- `missing` = the total characters of `t` still not covered. The window is valid when `missing == 0`.

## Optimal
```cpp
string minWindow(string s, string t) {
    if (t.size() > s.size()) return "";
    vector<int> need(128, 0);
    for (char c : t) need[c]++;
    int missing = t.size();
    int i = 0, bestLen = INT_MAX, bestStart = 0;
    for (int j = 0; j < s.size(); j++) {
        if (need[s[j]] > 0) missing--;      // s[j] was actually needed
        need[s[j]]--;                       // may go negative = surplus
        while (missing == 0) {              // window covers t → shrink
            if (j - i + 1 < bestLen) { bestLen = j - i + 1; bestStart = i; }
            need[s[i]]++;
            if (need[s[i]] > 0) missing++;  // removed a needed char → invalid
            i++;
        }
    }
    return bestLen == INT_MAX ? "" : s.substr(bestStart, bestLen);
}
```

## Why the counts work
Characters that aren't in `t` start at `need = 0`. They go negative when they enter and come back to 0 when they leave, never above 0, so they never change `missing`.
Surplus copies of a `t` character (`need < 0`) can be dropped without breaking the window.

## Complexity
- Time O(|s| + |t|), Space O(1) (128 slots)

## Traps
- Store `bestStart` and `bestLen` and call `substr` **once** at the end. Building strings inside the loop is slow.
- Duplicates in `t` matter: `t = "AA"` needs two A's.
- Upper **and** lower case letters are both possible, so use 128 slots, not 26.

## Related
- [[LC 209 - Minimum Size Subarray Sum]] (the same shortest-window template)
- [[LC 567 - Permutation in String]] (a fixed-size version: exact anagram)
