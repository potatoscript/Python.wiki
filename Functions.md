# **📜 Functions in Python 🐍**



## **🔹 What Is a Function? 🤔**

A function is a block of reusable code that performs a specific task. Functions help organize your code, making it more readable and maintainable. You can call a function multiple times in your program, which saves time and reduces errors.

---

## **1️⃣ Defining a Function ✍️**

To create a function in Python, use the `def` keyword, followed by the function name and parentheses `()`. You can also specify parameters within the parentheses.

### **Basic Syntax:**

```python
def function_name(parameters):
    # Code block
    return value  # Optional
```

### **Example:**

```python
def greet():
    print("Hello, World!")
```

### **Calling the Function:**

To use the function, you simply call it by its name followed by parentheses:

```python
greet()  # Output: Hello, World!
```

---

## **2️⃣ Function Parameters 🛠️**

Parameters allow you to pass information into a function. You can define a function with one or more parameters.

### **Example:**

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")  # Output: Hello, Alice!
greet("Bob")    # Output: Hello, Bob!
```

---

## **3️⃣ Return Statement 🔄**

A function can return a value using the `return` statement. This value can then be used elsewhere in your program.

### **Example:**

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # Output: 8
```

---

## **4️⃣ Default Parameters 🌟**

You can assign default values to function parameters. If a value is not provided during the function call, the default value will be used.

### **Example:**

```python
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet()          # Output: Hello, Guest!
greet("Alice")  # Output: Hello, Alice!
```

---

## **5️⃣ Keyword Arguments 🏷️**

You can pass arguments to a function by explicitly naming the parameters. This makes your function calls clearer and allows you to skip parameters.

### **Example:**

```python
def describe_pet(pet_name, animal_type="dog"):
    print(f"I have a {animal_type} named {pet_name}.")

describe_pet(pet_name="Buddy")               # Output: I have a dog named Buddy.
describe_pet(pet_name="Whiskers", animal_type="cat")  # Output: I have a cat named Whiskers.
```

---

## **6️⃣ Variable-Length Arguments 📏**

Sometimes you may want to pass a variable number of arguments to a function. You can use the asterisk `*` to collect these arguments into a tuple.

### **Example:**

```python
def make_pizza(*toppings):
    print("Making a pizza with the following toppings:")
    for topping in toppings:
        print(f"- {topping}")

make_pizza("pepperoni", "mushrooms", "green peppers")
```

### **Output:**

```
Making a pizza with the following toppings:
- pepperoni
- mushrooms
- green peppers
```

---

## **7️⃣ Lambda Functions 💡**

A lambda function is a small anonymous function defined using the `lambda` keyword. It's often used for short, throwaway functions.

### **Example:**

```python
multiply = lambda x, y: x * y
result = multiply(4, 5)
print(result)  # Output: 20
```

---

## **✅ Summary**

- Functions are reusable blocks of code that perform specific tasks.
- Use `def` to define a function and call it by its name followed by parentheses.
- You can pass parameters to functions, use default parameters, and return values.
- Use `*` to handle variable-length arguments and `lambda` for short, anonymous functions.


```python
def square(number):
  print(number * number)
```
- reusable function
```python
def emoji_converter(message):
  words = message.split(" ")
  emojis = {
    ":)": "〇",
     ":(": "×"
  }
  output = ""
  for word in words:
     output += emojis.get(word, word) + " "
  return output



```








