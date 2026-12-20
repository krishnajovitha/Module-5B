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
```
import pandas as pd

# Create the first DataFrame
student_data1 = {
    'Name': ['John', 'Alice', 'Bob'],
    'Age': [20, 21, 22],
    'Marks': [85, 90, 78]
}

df1 = pd.DataFrame(student_data1)

# Create the second DataFrame
student_data2 = {
    'Name': ['David', 'Emma', 'Charlie'],
    'Age': [23, 20, 21],
    'Marks': [88, 92, 80]
}

df2 = pd.DataFrame(student_data2)

# Join two DataFrames along rows
result = pd.concat([df1, df2], axis=0)

# Display the result
print(result)
```
## Output

<img width="1226" height="693" alt="{8DACB3B7-B760-4709-B199-FC4FFFEDF381}" src="https://github.com/user-attachments/assets/7df60831-b45b-4bc1-b10e-9875184c785c" />

## Result
Two DataFrames are successfully concatenated row-wise using pd.concat() with axis=0 and stored in a new DataFrame named result.
