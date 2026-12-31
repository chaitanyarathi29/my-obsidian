---
tags: [concept]
---
# Matrix Tricks

Back to [[00 Home]] · Works on [[Array]] (2D) · Day: [[Day 05]]

## Basics in C++
```cpp
int m = mat.size(), n = mat[0].size();        // rows, cols
vector<vector<int>> grid(m, vector<int>(n, 0));
for (auto& row : mat) for (int x : row) ...    // auto& = no copy
```

## Trick 1: rotate = transpose + reverse
- **90° clockwise:** transpose, then reverse each **row**
- **90° counter-clockwise:** transpose, then reverse each **column** (or reverse the rows first, then transpose)
- **180°:** reverse the rows, then reverse each row
- Transpose in place: swap `m[i][j]` with `m[j][i]` for **`j > i` only**

## Trick 2: spiral / layer traversal with 4 boundaries
Keep `top, bottom, left, right`. Walk right → down → left → up, shrinking one boundary after each walk.
**Re-check `top <= bottom` / `left <= right` before the 3rd and 4th walks**, or a single leftover row or column gets added twice.

## Trick 3: first row / column as markers (O(1) space)
Instead of extra `row[]` / `col[]` arrays, store the flags **inside the matrix**, in row 0 and column 0. Remember whether row 0 and column 0 themselves need zeroing, using two separate booleans.

## Trick 4: index tricks
| Fact | Formula |
|---|---|
| Flattened index → cell | `(k / n, k % n)` (see [[LC 74 - Search a 2D Matrix]]) |
| Same main diagonal | `i - j` is constant |
| Same anti-diagonal | `i + j` is constant |
| 4 neighbours | `dr = {-1,1,0,0}`, `dc = {0,0,-1,1}` (grids as graphs, Day 16) |

## Traps
- `m` = rows = `mat.size()`, `n` = cols = `mat[0].size()`. Don't mix them up in non-square matrices.
- Check the bounds `0 <= r < m && 0 <= c < n` before touching a neighbour.

## Problems
- [[LC 48 - Rotate Image]]
- [[LC 54 - Spiral Matrix]]
- [[LC 73 - Set Matrix Zeroes]]
- [[LC 74 - Search a 2D Matrix]]
