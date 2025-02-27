# **📋 Lists in Python 🐍**  


## **🔹 What is a List? 🤔**  

A **list** is a data structure that allows you to store multiple items in a single variable. Lists can hold items of different data types, such as numbers, strings, and even other lists!  

### **Key Features of Lists:**
- **Ordered:** The items in a list have a defined order, and that order will not change unless you change it.
- **Mutable:** You can change, add, or remove items from a list.
- **Dynamic Size:** Lists can grow or shrink in size as needed.  

### **Creating a List**  

You can create a list by placing items inside square brackets `[]`, separated by commas.  

```python
# Example of creating a list
fruits = ["apple", "banana", "cherry"]
```

---

## **1️⃣ Accessing List Items 🔍**  

You can access items in a list using their index (position), starting from `0`.  

### **Example:**  

```python
fruits = ["apple", "banana", "cherry"]
print(fruits[0])  # Output: apple
print(fruits[1])  # Output: banana
print(fruits[2])  # Output: cherry
```
💡 **Negative Indexing:** You can also use negative indices to access items from the end of the list.  

```python
print(fruits[-1])  # Output: cherry (last item)
print(fruits[-2])  # Output: banana
```

---

## **2️⃣ Modifying Lists ✏️**  

You can change items in a list by accessing them through their index and assigning a new value.  

### **Example:**  

```python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "blueberry"  # Change 'banana' to 'blueberry'
print(fruits)  # Output: ['apple', 'blueberry', 'cherry']
```

### **Adding Items**  

You can add items to the end of a list using the `append()` method or insert items at a specific position using the `insert()` method.  

```python
fruits.append("orange")  # Adds 'orange' to the end
print(fruits)  # Output: ['apple', 'blueberry', 'cherry', 'orange']

fruits.insert(1, "kiwi")  # Inserts 'kiwi' at index 1
print(fruits)  # Output: ['apple', 'kiwi', 'blueberry', 'cherry', 'orange']
```

### **Removing Items**  

You can remove items using the `remove()` method (removes the first occurrence of the item) or `pop()` method (removes the item at the specified index).  

```python
fruits.remove("kiwi")  # Removes 'kiwi'
print(fruits)  # Output: ['apple', 'blueberry', 'cherry', 'orange']

popped_item = fruits.pop(2)  # Removes the item at index 2
print(popped_item)  # Output: cherry
print(fruits)  # Output: ['apple', 'blueberry', 'orange']
```

---

## **3️⃣ List Length 📏**  

You can find out how many items are in a list using the `len()` function.  

### **Example:**  

```python
fruits = ["apple", "blueberry", "orange"]
print(len(fruits))  # Output: 3
```

---

## **4️⃣ Looping Through Lists 🔄**  

You can use a **for loop** to iterate through each item in a list.  

### **Example:**  

```python
fruits = ["apple", "blueberry", "orange"]
for fruit in fruits:
    print(fruit)
```
💡 **Output:**  
```
apple
blueberry
orange
```

---

## **5️⃣ List Slicing 🍰**  

You can create a new list by selecting a range of items from an existing list using **slicing**.  

### **Example:**  

```python
fruits = ["apple", "blueberry", "cherry", "orange", "kiwi"]
sliced_fruits = fruits[1:4]  # Get items from index 1 to 3
print(sliced_fruits)  # Output: ['blueberry', 'cherry', 'orange']
```

### **Slicing with Steps:**  

You can also specify a step value in slicing.  

```python
fruits = ["apple", "blueberry", "cherry", "orange", "kiwi"]
sliced_fruits = fruits[0:5:2]  # Get every second item
print(sliced_fruits)  # Output: ['apple', 'cherry', 'kiwi']
```

---

## **6️⃣ List Methods 🛠️**  

Here are some common methods you can use with lists:

- **`append(item)`**: Adds an item to the end of the list.
- **`insert(index, item)`**: Inserts an item at the specified index.
- **`remove(item)`**: Removes the first occurrence of the specified item.
- **`pop(index)`**: Removes and returns the item at the specified index.
- **`sort()`**: Sorts the list in ascending order.
- **`reverse()`**: Reverses the order of the list.

### **Example:**  

```python
fruits.sort()  # Sorts the list
print(fruits)  # Output: ['apple', 'blueberry', 'cherry', 'kiwi', 'orange']

fruits.reverse()  # Reverses the list
print(fruits)  # Output: ['orange', 'kiwi', 'cherry', 'blueberry', 'apple']
```

---

## **✅ Summary**  

- A **list** is a collection of items that can be changed and is ordered.
- You can access, modify, add, and remove items in a list.
- Lists can hold different data types and are flexible in size.
- Common list methods include `append()`, `remove()`, `sort()`, and `reverse()`.



```python
names = ['John', 'Ali', 'Bruce', 'Lim']
print(names[0]) #output - John
print(names[-1]) #output - Lim - negative value will start from the end
print(names[2:]) # this will give you all data start from index 2 - 'Bruce', 'Lim'
print(names[1:3] # this will give you data from index 1 up to index 3 but not included index 3 data - 'Ali', 'Bruce'
```
- to edit the value
```python
names = ['John', 'Ali', 'Bruce', 'Lim']
names[0] = 'Michael'
```
- Find the largest Number in a List
```python
numbers = [3, 6, 2, 8, 4, 10]
max = numbers[0]
for number in numbers:
  if number > max:
    max = number
print(max)
```
- 2D Lists
```python
matrix = [
   [1, 2, 3],
   [4, 5, 6],
   [7, 8, 9] 
]
matrix[0][1] = 20 # editing the matrix value
print(matrix[0][1]) # this will give you 20

for row in matrix:
   for item in row:
      print(item) #this will give you list of value in row
```























