## Chapter Summary

### Overview

Conditional statements allow Python programs to make decisions based on conditions. The key conditional statements in Python are `if`, `elif`, and `else`.

### 1. `if` Statement

The `if` statement executes a block of code only if a condition is `True`.

```python
age = 18
if age >= 18:
    print("You are an adult.")
```

### 2. `if-else` Statement

The `else` block executes if the `if` condition is `False`.

```python
age = 16
if age >= 18:
    print("You are an adult.")
else:
    print("You are a minor.")
```

### 3. `if-elif-else` Statement

Allows checking multiple conditions.

```python
score = 75
if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")
```

### 4. Logical Operators

Python supports logical operators for combining conditions.

| Operator | Description                                      |
| -------- | ------------------------------------------------ |
| `and`    | Returns `True` if both conditions are true       |
| `or`     | Returns `True` if at least one condition is true |
| `not`    | Reverses the logical value                       |

Example:

```python
x = 10
y = 20
if x > 5 and y > 15:
    print("Both conditions are True")
```


### [Chapter 10 Quiz](https://docs.google.com/forms/d/e/1FAIpQLSfciqI9X5nkYGHTjG3lB5PHv3cM4QG6-QRel6uOvB3o1IuepA/viewform)
