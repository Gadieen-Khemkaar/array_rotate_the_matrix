# Rotate a Square Matrix 90° Clockwise (C++)

## Description

This C++ program rotates a given **n × n square matrix** by **90 degrees clockwise** in-place. The solution is optimized to **use no extra space** and works efficiently for matrices of any size.

---

## Approach

The algorithm uses a **two-step process**:

1. **Transpose the Matrix**
   Swap elements across the main diagonal (`matrix[i][j] ↔ matrix[j][i]`).

   **Example:**

   ```
   Original Matrix:      After Transpose:
   1 2 3                 1 4 7
   4 5 6       →         2 5 8
   7 8 9                 3 6 9
   ```
   Notice that i<n-1 is enough because when i=n-1, there’s nothing above the diagonal to swap.

2. **Reverse Each Row**
   Reverse all rows to complete the 90° clockwise rotation.

   ```
   After Reversing Rows:
   7 4 1
   8 5 2
   9 6 3
   ```

---

## Code

```cpp
class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int n = matrix.size();
        
        // Step 1: Transpose the matrix
        for (int i = 0; i < n-1; i++) {
            for (int j = i+1; j < n; j++) {
                swap(matrix[i][j], matrix[j][i]);
            }
        }

        // Step 2: Reverse each row
        for (int i = 0; i < n; i++) {
            reverse(matrix[i].begin(), matrix[i].end());
        }
    }
};
```

---

## Example

**Input:**

```
matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
]
```

**Output:**

```
[
  [7, 4, 1],
  [8, 5, 2],
  [9, 6, 3]
]
```

---

## Complexity Analysis

* **Time Complexity:** `O(n^2)` – Transposing and reversing rows both iterate over the matrix elements.
* **Space Complexity:** `O(1)` – The rotation is done in-place without extra memory.

