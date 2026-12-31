---
tags: [problem, sorting]
lc: 912
difficulty: Medium
status: todo
link: https://leetcode.com/problems/sort-an-array/
---
# LC 912 - Sort an Array

**Link:** [Sort an Array](https://leetcode.com/problems/sort-an-array/) · [[Day 05]]
**Patterns:** [[Sorting]] (merge, quick, counting) · **DS:** [[Array]]

## Problem
Sort the array ascending **without built-in sort functions**, in O(n log n) time with as little extra space as possible.

## One-line idea
> Implement merge sort (split, sort halves, merge) or quick sort (random pivot, 3-way partition).

## Merge sort
```cpp
void mergeSort(vector<int>& a, vector<int>& tmp, int l, int r) {   // sorts a[l..r]
    if (l >= r) return;
    int m = l + (r - l) / 2;
    mergeSort(a, tmp, l, m);
    mergeSort(a, tmp, m + 1, r);
    int i = l, j = m + 1, k = l;
    while (i <= m && j <= r) tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];  // <= keeps it stable
    while (i <= m) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    for (int t = l; t <= r; t++) a[t] = tmp[t];
}

vector<int> sortArray(vector<int>& nums) {
    vector<int> tmp(nums.size());          // allocate once, not in every call
    mergeSort(nums, tmp, 0, (int)nums.size() - 1);
    return nums;
}
```

## Quick sort (random pivot + 3-way partition)
```cpp
void quickSort(vector<int>& a, int l, int r) {
    if (l >= r) return;
    int pivot = a[l + rand() % (r - l + 1)];     // random pivot
    int lt = l, i = l, gt = r;                   // Dutch flag around the pivot
    while (i <= gt) {
        if (a[i] < pivot)      swap(a[lt++], a[i++]);
        else if (a[i] > pivot) swap(a[i], a[gt--]);
        else i++;
    }
    // a[l..lt-1] < pivot, a[lt..gt] == pivot, a[gt+1..r] > pivot
    quickSort(a, l, lt - 1);
    quickSort(a, gt + 1, r);
}

vector<int> sortArray(vector<int>& nums) {
    quickSort(nums, 0, (int)nums.size() - 1);
    return nums;
}
```

## Counting sort (values in [-5·10⁴, 5·10⁴])
```cpp
vector<int> sortArray(vector<int>& nums) {
    const int OFFSET = 50000;
    vector<int> cnt(100001, 0);
    for (int x : nums) cnt[x + OFFSET]++;       // shift negatives to >= 0
    int k = 0;
    for (int v = 0; v <= 100000; v++)
        while (cnt[v]--) nums[k++] = v - OFFSET;
    return nums;
}
```

## Complexity
| | Time | Space |
|---|---|---|
| Merge | O(n log n) always | O(n) |
| Quick | O(n log n) avg, O(n²) worst (unlikely with a random pivot) | O(log n) stack |
| Counting | O(n + k), k = value range | O(k) |

## Traps
- **Quick sort TLEs** on LeetCode with a fixed pivot (sorted input) or a 2-way partition (all-equal input). Use a random pivot **and** a 3-way partition.
- In merge sort, use `<=` in the merge for **stability**.
- Allocate the `tmp` buffer once. Creating vectors inside the recursion is slow.
- Bubble / selection / insertion sort are O(n²), which TLEs at n = 5·10⁴. Know them for theory questions only.

## Related
- [[LC 88 - Merge Sorted Array]] (just the merge step)
- [[LC 75 - Sort Colors]] (the 3-way partition = Dutch flag)
- Count Inversions (GFG), Reverse Pairs (LC 493): merge sort applications
- Kth Largest (LC 215, Day 15): quickselect
