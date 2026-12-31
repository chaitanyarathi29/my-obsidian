---
tags: [data-structure]
---
# Array

Back to [[00 Home]]

Contiguous block of memory, accessed by index.

| Operation | Cost |
|---|---|
| Access `a[i]` | O(1) |
| Search (unsorted) | O(n) |
| Search (sorted) | O(log n) binary search |
| `push_back` (vector, amortised) | O(1) |
| Insert / delete in the middle | O(n), elements shift |

## C++ `vector` cheatsheet
```cpp
vector<int> v(n, 0);                 // n zeros
v.push_back(x); v.pop_back();
sort(v.begin(), v.end());            // O(n log n)
reverse(v.begin(), v.end());
*max_element(v.begin(), v.end());
accumulate(v.begin(), v.end(), 0LL); // sum as long long (note 0LL)
```
- Pass as `vector<int>&` (by reference) or every call copies the whole vector.
- `v.size()` is **unsigned**, so `v.size() - 1` on an empty vector wraps to a huge number. Cast to `(int)v.size()`.

## Patterns that live on arrays
- [[Hashing]] — lookups in O(1) instead of scans
- [[Two Pointers]] — in-place changes, sorted pair problems
- [[Sliding Window]] — longest / shortest / count of contiguous subarrays
- [[Binary Search]] / [[Binary Search on Answer]] — sorted or monotonic → O(log n)
- [[Sorting]] — often the first step; [[Intervals]]; [[Matrix Tricks]] for 2D arrays
- [[Prefix Sum]] — range queries
- [[Kadane's Algorithm]] — best subarray
- [[Greedy]] — single scan with a running summary
- [[Boyer-Moore Voting]] — majority with O(1) space

## Questions to ask first
- Sorted? → two pointers / [[Binary Search]]
- Negatives allowed? → breaks sliding window; use prefix sum + hash map
- In place / O(1) extra space required?
- Duplicates?

## Problems
- [[LC 1 - Two Sum]] · [[LC 217 - Contains Duplicate]] · [[LC 169 - Majority Element]]
- [[LC 121 - Best Time to Buy and Sell Stock]] · [[LC 26 - Remove Duplicates from Sorted Array]] · [[LC 283 - Move Zeroes]]
- [[LC 303 - Range Sum Query Immutable]] · [[LC 238 - Product of Array Except Self]] · [[LC 560 - Subarray Sum Equals K]]
- [[LC 53 - Maximum Subarray]] · [[LC 128 - Longest Consecutive Sequence]]
- Day 5: [[LC 912 - Sort an Array]] · [[LC 88 - Merge Sorted Array]] · [[LC 56 - Merge Intervals]] · [[LC 57 - Insert Interval]] · [[LC 435 - Non-overlapping Intervals]] · [[LC 48 - Rotate Image]] · [[LC 54 - Spiral Matrix]] · [[LC 73 - Set Matrix Zeroes]]
- Day 4: [[LC 704 - Binary Search]] · [[LC 34 - Find First and Last Position of Element in Sorted Array]] · [[LC 33 - Search in Rotated Sorted Array]] · [[LC 153 - Find Minimum in Rotated Sorted Array]] · [[LC 74 - Search a 2D Matrix]] · [[LC 875 - Koko Eating Bananas]] · [[LC 1011 - Capacity To Ship Packages Within D Days]] · [[LC 4 - Median of Two Sorted Arrays]]
- Day 3: [[LC 643 - Maximum Average Subarray I]] · [[LC 209 - Minimum Size Subarray Sum]] · [[LC 1004 - Max Consecutive Ones III]]
- Day 2: [[LC 167 - Two Sum II]] · [[LC 15 - 3Sum]] · [[LC 11 - Container With Most Water]] · [[LC 75 - Sort Colors]] · [[LC 42 - Trapping Rain Water]]
