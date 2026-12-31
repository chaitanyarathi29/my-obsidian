---
tags: [problem, strings, hashing]
lc: 242
difficulty: Easy
status: todo
link: https://leetcode.com/problems/valid-anagram/
---
# LC 242 - Valid Anagram

**Link:** [Valid Anagram](https://leetcode.com/problems/valid-anagram/) · [[Day 01]]
**Patterns:** [[Frequency Counting]], [[Hashing]] · **DS:** [[String]], [[Hash Map]]

## Problem
Is `t` a rearrangement of `s`?

## One-line idea
> Same character counts means anagram.

## Approaches
| Approach | Time | Space |
|---|---|---|
| `sorted(s) == sorted(t)` | O(n log n) | O(n) |
| Count array of 26 | O(n) | O(1) |

## Optimal
```cpp
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    int count[26] = {0};
    for (int i = 0; i < s.size(); i++) {
        count[s[i] - 'a']++;
        count[t[i] - 'a']--;
    }
    for (int c : count)
        if (c != 0) return false;
    return true;
}

// Sort version: sort both strings, then return s == t;
```

## Traps
- Check lengths first, as an early exit.
- Follow-up with **Unicode** characters → use a hash map, not the 26-slot array.

## Related
- [[LC 49 - Group Anagrams]]
- [[LC 567 - Permutation in String]]: the anagram check inside a sliding window
