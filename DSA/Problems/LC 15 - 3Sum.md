---
tags: [problem, two-pointers, sorting]
lc: 15
difficulty: Medium
status: todo
link: https://leetcode.com/problems/3sum/
---
# LC 15 - 3Sum

**Link:** [3Sum](https://leetcode.com/problems/3sum/) · [[Day 02]]
**Patterns:** Sorting + [[Two Pointers]] · **DS:** [[Array]]

## Problem
Return all **unique** triplets `[a, b, c]` with `a + b + c == 0`, using different indices. The output must not contain duplicate triplets.

## One-line idea
> Sort. Fix `nums[i]`, then run [[LC 167 - Two Sum II]] on the rest for target `-nums[i]`. Skip duplicates.

## 💡 Note: fix one index, then do Two Sum on the rest
> 3Sum = **fix one index `i`**, then run **Two Sum** on the rest of the array (`i+1 .. n-1`) with target `-nums[i]`.

`nums[i] + nums[l] + nums[r] = 0  →  nums[l] + nums[r] = -nums[i]`

- Sort first, so the rest of the array is sorted and the two-pointer Two Sum works: `l = i+1` (left end) and `r = n-1` (right end). See [[LC 167 - Two Sum II]].
- This removes one loop: O(n³) → O(n²).
- The same trick generalises: **k-Sum = fix (k−2) indices, then Two Sum.**

## Brute force
Three nested loops plus a `set` to dedupe: O(n³).

## Optimal
```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> ans;
    int n = nums.size();
    for (int i = 0; i < n - 2; i++) {
        if (nums[i] > 0) break;                          // smallest is positive → no more triplets
        if (i > 0 && nums[i] == nums[i - 1]) continue;   // skip duplicate first element
        int l = i + 1, r = n - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (sum < 0) l++;
            else if (sum > 0) r--;
            else {
                ans.push_back({nums[i], nums[l], nums[r]});
                l++; r--;
                while (l < r && nums[l] == nums[l - 1]) l++;  // skip duplicate second
                while (l < r && nums[r] == nums[r + 1]) r--;  // skip duplicate third
            }
        }
    }
    return ans;
}
```

## Complexity
- Time O(n²), from n iterations × O(n) two pointers. The sort's O(n log n) is smaller.
- Space O(1) extra, not counting the output and the sort.

## Traps
- **Duplicates** are the whole difficulty:
  - The `i` skip compares with `nums[i-1]`, **not** `nums[i+1]`. Comparing with `i+1` would wrongly skip `[-1,-1,2]`.
  - Skip `l`/`r` duplicates only **after** finding a valid triplet.
- `int n = nums.size()` as a signed int keeps `n - 2` from wrapping around when n < 2.
- After a match, move **both** pointers. Moving only one can never produce a different valid triplet with the same `i`.

## Related
- [[LC 167 - Two Sum II]] (the inner loop)
- 3Sum Closest (LC 16), 4Sum (LC 18): add one more fixed loop and use `long long` for the sum
