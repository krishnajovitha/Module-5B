# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Get input array
arr = np.array([[9, 3, 7],
                [4, 8, 2],
                [6, 1, 5]])

# Sort each column in ascending order
sorted_arr = np.sort(arr, axis=0)

# Display original and sorted arrays
print("Original Array:")
print(arr)

print("\nColumn-wise Sorted Array:")
print(sorted_arr)
```
## Output

<img width="1597" height="667" alt="{A712BBC4-73E1-42C7-A7BC-2E9FD556412E}" src="https://github.com/user-attachments/assets/ecc9d137-a88b-4a7b-857d-743054701425" />


## Result
Thus, the NumPy program successfully sorts the elements of each column of the given 2D array in ascending order using the np.sort() function with axis=0.


