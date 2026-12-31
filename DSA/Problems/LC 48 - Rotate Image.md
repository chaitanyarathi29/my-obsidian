---
tags: [problem, matrix]
lc: 48
difficulty: Medium
status: todo
link: https://leetcode.com/problems/rotate-image/
---
# LC 48 - Rotate Image

**Link:** [Rotate Image](https://leetcode.com/problems/rotate-image/) · [[Day 05]]
**Patterns:** [[Matrix Tricks]] · **DS:** [[Array]] (2D)

## Problem
Rotate an `n × n` matrix 90° **clockwise, in place**, without allocating another matrix.

## One-line idea
> Clockwise rotation = **transpose** (swap across the main diagonal), then **reverse each row**.

## Brute force
Use a new matrix with `res[j][n-1-i] = mat[i][j]`. That needs O(n²) extra space, which isn't allowed.

## Optimal
```cpp
void rotate(vector<vector<int>>& matrix) {
    int n = matrix.size();
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)                 // upper triangle only
            swap(matrix[i][j], matrix[j][i]);           // transpose
    for (auto& row : matrix)
        reverse(row.begin(), row.end());                // mirror left ↔ right
}
```

## Example
```
1 2 3     transpose     1 4 7    reverse rows    7 4 1
4 5 6        →          2 5 8        →           8 5 2
7 8 9                   3 6 9                    9 6 3
```

## Complexity
- Time O(n²), Space O(1)

## Traps
- Start `j` at **`i + 1`**. Looping over all `j` swaps every pair twice, which undoes the transpose.
- Counter-clockwise: transpose, then reverse each **column** (or reverse the rows' order first, then transpose).
- Alternative: rotate 4 cells at a time, layer by layer. Same complexity, but easier to get wrong.

## Related
- [[Matrix Tricks]] · [[LC 54 - Spiral Matrix]]
