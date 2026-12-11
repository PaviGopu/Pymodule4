# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
import math

class cse:
    def __init__(self,radius):
    
        self.radius = radius

    def mech(self):
    
        return round(math.pi * self.radius ** 2,2)


num = float(input("Enter the radius: "))

cse1 = cse(num)

print("The area of the circle is:", cse1.mech())

## Output
<img width="650" height="217" alt="Screenshot 2026-12-11 134355" src="https://github.com/user-attachments/assets/d8b645c8-9a3d-43e0-b1a6-fc3a88753a0f" />

## Result
Thus the python program to calculate the area of circle is successfully done.
