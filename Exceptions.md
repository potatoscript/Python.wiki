# **🛡️ Try & Except (Error Handling) in Python 🛡️**


## **🔹 What Is Error Handling? 🤔**

Error handling is the process of responding to the occurrence of exceptions—unexpected events that disrupt the normal flow of a program. Instead of crashing, we can catch these errors and handle them gracefully.

### **Why Do We Need Error Handling?**

- **Prevent Crashes**: Without error handling, unhandled exceptions can cause your program to crash.
- **Improve User Experience**: By managing errors, you can provide helpful feedback to users.
- **Debugging**: It helps in identifying and fixing issues in your code.

---

## **1️⃣ Using Try & Except Blocks 🛠️**

The basic syntax for error handling in Python involves the `try` and `except` keywords:

```python
try:
    # Code that may raise an exception
    risky_code
except SomeException:
    # Code that runs if an exception occurs
    handle_exception
```

### **Example: Dividing by Zero 🚫**

Let’s look at an example where we handle a division by zero error:

```python
try:
    numerator = int(input("Enter the numerator: "))
    denominator = int(input("Enter the denominator: "))
    result = numerator / denominator
    print(f"Result: {result}")
except ZeroDivisionError:
    print("Error: You cannot divide by zero! Please enter a non-zero denominator.")
except ValueError:
    print("Error: Please enter valid numbers.")
```

### **Explanation of the Example:**

- **Try Block**: This block contains code that may throw an exception. If the user inputs a valid number, the division will proceed.
- **Except Block**: If a `ZeroDivisionError` occurs (when the denominator is zero), the program will not crash but will instead print an error message. Additionally, if the input is not a valid number, a `ValueError` will be caught and handled.

---

## **2️⃣ Catching Multiple Exceptions 📜**

You can catch multiple exceptions using multiple `except` blocks. For example:

```python
try:
    age = int(input("Enter your age: "))
    print(f"Your age is {age}.")
except ValueError:
    print("Error: Please enter a valid number.")
except Exception as e:  # Catching all other exceptions
    print(f"An unexpected error occurred: {e}")
```

### **In this example:**

- We first catch a `ValueError` if the user inputs an invalid age.
- The second `except` block uses a generic `Exception` to catch any other unexpected errors, providing more flexibility in error handling.

---

## **3️⃣ Finally Block 🔚**

The `finally` block can be added after `try` and `except` blocks. Code inside the `finally` block will always execute, regardless of whether an exception occurred or not.

```python
try:
    file = open("example.txt", "r")
    content = file.read()
    print(content)
except FileNotFoundError:
    print("Error: The file does not exist.")
finally:
    file.close()  # This line will always execute, ensuring the file is closed.
```

### **Key Point:**
- The `finally` block is useful for cleaning up resources, like closing files or releasing connections, ensuring that these actions are always performed.

---

## **4️⃣ Raising Exceptions 🚨**

You can also raise exceptions manually using the `raise` keyword. This can be helpful when you want to enforce certain conditions in your code.

```python
def check_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    print(f"Your age is {age}.")

try:
    check_age(-5)
except ValueError as e:
    print(e)  # Output: Age cannot be negative!
```

---

## **✅ Summary**

- Error handling in Python is done using `try` and `except` blocks to catch exceptions.
- You can catch specific exceptions or use a generic exception handler for unforeseen errors.
- The `finally` block ensures certain code runs regardless of exceptions.
- You can manually raise exceptions with the `raise` keyword.

```python
try:
   age = int(input('Age: '))
   income = 10000
   risk = income / age
   print(age)
except ZeroDivisionError:
   print('Age cannot be 0.')
except ValueError:
   print('Invalid value')
```