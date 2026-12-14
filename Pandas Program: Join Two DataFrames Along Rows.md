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
```
      Name  Age  Marks
0     John   20     85
1    Alice   21     90
2      Bob   22     78
0    David   23     88
1     Emma   20     92
2  Charlie   21     80
```
## Result
Two DataFrames are successfully concatenated row-wise using pd.concat() with axis=0 and stored in a new DataFrame named result.
