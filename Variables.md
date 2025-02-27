# 🐍 **Variables & Data Types in Python** 🎯  

This section will cover:  
✅ What variables are 🤔  
✅ How to create variables 📝  
✅ Different types of data (numbers, text, lists, etc.) 🔢🔠  
✅ Best practices for using variables professionally 👩‍💻  

---

## **1️⃣ What is a Variable?** 🤔  

A **variable** is like a **box** 📦 where you can **store** data (numbers, words, lists, etc.). You can **give the box a name** and **change its contents** anytime!  

🔹 **Example**:  
```python
name = "Lucy"
age = 10
```  
In this example:  
- `name` is a **variable** storing `"Lucy"` (a string)  
- `age` is a **variable** storing `10` (a number)  

---

## **2️⃣ How to Create a Variable in Python** 📝  

Creating a variable in Python is **super easy**! Just follow this format:  
```python
variable_name = value
```  
🔹 **Example**:  
```python
fruit = "🍎 Apple"
price = 100
is_available = True
```  

📌 **Rules for Naming Variables**:  
✔️ **Must start with a letter or `_`** (e.g., `_myVar`, `age`).  
✔️ **Cannot start with a number** (❌ `1name`).  
✔️ **Only letters, numbers, and `_` are allowed** (❌ `name@123` is invalid).  
✔️ **Case-sensitive** (🚨 `Age` and `age` are different!).  

---

## **3️⃣ Data Types in Python** 📊  

Every variable in Python has a **data type**, which tells Python **what kind of value** is stored. Let's look at some important ones:  

| Data Type  | Example | Description |
|------------|--------|-------------|
| **String** (📜 `str`) | `"Hello"` | Text enclosed in `" "` or `' '` |
| **Integer** (🔢 `int`) | `10` | Whole numbers |
| **Float** (💧 `float`) | `3.14` | Decimal numbers |
| **Boolean** (✅ `bool`) | `True`, `False` | Yes/No, On/Off values |
| **List** (📋 `list`) | `["apple", "banana"]` | A collection of values |
| **Tuple** (🔗 `tuple`) | `("red", "blue")` | Like a list but cannot change |
| **Dictionary** (📖 `dict`) | `{"name": "Lucy", "age": 10}` | Stores data in key-value pairs |

---

## **4️⃣ Examples of Each Data Type** 📝  

### **🔹 Strings (Text) 📜**
```python
greeting = "Hello, world!"
print(greeting)
```
📌 **Output**:  
```
Hello, world!
```

---

### **🔹 Numbers (Integers & Floats) 🔢**  
```python
age = 25  # Integer
height = 5.9  # Float
print(age, height)
```
📌 **Output**:  
```
25 5.9
```

---

### **🔹 Boolean (True/False) ✅❌**  
```python
is_student = True
print(is_student)
```
📌 **Output**:  
```
True
```

---

### **🔹 List (Multiple Items) 📋**  
```python
fruits = ["🍎 Apple", "🍌 Banana", "🍓 Strawberry"]
print(fruits[0])  # Access first item
```
📌 **Output**:  
```
🍎 Apple
```

---

### **🔹 Tuple (Immutable List) 🔗**  
```python
colors = ("Red", "Blue", "Green")
print(colors[1])  # Access second item
```
📌 **Output**:  
```
Blue
```

---

### **🔹 Dictionary (Key-Value Pairs) 📖**  
```python
person = {"name": "Lucy", "age": 10}
print(person["name"])
```
📌 **Output**:  
```
Lucy
```

---

## **5️⃣ Checking the Type of a Variable** 🔍  
Use the `type()` function to check a variable’s data type:  
```python
x = 10
print(type(x))  # Output: <class 'int'>
```

---

## **6️⃣ Changing Variable Values (Reassigning)** 🔄  
Variables can change their values anytime!  
```python
x = 5
print(x)  # 5
x = "Hello"
print(x)  # Hello
```

---

## **✅ Summary**  

✔️ **Variables store values** like numbers, text, lists, etc.  
✔️ **Use meaningful names** (e.g., `age`, not `a`).  
✔️ **Python has different data types** (`int`, `float`, `str`, etc.).  
✔️ **Use `type()` to check a variable's type**.  
