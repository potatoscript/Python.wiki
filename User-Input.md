# **🎤 User Input in Python** 🔥  

This section will cover:  
✅ How to take input from the user 🎤  
✅ Working with numbers from input 🔢  
✅ Using input inside a program 🖥️  
✅ Handling errors when taking input 🚫  

---

## **1️⃣ Getting User Input 🎤**  

In Python, we use the **`input()`** function to get input from the user.  

🔹 **Example**:  
```python
name = input("Enter your name: ")
print("Hello, " + name + "! Welcome! 🎉")
```
📌 **Example Output**:  
```
Enter your name: Lucy
Hello, Lucy! Welcome! 🎉
```

💡 **Important!**  
The `input()` function always returns **a string**! Even if the user enters numbers, Python will treat them as **text**.

---

## **2️⃣ Taking Numbers as Input 🔢**  

Since `input()` returns a **string**, you must **convert** it to a number (`int` or `float`) before doing calculations.  

🔹 **Example** (without conversion → ❌ ERROR! 🚨):  
```python
age = input("Enter your age: ")
print(age + 5)  # ❌ ERROR! Can't add a number to a string!
```
📌 **Output**:  
```
TypeError: can only concatenate str (not "int") to str
```

🔹 **Correct way (convert to an integer) ✅**:  
```python
age = int(input("Enter your age: "))
print("In 5 years, you will be", age + 5, "years old! 🎂")
```
📌 **Example Output**:  
```
Enter your age: 20
In 5 years, you will be 25 years old! 🎂
```

🔹 **Convert to a floating-point number (`float`) if needed**:  
```python
price = float(input("Enter the price of the item: "))
print("The total price with tax is:", price * 1.10)
```
📌 **Example Output**:  
```
Enter the price of the item: 100.50
The total price with tax is: 110.55
```

---

## **3️⃣ Using User Input in a Program 🖥️**  

Let’s create a **simple calculator** using user input!  

🔹 **Example**:  
```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
sum = num1 + num2
print("The sum is:", sum)
```
📌 **Example Output**:  
```
Enter first number: 10
Enter second number: 5
The sum is: 15.0
```

---

## **4️⃣ Handling Input Errors 🚫**  

What if the user **enters text instead of numbers**? 😱  
We can **handle errors** using **try-except** to prevent the program from crashing.  

🔹 **Example**:  
```python
try:
    age = int(input("Enter your age: "))
    print("Next year, you will be", age + 1)
except ValueError:
    print("Oops! Please enter a valid number! 🚨")
```
📌 **Example Output** (when entering incorrect input):  
```
Enter your age: twenty
Oops! Please enter a valid number! 🚨
```

---

## **✅ Summary**  

✔️ **`input()`** is used to take user input.  
✔️ Input is always a **string**, so convert it to **`int`** or **`float`** if needed.  
✔️ Use `try-except` to **handle errors** and prevent crashes.  
✔️ You can use input to **make interactive programs** like calculators!  

