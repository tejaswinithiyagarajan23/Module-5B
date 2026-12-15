# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print("Enter the elements row-wise:")
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

arr = np.array(elements)

new_col = np.array(list(map(int, input(f"Enter {rows} elements for the new second column: ").split())))

print("\nOriginal 2D Array:")
print(arr)

# Delete the second column (index 1)
arr_deleted = np.delete(arr, 1, axis=1)

# Insert the new column at index 1
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("\nUpdated 2D Array:")
print(updated_arr)


## Output
<img width="671" height="503" alt="image" src="https://github.com/user-attachments/assets/3c3d4e70-a426-4979-a0ec-1d47e74b4fb0" />

## Result
The Python program using NumPy successfully deleted the second column using np.delete(), inserted the new column at index 1 using np.insert(), and displayed the updated 2D array.
