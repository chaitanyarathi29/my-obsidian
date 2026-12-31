---
tags: [problem, strings]
lc: 14
difficulty: Easy
status: todo
link: https://leetcode.com/problems/longest-common-prefix/
---
# LC 14 - Longest Common Prefix

**Link:** [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) · [[Day 01]]
**Patterns:** vertical scan · **DS:** [[String]]

## Problem
Longest prefix that all strings share, or `""` if there isn't one.

## One-line idea
> Compare column by column. Stop at the first mismatch or when the shortest string runs out.

## Vertical scan
```cpp
string longestCommonPrefix(vector<string>& strs) {
    for (int i = 0; i < strs[0].size(); i++) {
        char ch = strs[0][i];
        for (int j = 1; j < strs.size(); j++) {
            if (i == strs[j].size() || strs[j][i] != ch)
                return strs[0].substr(0, i);
        }
    }
    return strs[0];
}
```

## Sorting trick
After sorting, only the **first and last** strings need comparing. They're the most different, so their common prefix is everyone's.
```cpp
string longestCommonPrefix(vector<string>& strs) {
    auto [lo, hi] = minmax_element(strs.begin(), strs.end());  // O(n), no full sort needed
    const string &a = *lo, &b = *hi;
    int i = 0;
    while (i < a.size() && a[i] == b[i]) i++;
    return a.substr(0, i);
}
```

## Complexity
- Vertical scan: O(S), where S is the total number of characters. Space O(1).

## Traps
- A string shorter than `strs[0]` → check `i == strs[j].size()` **before** indexing (C++ won't throw; it just reads garbage or `'\0'`).
- A single string → the answer is the string itself.

## Related
- Trie-based solution (useful when there are many queries)
