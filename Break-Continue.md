# **⏹️ Break & Continue in Python 🚀**  



## **🔹 What is `break`? 🤔**  

The `break` statement is used to **exit a loop immediately** when a specific condition is met. Once `break` is executed, the loop **stops** running, and the program continues with the next code outside the loop.  

📌 **Syntax:**  
```python
for item in sequence:
    if condition:
        break  # Exits the loop
```

---

## **1️⃣ Using `break` in a For Loop 🛑**  

🔹 **Example: Stop printing when "Banana" is found**  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape", "🍍 Pineapple"]

for fruit in fruits:
    if fruit == "🍌 Banana":
        print("Banana found! Stopping the loop.")
        break  # Loop stops here
    print(fruit)
```
💡 **Output:**  
```
🍎 Apple
Banana found! Stopping the loop.
```
✅ The loop **stops immediately** when `"Banana"` is found.  

---

## **2️⃣ Using `break` in a While Loop ⏹️**  

🔹 **Example: Stop loop when the number reaches 5**  

```python
num = 1

while num <= 10:
    print(num)
    if num == 5:
        print("Stopping at 5!")
        break  # Loop exits when num is 5
    num += 1
```
💡 **Output:**  
```
1
2
3
4
5
Stopping at 5!
```
✅ The loop stops when `num` is `5`.  

---

## **3️⃣ Using `break` in a Number Guessing Game 🎮**  

🔹 **Example: Exit loop when the correct number is guessed**  

```python
correct_number = 7

for attempt in range(1, 6):  # Allow 5 attempts
    guess = int(input("Guess the number (1-10): "))
    
    if guess == correct_number:
        print("🎉 Correct! You guessed it.")
        break  # Exit loop if correct
    else:
        print("❌ Try again!")

print("Game over.")
```
💡 **Output (Example Run):**  
```
Guess the number (1-10): 3
❌ Try again!
Guess the number (1-10): 7
🎉 Correct! You guessed it.
Game over.
```
✅ The loop **stops immediately** when the correct number is guessed.  

---

## **🔹 What is `continue`? 🔄**  

The `continue` statement **skips** the current iteration and moves to the **next iteration** of the loop. The loop **does NOT stop**; it just skips the current step and moves on.  

📌 **Syntax:**  
```python
for item in sequence:
    if condition:
        continue  # Skip this iteration
```

---

## **4️⃣ Using `continue` in a For Loop ⏭️**  

🔹 **Example: Skip `"Banana"` but continue printing other fruits**  

```python
fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape", "🍍 Pineapple"]

for fruit in fruits:
    if fruit == "🍌 Banana":
        print("Skipping Banana! ⏭️")
        continue  # Skip this iteration
    print(fruit)
```
💡 **Output:**  
```
🍎 Apple
Skipping Banana! ⏭️
🍇 Grape
🍍 Pineapple
```
✅ `"Banana"` is **skipped**, but the loop **continues** for other fruits.  

---

## **5️⃣ Using `continue` in a While Loop ⏭️**  

🔹 **Example: Skip printing the number 5**  

```python
num = 0

while num < 10:
    num += 1
    if num == 5:
        print("Skipping 5! ⏭️")
        continue  # Skip 5
    print(num)
```
💡 **Output:**  
```
1
2
3
4
Skipping 5! ⏭️
6
7
8
9
10
```
✅ The number **5 is skipped**, but the loop **continues**.  

---

## **6️⃣ Using `continue` in an Odd/Even Checker 🔢**  

🔹 **Example: Print only even numbers between 1 and 10**  

```python
for num in range(1, 11):  
    if num % 2 != 0:  # If the number is odd
        continue  # Skip odd numbers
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
✅ **Only even numbers** are printed because odd numbers are skipped.  

---

## **7️⃣ Using Both `break` & `continue` Together 🔄⏹️**  

🔹 **Example: Skip 5, but stop at 8**  

```python
for num in range(1, 11):
    if num == 5:
        print("Skipping 5! ⏭️")
        continue  # Skip 5

    if num == 8:
        print("Stopping at 8! ⏹️")
        break  # Stop at 8

    print(num)
```
💡 **Output:**  
```
1
2
3
4
Skipping 5! ⏭️
6
7
Stopping at 8! ⏹️
```
✅ **`5` is skipped**, and the loop **stops completely at `8`**.  

---

## **✅ Summary**  

| Keyword | Action |
|---------|--------|
| `break` | **Stops** the loop immediately |
| `continue` | **Skips** the current iteration and moves to the next |

✔️ `break` **exits** a loop early when a condition is met.  
✔️ `continue` **skips** the current iteration and moves to the next.  
✔️ Use `break` for **stopping** loops based on conditions.  
✔️ Use `continue` for **skipping** unwanted values but continuing the loop.  
