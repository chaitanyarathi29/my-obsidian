---
tags: [data-structure]
---
# Hash Map

Back to [[00 Home]] · Concept: [[Hashing]]

Stores key → value pairs. A hash function maps each key to a bucket, and collisions are handled by chaining or open addressing.

| Operation | Average | Worst |
|---|---|---|
| insert / lookup / delete | O(1) | O(n) |

C++: `unordered_map<K,V>` (hash, O(1) avg) · `map<K,V>` (sorted tree, O(log n))

## Typical uses
- value → index ([[LC 1 - Two Sum]])
- value → count ([[LC 169 - Majority Element]], [[LC 242 - Valid Anagram]])
- canonical key → group ([[LC 49 - Group Anagrams]])
- prefix sum → how often it occurred ([[LC 560 - Subarray Sum Equals K]])

## C++ snippets
```cpp
unordered_map<int, int> freq;
for (int x : nums) freq[x]++;              // missing key auto-starts at 0

unordered_map<string, vector<string>> groups;
groups[key].push_back(w);                  // missing key auto-starts as empty vector

if (freq.count(k)) { ... }                 // check only, no insert
auto it = freq.find(k);                    // check + read in one lookup
if (it != freq.end()) use(it->second);

for (auto& [key, val] : freq) { ... }      // iterate (C++17)
```

## Traps
- `freq[k]` on a missing key **inserts** it. Don't use it just to check whether a key exists.
- Iteration order of `unordered_map` is random. Use `map` if you need sorted keys.

See also [[Hash Set]].
