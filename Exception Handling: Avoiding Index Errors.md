# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list = [1,2,3,4,5,6]

try:

    print(list[10])
    
except IndexError:

    print("You're out of range!")
## Output
<img width="748" height="230" alt="Screenshot 2026-12-11 140033" src="https://github.com/user-attachments/assets/ee7b9885-291c-4c4d-8782-4c8e244a12cd" />

## Result
Thus the python program to handle error using try,except is successfully done.
