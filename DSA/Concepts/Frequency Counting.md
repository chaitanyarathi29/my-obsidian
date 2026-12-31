---
tags: [concept]
---
# Frequency Counting

Back to [[00 Home]] · Special case of [[Hashing]]

## Core idea
Count how many times each element occurs. Two collections are "equal as multisets" (anagrams) when their counts match.

## Two ways to count
| Way | When | Space |
|---|---|---|
| `unordered_map<T,int>` | any alphabet / values | O(k) distinct |
| fixed array `int count[26]` | only lowercase letters | O(1) |

```cpp
int count[26] = {0};
for (char c : s) count[c - 'a']++;
for (char c : t) count[c - 'a']--;
for (int x : count) if (x != 0) return false;
return true;
```

## Tricks
- Increment for one string and decrement for the other, then check that everything is 0. One array does the job.
- `c - 'a'` maps a lowercase letter to 0..25. Use `int count[128]` for any ASCII character.
- Counts encoded as a `string` work as a **hash key** for grouping (see [[LC 49 - Group Anagrams]]).

## Problems
- [[LC 242 - Valid Anagram]]
- [[LC 49 - Group Anagrams]]
- [[LC 169 - Majority Element]]
- As the window state in a [[Sliding Window]]: [[LC 424 - Longest Repeating Character Replacement]], [[LC 567 - Permutation in String]], [[LC 76 - Minimum Window Substring]]
