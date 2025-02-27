# **🛠️ If Statements in Python 🚦**  


In this tutorial, you will learn:  
✅ How to use `if`, `elif`, and `else` 🌱  
✅ How to compare values using conditions ⚖️  
✅ How to use logical operators (`and`, `or`, `not`) 🧩  
✅ Common mistakes and how to avoid them ❌✅  

---

## **1️⃣ What is an If Statement? 🤔**  

An **if statement** is used to check a condition. If the condition is **True**, Python **executes the code inside the if block**. Otherwise, it **skips the code**.  

### **Basic Syntax:**  
```python
if condition:
    # Code to run if the condition is True
```

🔹 Example: Checking if a number is positive  
```python
num = 10

if num > 0:  # ✅ Condition is True
    print("The number is positive!")
```
💡 **Output:**  
```
The number is positive!
```

---

## **2️⃣ Using If-Else Statements 🏗️**  

An **if-else** statement helps run **different code** when a condition is **False**.  

### **Syntax:**  
```python
if condition:
    # Code if condition is True
else:
    # Code if condition is False
```

🔹 Example: Checking if a number is positive or negative  
```python
num = -5

if num > 0:
    print("Positive number")
else:
    print("Negative number")
```
💡 **Output:**  
```
Negative number
```

---

## **3️⃣ Adding More Conditions with Elif 🚀**  

Use `elif` (short for "**else if**") to check **multiple conditions**.  

### **Syntax:**  
```python
if condition1:
    # Code if condition1 is True
elif condition2:
    # Code if condition2 is True
else:
    # Code if both conditions are False
```

🔹 Example: Checking if a number is positive, negative, or zero  
```python
num = 0

if num > 0:
    print("Positive number")
elif num < 0:
    print("Negative number")
else:
    print("The number is zero")
```
💡 **Output:**  
```
The number is zero
```

---

## **4️⃣ Comparison Operators ⚖️**  

Comparison operators help **compare values** in if statements.  

| **Operator** | **Description** | **Example** | **Result** |
|-------------|---------------|-------------|------------|
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 3` | `True` |
| `>` | Greater than | `10 > 5` | `True` |
| `<` | Less than | `2 < 7` | `True` |
| `>=` | Greater than or equal to | `5 >= 5` | `True` |
| `<=` | Less than or equal to | `3 <= 4` | `True` |

🔹 Example: Checking if two numbers are equal  
```python
x = 10
y = 20

if x == y:
    print("x and y are equal")
else:
    print("x and y are NOT equal")
```
💡 **Output:**  
```
x and y are NOT equal
```

---

## **5️⃣ Using Logical Operators 🧩**  

Logical operators allow you to **combine multiple conditions** in an if statement.  

| **Operator** | **Description** | **Example** | **Result** |
|-------------|---------------|-------------|------------|
| `and` | True if both conditions are True | `5 > 3 and 10 > 5` | `True` |
| `or` | True if at least one condition is True | `5 > 3 or 10 < 5` | `True` |
| `not` | Reverses the result | `not(5 > 3)` | `False` |

🔹 Example: Checking multiple conditions  
```python
age = 25
has_ticket = True

if age >= 18 and has_ticket:
    print("You can enter the movie!")
else:
    print("You cannot enter.")
```
💡 **Output:**  
```
You can enter the movie!
```

🔹 Example: Checking if a number is **outside a range**  
```python
num = 50

if num < 0 or num > 100:
    print("Number is out of range!")
else:
    print("Number is in range.")
```
💡 **Output:**  
```
Number is in range.
```

🔹 Example: Using `not` to reverse a condition  
```python
is_raining = False

if not is_raining:
    print("Go outside and play!")
else:
    print("Stay inside.")
```
💡 **Output:**  
```
Go outside and play!
```

---

## **6️⃣ Nested If Statements 🏗️**  

You can put an `if` statement **inside another if statement**. This is called a **nested if**.  

🔹 Example: Checking if a number is positive and even  
```python
num = 8

if num > 0:
    print("Positive number")
    
    if num % 2 == 0:
        print("Even number")
    else:
        print("Odd number")
else:
    print("Negative number")
```
💡 **Output:**  
```
Positive number
Even number
```

---

## **7️⃣ Common Mistakes & How to Fix Them ❌✅**  

❌ **Forgetting the colon (`:`) at the end of `if`, `elif`, or `else`**  
```python
if x > 10  # ❌ SyntaxError: expected ':'
    print("x is greater than 10")
```
✅ **Solution:**  
```python
if x > 10:  # ✅ Correct
    print("x is greater than 10")
```

❌ **Incorrect indentation (spaces/tabs at the start of a line)**  
```python
if x > 10:
print("x is greater than 10")  # ❌ IndentationError
```
✅ **Solution:**  
```python
if x > 10:
    print("x is greater than 10")  # ✅ Correct
```

❌ **Using `=` instead of `==` in comparisons**  
```python
if x = 10:  # ❌ SyntaxError: invalid syntax
    print("x is 10")
```
✅ **Solution:**  
```python
if x == 10:  # ✅ Correct
    print("x is 10")
```

---

## **✅ Summary**  

✔️ **`if` statement** runs code when a condition is **True**.  
✔️ **`if-else` statement** runs **different** code for **True** and **False** cases.  
✔️ **`elif` statement** allows multiple conditions.  
✔️ **Comparison operators (`==`, `>`, `<`, etc.)** are used for conditions.  
✔️ **Logical operators (`and`, `or`, `not`)** combine multiple conditions.  
✔️ **Nested if statements** allow more complex checks.  
✔️ **Common errors** include missing colons (`:`), incorrect indentation, and using `=` instead of `==`.  


---

```python
is_good = True
is_bad = False
price = 100
down_payment = 0 

if is_good:
  down_payment = price*0.1
  print("they need to put down 10%")
elif is_bad:  # elif = elseif
  down_payment = price*0.2
  print("they need to put down 20%")
else:
  print("forget it")
print(f"The down payment is ${down_payment}")
```
