---
tags: [problem, binary-search, matrix]
lc: 74
difficulty: Medium
status: todo
link: https://leetcode.com/problems/search-a-2d-matrix/
---
# LC 74 - Search a 2D Matrix

**Link:** [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) · [[Day 04]]
**Patterns:** [[Binary Search]] · **DS:** [[Array]] (2D)

## Problem
An `m × n` matrix where each row is sorted and each row's first value is greater than the previous row's last. Is `target` in it? Must be O(log(m·n)).

## One-line idea
> Read row by row, it's one sorted array of length `m·n`. Binary search over a virtual index `k`, which is `matrix[k / n][k % n]`.

## Optimal
```cpp
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int m = matrix.size(), n = matrix[0].size();
    int lo = 0, hi = m * n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int val = matrix[mid / n][mid % n];    // flattened index → (row, col)
        if (val == target) return true;
        if (val < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}
```

## Alternative
Binary search over rows to find the right one, then binary search inside that row. Also O(log m + log n).

## Complexity
- Time O(log(m·n)), Space O(1)

## Traps
- Divide and take the remainder by **`n` (the number of columns)**, not `m`.
- Don't confuse it with **Search a 2D Matrix II (LC 240)**, where rows and columns are sorted separately and rows don't continue into each other. There, start at the **top-right** corner: too big → go left, too small → go down. That's O(m + n).

## Related
- [[LC 704 - Binary Search]]
- [[Matrix Tricks]] (flattened index and other 2D tricks)
