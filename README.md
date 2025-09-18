# 🧮 Calculator using If-Else

This is the **second assignment of PIAIC**, where a simple **calculator program** is created using only **if-else conditions** in Python.

## 📌 Features
- Takes **two numbers** and an **operator** as input.
- Supports:
  - Addition (`+`)
  - Subtraction (`-`)
  - Multiplication (`*`)
  - Division (`/`) with zero-division check
- Shows an error for an **invalid operator**.

## 🚀 Code
```python
def calculator(num1, num2, operator):
    if operator == '+':
        return num1 + num2
    elif operator == '-':
        return num1 - num2
    elif operator == '*':
        return num1 * num2
    elif operator == '/':
        if num2 != 0:
            return num1 / num2
        else:
            return "Error: Division by zero"
    else:
        return "Error: Invalid operator"

# Example calls
print(calculator(10, 5, '+'))  # 15
print(calculator(10, 5, '-'))  # 5
print(calculator(10, 5, '*'))  # 50
print(calculator(10, 5, '/'))  # 2.0
print(calculator(10, 0, '/'))  # Error: Division by zero
print(calculator(10, 0, '('))  # Error: Invalid operator

