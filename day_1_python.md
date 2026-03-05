# Python Basics – Beginner Guide

This document explains the **basic Python concepts** used in the following example code.

The goal of this guide is to help beginners understand:

* Printing
* Variables
* Types
* Arithmetic operations
* Conditions
* Lists
* Loops
* Dictionaries

---

# Original Code

Below is the **exact code example** demonstrating multiple Python basics.

```python
print("Hello")

# multiple varible command

print("He","ll",4,"times")

#Variables : 
name = "Abhishek"  # String
age = 25    # Number
price = 19.99 # Float 
is_active = True # Boolean

print(name,age,price,is_active);

#Type
print(type(name));

# format output

print("a is {} and b is {}".format(4,5));

# Arithmetic Operations
a,b = 13,3
print("a+b :",a+b);
print("a+b :",a-b);
print("a+b :",a*b);
print("a+b :",a/b);
print("a+b :",a//b);
print("a+b :",a*b);
print("a+b :",a%b);


# Conditional
if(a>b) : 
    print("a > b")
elif (b>a) : 
    print("b > a")
else :
    print("equal")
    

# List 
numbers = [1, 2, 3, 4]
numbers.append(5)
print(numbers)


# Loop
for num in numbers:
    print(num, end=" ")
print ("\n");
# Dictionaries
user = {
    "name": "Abhishek",
    "city": "Delhi",
    "age": 25
}

print(user["name"])
print(user.get("cityu", "Not Found"))  # get Function for object
print(user["city"])
print(user["age"])

# loop in dictionary
for key, value in user.items():
    print("Key : ",key,", value : ",value)
```

---

# 1. Printing Output

Python uses `print()` to display output.

```python
print("Hello")
```

Output

```
Hello
```

---

# 2. Printing Multiple Values

Python allows printing multiple values in a single statement.

```python
print("He","ll",4,"times")
```

Output

```
He ll 4 times
```

Python automatically adds **spaces between arguments**.

---

# 3. Variables

Variables store values in memory.

```python
name = "Abhishek"
age = 25
price = 19.99
is_active = True
```

Types used here:

| Variable  | Type    |
| --------- | ------- |
| name      | String  |
| age       | Integer |
| price     | Float   |
| is_active | Boolean |

Printing them:

```python
print(name,age,price,is_active)
```

---

# 4. Checking Type

Python provides `type()` to check the datatype.

```python
print(type(name))
```

Output

```
<class 'str'>
```

---

# 5. String Formatting

Using `.format()` to insert values into a string.

```python
print("a is {} and b is {}".format(4,5))
```

Output

```
a is 4 and b is 5
```

### Modern Alternative (f-strings)

```python
a = 4
b = 5

print(f"a is {a} and b is {b}")
```

---

# 6. Arithmetic Operations

Python supports common math operations.

```python
a,b = 13,3
```

Operations used:

| Operation      | Example  | Result |
| -------------- | -------- | ------ |
| Addition       | `a + b`  | 16     |
| Subtraction    | `a - b`  | 10     |
| Multiplication | `a * b`  | 39     |
| Division       | `a / b`  | 4.33   |
| Floor Division | `a // b` | 4      |
| Modulus        | `a % b`  | 1      |

---

# 7. Conditional Statements

Used to execute code based on conditions.

```python
if(a>b):
    print("a > b")
elif(b>a):
    print("b > a")
else:
    print("equal")
```

Structure

```
if condition
    run code
elif condition
    run code
else
    run code
```

---

# 8. Lists

Lists store multiple values.

```python
numbers = [1,2,3,4]
```

Add element:

```python
numbers.append(5)
```

Output

```
[1,2,3,4,5]
```

Access elements

```python
numbers[0]   # first element
numbers[-1]  # last element
```

---

# 9. Loops

Looping through a list.

```python
for num in numbers:
    print(num, end=" ")
```

Output

```
1 2 3 4 5
```

`end=" "` prevents new line after each print.

---

# 10. Dictionaries

Dictionaries store **key-value pairs**.

```python
user = {
    "name": "Abhishek",
    "city": "Delhi",
    "age": 25
}
```

Access values:

```python
print(user["name"])
print(user["city"])
print(user["age"])
```

---

# 11. Safe Access using `.get()`

`.get()` prevents errors if the key doesn't exist.

```python
print(user.get("cityu", "Not Found"))
```

Output

```
Not Found
```

---

# 12. Loop Through Dictionary

```python
for key, value in user.items():
    print("Key :",key,", value :",value)
```

Output example

```
Key : name , value : Abhishek
Key : city , value : Delhi
Key : age , value : 25
```

---

# Extra Example – Functions

Functions help reuse code.

```python
def greet(name):
    return f"Hello {name}"

print(greet("Abhishek"))
```

Output

```
Hello Abhishek
```

---

# Extra Example – List Comprehension

Very common in **data processing and AI pipelines**.

```python
numbers = [1,2,3,4,5]

squares = [x*x for x in numbers]

print(squares)
```

Output

```
[1,4,9,16,25]
```

---

# Summary

Concepts covered:

* Printing
* Variables
* Types
* String formatting
* Arithmetic operations
* Conditionals
* Lists
* Loops
* Dictionaries
* Functions
* List comprehension

