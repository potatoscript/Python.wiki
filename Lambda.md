# **🪄 Lambda Functions in Python 🐍**



## **🔹 What Is a Lambda Function? 🤔**

A **lambda function** is a small, anonymous function defined with the `lambda` keyword. Unlike regular functions defined using `def`, lambda functions can have any number of parameters but only one expression. They are often used for short, throwaway functions that you don’t want to formally define.

---

## **1️⃣ Syntax of Lambda Functions 📝**

The syntax for creating a lambda function is as follows:

```python
lambda arguments: expression
```

### **Example:**

```python
add = lambda x, y: x + y
```

In this example, `add` is a lambda function that takes two arguments, `x` and `y`, and returns their sum.

---

## **2️⃣ Using Lambda Functions 📦**

You can use lambda functions wherever a function object is required. This is especially common in higher-order functions, which take other functions as arguments.

### **Example with `map()` 🔄**

The `map()` function applies a given function to all items in an iterable (like a list).

```python
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # Output: [1, 4, 9, 16, 25]
```

### **Example with `filter()` 🔍**

The `filter()` function creates a list of elements for which a function returns `True`.

```python
numbers = [1, 2, 3, 4, 5]
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(even_numbers)  # Output: [2, 4]
```

### **Example with `sorted()` 📏**

You can also use lambda functions to customize the sorting of lists.

```python
students = [("Alice", 25), ("Bob", 22), ("Charlie", 23)]
sorted_students = sorted(students, key=lambda student: student[1])
print(sorted_students)  # Output: [('Bob', 22), ('Charlie', 23), ('Alice', 25)]
```

---

## **3️⃣ Advantages of Lambda Functions 🌟**

- **Conciseness**: Lambda functions can be defined in a single line, making your code more compact.
- **Anonymity**: They are often used when you need a short function for a short period.
- **Functional Programming**: They can be passed as arguments to higher-order functions, enhancing functional programming techniques.

---

## **4️⃣ Limitations of Lambda Functions ⚠️**

- **Single Expression**: Lambda functions can only contain one expression. You cannot add statements or annotations.
- **Readability**: For complex functions, using `def` is often more readable and maintainable.

---

## **✅ Summary**

- Lambda functions are small anonymous functions defined with the `lambda` keyword.
- They can take multiple parameters but only have a single expression.
- Commonly used with `map()`, `filter()`, and `sorted()` to create more concise code.
- While useful, they have limitations in complexity and readability.

