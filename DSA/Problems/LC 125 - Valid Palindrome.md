---
tags: [problem, two-pointers, strings]
lc: 125
difficulty: Easy
status: todo
link: https://leetcode.com/problems/valid-palindrome/
---
# LC 125 - Valid Palindrome

**Link:** [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) · [[Day 02]]
**Patterns:** [[Two Pointers]] (opposite ends) · **DS:** [[String]]

## Problem
After lowercasing and removing every non-alphanumeric character, does the string read the same forwards and backwards?

## One-line idea
> `l` from the left and `r` from the right. Skip characters that aren't letters or digits, then compare lowercase versions.

## Brute force
Build a cleaned string, then compare it to its reverse. O(n) time but O(n) extra space.

## Optimal (O(1) space)
```cpp
bool isPalindrome(string s) {
    int l = 0, r = (int)s.size() - 1;
    while (l < r) {
        while (l < r && !isalnum(s[l])) l++;
        while (l < r && !isalnum(s[r])) r--;
        if (tolower(s[l]) != tolower(s[r])) return false;
        l++; r--;
    }
    return true;
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- Keep `l < r` inside the **inner** skip loops too, or a string of only symbols (`".,"`) runs out of bounds.
- **Digits count**: `"0P"` is **not** a palindrome. Use `isalnum`, not `isalpha`.
- An empty string, or one made only of symbols, counts as a palindrome → `true`.
- `isalnum` / `tolower` on a negative `char` is undefined behaviour. That's fine for LeetCode's ASCII input; for general input, cast to `(unsigned char)`.

## Related
- Valid Palindrome II (LC 680): allowed to delete one character. On a mismatch, try skipping `l` or skipping `r`.
- [[LC 5 - Longest Palindromic Substring]] (Day 20)
