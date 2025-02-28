# **📋 Sets in Python 🐍**


## **🔹 What Is a Set? 🤔**

A set is an unordered collection of unique items in Python. This means that a set cannot contain duplicate elements, and the order of elements is not guaranteed. Sets are useful when you want to store items without worrying about duplicates and need to perform mathematical set operations like unions and intersections.

### **Key Characteristics of Sets:**
- **Unordered:** The items in a set do not have a defined order.
- **Unique:** Sets cannot have duplicate items.
- **Mutable:** You can add or remove items from a set after its creation.

---

## **1️⃣ Creating a Set 📦**

You can create a set by placing a comma-separated sequence of items within curly braces `{}` or by using the `set()` function.

### **Example:**

```python
# Creating a set using curly braces
fruits = {"apple", "banana", "cherry"}
print(fruits)  # Output: {'apple', 'banana', 'cherry'}

# Creating a set using the set() function
more_fruits = set(["banana", "orange", "kiwi"])
print(more_fruits)  # Output: {'banana', 'kiwi', 'orange'}
```

---

## **2️⃣ Accessing Set Elements 🔍**

Since sets are unordered, you cannot access elements using indexing like you would with lists or tuples. However, you can check if an item exists in a set using the `in` keyword.

### **Example:**

```python
fruits = {"apple", "banana", "cherry"}
print("banana" in fruits)  # Output: True
print("orange" in fruits)  # Output: False
```

---

## **3️⃣ Adding and Removing Elements ➕➖**

You can add items to a set using the `add()` method and remove items using the `remove()` or `discard()` methods.

### **Example:**

```python
fruits = {"apple", "banana"}
fruits.add("cherry")  # Adding an item
print(fruits)  # Output: {'banana', 'cherry', 'apple'}

fruits.remove("banana")  # Removing an item
print(fruits)  # Output: {'cherry', 'apple'}

# Using discard() - does not raise an error if the item is not found
fruits.discard("orange")  # This will not raise an error
```

### **Difference Between `remove()` and `discard()`:**
- **`remove()`**: Raises a KeyError if the item does not exist in the set.
- **`discard()`**: Does not raise an error if the item is not found.

---

## **4️⃣ Set Operations ⚙️**

Sets support various mathematical operations such as union, intersection, difference, and symmetric difference.

### **a. Union (`|`)**

Combines two sets, returning a new set with all unique elements from both.

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
union_set = set1 | set2
print(union_set)  # Output: {1, 2, 3, 4, 5}
```

### **b. Intersection (`&`)**

Returns a new set with elements common to both sets.

```python
intersection_set = set1 & set2
print(intersection_set)  # Output: {3}
```

### **c. Difference (`-`)**

Returns a new set with elements in the first set but not in the second.

```python
difference_set = set1 - set2
print(difference_set)  # Output: {1, 2}
```

### **d. Symmetric Difference (`^`)**

Returns a new set with elements in either set but not in both.

```python
symmetric_difference_set = set1 ^ set2
print(symmetric_difference_set)  # Output: {1, 2, 4, 5}
```

---

## **5️⃣ Set Methods ⚙️**

Sets have several built-in methods that allow you to manipulate them easily:

### **a. `clear()`**

Removes all items from the set.

```python
fruits.clear()
print(fruits)  # Output: set()
```

### **b. `copy()`**

Returns a shallow copy of the set.

```python
fruits_copy = fruits.copy()
print(fruits_copy)  # Output: set()
```

---

## **6️⃣ Converting Between Lists and Sets 🔄**

You can convert a list or tuple to a set to eliminate duplicates, and you can also convert a set back to a list.

### **Example:**

```python
# Converting a list to a set
numbers_list = [1, 2, 2, 3, 4]
numbers_set = set(numbers_list)
print(numbers_set)  # Output: {1, 2, 3, 4}

# Converting a set back to a list
unique_numbers_list = list(numbers_set)
print(unique_numbers_list)  # Output: [1, 2, 3, 4] (order may vary)
```

---

## **✅ Summary**

- Sets are unordered collections of unique items in Python.
- You can create, add, remove, and perform mathematical operations with sets.
- Sets have built-in methods such as `clear()` and `copy()`.
- You can convert between lists (or tuples) and sets easily.

