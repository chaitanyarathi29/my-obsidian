---
tags: [data-structure]
---
# String

Back to [[00 Home]]

A sequence of characters. C++ `std::string` is **mutable**, so `s += c` and `s.push_back(c)` are amortised O(1). But `s = s + c` makes a copy each time, which is O(n²) in a loop.

## Useful facts
- `c - 'a'` maps a lowercase letter to 0..25 (see [[Frequency Counting]])
- `sort(s.begin(), s.end())` costs O(k log k) and gives a canonical form for anagrams
- Comparing two strings costs O(length), not O(1)
- `s.substr(pos, len)` takes a **length**, not an end index, and costs O(len)
- `to_string(n)`, `stoi(s)`, `isalpha(c)`, `isdigit(c)`, `tolower(c)`
- Pass as `const string&` to avoid copies

## Patterns
- [[Frequency Counting]] / [[Hashing]] — anagrams, character counts
- [[Two Pointers]] — palindromes, reversing
- Vertical scan — common prefix

## Problems
- [[LC 242 - Valid Anagram]]
- [[LC 49 - Group Anagrams]]
- [[LC 14 - Longest Common Prefix]]
- [[LC 125 - Valid Palindrome]] — two pointers, `isalnum` / `tolower`
- [[Sliding Window]] on strings: [[LC 3 - Longest Substring Without Repeating Characters]], [[LC 424 - Longest Repeating Character Replacement]], [[LC 567 - Permutation in String]], [[LC 76 - Minimum Window Substring]]
