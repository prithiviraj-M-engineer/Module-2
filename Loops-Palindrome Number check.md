<img width="436" height="292" alt="503003466-df14742e-bded-4ef7-b266-bebb4ef81f8a" src="https://github.com/user-attachments/assets/dc2d97d4-bbd0-4cf1-aa96-a0c4c4ec1e4e" />
## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10
if rev == num:
    print("The number is a palindrome.")
else:
    print("The number is not a palindrome.")
```
## Output
<img width="432" height="282" alt="Screenshot 2026-12-21 191249" src="https://github.com/user-attachments/assets/2709168c-95be-464c-922f-02993cd30e14" />




## Result
Successfully wrote a Python program that checks whether a given number is a palindrome using loops.
