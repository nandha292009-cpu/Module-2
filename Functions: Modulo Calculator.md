# Functions in Python: Modulo Calculator

# FUNCTIONS IN PYTHON: MODULO CALCULATOR

## AIM
To write a Python program that defines a function which accepts two values and returns their modulo using the % operator.

## ALGORITHM
1. Define a function called result that takes two arguments a and b.
2. Inside the function, calculate modulo using a % b.
3. Print the result.
4. Get two integer inputs from the user.
5. Call the result function with the given values.

## PROGRAM
```python
def result(a, b):
    return a % b

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

print("Modulo:", result(a, b))
```

## OUTPUT
```text
Enter first number: 10
Enter second number: 3
Modulo: 1
```

## RESULT
Thus, the Python program to calculate the modulo of two numbers using a function was successfully executed.
