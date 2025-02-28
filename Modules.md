# **📦 Modules in Python 📦**


## **🔹 What Are Modules? 🤔**

A **module** is a file containing Python code that defines functions, classes, variables, and runnable code. Modules allow you to organize your code into manageable, reusable pieces, making it easier to maintain and understand. 

### **Key Benefits of Using Modules:**
- **Code Organization**: Helps keep your code organized by separating different functionalities.
- **Reusability**: You can reuse code across multiple programs without rewriting it.
- **Collaboration**: Makes it easier for teams to work on different parts of a project simultaneously.

---

## **1️⃣ Using Built-in Modules 🏗️**

Python comes with a variety of built-in modules that you can use right away. Some common built-in modules include:

- **`math`**: Provides mathematical functions.
- **`datetime`**: Works with dates and times.
- **`random`**: Generates random numbers.

### **Example: Using a Built-in Module**

```python
import math  # Import the math module

# Calculate the square root of a number
number = 16
sqrt_number = math.sqrt(number)
print(f"The square root of {number} is {sqrt_number}.")  # Output: The square root of 16 is 4.0.
```

### **Explanation:**
- The `import math` statement imports the math module, allowing you to access its functions. Here, we use `math.sqrt()` to calculate the square root of 16.

---

## **2️⃣ Creating Your Own Module 🛠️**

You can create your own module by saving Python code in a `.py` file. Let’s create a simple module named `greetings.py`.

### **Example: Creating a Module**

**File: `greetings.py`**
```python
def say_hello(name):
    return f"Hello, {name}!"

def say_goodbye(name):
    return f"Goodbye, {name}!"
```

### **Explanation:**
- This module contains two functions: `say_hello()` and `say_goodbye()`, which return greeting messages.

---

## **3️⃣ Importing Your Module 📥**

To use your custom module in another Python file, you can import it using the `import` statement.

### **Example: Importing Your Module**

**File: `main.py`**
```python
import greetings  # Import the greetings module

# Use the functions from the greetings module
print(greetings.say_hello("Lucy"))  # Output: Hello, Lucy!
print(greetings.say_goodbye("Lucy"))  # Output: Goodbye, Lucy!
```

### **Explanation:**
- The `import greetings` statement allows you to access the functions defined in the `greetings.py` module.

---

## **4️⃣ Using `from ... import ...` Statement 🔄**

You can also import specific functions or variables from a module using the `from ... import ...` statement. This way, you don’t need to use the module name to access the functions.

### **Example: Importing Specific Functions**

```python
from greetings import say_hello  # Import only the say_hello function

# Use the imported function directly
print(say_hello("Lucy"))  # Output: Hello, Lucy!
```

### **Explanation:**
- By using `from greetings import say_hello`, you can call `say_hello()` directly without prefixing it with the module name.

---

## **5️⃣ Creating a Package 📦**

A **package** is a way to organize multiple related modules. To create a package, you simply need a directory with an `__init__.py` file.

### **Example: Creating a Package**

1. Create a directory named `my_package`.
2. Inside `my_package`, create a file named `__init__.py`.
3. Add your module files, e.g., `greetings.py` and any other related modules.

### **Directory Structure:**
```
my_package/
    __init__.py
    greetings.py
    another_module.py
```

### **Explanation:**
- The `__init__.py` file can be empty or contain initialization code for the package. This structure allows you to organize your modules neatly.

---

## **6️⃣ Importing from a Package 🗂️**

You can import modules from a package just like you import regular modules.

### **Example: Importing from a Package**

```python
from my_package import greetings  # Import the greetings module from my_package

print(greetings.say_hello("Lucy"))  # Output: Hello, Lucy!
```

### **Explanation:**
- You can access the functions within the `greetings` module just as before.

---

## **✅ Summary**

- A **module** is a file containing Python code that helps organize and reuse code.
- You can use built-in modules or create your own custom modules.
- The `import` statement allows you to use functions from modules.
- A **package** is a way to organize multiple related modules into a directory.
- You can import modules from a package just like you import regular modules.



---

- Create a file `module` called `converters.py`
```python
def lbs_to_kg(weight):
   return weight * 0.45

def kg_to_lbs(weight):
   return weight / 0.45
```
- in our app.py let import the module into it
- next we can use the dot operator to access our method
```python
import converters

converters.kg_to_lbs(80)
```
- we also can import specific method from that module
- you can press `ctrl`+`spare` to list out the methods
- after that you can call the function directly 
```python
from converters import kg_to_lbs

kg_to_lbs(200)

```
- Example
```python
# utils.py
def find_max(numbers):
   max = numbers[0]
   for number in numbers:
      if number > max:
         max = number
   return max
```
```python
# app.py
import utils
from utils import find_max

numbers = [10, 3, 6, 2]
# max = find_max(numbers)
print(max(numbers))

```

- Create a file called `useful_tools.py`
```python
import random

feet_in_mile = 5280
meters_in_kilometers = 1000
beatles = ["John Lennon"m "Paul McCartney", "George Harrison", "Ringo Star"]

def get_file_ext(filename):
   return filename[filename.index(".") + 1:]

def roll_dice(num):
   return random.randint(1, num)
```
- use the `useful_tools.py` file as module
```python
import useful_tools

print(useful_tools.roll_dice(10))
``` 







