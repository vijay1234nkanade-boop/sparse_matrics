
# Sparse Matrix Transpose using Triplet Representation in C
 
##  What is a Sparse Matrix?

A **Sparse Matrix** is a 2D matrix in which most of the elements are **zero**.  
Instead of storing all the elements (including zeros), we store only the **non-zero elements** with their **row index, column index, and value** in a **triplet form**.  

This saves memory and improves efficiency when the matrix has very few non-zero elements.

---

##  Algorithm

1. Start.  
2. Input the number of rows **m_VNK** and columns **n_VNK**.  
3. Dynamically allocate memory for a 2D matrix **mat_VNK[m_VNK][n_VNK]**.  
4. Input the matrix elements.  
5. Count the number of non-zero elements **nonZero_VNK**.  
6. Allocate memory for the triplet array **triplet_VNK** and transpose array **trans_VNK** of size `(nonZero_VNK + 1) × 3`.  
7. Store the triplet representation:  
   - Header row `[m_VNK, n_VNK, nonZero_VNK]`.  
   - Remaining rows `[row_index, col_index, value]`.  
8. Compute transpose:  
   - Header becomes `[n_VNK, m_VNK, nonZero_VNK]`.  
   - Swap row and column indices for each element.  
9. Print original and transposed triplet representation.  
10. Free all dynamically allocated memory.  
11. End.

---

##  Pseudo Code

START

Input number of rows (m_VNK) and columns (n_VNK)

Allocate dynamic memory for mat_VNK[m_VNK][n_VNK]

Input matrix elements into mat_VNK

Count non-zero elements → nonZero_VNK

Allocate memory for triplet_VNK and trans_VNK of size (nonZero_VNK + 1) × 3

Store triplet:
triplet_VNK[0] = [m_VNK, n_VNK, nonZero_VNK]
k_VNK = 1
For i_VNK = 0 to m_VNK-1:
For j_VNK = 0 to n_VNK-1:
If mat_VNK[i_VNK][j_VNK] != 0:
triplet_VNK[k_VNK] = [i_VNK, j_VNK, mat_VNK[i_VNK][j_VNK]]
k_VNK = k_VNK + 1

Transpose:
trans_VNK[0] = [n_VNK, m_VNK, nonZero_VNK]
k_VNK = 1
For i_VNK = 0 to n_VNK-1:
For j_VNK = 1 to nonZero_VNK:
If triplet_VNK[j_VNK][1] == i_VNK:
trans_VNK[k_VNK] = [triplet_VNK[j_VNK][1], triplet_VNK[j_VNK][0], triplet_VNK[j_VNK][2]]
k_VNK = k_VNK + 1

Print triplet_VNK and trans_VNK

Free all allocated memory

END

---

##  Dry Run Example

### Input:
Rows = 3, Cols = 3  
Matrix:

0 5 0  
3 0 4  
0 2 0

### Step 1: Count Non-Zero Elements
Non-zero elements: **5, 3, 4, 2** → count = 4  

### Step 2: Triplet Representation
Row Col Value  
3 3 4 ← header  
0 1 5  
1 0 3  
1 2 4  
2 1 2

### Step 3: Transposed Triplet Representation
Row Col Value  
3 3 4 ← header  
1 0 5  
0 1 3  
2 1 4  
1 2 2

---

##  C++ Program

