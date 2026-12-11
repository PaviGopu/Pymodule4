## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
dict1 = {"apple":1,"banana":2,"cherry":3}

dict2 = {"date":4,"fig":5,"grape":6}

def merge(dict1,dict2):

    return {**dict1, **dict2}

print(merge(dict1,dict2))
## Output
<img width="880" height="232" alt="Screenshot 2026-12-11 134820" src="https://github.com/user-attachments/assets/920d98b8-6dd3-4b0e-b92a-4eea5ea4abc3" />

## Result
Thus the python program to merge two dictionaries is successfully done.
