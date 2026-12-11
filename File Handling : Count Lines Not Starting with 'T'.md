# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
with open("story.txt", "r") as file:

    count = 0
    
    for line in file:
    
        if line[0] != "T":
        
            count += 1

print(count)
## Output
<img width="717" height="203" alt="Screenshot 2026-12-11 140601" src="https://github.com/user-attachments/assets/6d2b1cea-04fb-4e00-8698-87bfe60886fe" />

## Result
Thus the python program to count lines not starting with T is successfully done.
