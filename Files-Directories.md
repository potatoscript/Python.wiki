# **📁 Files & Directories in Python 📁**


## **🔹 What Are Files and Directories? 🤔**

- **Files**: A file is a collection of data stored on your computer. It can contain text, images, audio, or any other type of data.
- **Directories**: A directory (or folder) is a container used to organize files. You can think of it as a way to keep your files neat and organized on your computer.

---

## **1️⃣ Working with Files 📄**

Python provides built-in functions to work with files. The most common operations are reading from files and writing to files.

### **Step 1: Opening a File**

To open a file, you use the `open()` function. The syntax is as follows:

```python
file_object = open("file_name.txt", "mode")
```

- **file_name.txt**: The name of the file you want to open. Make sure the file exists in the current directory, or provide the full path.
- **mode**: The mode in which you want to open the file:
  - `'r'`: Read mode (default). Opens a file for reading.
  - `'w'`: Write mode. Opens a file for writing (creates a new file or overwrites an existing one).
  - `'a'`: Append mode. Opens a file for adding new content at the end.
  - `'b'`: Binary mode. Used for reading or writing binary files.

### **Example: Opening a File in Read Mode**
```python
file = open("example.txt", "r")  # Open a file for reading
```

---

## **2️⃣ Reading from a File 📖**

Once you have opened a file in read mode, you can read its contents using the following methods:

### **Method 1: `read()`**
Reads the entire file content as a single string.
```python
content = file.read()  # Read the entire file
print(content)  # Print the file content
```

### **Method 2: `readline()`**
Reads one line at a time.
```python
line = file.readline()  # Read the first line
print(line)  # Print the first line
```

### **Method 3: `readlines()`**
Reads all the lines and returns them as a list.
```python
lines = file.readlines()  # Read all lines
for line in lines:
    print(line.strip())  # Print each line, removing extra whitespace
```

### **Step 3: Closing the File**
After you are done working with the file, make sure to close it to free up system resources.
```python
file.close()  # Close the file
```

### **Complete Example: Reading a File**
```python
# Open the file in read mode
file = open("example.txt", "r")

# Read and print the content
content = file.read()
print(content)

# Close the file
file.close()
```

---

## **3️⃣ Writing to a File ✍️**

You can write to a file using the `open()` function in write or append mode.

### **Step 1: Opening a File in Write Mode**
```python
file = open("output.txt", "w")  # Open a file for writing (overwrites existing file)
```

### **Step 2: Writing Content**
Use the `write()` method to write a string to the file.
```python
file.write("Hello, World!\n")  # Write a line to the file
file.write("This is a new line.\n")  # Write another line
```

### **Step 3: Closing the File**
Always close the file after writing.
```python
file.close()  # Close the file
```

### **Complete Example: Writing to a File**
```python
# Open the file in write mode
file = open("output.txt", "w")

# Write content to the file
file.write("Hello, World!\n")
file.write("This is a new line.\n")

# Close the file
file.close()
```

---

## **4️⃣ Appending to a File ➕**

If you want to add content to an existing file without overwriting it, use the append mode `'a'`.

### **Example: Appending to a File**
```python
# Open the file in append mode
file = open("output.txt", "a")  # Open the file for appending

# Append new content
file.write("This line will be added at the end.\n")

# Close the file
file.close()
```

---

## **5️⃣ Working with Directories 🗂️**

Python provides the `os` module to interact with the operating system, including creating and deleting directories.

### **Step 1: Import the `os` Module**
```python
import os  # Import the os module
```

### **Step 2: Creating a Directory**
Use the `os.mkdir()` function to create a new directory.
```python
os.mkdir("new_directory")  # Create a new directory named 'new_directory'
```

### **Step 3: Deleting a Directory**
Use the `os.rmdir()` function to delete an empty directory.
```python
os.rmdir("new_directory")  # Remove the 'new_directory'
```

### **Step 4: Checking If a Directory Exists**
You can check if a directory exists using `os.path.exists()`.
```python
if os.path.exists("new_directory"):
    print("The directory exists!")
else:
    print("The directory does not exist.")
```

### **Complete Example: Creating and Deleting a Directory**
```python
import os  # Import the os module

# Create a new directory
os.mkdir("new_directory")
print("Directory created!")

# Check if the directory exists
if os.path.exists("new_directory"):
    print("The directory exists!")

# Delete the directory
os.rmdir("new_directory")
print("Directory deleted!")
```

---

## **✅ Summary**

- **Files** are collections of data stored on your computer, while **directories** are containers for organizing files.
- You can open, read, write, and append to files using Python's built-in functions.
- Use the `os` module to create, delete, and manage directories.
- Always remember to close files after you're done working with them to free up system resources.



---

- use `Path()` for current directory
- use `exists()` to check the existing of the directory
- use `mkdir()` to create the directory
- use `rmdir()` to remove the directory
- use `glob()` to list the files and directory in the currently Path()
```python
from pathlib import Path

path = Path("emails")
print(path.exists()) #output true or false
#print(path.mkdir())
print(path.rmdir())
```
- `*.*` for all files
```python
from pathlib import Path

path = Path()
for file in path.glob('*.py'):
    print(file)
```
- `open("myFile.txt", "r")` mean you just want to read the file
- `open("myFile.txt", "w")` mean you can write and edit the file
- `open("myFile.txt", "a")` mean you append information to the end of the file
- `open("myFile.txt", "r+")` mean you can read and write to the file you got the total power over the file
- normally when you open a file you got to close the file as well.
```python
  employee_file = open("employee.txt", "r")
  print(employee_file.readable()) #this will return the boolean value to check whether the file is readable
  print(employee_file.readline()) #this will read the individual line in the file
  print(employee.file.readlines()) #this will read the file and taking the each line into an array
  print(employee.file.readlines()[1]) #this will print out the file line of the file
  
  for employee in employee_file.readlines():
    print(employee)

  employee_file.close()
```
- Writing and appending to the existing file
```python
  employee_file = open("employee.txt", "a")
  employee_file.write("\nnew employee - Human Resources") #use the \n to make a new line for the new input value
  print(employee_file.read())
  employee_file.close()
```
- by using the `w` you will overwrite the entire file
- you also can create a new file with the `w`
```python
  employee_file = open("employee.txt", "w")
  employee_file.write("\nnew employee - Human Resources") #use the \n to make a new line for the new input value
  print(employee_file.read())
  employee_file.close()
```









