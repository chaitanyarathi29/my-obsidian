---
tags: [concept]
---
# Sliding Window

Back to [[00 Home]] · Special case of [[Two Pointers]] · Works on [[Array]], [[String]] · Day: [[Day 03]]

## Core idea
Keep a **contiguous window `[i, j]`** and update its state (sum, counts, …) **incrementally**. When `j` moves right, add `nums[j]`. When `i` moves right, remove `nums[i]`.
Each element enters once and leaves once, so the whole scan is **O(n)**, compared with O(n²) for checking every subarray.

## How to recognise it
- "**contiguous** subarray / substring"
- "**longest / shortest / count** of subarrays such that …"
- "**at most K** distinct / zeros / replacements"
- "window of size **k**"

## When it works (the key condition)
The window must be **monotonic**:
- for **longest**: if `[i, j]` is valid, every smaller window inside it is valid too
- for **shortest**: if `[i, j]` is valid, every bigger window containing it is valid too

That holds for **positive** sums and for counts of chars, zeros or distinct values.
**Negative numbers break it.** Use prefix sum + hash map instead (see [[LC 560 - Subarray Sum Equals K]]).

---

## Template 1: fixed size `k`
```cpp
for (int j = 0; j < n; j++) {
    add(nums[j]);                       // element enters
    if (j >= k) remove(nums[j - k]);    // element leaves
    if (j >= k - 1) update(answer);     // window has exactly k elements
}
```
Problems: [[LC 643 - Maximum Average Subarray I]], [[LC 567 - Permutation in String]]

## Template 2: variable, LONGEST valid window
```cpp
int i = 0, best = 0;
for (int j = 0; j < n; j++) {
    add(nums[j]);                        // expand
    while (/* window invalid */) remove(nums[i++]);   // shrink until valid
    best = max(best, j - i + 1);         // update AFTER the while
}
```
Problems: [[LC 3 - Longest Substring Without Repeating Characters]], [[LC 1004 - Max Consecutive Ones III]], [[LC 424 - Longest Repeating Character Replacement]]

## Template 3: variable, SHORTEST valid window
```cpp
int i = 0, best = INT_MAX;
for (int j = 0; j < n; j++) {
    add(nums[j]);                        // expand
    while (/* window valid */) {
        best = min(best, j - i + 1);     // update INSIDE the while
        remove(nums[i++]);               // shrink to try for a smaller window
    }
}
```
Problems: [[LC 209 - Minimum Size Subarray Sum]], [[LC 76 - Minimum Window Substring]]

> **Longest:** shrink while the window is *invalid*, then record the answer.
> **Shortest:** record the answer while the window is *valid*, shrinking as you go.

## Template 4: COUNT subarrays (atMost trick)
The number of valid subarrays **ending at `j`** = `j - i + 1`.
`exactly(K) = atMost(K) − atMost(K − 1)`
```cpp
int atMost(vector<int>& nums, int K) {
    int i = 0, cnt = 0;  /* state */
    for (int j = 0; j < nums.size(); j++) {
        add(nums[j]);
        while (/* window exceeds K */) remove(nums[i++]);
        cnt += j - i + 1;
    }
    return cnt;
}
```
Example: the all-positive / zeros variant in [[LC 560 - Subarray Sum Equals K]]. Later: LC 930, LC 992.

## Window state: what to track
| Problem asks about | Track |
|---|---|
| sum | `int sum` |
| repeated chars | `cnt[128]` or a last-seen index |
| number of zeros | `int zeros` |
| matching another string's chars | `need[]` + `missing` / `matches` counter ([[Frequency Counting]]) |
| max in window | monotonic deque (Day 7, LC 239) |

## Traps
- Window length is `j - i + 1`.
- Use a fixed-size array (`int cnt[128]`) over `unordered_map` for chars. It's faster and simpler.
- Decide carefully whether the answer update goes **inside** or **after** the `while`.
