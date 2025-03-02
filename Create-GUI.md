# **🖥️ GUI Programming in Python (Graphical User Interface) 🎨**  


## **🔹 Why Learn GUI Programming?**  
GUI applications are widely used in software development for:  
✅ **User-friendly applications** – No need for command-line interaction.  
✅ **Interactive tools** – Build applications like calculators, note-taking apps, or even games.  
✅ **Cross-platform applications** – Python GUI frameworks work on Windows, macOS, and Linux.  

---

## **1️⃣ Choosing a GUI Library 🏗️**  
Python has several GUI libraries, but the most popular ones are:  
- **Tkinter** – Built into Python, easy to learn (📌 Recommended for beginners).  
- **PyQt** – Advanced and feature-rich, requires installation.  
- **Kivy** – Best for multi-touch applications and mobile-friendly UIs.  

For this tutorial, we will use **Tkinter** because it's simple and comes pre-installed with Python.  

---

## **2️⃣ Creating Your First GUI App 🚀**  
Let’s start by creating a simple **Hello, World!** window using Tkinter.  

### **Step 1: Import Tkinter**  
First, import Tkinter in your Python script:  

```python
import tkinter as tk  # Import Tkinter
```

### **Step 2: Create a Window**  
Now, create a basic window:  

```python
import tkinter as tk

# Create the main window
root = tk.Tk()
root.title("My First GUI")  # Set the window title
root.geometry("300x200")  # Set window size (width x height)

# Run the GUI event loop
root.mainloop()
```

🔹 **Explanation:**  
✔ `tk.Tk()` creates the main window.  
✔ `title("My First GUI")` sets the window title.  
✔ `geometry("300x200")` sets the window size.  
✔ `mainloop()` keeps the window running.  

---

## **3️⃣ Adding Widgets (Buttons, Labels, and Text Fields) 🏗️**  

### **Adding a Label (Text Display)**  
```python
label = tk.Label(root, text="Hello, World!", font=("Arial", 16))
label.pack()  # Place the label in the window
```

🔹 `Label()` creates a text label.  
🔹 `pack()` arranges the widget in the window.  

---

### **Adding a Button (Clickable Action)**  
```python
def on_click():
    label.config(text="Button Clicked!")  # Change text when button is clicked

button = tk.Button(root, text="Click Me", command=on_click)
button.pack()
```

🔹 `Button()` creates a clickable button.  
🔹 `command=on_click` links the button to a function.  

---

### **Adding a Text Entry Field**  
```python
entry = tk.Entry(root)
entry.pack()
```
🔹 `Entry()` creates a text input field.  

---

## **4️⃣ Handling User Input 📩**  
Let’s take user input from a text field and display it when the button is clicked.  

```python
def display_text():
    user_text = entry.get()  # Get text from entry field
    label.config(text=user_text)  # Update label text

entry = tk.Entry(root)
entry.pack()

button = tk.Button(root, text="Submit", command=display_text)
button.pack()
```

---

## **5️⃣ Using Frames & Layouts 📏**  
Tkinter provides different layout managers:  
- **pack()** – Arranges widgets automatically.  
- **grid()** – Places widgets in a table-like structure.  
- **place()** – Positions widgets using x, y coordinates.  

Example using `grid()` for better alignment:  

```python
label1 = tk.Label(root, text="Name:")
label1.grid(row=0, column=0)  # Position (row 0, column 0)

entry1 = tk.Entry(root)
entry1.grid(row=0, column=1)  # Position (row 0, column 1)
```

---

## **6️⃣ Creating a Simple Calculator 🧮**  

Let’s create a basic calculator that performs addition:  

```python
def add_numbers():
    num1 = int(entry1.get())
    num2 = int(entry2.get())
    result_label.config(text=f"Result: {num1 + num2}")

root = tk.Tk()
root.title("Calculator")

# Number inputs
entry1 = tk.Entry(root)
entry1.pack()
entry2 = tk.Entry(root)
entry2.pack()

# Add button
button = tk.Button(root, text="Add", command=add_numbers)
button.pack()

# Result display
result_label = tk.Label(root, text="Result: ")
result_label.pack()

root.mainloop()
```

---

## **7️⃣ Advanced GUI Features 🎨**  
Here are more advanced Tkinter features you can explore:  
🔹 **Canvas** – Draw shapes and images.  
🔹 **Messagebox** – Display pop-up messages.  
🔹 **Menu** – Add menus like File, Edit, Help.  
🔹 **Scrollbar** – Scroll through text or lists.  

Example of a message box:  
```python
from tkinter import messagebox

def show_message():
    messagebox.showinfo("Hello", "This is a pop-up message!")

button = tk.Button(root, text="Show Message", command=show_message)
button.pack()
```

---

## **✅ Summary**  
🎯 **Tkinter** is the easiest way to create GUIs in Python.  
🎯 Widgets like **Labels, Buttons, and Entry fields** make applications interactive.  
🎯 Use **grid()** and **pack()** for layout management.  
🎯 Try building a **calculator, to-do list, or even a mini game!**  



---

```python
import csv
import Config
from Config import schemas, HeaderTable, Sheet_Max_Row, downloadFileDirectory
import tkinter as tk
from tkinter import ttk
import tkinter.messagebox as messagebox
import psycopg2
from psycopg2 import Error, connect

class CreateObjects(tk.Frame):
  def __init__(self, DT, master=None, *args, **kwargs):
     tk.Frame.__init__(self, master, *args, **kwargs)
     self.DT = DT
     self.filter_var = tk.StringVar()
     self.filter_var.trace("w", self.filter_items)

     # create a treeview widget
     # the show=headings will hide the ID column at he left-most side
     self.tree = ttk.Treeview(self, show="headings")  
     if self.DT[0]["TableName"] == "td_ldd":
       #defile the columns
       self.tree["columns"] = (
           self.DT[1]["DIE_X"],
           self.DT[1]["DIE_Y"],
           self.DT[1]["WID"],
           self.DT[1]["DATA"])
       #set the size
       self.tree.column(self.DT[1]["DIE_X"], minwidth=0, width=100 stretch=tk.NO, anchor="center")    
```









