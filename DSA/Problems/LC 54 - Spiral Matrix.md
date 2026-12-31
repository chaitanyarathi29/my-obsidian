---
tags: [problem, matrix]
lc: 54
difficulty: Medium
status: todo
link: https://leetcode.com/problems/spiral-matrix/
---
# LC 54 - Spiral Matrix

**Link:** [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) · [[Day 05]]
**Patterns:** [[Matrix Tricks]] (boundaries / simulation) · **DS:** [[Array]] (2D)

## Problem
Return all the elements of an `m × n` matrix in spiral order (clockwise, starting top-left).

## One-line idea
> Keep 4 boundaries. Walk right along `top`, down along `right`, left along `bottom`, up along `left`, shrinking each boundary after its walk.

## Optimal
```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    int top = 0, bottom = (int)matrix.size() - 1;
    int left = 0, right = (int)matrix[0].size() - 1;
    vector<int> res;
    while (top <= bottom && left <= right) {
        for (int j = left; j <= right; j++) res.push_back(matrix[top][j]);     // →
        top++;
        for (int i = top; i <= bottom; i++) res.push_back(matrix[i][right]);   // ↓
        right--;
        if (top <= bottom) {
            for (int j = right; j >= left; j--) res.push_back(matrix[bottom][j]); // ←
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; i--) res.push_back(matrix[i][left]);   // ↑
            left++;
        }
    }
    return res;
}
```

## Complexity
- Time O(m·n), Space O(1) apart from the output

## Traps
- **Re-check** `top <= bottom` before the ← walk and `left <= right` before the ↑ walk. Without them, a single leftover row or column (e.g. a 3×1 matrix) gets added twice.
- Non-square matrices are where the bugs show up. Test with 1×n, m×1 and 3×4.

## Related
- Spiral Matrix II (LC 59): the same walk, writing 1..n² instead of reading
- [[LC 48 - Rotate Image]]
