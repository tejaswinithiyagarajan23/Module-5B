# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program

import numpy as np

x = np.array([10, 25, 30, 15, 50])
y = np.array([12, 25, 20, 18, 40])

print("Array x:", x)
print("Array y:", y)

print("\nElements where x > y (Boolean):", x > y)
print("Elements where x == y (Boolean):", x == y)

indices = np.where(x >= y)[0]

print("\nIndices where x >= y:", indices)


## Output
<img width="737" height="226" alt="image" src="https://github.com/user-attachments/assets/6ff276da-951c-4c3e-9a32-4d5bd9a9c212" />

## Result
The Python program using NumPy successfully compared the corresponding elements of arrays x and y and printed the indices [1, 2, 4] where the elements of x are greater than or equal to those in y.
