---
tags: [day]
date: 2026-12-11
---
# DSA — Day 1

Back to [[00 Home]]

## Arrays
- [ ] [[LC 1 - Two Sum]] — [[Hashing]]
- [ ] [[LC 217 - Contains Duplicate]] — [[Hashing]] / [[Hash Set]]
- [ ] [[LC 169 - Majority Element]] — [[Hashing]] / [[Boyer-Moore Voting]]
- [ ] [[LC 121 - Best Time to Buy and Sell Stock]] — [[Array]] / [[Greedy]]
- [ ] [[LC 26 - Remove Duplicates from Sorted Array]] — [[Two Pointers]]
- [ ] [[LC 283 - Move Zeroes]] — [[Two Pointers]]

## Strings
- [ ] [[LC 242 - Valid Anagram]] — [[Hashing]] / [[Frequency Counting]]
- [ ] [[LC 49 - Group Anagrams]] — [[Hashing]] / [[String]]
- [ ] [[LC 14 - Longest Common Prefix]] — [[String]]

## Prefix Sum
- [ ] [[LC 303 - Range Sum Query Immutable]] — [[Prefix Sum]]
- [ ] [[LC 238 - Product of Array Except Self]] — [[Prefix Sum|Prefix / Suffix Product]]
- [ ] [[LC 560 - Subarray Sum Equals K]] — [[Prefix Sum]] / [[Hashing]]

## Kadane's Algorithm
- [ ] [[LC 53 - Maximum Subarray]] — [[Kadane's Algorithm]]

## Advanced Hashing
- [ ] [[LC 128 - Longest Consecutive Sequence]] — [[Hash Set]] / [[Array]]

## Day 1 takeaways
- A **hash map/set** turns "search for something I've seen before" from O(n) into O(1). That's the whole trick behind #1, #217, #242, #49, #560 and #128.
- **Two pointers** (read/write) handle in-place array changes in O(1) extra space: #26, #283.
- **Prefix sums** answer range questions fast. Add a hash map and they count subarrays with a given sum (#560).
- **Kadane** at each index asks: extend the current subarray, or restart here?

## My notes / doubts
- **#560 = Two Sum on prefix sums.** Subarray sum = `pre[i] - pre[j]`, so look up `pre[i] - k` in a map of prefix sum → count. → [[LC 560 - Subarray Sum Equals K]]
- **If all numbers are positive**, a sliding window works instead (O(1) space): grow `j`; while `sum > k`, shrink with `i++` (keeping `i <= j`); count when `sum == k`. *(TLE Eliminators)*
  - With zeros, count with `atMost(k) - atMost(k-1)`. With negatives the window breaks, so use prefix sum + hash map.
