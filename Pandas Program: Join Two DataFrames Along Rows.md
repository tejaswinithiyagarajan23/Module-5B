# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

import pandas as pd

# Create first DataFrame
student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3', 'S4', 'S5'],
    'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen', 'Ed Bernal', 'Kwame Morin'],
    'marks': [200, 210, 190, 222, 199]
})

# Create second DataFrame
student_data2 = pd.DataFrame({
    'student_id': ['S4', 'S5', 'S6', 'S7', 'S8'],
    'name': ['Scarlette Fisher', 'Carla Williamson', 'Dante Morse', 'Kaiser William', 'Madeeha Preston'],
    'marks': [201, 200, 198, 219, 201]
})

print("Original DataFrames:")
print(student_data1)
print("\n-------------------------------------\n")
print(student_data2)

# Join the two DataFrames along rows
result_data = pd.concat([student_data1, student_data2], axis=0)

print("\nJoin the said two dataframes along rows:")
print(result_data)


## Output
<img width="542" height="512" alt="image" src="https://github.com/user-attachments/assets/76cf8792-4891-4843-afdf-d002d9bc1ac8" />
<img width="565" height="671" alt="image" src="https://github.com/user-attachments/assets/04bab276-129e-4495-86b2-9186a67e14e7" />

## Result
The Python program using the Pandas library successfully joined student_data1 and student_data2 along rows using pd.concat(..., axis=0) and displayed the combined DataFrame.
