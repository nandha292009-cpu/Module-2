# Lambda Function in Python: Addition of Two Numbers
# LAMBDA FUNCTION IN PYTHON: ADDITION OF TWO NUMBERS

## AIM
To write a Python program that defines a lambda function which takes two arguments a and b and returns their sum.

## ALGORITHM
1. Get two integer inputs from the user.
2. Use a lambda function to define a function f that returns a + b.
3. Call the function with the user inputs.
4. Print the result.

## PROGRAM
```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))
```

## OUTPUT
```text
Enter first number: 10
Enter second number: 20
Sum: 30
```

## RESULT
Thus, the Python program to add two numbers using a lambda function was successfully executed.