```c
#include <iostream>
using namespace std;

// Function to transpose a sparse matrix (triplet representation)
void transpose(int **triplet_VNK, int **trans_VNK) {
    int rows_VNK = triplet_VNK[0][0], cols_VNK = triplet_VNK[0][1], terms_VNK = triplet_VNK[0][2];
    int i_VNK, j_VNK, k_VNK = 1;

    trans_VNK[0][0] = cols_VNK;
    trans_VNK[0][1] = rows_VNK;
    trans_VNK[0][2] = terms_VNK;

    for (i_VNK = 0; i_VNK < cols_VNK; i_VNK++) {
        for (j_VNK = 1; j_VNK <= terms_VNK; j_VNK++) {
            if (triplet_VNK[j_VNK][1] == i_VNK) {
                trans_VNK[k_VNK][0] = triplet_VNK[j_VNK][1];
                trans_VNK[k_VNK][1] = triplet_VNK[j_VNK][0];
                trans_VNK[k_VNK][2] = triplet_VNK[j_VNK][2];
                k_VNK++;
            }
        }
    }
}

int main() {
    int m_VNK, n_VNK;
    cout << "Enter number of rows and columns: ";
    cin >> m_VNK >> n_VNK;

    int **mat_VNK = new int*[m_VNK];
    for (int i_VNK = 0; i_VNK < m_VNK; i_VNK++)
        mat_VNK[i_VNK] = new int[n_VNK];

    cout << "Enter matrix elements:\n";
    for (int i_VNK = 0; i_VNK < m_VNK; i_VNK++)
        for (int j_VNK = 0; j_VNK < n_VNK; j_VNK++)
            cin >> mat_VNK[i_VNK][j_VNK];

    int nonZero_VNK = 0;
    for (int i_VNK = 0; i_VNK < m_VNK; i_VNK++)
        for (int j_VNK = 0; j_VNK < n_VNK; j_VNK++)
            if (mat_VNK[i_VNK][j_VNK] != 0)
                nonZero_VNK++;

    int **triplet_VNK = new int*[nonZero_VNK + 1];
    int **trans_VNK = new int*[nonZero_VNK + 1];
    for (int i_VNK = 0; i_VNK <= nonZero_VNK; i_VNK++) {
        triplet_VNK[i_VNK] = new int[3];
        trans_VNK[i_VNK] = new int[3];
    }

    triplet_VNK[0][0] = m_VNK;
    triplet_VNK[0][1] = n_VNK;
    triplet_VNK[0][2] = nonZero_VNK;

    int k_VNK = 1;
    for (int i_VNK = 0; i_VNK < m_VNK; i_VNK++)
        for (int j_VNK = 0; j_VNK < n_VNK; j_VNK++)
            if (mat_VNK[i_VNK][j_VNK] != 0) {
                triplet_VNK[k_VNK][0] = i_VNK;
                triplet_VNK[k_VNK][1] = j_VNK;
                triplet_VNK[k_VNK][2] = mat_VNK[i_VNK][j_VNK];
                k_VNK++;
            }

    transpose(triplet_VNK, trans_VNK);

    cout << "\nOriginal Triplet Representation:\n";
    for (int i_VNK = 0; i_VNK <= nonZero_VNK; i_VNK++)
        cout << triplet_VNK[i_VNK][0] << "\t" << triplet_VNK[i_VNK][1] << "\t" << triplet_VNK[i_VNK][2] << "\n";

    cout << "\nTransposed Triplet Representation:\n";
    for (int i_VNK = 0; i_VNK <= nonZero_VNK; i_VNK++)
        cout << trans_VNK[i_VNK][0] << "\t" << trans_VNK[i_VNK][1] << "\t" << trans_VNK[i_VNK][2] << "\n";

    for (int i_VNK = 0; i_VNK < m_VNK; i_VNK++)
        delete[] mat_VNK[i_VNK];
    delete[] mat_VNK;

    for (int i_VNK = 0; i_VNK <= nonZero_VNK; i_VNK++) {
        delete[] triplet_VNK[i_VNK];
        delete[] trans_VNK[i_VNK];
    }
    delete[] triplet_VNK;
    delete[] trans_VNK;

    return 0;
}

## output
Enter number of rows and columns: 3 3
Enter matrix elements:
0 5 0
3 0 4
0 2 0

Original Triplet Representation:
3	3	4
0	1	5
1	0	3
1	2	4
2	1	2

Transposed Triplet Representation:
3	3	4
1	0	5
0	1	3
2	1	4
1	2	2


