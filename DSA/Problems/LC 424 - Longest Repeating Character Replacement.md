---
tags: [problem, sliding-window, strings]
lc: 424
difficulty: Medium
status: todo
link: https://leetcode.com/problems/longest-repeating-character-replacement/
---
# LC 424 - Longest Repeating Character Replacement

**Link:** [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (longest), [[Frequency Counting]] · **DS:** [[String]]

## Problem
Uppercase string. You may replace at most `k` characters. Return the length of the longest substring made of one repeated letter.

## One-line idea
> A window is valid if `length − (count of its most frequent char) ≤ k`, i.e. the characters to replace number at most k.

## Brute force
Every substring, checking its counts: O(26·n²).

## Optimal
```cpp
int characterReplacement(string s, int k) {
    int cnt[26] = {0};
    int i = 0, maxFreq = 0, best = 0;
    for (int j = 0; j < s.size(); j++) {
        maxFreq = max(maxFreq, ++cnt[s[j] - 'A']);
        while ((j - i + 1) - maxFreq > k) {   // too many to replace
            cnt[s[i] - 'A']--;
            i++;
        }
        best = max(best, j - i + 1);
    }
    return best;
}
```

## Why `maxFreq` never decreases (the tricky part)
When `i` shrinks, the real max frequency might drop, but we keep the old, larger `maxFreq`. That's fine because:
- The answer only **improves** when the window grows, which needs a **larger** `maxFreq` than before.
- With a stale `maxFreq`, the window just stops growing (it slides at the same size). It never reports a length bigger than one that was really valid.

**Safe alternative:** inside the `while`, recompute `maxFreq = *max_element(cnt, cnt + 26)`. That's O(26·n), still linear, and easier to justify in an interview.

## Complexity
- Time O(n), Space O(1)

## Traps
- Uppercase letters only, so use `s[j] - 'A'`, not `'a'`.
- It's the same shape as [[LC 1004 - Max Consecutive Ones III]]: "chars that aren't the majority" play the role of the zeros.

## Related
- [[LC 1004 - Max Consecutive Ones III]] · [[LC 3 - Longest Substring Without Repeating Characters]]
