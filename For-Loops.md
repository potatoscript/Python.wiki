# **🔄 Loops in Python - For Loop 🔄**  



## **🔹 What is a For Loop? 🤔**  

A **for loop** is used to **iterate** over a sequence (like a list, tuple, string, or range) and execute a block of code **for each item** in that sequence.  

📌 **Syntax of a For Loop:**  
```python
for variable in sequence:
    # Code that runs for each item in the sequence
```
👉 The **variable** takes the value of each item in the sequence, one at a time.  
👉 The **loop runs once for each item** in the sequence.  

---

## **1️⃣ Basic For Loop Example 🎯**  

Let's print **each letter** in the word `"Python"`.  

```python
for letter in "Python":
    print(letter)
```
💡 **Output:**  
```
P
y
t
h
o
n
```
✅ The loop **iterates** through each letter in `"Python"` and prints it.  

---

## **2️⃣ Using a For Loop with a List 📋**  

Let's print **each item** in a list of fruits.  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape", "🍍 Pineapple"]

for fruit in fruits:
    print(fruit)
```
💡 **Output:**  
```
🍎 Apple
🍌 Banana
🍇 Grape
🍍 Pineapple
```
✅ The loop runs **once for each fruit** in the list.  

---

## **3️⃣ Using For Loop with a Range of Numbers 🔢**  

🔹 **Example: Printing numbers from 1 to 5**  

```python
for num in range(1, 6):  # range(start, stop) -> stop is EXCLUDED
    print(num)
```
💡 **Output:**  
```
1
2
3
4
5
```
✅ The loop prints numbers **from 1 to 5** (6 is excluded).  

---

## **4️⃣ Using a For Loop with Step Value 🚀**  

🔹 **Example: Printing even numbers from 2 to 10**  

```python
for num in range(2, 11, 2):  # range(start, stop, step)
    print(num)
```
💡 **Output:**  
```
2
4
6
8
10
```
✅ The loop **increments** by `2` each time (skipping odd numbers).  

---

## **5️⃣ Using a For Loop with a Countdown ⏳**  

🔹 **Example: Counting down from 5 to 1**  

```python
for num in range(5, 0, -1):  # Step is -1 (counting backward)
    print(num)

print("Blast off! 🚀")
```
💡 **Output:**  
```
5
4
3
2
1
Blast off! 🚀
```
✅ The loop **counts down** from `5` to `1` and then prints `"Blast off!"`.  

---

## **6️⃣ Using a For Loop with a Dictionary 📖**  

🔹 **Example: Looping through a dictionary of students and their grades**  

```python
grades = {"Alice": 90, "Bob": 85, "Charlie": 92}

for student, grade in grades.items():
    print(f"{student}: {grade}")
```
💡 **Output:**  
```
Alice: 90
Bob: 85
Charlie: 92
```
✅ The loop **iterates through dictionary items** and prints each key-value pair.  

---

## **7️⃣ Nested For Loops (Loop inside a Loop) 🔁**  

🔹 **Example: Printing a multiplication table (2D Loop)**  

```python
for i in range(1, 4):  # Outer loop (rows)
    for j in range(1, 4):  # Inner loop (columns)
        print(f"{i} × {j} = {i * j}")
    print("------")
```
💡 **Output:**  
```
1 × 1 = 1
1 × 2 = 2
1 × 3 = 3
------
2 × 1 = 2
2 × 2 = 4
2 × 3 = 6
------
3 × 1 = 3
3 × 2 = 6
3 × 3 = 9
------
```
✅ The **outer loop** repeats for **each row**, and the **inner loop** prints the multiplication results.  

---

## **8️⃣ Using `break` to Exit a For Loop 🚪**  

🔹 **Example: Stopping the loop when we find "Banana"**  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape"]

for fruit in fruits:
    if fruit == "🍌 Banana":
        print("Found Banana! Stopping the loop.")
        break  # Exits the loop
    print(fruit)
```
💡 **Output:**  
```
🍎 Apple
Found Banana! Stopping the loop.
```
✅ The loop **stops immediately** when `"🍌 Banana"` is found.  

---

## **9️⃣ Using `continue` to Skip an Item ⏭️**  

🔹 **Example: Skipping `"Banana"` in the list**  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape"]

for fruit in fruits:
    if fruit == "🍌 Banana":
        continue  # Skips Banana
    print(fruit)
```
💡 **Output:**  
```
🍎 Apple
🍇 Grape
```
✅ The loop **skips** `"🍌 Banana"` but continues printing other fruits.  

---

## **🔟 Looping with `else` (Runs After the Loop) 🎯**  

🔹 **Example: Checking if we find `"Mango"` in the list**  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape"]

for fruit in fruits:
    if fruit == "🥭 Mango":
        print("Found Mango!")
        break
else:
    print("Mango not found!")
```
💡 **Output:**  
```
Mango not found!
```
✅ The `else` block **only runs** if the loop **completes fully** (without `break`).  

---

## **✅ Summary**  

✔️ A **for loop** repeats a block of code **for each item** in a sequence (list, string, range, etc.).  
✔️ **Use `range()`** to generate numbers for looping.  
✔️ **Use `break`** to **exit** a loop early.  
✔️ **Use `continue`** to **skip** an iteration but continue the loop.  
✔️ **Use `else`** to execute code **after the loop completes** without `break`.  
✔️ **Nested loops** allow looping inside another loop.  



---

- Iterate a string
```python
for item in "Python":
  print(item)
```
- Iterate array
```python
for item in [1,2,3]:
  print(item)
```
- use range()
```python
for item in range(10)
  print(item)
```
```python
for item in range(5, 10):
  print(item)
# output 5 6 7 8 9
```
- use step in range(start, end, step)
```python
for item in range(5, 10, 2)
  print(item)
# output 5 7 9
```
- Example
```python
prices = [10, 20, 30]
total = 0
for price in prices:
    total += price
print(f"Total: {total}")
```
- Translate example
```python
def translate(phrase):
    translation = ""
    for letter in phrase:
       if letter.lower() in "aeiou":
          if letter.isupper():
                translation = translation + 'G'
          else:
              translation = translation + 'g'
                
       else:
          translation = translation + letter
    return translation

print(translate(input("Enter a phrase: ")))
```








