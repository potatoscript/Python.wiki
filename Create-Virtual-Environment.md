# **🔧 Python Virtual Environment 🐍**


## **🔹 What Is a Virtual Environment? 🤔**

A virtual environment is a self-contained directory that contains a Python installation for a particular version of Python, plus several additional packages. It allows you to create an isolated space where you can install packages without affecting other projects or the system-wide Python installation.

---

## **1️⃣ Why Use Virtual Environments? 💡**

- **Isolation**: Keeps dependencies required by different projects in separate places.
- **Avoid Conflicts**: Prevents version conflicts between packages required by different projects.
- **Reproducibility**: Makes it easier to reproduce environments across different machines.

---

## **2️⃣ Installing `venv` 📦**

Python 3 comes with a built-in module called `venv` for creating virtual environments. You don’t need to install anything extra. Just ensure you have Python 3 installed on your system.

### **Checking Python Installation**

To check if Python is installed, open your terminal (Command Prompt, PowerShell, or Terminal) and type:
```bash
python --version  # For Windows
# or
python3 --version  # For macOS/Linux
```

If you see a version number (e.g., Python 3.x.x), you're good to go! 🎉

---

## **3️⃣ Creating a Virtual Environment 🌱**

Now, let's create a virtual environment. Follow these steps:

### **Step 1: Open Your Terminal**

Open your terminal or command prompt.

### **Step 2: Navigate to Your Project Directory**

Use the `cd` command to navigate to the directory where you want to create your virtual environment.

```bash
cd path/to/your/project  # Replace with your project path
```

### **Step 3: Create the Virtual Environment**

Use the `venv` module to create a virtual environment. Replace `venv_name` with your desired name for the virtual environment.

```bash
python -m venv venv_name  # For Windows
# or
python3 -m venv venv_name  # For macOS/Linux
```

### **Example:**
```bash
python -m venv myenv  # This creates a virtual environment named 'myenv'
```

### **Step 4: Verify the Creation**

After running the command, you should see a new folder named `venv_name` in your project directory. This folder contains the virtual environment!

---

## **4️⃣ Activating the Virtual Environment 🔄**

Before using the virtual environment, you need to activate it.

### **On Windows:**
```bash
venv_name\Scripts\activate
```

### **On macOS/Linux:**
```bash
source venv_name/bin/activate
```

### **Example:**
```bash
# Windows
myenv\Scripts\activate

# macOS/Linux
source myenv/bin/activate
```

### **You Will Know It's Activated!**
Once activated, you’ll see the virtual environment’s name in parentheses at the beginning of the command line, like this:
```
(myenv) C:\path\to\your\project>
```

---

## **5️⃣ Installing Packages 📦**

With the virtual environment activated, you can now install packages using `pip`. These packages will be installed only in this virtual environment.

### **Example: Installing a Package**
```bash
pip install package_name  # Replace with the package you want to install
```

### **Example: Installing `requests`**
```bash
pip install requests  # Installs the requests package
```

### **List Installed Packages**
To see a list of all installed packages in your virtual environment, run:
```bash
pip list
```

---

## **6️⃣ Deactivating the Virtual Environment ❌**

When you're done working in the virtual environment, you can deactivate it by running:

```bash
deactivate
```

### **Example:**
```bash
(myenv) C:\path\to\your\project> deactivate
```

You will return to your normal command prompt without the virtual environment name.

---

## **7️⃣ Removing a Virtual Environment 🗑️**

If you no longer need a virtual environment, you can remove it by simply deleting the folder.

### **Example: Deleting the Environment**
```bash
rm -rf venv_name  # For macOS/Linux
# or
rmdir /s /q venv_name  # For Windows
```

---

## **✅ Summary**

- A virtual environment is an isolated space for your Python projects.
- Use the `venv` module to create and manage virtual environments.
- Activate the environment before installing packages with `pip`.
- Deactivate when you’re done, and delete the folder when you no longer need it.



- Create working dir `mkdir /c/excel-python`
- Create virtual environment - cd to the working dir and type `python -m venv virt` where `virt` is the name of your virtual environment
- To list the virtual environment type `ls`
- To turn it on type `source virt/Scripts/activate`
- To turn it off type `deactivate`
