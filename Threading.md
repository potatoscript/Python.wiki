# **🚀 Multi-threading in Python 🧵**  

## **🔹 What is Multi-threading?**  
Multi-threading allows a program to run multiple tasks (threads) at the same time, improving efficiency and performance.  

Example scenarios where multi-threading is useful:  
✅ Running background tasks while keeping a GUI responsive.  
✅ Downloading multiple files simultaneously.  
✅ Performing computations without freezing the main application.  

Python provides the `threading` module for multi-threading.  

---

## **1️⃣ Creating a Simple Thread**  

### **🔹 Step 1: Import the Threading Module**
```python
import threading
import time  # To simulate a delay
```

### **🔹 Step 2: Define a Function to Run in a Thread**  
```python
def print_numbers():
    for i in range(5):
        print(f"Number: {i}")
        time.sleep(1)  # Simulate a delay
```

### **🔹 Step 3: Create and Start a Thread**  
```python
thread = threading.Thread(target=print_numbers)  # Create a thread
thread.start()  # Start the thread

print("Main thread continues...")
```

🔹 **Explanation:**  
✔ `threading.Thread(target=print_numbers)` creates a new thread to run the `print_numbers` function.  
✔ `.start()` begins execution of the thread while the main program continues.  

---

## **2️⃣ Running Multiple Threads 🏃‍♂️🏃‍♀️**  
We can start multiple threads to perform different tasks.  

```python
def task1():
    for i in range(3):
        print("Task 1 running...")
        time.sleep(1)

def task2():
    for i in range(3):
        print("Task 2 running...")
        time.sleep(1)

# Create threads
thread1 = threading.Thread(target=task1)
thread2 = threading.Thread(target=task2)

# Start threads
thread1.start()
thread2.start()

print("Both tasks are running in parallel!")
```

🔹 Both `task1()` and `task2()` run **at the same time** without blocking each other.  

---

## **3️⃣ Waiting for Threads to Finish (`join()`) ⏳**  
To make sure the main program waits for all threads to finish, use `.join()`.  

```python
thread1.start()
thread2.start()

thread1.join()  # Wait for thread1 to finish
thread2.join()  # Wait for thread2 to finish

print("All threads have finished execution.")
```

🔹 Without `.join()`, the main program might finish before the threads complete.  

---

## **4️⃣ Using Arguments in Threads 🎯**  
Threads can accept arguments using `args=()`  

```python
def greet(name):
    for _ in range(3):
        print(f"Hello, {name}!")
        time.sleep(1)

# Create thread with arguments
thread = threading.Thread(target=greet, args=("Lucy",))
thread.start()
```

🔹 The `args=("Lucy",)` passes `"Lucy"` to the `greet()` function.  

---

## **5️⃣ Daemon Threads 🕒 (Background Tasks)**  
A **daemon thread** runs in the background and stops when the main program exits.  

```python
def background_task():
    while True:
        print("Background task running...")
        time.sleep(2)

thread = threading.Thread(target=background_task, daemon=True)
thread.start()

time.sleep(5)  # Main thread runs for 5 seconds
print("Main program exiting...")
```

🔹 **Daemon threads automatically stop** when the main program exits.  

---

## **6️⃣ Thread Synchronization (Avoiding Conflicts) 🔐**  
If multiple threads access shared resources (e.g., files, databases), they can **interfere** with each other.  
Use a **Lock** to prevent conflicts.  

```python
lock = threading.Lock()

def safe_task():
    lock.acquire()  # Lock access
    for _ in range(3):
        print("Performing a safe operation...")
        time.sleep(1)
    lock.release()  # Release lock

# Create two threads
thread1 = threading.Thread(target=safe_task)
thread2 = threading.Thread(target=safe_task)

thread1.start()
thread2.start()
```

🔹 **Without a lock**, both threads might access shared data at the same time, causing issues.  

---

## **✅ Summary**  
✅ **Multi-threading** allows multiple tasks to run at the same time.  
✅ Use `threading.Thread(target=function)` to create a thread.  
✅ `.start()` runs the thread, and `.join()` waits for it to finish.  
✅ Use `daemon=True` for background tasks.  
✅ Use `threading.Lock()` to prevent conflicts in shared resources.  
