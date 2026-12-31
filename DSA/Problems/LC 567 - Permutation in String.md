---
tags: [problem, sliding-window, strings, hashing]
lc: 567
difficulty: Medium
status: todo
link: https://leetcode.com/problems/permutation-in-string/
---
# LC 567 - Permutation in String

**Link:** [Permutation in String](https://leetcode.com/problems/permutation-in-string/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (fixed size), [[Frequency Counting]] · **DS:** [[String]]

## Problem
Does `s2` contain a permutation of `s1` as a substring? (Both lowercase.)

## One-line idea
> A permutation is an **anagram**. Slide a window of size `|s1|` over `s2` and compare the 26-letter counts.

## Brute force
Generate every permutation of s1: O(m!), far too slow. Sorting each window instead costs O(n · m log m).

## Optimal
```cpp
bool checkInclusion(string s1, string s2) {
    int m = s1.size(), n = s2.size();
    if (m > n) return false;
    vector<int> need(26, 0), have(26, 0);
    for (int i = 0; i < m; i++) {
        need[s1[i] - 'a']++;
        have[s2[i] - 'a']++;                 // first window
    }
    if (need == have) return true;
    for (int j = m; j < n; j++) {
        have[s2[j] - 'a']++;                 // char enters
        have[s2[j - m] - 'a']--;             // char leaves
        if (need == have) return true;
    }
    return false;
}
```

## Complexity
- Time O(26·n) = O(n), Space O(1)
- Optimisation: keep a `matches` counter (how many of the 26 letters currently have equal counts) and update it on each add/remove. Then each step is O(1) instead of O(26).

## Traps
- Check `m > n` first. Otherwise the first-window loop reads past the end of `s2`.
- Check the **first** window before sliding.
- Comparing two `vector`s with `==` is O(26), which is fine.

## Related
- [[LC 242 - Valid Anagram]]: the same counting idea, on two whole strings
- Find All Anagrams in a String (LC 438): the same code, but collect every start index
- [[LC 76 - Minimum Window Substring]]: a variable-size window instead of a fixed one
