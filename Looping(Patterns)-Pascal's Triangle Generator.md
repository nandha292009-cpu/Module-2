# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

# LOOPING (PATTERNS) - PASCAL'S TRIANGLE GENERATOR IN PYTHON

## AIM
To write a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user.

## ALGORITHM
1. Start the program.
2. Get the number of rows from the user.
3. Use a loop to generate each row.
4. Calculate the values using the combination formula.
5. Print the numbers in triangle format.
6. End the program.

## PROGRAM
```python
n = int(input("Enter number of rows: "))

for i in range(n):
    print(" " * (n - i), end="")

    num = 1
    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()
```

## SAMPLE OUTPUT
```text
Enter number of rows: 5

     1
    1 1
   1 2 1
  1 3 3 1
 1 4 6 4 1
```

## RESULT
Thus, the Python program to generate Pascal's Triangle using looping statements was successfully executed.
