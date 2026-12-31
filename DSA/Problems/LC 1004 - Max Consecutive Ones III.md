---
tags: [problem, sliding-window, arrays]
lc: 1004
difficulty: Medium
status: todo
link: https://leetcode.com/problems/max-consecutive-ones-iii/
---
# LC 1004 - Max Consecutive Ones III

**Link:** [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (longest) · **DS:** [[Array]]

## Problem
A binary array, where you may flip at most `k` zeros to ones. What's the longest run of consecutive 1s you can get?

## One-line idea
> Reframe it as: the **longest window containing at most k zeros**. Expand `j`, and shrink `i` while there are more than k zeros.

## Brute force
Every subarray, counting its zeros: O(n²).

## Optimal
```cpp
int longestOnes(vector<int>& nums, int k) {
    int i = 0, zeros = 0, best = 0;
    for (int j = 0; j < nums.size(); j++) {
        if (nums[j] == 0) zeros++;
        while (zeros > k) {                  // invalid: too many zeros
            if (nums[i] == 0) zeros--;
            i++;
        }
        best = max(best, j - i + 1);         // record AFTER (longest)
    }
    return best;
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- You don't actually flip anything. Just **count the zeros in the window**.
- `k = 0` → plain longest run of 1s, which still works.

## Related
- [[LC 424 - Longest Repeating Character Replacement]]: the same idea with "the chars that aren't the majority" in place of "zeros"
- Max Consecutive Ones (LC 485), Longest Subarray of 1's After Deleting One Element (LC 1493)
