## LOOPS IN PYTHON: PALINDROME NUMBER CHECKER

## AIM
To write a Python program that checks whether a given number is a palindrome using loops.

## ALGORITHM
1. Get a number from the user and store it in num.
2. Assign num to a temporary variable temp.
3. Initialize rev to 0.
4. Use a while loop to reverse the number.
5. Compare rev with num.
6. If both are equal, print "Palindrome".
7. Otherwise, print "Not a Palindrome".

## PROGRAM
```python
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

## OUTPUT

**Example 1:**
```text
Enter a number: 121
Palindrome
```

**Example 2:**
```text
Enter a number: 123
Not a Palindrome
```

## RESULT
Thus, the Python program to check whether a given number is a palindrome using loops was successfully executed.
