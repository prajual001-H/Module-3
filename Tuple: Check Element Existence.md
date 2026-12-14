# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program

```python
x = ('a', 'n', 5, 8, 'p', 12)

has_n = 'n' in x
has_8 = 8 in x

print("Is 'n' in tuple x?", has_n)
print("Is 8 in tuple x?", has_8)
```

## Output

```text
Is 'n' in tuple x? True
Is 8 in tuple x? True
```

## Result
Thus, the Python program to check whether the string `'n'` and the integer `8` exist within a given tuple `x` using the `in` membership operator and print the results was written, executed, and verified successfully.
