# **🔍 Regular Expressions in Python 🔍**


## **🔹 What Are Regular Expressions? 🤔**

Regular expressions are sequences of characters that form a search pattern. They are used to find specific patterns in text, such as validating email addresses, searching for phone numbers, or extracting data from strings. In Python, the `re` module provides tools to work with regular expressions.

---

## **1️⃣ Importing the `re` Module 📦**

Before using regular expressions, you need to import the `re` module.

### **Example: Importing the Module**
```python
import re  # Import the re module
```

---

## **2️⃣ Basic Patterns 📝**

Here are some basic patterns you can use with regular expressions:

- **`.`** - Matches any single character except a newline.
- **`^`** - Matches the start of a string.
- **`$`** - Matches the end of a string.
- **`*`** - Matches 0 or more occurrences of the preceding character.
- **`+`** - Matches 1 or more occurrences of the preceding character.
- **`?`** - Matches 0 or 1 occurrence of the preceding character.
- **`[]`** - Matches any single character within the brackets.
- **`|`** - Acts as an OR operator.

---

## **3️⃣ Searching for Patterns 🔍**

You can use the `search()` function to search for a pattern in a string. It returns a match object if a match is found, or `None` if no match is found.

### **Example: Searching for a Pattern**
```python
import re  # Import the re module

# String to search
text = "Hello, welcome to Python programming!"

# Search for the word "Python"
match = re.search(r'Python', text)

# Check if a match was found
if match:
    print("Match found:", match.group())  # Output: Match found: Python
else:
    print("No match found.")
```

---

## **4️⃣ Matching Patterns with `match()` 🧩**

The `match()` function checks for a match only at the beginning of the string.

### **Example: Using `match()`**
```python
import re  # Import the re module

# String to match
text = "Python is fun!"

# Match the word "Python" at the start
match = re.match(r'Python', text)

# Check if a match was found
if match:
    print("Match found:", match.group())  # Output: Match found: Python
else:
    print("No match found.")
```

---

## **5️⃣ Finding All Matches 🔄**

You can use the `findall()` function to find all occurrences of a pattern in a string. It returns a list of matches.

### **Example: Finding All Matches**
```python
import re  # Import the re module

# String to search
text = "I love apples, bananas, and cherries!"

# Find all fruit names
fruits = re.findall(r'apple|banana|cherry', text)

# Print all matches
print("Fruits found:", fruits)  # Output: Fruits found: ['apple', 'banana', 'cherry']
```

---

## **6️⃣ Replacing Patterns with `sub()` 🔄**

You can use the `sub()` function to replace occurrences of a pattern with a specified string.

### **Example: Replacing Text**
```python
import re  # Import the re module

# String to modify
text = "I like cats and dogs."

# Replace "cats" with "pets"
new_text = re.sub(r'cats', 'pets', text)

# Print the modified string
print("Modified Text:", new_text)  # Output: Modified Text: I like pets and dogs.
```

---

## **7️⃣ Special Characters and Escaping 🔒**

Some characters have special meanings in regular expressions (like `.`, `*`, `?`, etc.). To use these characters literally, you need to escape them with a backslash (`\`).

### **Example: Escaping Special Characters**
```python
import re  # Import the re module

# String to search
text = "The price is $100."

# Search for the dollar sign
match = re.search(r'\$', text)

# Check if a match was found
if match:
    print("Match found:", match.group())  # Output: Match found: $
else:
    print("No match found.")
```

---

## **8️⃣ Character Classes and Ranges 📚**

Character classes allow you to define a set of characters to match. You can also specify ranges.

### **Example: Character Classes and Ranges**
```python
import re  # Import the re module

# String to search
text = "The code is 12345."

# Find digits
digits = re.findall(r'[0-9]', text)

# Print all digits found
print("Digits found:", digits)  # Output: Digits found: ['1', '2', '3', '4', '5']
```

### **Example: Using Ranges**
```python
import re  # Import the re module

# String to search
text = "A1, B2, C3!"

# Find letters followed by digits
matches = re.findall(r'[A-C][0-9]', text)

# Print matches
print("Matches found:", matches)  # Output: Matches found: ['A1', 'B2', 'C3']
```

---

## **9️⃣ Quantifiers ⚖️**

Quantifiers allow you to specify how many times a character or group of characters should appear.

### **Example: Using Quantifiers**
```python
import re  # Import the re module

# String to search
text = "The number is 100, 2000, and 30000."

# Find numbers with 1 or more digits
numbers = re.findall(r'\d+', text)

# Print all numbers found
print("Numbers found:", numbers)  # Output: Numbers found: ['100', '2000', '30000']
```

---

## **✅ Summary**

- Regular expressions are used for pattern matching in strings.
- The `re` module provides functions like `search()`, `match()`, `findall()`, and `sub()`.
- You can create complex patterns using special characters, character classes, and quantifiers.
- Use backslashes to escape special characters when necessary.
