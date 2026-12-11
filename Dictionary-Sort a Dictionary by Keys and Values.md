# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
dict1 = {"banana":2,"cherry":3,"apple":1,"date":4}

print("Original Dictionary: ",dict1)

sorted_keys = sorted(dict1.items())

print("Sorted by Keys: ",dict(sorted_keys))

sorted_values = sorted(dict1.items(),key=lambda x: x[1])

print("Sorted by Values: ",dict(sorted_values))
## Sample Output
<img width="941" height="217" alt="Screenshot 2026-12-11 135635" src="https://github.com/user-attachments/assets/212a96db-583c-43ae-889c-5e07a8d4e355" />

## Result
Thus the python program to sort a dictionary by using keys and values is successfully done.
