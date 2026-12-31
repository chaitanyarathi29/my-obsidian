---
tags: [problem, prefix-sum, arrays]
lc: 238
difficulty: Medium
status: todo
link: https://leetcode.com/problems/product-of-array-except-self/
---
# LC 238 - Product of Array Except Self

**Link:** [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) · [[Day 01]]
**Patterns:** [[Prefix Sum]] (prefix/suffix product) · **DS:** [[Array]]

## Problem
`ans[i]` = the product of every element except `nums[i]`. **No division** allowed, O(n) time.

## One-line idea
> `ans[i] = (product of everything left of i) × (product of everything right of i)`.

## Optimal (O(1) extra space)
```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(n, 1);
    int left = 1;
    for (int i = 0; i < n; i++) {       // ans[i] = product of left side
        ans[i] = left;
        left *= nums[i];
    }
    int right = 1;
    for (int i = n - 1; i >= 0; i--) {  // multiply in the right side
        ans[i] *= right;
        right *= nums[i];
    }
    return ans;
}
```

## Complexity
- Time O(n), Space O(1) apart from the output array

## Traps
- Why not divide? Zeros. One zero → only that index is non-zero. Two or more zeros → everything is 0.
- Assign `ans[i] = left` **before** multiplying by `nums[i]`. That ordering is what excludes the element itself.

## Related
- [[LC 303 - Range Sum Query Immutable]] — same prefix idea, with sums
