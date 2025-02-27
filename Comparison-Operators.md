# **🔍 Comparison Operators in Python 🎯**  


## **🔹 What are Comparison Operators? 🤔**  

Comparison operators are used to **compare two values**. The result is always **True** or **False** (Boolean value).  

Python has **six** comparison operators:  

| **Operator** | **Symbol** | **Example** | **Description** |
|-------------|-----------|-------------|---------------|
| **Equal to** | `==` | `x == y` | ✅ True if `x` is **equal to** `y` |
| **Not equal to** | `!=` | `x != y` | ✅ True if `x` is **not equal to** `y` |
| **Greater than** | `>` | `x > y` | ✅ True if `x` is **greater than** `y` |
| **Less than** | `<` | `x < y` | ✅ True if `x` is **less than** `y` |
| **Greater than or equal to** | `>=` | `x >= y` | ✅ True if `x` is **greater than or equal to** `y` |
| **Less than or equal to** | `<=` | `x <= y` | ✅ True if `x` is **less than or equal to** `y` |

---

## **1️⃣ The `==` (Equal To) Operator ✅**  

This checks if two values are **exactly the same**.  

🔹 **Example: Checking Password 🔑**  
```python
password = "Python123"

if password == "Python123":
    print("Access Granted! ✅")
else:
    print("Access Denied! ❌")
```
💡 **Output:**  
```
Access Granted! ✅
```
✅ `"Python123" == "Python123"` → **True**  

❌ If `password = "python123"`, the result would be:  
```
Access Denied! ❌
```
🚀 **Python is case-sensitive!** `"Python123"` is **not** equal to `"python123"`.

---

## **2️⃣ The `!=` (Not Equal To) Operator ❌✅**  

This checks if two values are **different**.  

🔹 **Example: Checking Age Restriction 🎮**  
```python
age = 15

if age != 18:
    print("You cannot enter. ❌")
else:
    print("Welcome! ✅")
```
💡 **Output:**  
```
You cannot enter. ❌
```
✅ `15 != 18` → **True**  

❌ If `age = 18`, the result would be:  
```
Welcome! ✅
```

---

## **3️⃣ The `>` (Greater Than) Operator 🔼**  

This checks if the **left value** is **greater** than the right value.  

🔹 **Example: Checking High Score 🏆**  
```python
score = 90

if score > 80:
    print("You passed! 🎉")
```
💡 **Output:**  
```
You passed! 🎉
```
✅ `90 > 80` → **True**  

❌ If `score = 75`, nothing would print because `75 > 80` is **False**.

---

## **4️⃣ The `<` (Less Than) Operator 🔽**  

This checks if the **left value** is **less** than the right value.  

🔹 **Example: Checking Temperature 🌡️**  
```python
temperature = 15

if temperature < 20:
    print("It's cold outside! ❄️")
```
💡 **Output:**  
```
It's cold outside! ❄️
```
✅ `15 < 20` → **True**  

❌ If `temperature = 25`, nothing would print because `25 < 20` is **False**.

---

## **5️⃣ The `>=` (Greater Than or Equal To) Operator ✅🔼**  

This checks if the **left value** is **greater than or equal to** the right value.  

🔹 **Example: Checking Exam Pass 📚**  
```python
grade = 70

if grade >= 50:
    print("You passed the exam! 🎓")
else:
    print("You failed. 😢")
```
💡 **Output:**  
```
You passed the exam! 🎓
```
✅ `70 >= 50` → **True**  

❌ If `grade = 40`, the result would be:  
```
You failed. 😢
```

---

## **6️⃣ The `<=` (Less Than or Equal To) Operator ✅🔽**  

This checks if the **left value** is **less than or equal to** the right value.  

🔹 **Example: Checking Discount Eligibility 💰**  
```python
age = 12

if age <= 12:
    print("You get a child discount! 🎟️")
```
💡 **Output:**  
```
You get a child discount! 🎟️
```
✅ `12 <= 12` → **True**  

❌ If `age = 13`, nothing would print because `13 <= 12` is **False**.

---

## **7️⃣ Combining Comparison Operators with `and`, `or`, `not` 🧩**  

We can combine **comparison operators** with **logical operators** (`and`, `or`, `not`) for more complex conditions!  

🔹 **Example: Checking Age for a Ride 🎢**  
```python
age = 16
height = 150

if age >= 12 and height >= 140:
    print("You can ride the rollercoaster! 🎢")
else:
    print("Sorry, you can't ride. ❌")
```
💡 **Output:**  
```
You can ride the rollercoaster! 🎢
```
✅ `16 >= 12` → True  
✅ `150 >= 140` → True  
✅ `True and True` → **True** (So, the message is printed!)  

❌ If `age = 10`, the result would be:  
```
Sorry, you can't ride. ❌
```

---

## **8️⃣ Common Mistakes & Fixes ❌✅**  

❌ **Using `=` instead of `==`**  
```python
if x = 10:  # ❌ SyntaxError!
```
✅ **Fix:** Use `==` for comparison  
```python
if x == 10:  # ✅ Correct
```

❌ **Using `>=` instead of `>` when needed**  
```python
if score > 50:  # ❌ Misses 50 exactly!
```
✅ **Fix:** Use `>=` if 50 should be included  
```python
if score >= 50:  # ✅ Includes 50
```

❌ **Not using parentheses for clarity**  
```python
if x > 5 and y < 3 or z == 10:  # ❌ Confusing!
```
✅ **Fix:** Use parentheses to group conditions  
```python
if (x > 5 and y < 3) or (z == 10):  # ✅ Clearer
```

---

## **✅ Summary**  

✔️ `==` → Equal to  
✔️ `!=` → Not equal to  
✔️ `>` → Greater than  
✔️ `<` → Less than  
✔️ `>=` → Greater than or equal to  
✔️ `<=` → Less than or equal to  
✔️ **Use logical operators** (`and`, `or`, `not`) to combine comparisons  
✔️ **Use parentheses** for clarity in complex conditions  


```python
weight = int(input('Weight: '))
unit = input('(L)bs' or (K)g: ')
if unit.upper() == "L":
  converted = weight * 0.45
  print(f"You are {converted} kilos")
else:
  converted = weight / 0.45
  print(f"You are {converted} pounds")
```