# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a palindrome or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
4. If they are equal, print that the string is a palindrome.
5. Otherwise, print that it is not a palindrome.
6. Execute the program.

## 🧾 Program

```python
word = "google"
reversed_word = word[::-1]

if word == reversed_word:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")
```

## Output

```text
The string is not a palindrome.
```

## Result
Thus, the Python program to check whether the string `"google"` is a palindrome by reversing it with slicing (`[::-1]`) and comparing it to the original string was written, executed, and verified successfully.
