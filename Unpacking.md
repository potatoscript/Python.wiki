# **📦 Unpacking in Python 🐍**


## **🔹 What Is Unpacking? 🤔**

Unpacking is a process in Python that allows you to extract values from collections (like lists, tuples, or dictionaries) and assign them to multiple variables in a single statement. This feature makes your code cleaner and more readable.

---

## **1️⃣ Unpacking Lists and Tuples 📜**

You can unpack the values of a list or a tuple into separate variables. The number of variables must match the number of elements in the collection.

### **Example:**

```python
# Unpacking a list
fruits = ["apple", "banana", "cherry"]
a, b, c = fruits

print(a)  # Output: apple
print(b)  # Output: banana
print(c)  # Output: cherry

# Unpacking a tuple
coordinates = (10, 20)
x, y = coordinates

print(x)  # Output: 10
print(y)  # Output: 20
```

---

## **2️⃣ Unpacking with the Asterisk (*) Operator 🌟**

You can use the asterisk `*` operator to unpack multiple values into a single variable. This is particularly useful when you're unsure about the number of items in a collection.

### **Example:**

```python
# Unpacking with *
numbers = [1, 2, 3, 4, 5]
a, *b, c = numbers

print(a)  # Output: 1
print(b)  # Output: [2, 3, 4]
print(c)  # Output: 5
```

---

## **3️⃣ Unpacking Nested Structures 🏠**

You can also unpack values from nested structures (lists or tuples within lists or tuples).

### **Example:**

```python
# Unpacking a nested list
nested_list = [[1, 2], [3, 4]]
(a, b), (c, d) = nested_list

print(a)  # Output: 1
print(b)  # Output: 2
print(c)  # Output: 3
print(d)  # Output: 4
```

---

## **4️⃣ Unpacking Dictionaries 🔍**

When unpacking dictionaries, you can use the `**` operator to unpack key-value pairs.

### **Example:**

```python
# Unpacking a dictionary
person = {
    "name": "Alice",
    "age": 25,
    "city": "New York"
}

# Unpacking key-value pairs
name, age, city = person.values()

print(name)  # Output: Alice
print(age)   # Output: 25
print(city)  # Output: New York
```

### **Using the `**` operator:**

You can also use the `**` operator to combine dictionaries.

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}

combined_dict = {**dict1, **dict2}
print(combined_dict)  # Output: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

---

## **5️⃣ Practical Example: Unpacking in a Function 🚀**

Unpacking can be particularly useful when working with functions. You can pass a collection as arguments using unpacking.

### **Example:**

```python
def greet(name, age):
    print(f"Hello, {name}! You are {age} years old.")

person_info = ["Alice", 25]

# Unpacking the list into function arguments
greet(*person_info)  # Output: Hello, Alice! You are 25 years old.
```

---

## **✅ Summary**

- Unpacking allows you to assign values from collections (lists, tuples, dictionaries) to multiple variables easily.
- Use the asterisk `*` operator to unpack multiple values and the double asterisk `**` operator for dictionaries.
- Unpacking enhances code readability and simplifies working with collections.



```python
coordinates = (1, 2, 3)
x = coordinates[0]
y = coordinates[1]
z = coordinates[2]

x, y, z = coordinates # the values were unpacked into x y z

```