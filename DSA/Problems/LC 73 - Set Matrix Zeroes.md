---
tags: [problem, matrix]
lc: 73
difficulty: Medium
status: todo
link: https://leetcode.com/problems/set-matrix-zeroes/
---
# LC 73 - Set Matrix Zeroes

**Link:** [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) · [[Day 05]]
**Patterns:** [[Matrix Tricks]] (in-place markers) · **DS:** [[Array]] (2D)

## Problem
If a cell is 0, set its entire row and column to 0, **in place**. Follow-up: use O(1) extra space.

## One-line idea
> Use **row 0 and column 0 as the marker arrays**. Two booleans remember whether row 0 and column 0 were zero to begin with.

## Approaches
| Approach | Space |
|---|---|
| Copy the matrix | O(m·n) |
| `bool row[m]`, `bool col[n]` flags | O(m + n) |
| **First row / column as flags** | **O(1)** |

## O(m+n) version (simple)
```cpp
void setZeroes(vector<vector<int>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    vector<bool> row(m, false), col(n, false);
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (matrix[i][j] == 0) row[i] = col[j] = true;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (row[i] || col[j]) matrix[i][j] = 0;
}
```

## Optimal: O(1) space
```cpp
void setZeroes(vector<vector<int>>& matrix) {
    int m = matrix.size(), n = matrix[0].size();
    bool firstRowZero = false, firstColZero = false;
    for (int j = 0; j < n; j++) if (matrix[0][j] == 0) firstRowZero = true;
    for (int i = 0; i < m; i++) if (matrix[i][0] == 0) firstColZero = true;

    for (int i = 1; i < m; i++)                       // 1. mark
        for (int j = 1; j < n; j++)
            if (matrix[i][j] == 0) matrix[i][0] = matrix[0][j] = 0;

    for (int i = 1; i < m; i++)                       // 2. fill the inner cells
        for (int j = 1; j < n; j++)
            if (matrix[i][0] == 0 || matrix[0][j] == 0) matrix[i][j] = 0;

    if (firstRowZero) for (int j = 0; j < n; j++) matrix[0][j] = 0;   // 3. row 0
    if (firstColZero) for (int i = 0; i < m; i++) matrix[i][0] = 0;   //    col 0
}
```

## Complexity
- Time O(m·n), Space O(1)

## Traps
- **Don't zero cells while scanning.** New zeros would then spread across rows and columns that shouldn't change. Mark first, fill afterwards.
- Handle row 0 and column 0 **last**. They hold the markers, so zeroing them early wipes the information.
- `matrix[0][0]` belongs to both row 0 and column 0, which is why you need **two separate** booleans.

## Related
- [[Matrix Tricks]]
- Game of Life (LC 289): the same "store state in place" idea, using extra values
