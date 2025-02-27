# **🔄 Nested Loops in Python 🐍**  



## **🔹 What is a Nested Loop? 🤔**  

A **nested loop** is a loop inside another loop. The inner loop runs **completely** for each iteration of the outer loop. This is useful for tasks that require multiple levels of iteration, such as processing rows and columns in a grid or table.

### 📌 **Example Structure:**  
```python
for outer_item in outer_sequence:
    for inner_item in inner_sequence:
        # Code to execute
```

---

## **1️⃣ Using Nested For Loops 🔄**  

🔹 **Example: Multiplication Table (1 to 3)**  

```python
for i in range(1, 4):  # Outer loop for numbers 1 to 3
    for j in range(1, 4):  # Inner loop for numbers 1 to 3
        product = i * j
        print(f"{i} x {j} = {product}")  # Print the product
    print()  # Add a newline for better formatting
```
💡 **Output:**  
```
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3

2 x 1 = 2
2 x 2 = 4
2 x 3 = 6

3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```
✅ The outer loop goes through numbers `1` to `3`, and for each `i`, the inner loop calculates the product with `j`.  

---

## **2️⃣ Using Nested While Loops 🔄**  

🔹 **Example: Counting Down 🕒**  

```python
count = 3  # Outer loop counter

while count > 0:  # Outer loop condition
    print(f"Countdown: {count}")
    inner_count = 3  # Inner loop counter
    while inner_count > 0:  # Inner loop condition
        print(f"Inner Count: {inner_count}")
        inner_count -= 1  # Decrease inner count
    count -= 1  # Decrease outer count
    print()  # Add a newline for better formatting
```
💡 **Output:**  
```
Countdown: 3
Inner Count: 3
Inner Count: 2
Inner Count: 1

Countdown: 2
Inner Count: 3
Inner Count: 2
Inner Count: 1

Countdown: 1
Inner Count: 3
Inner Count: 2
Inner Count: 1
```
✅ The outer loop counts down from `3`, and for each count, the inner loop also counts down from `3`.  

---

## **3️⃣ Nested Loops with Lists 🔢**  

🔹 **Example: Printing a 2D List (Matrix)**  

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for row in matrix:  # Outer loop for each row
    for item in row:  # Inner loop for each item in the row
        print(item, end=' ')  # Print items in a row
    print()  # New line after each row
```
💡 **Output:**  
```
1 2 3 
4 5 6 
7 8 9 
```
✅ The outer loop iterates through each row of the matrix, and the inner loop prints each item in that row.  

---

## **4️⃣ Nested Loops for Patterns 🔺**  

🔹 **Example: Creating a Triangle Pattern**  

```python
rows = 5  # Number of rows in the triangle

for i in range(1, rows + 1):  # Outer loop for rows
    for j in range(i):  # Inner loop for spaces
        print("*", end=' ')  # Print stars in a row
    print()  # New line after each row
```
💡 **Output:**  
```
* 
* * 
* * * 
* * * * 
* * * * * 
```
✅ This creates a triangle pattern with `5` rows. The outer loop controls the number of rows, while the inner loop prints the stars in each row.  

---

## **✅ Summary**  

- **Nested loops** are loops within loops, allowing multiple levels of iteration.
- **Outer loop** runs once for each iteration of the **inner loop**.
- Useful for tasks involving multi-dimensional data structures like matrices.
- Remember that excessive nesting can lead to complex code, so keep it simple when possible!  



```python
numbers = [5, 2, 5, 2, 2]
for x_count in numbers:
  print('x' * x_count)
  #method 2
  output = ''
  for count in range(x_count):   #use range() to generate a sequence of number from 0 up to x_count
    output += 'x'
  print(output)

```