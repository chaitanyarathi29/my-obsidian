---
tags: [problem, strings, hashing]
lc: 49
difficulty: Medium
status: todo
link: https://leetcode.com/problems/group-anagrams/
---
# LC 49 - Group Anagrams

**Link:** [Group Anagrams](https://leetcode.com/problems/group-anagrams/) · [[Day 01]]
**Patterns:** [[Hashing]], [[Frequency Counting]] · **DS:** [[Hash Map]], [[String]]

## Problem
Group the strings that are anagrams of each other.

## One-line idea
> Map each word to a **canonical key** (its sorted letters or its count tuple), then group by that key.

## Key options
| Key | Cost per word (len k) |
|---|---|
| sorted copy of `w` | O(k log k) |
| counts encoded as a string | O(k) |

## Sorted key (simplest; usually what you write in an interview)
```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> groups;
    for (auto& w : strs) {
        string key = w;
        sort(key.begin(), key.end());
        groups[key].push_back(w);
    }
    vector<vector<string>> ans;
    for (auto& [key, g] : groups) ans.push_back(move(g));
    return ans;
}
```

## Count key (O(k) per word)
```cpp
string key(26, 0);                 // 26 "slots" stored as chars
for (char c : w) key[c - 'a']++;   // char overflows past 127 copies; use a
groups[key].push_back(w);          // "#"-separated string if words are long
```

## Complexity
- Sorted key: O(n · k log k)
- Count key: O(n · k)
- Space O(n · k)

## Traps
- `unordered_map` can't hash a `vector<int>` or `array<int,26>` out of the box. Turn the key into a `string`, or use an ordered `map<array<int,26>, ...>`.
- Take strings by reference (`auto& w`). Copying each word costs extra time.
- Empty string `""` is valid and gets its own group.

## Related
- [[LC 242 - Valid Anagram]] (the pairwise version)
