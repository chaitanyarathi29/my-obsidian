---
tags: [problem, prefix-sum, hashing]
lc: 560
difficulty: Medium
status: todo
link: https://leetcode.com/problems/subarray-sum-equals-k/
---
# LC 560 - Subarray Sum Equals K

**Link:** [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) · [[Day 01]]
**Patterns:** [[Prefix Sum]] + [[Hashing]] · **DS:** [[Hash Map]], [[Array]]

## Problem
Count the contiguous subarrays whose sum is exactly `k`. Values **can be negative**.

## One-line idea
> At each index the running sum is `s`. Every earlier prefix equal to `s - k` marks the start of a valid subarray, so add `count[s - k]`.

## 💡 Key insight: it's Two Sum on prefix sums
With prefix sums, a subarray sum is a **difference of two prefix values**:

`sum(j+1 .. i) = pre[i] - pre[j]`

So "find a subarray with sum k" becomes **"find two prefix values whose difference is k"**:

`pre[i] - pre[j] = k  →  pre[j] = pre[i] - k`

That's exactly [[LC 1 - Two Sum]]:

| | [[LC 1 - Two Sum]] | Subarray Sum = K |
|---|---|---|
| Values scanned | `nums[i]` | `pre[i]` (running sum) |
| Relation | `nums[j] + nums[i] = target` | `pre[i] - pre[j] = k` |
| Look up | `target - nums[i]` | `pre[i] - k` |
| Map stores | value → **index** | prefix sum → **count** |
| Answer | one pair | **number** of pairs |

### Example: `nums = [1, 2, 3]`, `k = 3`
Prefix sums: `0, 1, 3, 6`. The pairs that differ by 3 are:
- `(0, 3)` → subarray `[1, 2]`
- `(3, 6)` → subarray `[3]`

Answer = **2**.

### Differences from Two Sum to remember
- **Difference, not sum.** You look up `pre[i] - k`, not `k - pre[i]`.
- **Count, not index.** The same prefix value can appear many times (zeros and negatives cause this). Each earlier occurrence is a different valid start, so store **how many times** each prefix has occurred.
- **`count[0] = 1`** treats the empty prefix (sum 0, before index 0) as a value "already seen", so subarrays starting at index 0 get counted.
- **Order matters:** `j < i`. As in Two Sum, look up first and then insert the current value. That way only *earlier* prefixes are matched.

## Brute force
Every start, with a running sum over every end: O(n²).

## Optimal
```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> count;
    count[0] = 1;                 // empty prefix
    int s = 0, ans = 0;
    for (int x : nums) {
        s += x;
        auto it = count.find(s - k);
        if (it != count.end()) ans += it->second;
        count[s]++;
    }
    return ans;
}
```
> Use `find` rather than `count[s - k]`: `operator[]` inserts a 0 entry for every missing key.

## Complexity
- Time O(n), Space O(n)

## Traps
- **`count[0] = 1`** is essential: it counts subarrays that start at index 0.
- **Look up before you increment**. Otherwise, when k = 0, the empty subarray gets counted.
- A sliding window **doesn't work** because negative numbers break monotonicity. See the next section.

## Variant: all numbers positive → sliding window, O(1) space
*(from the TLE Eliminators module)*

If every element is **positive**, the window sum only **grows** when `j` moves right and only **shrinks** when `i` moves right. That monotonic behaviour is what makes a variable window work:
- grow the window by increasing `j` and adding `nums[j]`
- while `sum > k`, shrink it from the left by subtracting `nums[i]` and doing `i++`, keeping `i <= j`
- if `sum == k`, count one subarray

```cpp
int subarraySumPositive(vector<int>& nums, int k) {
    int i = 0, sum = 0, ans = 0;
    for (int j = 0; j < nums.size(); j++) {
        sum += nums[j];                          // expand
        while (sum > k && i <= j) sum -= nums[i++];  // shrink until sum <= k
        if (sum == k) ans++;
    }
    return ans;
}
```
- Time **O(n)**: `i` and `j` each move at most n times. Space **O(1)**, with no hash map needed.

### Careful with zeros (non-negative, not strictly positive)
For `[0, 0, 1]` with `k = 1`, the answer is 3: `[0,0,1]`, `[0,1]` and `[1]`. The code above counts only 1, because several start positions give the same sum and it checks just one of them.
Fix: **exactly(k) = atMost(k) − atMost(k−1)**
```cpp
int atMost(vector<int>& nums, int k) {      // # subarrays with sum <= k
    if (k < 0) return 0;
    int i = 0, sum = 0, cnt = 0;
    for (int j = 0; j < nums.size(); j++) {
        sum += nums[j];
        while (sum > k) sum -= nums[i++];
        cnt += j - i + 1;                   // every subarray ending at j that starts in [i, j]
    }
    return cnt;
}
// answer = atMost(nums, k) - atMost(nums, k - 1);
```

### Why it fails with negatives
Adding a negative `nums[j]` can **lower** the sum, and dropping a negative `nums[i]` can **raise** it. When `sum > k`, you can't tell whether shrinking or growing will reach k, so the window can't decide which way to move. That's why the general problem needs prefix sum + hash map.

| Array | Approach | Space |
|---|---|---|
| Any integers (negatives allowed) | Prefix sum + hash map | O(n) |
| All positive | Sliding window | O(1) |
| Non-negative (with zeros) | atMost(k) − atMost(k−1) window | O(1) |

## Related
- Sliding window in depth → [[Sliding Window]] · [[LC 209 - Minimum Size Subarray Sum]] (positives, shortest window) · LC 930 Binary Subarrays With Sum (atMost trick)
- [[LC 1 - Two Sum]] (complement lookup) · [[LC 303 - Range Sum Query Immutable]]
- Continuous Subarray Sum (LC 523, map of prefix mod k), Subarray Sums Divisible by K (LC 974)
