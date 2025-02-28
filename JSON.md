# **🌐 Handling JSON in Python 🌐**


## **🔹 What Is JSON? 🤔**

JSON is a format for storing and exchanging data. It uses a simple text format to represent data objects consisting of attribute-value pairs. Here’s a basic example of JSON data:

```json
{
    "name": "Alice",
    "age": 30,
    "city": "New York",
    "is_student": false
}
```

In this example:
- **`name`** is a string,
- **`age`** is a number,
- **`city`** is a string,
- **`is_student`** is a boolean.

---

## **1️⃣ Working with JSON Data 📖**

To handle JSON data in Python, we use the built-in `json` module. This module provides functions to convert JSON data into Python objects and vice versa.

### **Step 1: Import the `json` Module**
```python
import json  # Import the json module
```

### **Step 2: Parsing JSON Data (Reading) 📥**

If you have JSON data in a string format, you can convert it into a Python dictionary using the `json.loads()` function.

#### **Example: Parsing JSON Data from a String**
```python
import json  # Import the json module

# JSON data as a string
json_data = '{"name": "Alice", "age": 30, "city": "New York"}'

# Parse JSON data into a Python dictionary
data = json.loads(json_data)

# Print the data
print(data)  # Output: {'name': 'Alice', 'age': 30, 'city': 'New York'}
```

### **Step 3: Reading JSON Data from a File 📄**

You can also read JSON data from a file using the `json.load()` function.

#### **Example: Reading JSON Data from a File**
1. **Create a JSON file (data.json)**:
   ```json
   {
       "employees": [
           {"name": "Alice", "age": 30, "city": "New York"},
           {"name": "Bob", "age": 25, "city": "Los Angeles"}
       ]
   }
   ```

2. **Read the JSON data from the file**:
   ```python
   import json  # Import the json module

   # Open the JSON file for reading
   with open("data.json", "r") as file:
       data = json.load(file)  # Read JSON data into a Python dictionary

   # Print the data
   print(data)  # Output: {'employees': [{'name': 'Alice', 'age': 30, 'city': 'New York'}, {'name': 'Bob', 'age': 25, 'city': 'Los Angeles'}]}
   ```

---

## **2️⃣ Writing JSON Data to a File ✍️**

To write Python data (like dictionaries or lists) to a JSON file, you can use the `json.dump()` function.

### **Example: Writing JSON Data to a File**
1. **Prepare the data**:
   ```python
   import json  # Import the json module

   # Data to be written to the JSON file
   data = {
       "employees": [
           {"name": "Alice", "age": 30, "city": "New York"},
           {"name": "Bob", "age": 25, "city": "Los Angeles"}
       ]
   }
   ```

2. **Write the JSON data to a file**:
   ```python
   # Open the JSON file for writing
   with open("output.json", "w") as file:
       json.dump(data, file)  # Write the data to the file
   ```

---

## **3️⃣ Converting Python Objects to JSON 🎉**

You can convert Python objects (like dictionaries and lists) to JSON strings using the `json.dumps()` function.

### **Example: Converting Python Objects to JSON String**
```python
import json  # Import the json module

# Data to be converted to JSON
data = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}

# Convert Python dictionary to JSON string
json_string = json.dumps(data)

# Print the JSON string
print(json_string)  # Output: {"name": "Alice", "age": 30, "city": "New York"}
```

---

## **4️⃣ JSON Formatting Options 🛠️**

When converting Python objects to JSON, you can specify formatting options to make the output more readable.

### **Example: Pretty Printing JSON**
```python
import json  # Import the json module

# Data to be converted to JSON
data = {
    "name": "Alice",
    "age": 30,
    "city": "New York",
    "is_student": False
}

# Convert Python dictionary to a pretty-printed JSON string
json_string = json.dumps(data, indent=4)  # Indent for better readability

# Print the formatted JSON string
print(json_string)
```

### **Output:**
```json
{
    "name": "Alice",
    "age": 30,
    "city": "New York",
    "is_student": false
}
```

---

## **✅ Summary**

- **JSON (JavaScript Object Notation)** is a lightweight format for storing and exchanging data.
- Use the `json` module in Python to work with JSON data.
- You can parse JSON strings into Python dictionaries using `json.loads()` and read JSON files using `json.load()`.
- Write Python data to JSON files using `json.dump()` and convert Python objects to JSON strings using `json.dumps()`.
- Formatting options, such as indentation, can be applied for better readability.
