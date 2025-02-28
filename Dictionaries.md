# **📚 Dictionaries in Python 🐍**



## **🔹 What Is a Dictionary? 🤔**

A dictionary in Python is an unordered collection of items that stores data in key-value pairs. Each key in a dictionary is unique, and it is used to access its corresponding value. This structure is useful for storing related information and allows for efficient data retrieval.

### **Key Characteristics of Dictionaries:**
- **Unordered:** The items in a dictionary do not have a defined order.
- **Mutable:** You can change, add, or remove items after creation.
- **Key-Value Pair:** Each item is stored as a pair, where the key is used to access the value.

---

## **1️⃣ Creating a Dictionary 📦**

You can create a dictionary by placing a comma-separated list of key-value pairs within curly braces `{}` or by using the `dict()` function.

### **Example:**

```python
# Creating a dictionary using curly braces
person = {
    "name": "Alice",
    "age": 25,
    "city": "New York"
}
print(person)  # Output: {'name': 'Alice', 'age': 25, 'city': 'New York'}

# Creating a dictionary using the dict() function
car = dict(brand="Toyota", model="Corolla", year=2020)
print(car)  # Output: {'brand': 'Toyota', 'model': 'Corolla', 'year': 2020}
```

---

## **2️⃣ Accessing Dictionary Values 🔍**

You can access the values in a dictionary using their corresponding keys inside square brackets `[]` or by using the `get()` method.

### **Example:**

```python
# Accessing values using keys
print(person["name"])  # Output: Alice
print(person["age"])   # Output: 25

# Using the get() method
print(person.get("city"))  # Output: New York
```

---

## **3️⃣ Adding and Updating Items ➕🔄**

You can add new key-value pairs to a dictionary or update existing ones by assigning a value to a key.

### **Example:**

```python
# Adding a new key-value pair
person["email"] = "alice@example.com"
print(person)  # Output: {'name': 'Alice', 'age': 25, 'city': 'New York', 'email': 'alice@example.com'}

# Updating an existing value
person["age"] = 26
print(person)  # Output: {'name': 'Alice', 'age': 26, 'city': 'New York', 'email': 'alice@example.com'}
```

---

## **4️⃣ Removing Items ➖**

You can remove items from a dictionary using the `del` statement or the `pop()` method.

### **Example:**

```python
# Removing an item using del
del person["city"]
print(person)  # Output: {'name': 'Alice', 'age': 26, 'email': 'alice@example.com'}

# Removing an item using pop() - also returns the value removed
removed_email = person.pop("email")
print(removed_email)  # Output: alice@example.com
print(person)  # Output: {'name': 'Alice', 'age': 26}
```

---

## **5️⃣ Looping Through a Dictionary 🔄**

You can loop through a dictionary to access its keys, values, or key-value pairs.

### **Example:**

```python
# Looping through keys
for key in person:
    print(key)  # Output: name, age

# Looping through values
for value in person.values():
    print(value)  # Output: Alice, 26

# Looping through key-value pairs
for key, value in person.items():
    print(f"{key}: {value}")  # Output: name: Alice, age: 26
```

---

## **6️⃣ Dictionary Methods ⚙️**

Dictionaries have several built-in methods that allow for easy manipulation:

### **a. `clear()`**

Removes all items from the dictionary.

```python
person.clear()
print(person)  # Output: {}
```

### **b. `copy()`**

Returns a shallow copy of the dictionary.

```python
car_copy = car.copy()
print(car_copy)  # Output: {'brand': 'Toyota', 'model': 'Corolla', 'year': 2020}
```

### **c. `keys()`**

Returns a view object that displays a list of all the keys in the dictionary.

```python
print(car.keys())  # Output: dict_keys(['brand', 'model', 'year'])
```

### **d. `values()`**

Returns a view object that displays a list of all the values in the dictionary.

```python
print(car.values())  # Output: dict_values(['Toyota', 'Corolla', 2020])
```

### **e. `items()`**

Returns a view object that displays a list of key-value tuple pairs in the dictionary.

```python
print(car.items())  # Output: dict_items([('brand', 'Toyota'), ('model', 'Corolla'), ('year', 2020)])
```

---

## **7️⃣ Nesting Dictionaries 🏠**

You can nest dictionaries inside other dictionaries to create more complex data structures.

### **Example:**

```python
students = {
    "Alice": {
        "age": 25,
        "courses": ["Math", "Science"]
    },
    "Bob": {
        "age": 22,
        "courses": ["History", "Art"]
    }
}

print(students["Alice"]["courses"])  # Output: ['Math', 'Science']
```

---

## **✅ Summary**

- Dictionaries store data in key-value pairs and are mutable.
- You can create, access, add, update, and remove items in dictionaries.
- Looping through dictionaries allows you to access keys, values, or key-value pairs.
- Dictionaries come with built-in methods like `clear()`, `copy()`, `keys()`, `values()`, and `items()`.

```python
customer = {
   "name": "Bruce"
   "age": 30,
   "is_human": True
}
# we can access the value with the key in []
print(customer["name"]) # output Bruce

# we also can use `get` to access the value
print(customer.get("name"))
# we can supply the default value for the get()
print(customer.get("birthdate", "Jan 1 2022"))

# We can update the value 
customer["name"] = "Jakson"

#we also can add new value
customer["birthdate"] = "Nov 11 1999"
 ```
```python
phone = input("Phone: ")
digits_mapping = {
  "1": "One",
  "2": "Two",
  "2": "Two",
  "3": "Three",
  "4": "Four",
  "5": "Five",
  "6": "Six",
  "7": "Seven"
}
output = ""
for ch in phone:
  output += digits_mapping.get(ch, "!") + " "
print(output)
```
# we use split to separate the word
```python
message = input(">")
words = message.split(' ')
emojis = {
  ":)": "happy",
  ":(": "sad"
}
output = ""
for word in words:
  output += emojis.get(word, word) + " "

```


