# **📜 String Manipulation in Python** 🎯  


This section will cover:  
✅ What is a string? 🤔  
✅ Combining (concatenation) & repeating strings 🔄  
✅ Accessing characters & slicing strings ✂️  
✅ Changing case (uppercase/lowercase) 🔠  
✅ Finding & replacing text 🔍  
✅ Splitting & joining strings 🧩  
✅ Formatting strings like a pro 🎩  

---

## **1️⃣ What is a String?** 🤔  

A **string** is a collection of characters (letters, numbers, symbols) enclosed in **quotes**.  

🔹 **Examples of strings**:  
```python
text1 = "Hello, World!"  # Double quotes
text2 = 'Python is fun!'  # Single quotes
text3 = """Triple quotes allow
multiple lines!"""  # Triple quotes
```  

📌 **Strings can be enclosed in:**  
✔️ **Single quotes** `'Hello'`  
✔️ **Double quotes** `"Hello"`  
✔️ **Triple quotes** `"""Hello"""` (for multiple lines)  

---

## **2️⃣ String Concatenation (Joining Strings) 🔄**  

Concatenation means **joining two or more strings** together using `+`.  

🔹 **Example**:  
```python
first_name = "Lucy"
last_name = "Angel"
full_name = first_name + " " + last_name
print(full_name)
```
📌 **Output**:  
```
Lucy Angel
```

💡 **Important!** You cannot concatenate strings with numbers directly!  
❌ `print("Age: " + 25)` → This gives an error!  
✔️ **Fix:** Convert the number to a string using `str()`.  
```python
age = 25
print("Age: " + str(age))
```
📌 **Output**:  
```
Age: 25
```

---

## **3️⃣ Repeating Strings** 🔁  
You can repeat a string using `*`.  

🔹 **Example**:  
```python
text = "🍒 " * 5
print(text)
```
📌 **Output**:  
```
🍒 🍒 🍒 🍒 🍒 
```

---

## **4️⃣ Accessing Characters in a String 🔍**  

Strings are like a **list of characters**, and each character has a **position (index)** starting from `0`.  

🔹 **Example**:  
```python
word = "Python"
print(word[0])  # First letter (P)
print(word[2])  # Third letter (t)
print(word[-1])  # Last letter (n)
```
📌 **Output**:  
```
P
t
n
```

---

## **5️⃣ Slicing Strings ✂️**  

You can extract a part of a string using **slicing** (`[start:end]`).  

🔹 **Example**:  
```python
text = "Strawberry"
print(text[0:5])  # First 5 letters
print(text[:5])  # Same as above
print(text[5:])  # From 5th letter to end
print(text[-3:])  # Last 3 letters
```
📌 **Output**:  
```
Straw
Straw
berry
rry
```

---

## **6️⃣ Changing Case 🔠**  

Python provides easy methods to **convert text case**.  

🔹 **Example**:  
```python
message = "Hello, World!"
print(message.upper())  # UPPERCASE
print(message.lower())  # lowercase
print(message.title())  # Title Case (First Letter Capitalized)
print(message.capitalize())  # Only first letter capitalized
```
📌 **Output**:  
```
HELLO, WORLD!
hello, world!
Hello, World!
Hello, world!
```

---

## **7️⃣ Finding & Replacing Text 🔍**  

🔹 **Find a word in a string**:  
```python
sentence = "I love coding in Python!"
print(sentence.find("Python"))  # Finds "Python" (index 18)
print(sentence.find("Java"))  # Returns -1 (not found)
```
📌 **Output**:  
```
18
-1
```

🔹 **Replace words in a string**:  
```python
text = "I love Python!"
new_text = text.replace("Python", "JavaScript")
print(new_text)
```
📌 **Output**:  
```
I love JavaScript!
```

---

## **8️⃣ Splitting & Joining Strings 🧩**  

### **🔹 Splitting a string into a list**  
Use `.split()` to break a string into a **list of words**.  
```python
sentence = "Apples, Bananas, Cherries"
fruits = sentence.split(", ")  # Split by ", "
print(fruits)
```
📌 **Output**:  
```
['Apples', 'Bananas', 'Cherries']
```

### **🔹 Joining a list into a string**  
Use `.join()` to combine a list into a **single string**.  
```python
words = ["Hello", "Python", "World"]
joined_text = " ".join(words)  # Join with space
print(joined_text)
```
📌 **Output**:  
```
Hello Python World
```

---

## **9️⃣ Formatting Strings 🎩**  

### **🔹 Old method (`%` formatting)**  
```python
name = "Lucy"
age = 10
print("My name is %s and I am %d years old." % (name, age))
```
📌 **Output**:  
```
My name is Lucy and I am 10 years old.
```

### **🔹 Using `.format()` (Better method)**  
```python
print("My name is {} and I am {} years old.".format(name, age))
```
📌 **Output**:  
```
My name is Lucy and I am 10 years old.
```

### **🔹 f-strings (Best method in Python 3.6+)**  
```python
print(f"My name is {name} and I am {age} years old.")
```
📌 **Output**:  
```
My name is Lucy and I am 10 years old.
```

---

## **✅ Summary**  

✔️ **Strings** are text enclosed in quotes (`"Hello"`, `'Python'`).  
✔️ **Concatenation (`+`)** joins strings.  
✔️ **Repetition (`*`)** repeats strings.  
✔️ **Access characters using indexes** (e.g., `text[0]`).  
✔️ **Slicing extracts parts of a string** (`text[0:5]`).  
✔️ **Methods to change case**: `.upper()`, `.lower()`, `.title()`.  
✔️ **Find and replace text**: `.find()`, `.replace()`.  
✔️ **Split & join strings**: `.split()`, `.join()`.  
✔️ **String formatting**: `f"{name} is {age}"` is best!  

---

- Formatted string
```python
str = input('What is your name? ')
print(f'My name is {str}')
```
- textbox string - output multiple line string
```python
str = '''
Hi I am Bruce
Nice to meet you
See you later
'''
```

- to get the character of the string
```python
str = 'Bruce'
str[0] #output B
str[-1] #output c
str[1:-1] #output ruc
```
- str.upper()
- str.lower()
- str.title()
- str.find() - find the index of the str
- str.replace()
- 'xxx' in str - this will return true or false
