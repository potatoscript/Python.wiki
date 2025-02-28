# **🕒 Date & Time in Python 🕒**



## **🔹 What Are Dates and Times? 🤔**

Dates and times are crucial in programming for managing events, scheduling tasks, and logging information. Python has built-in libraries that allow us to manipulate dates and times effectively.

---

## **1️⃣ The `datetime` Module 📅**

Python provides a module called `datetime`, which has classes for manipulating dates and times. Let’s explore how to use it!

### **Step 1: Import the `datetime` Module**
```python
import datetime  # Import the datetime module
```

### **Step 2: Getting the Current Date and Time ⏰**

You can get the current date and time using the `datetime.now()` function.

#### **Example: Get Current Date and Time**
```python
import datetime  # Import the datetime module

# Get current date and time
current_datetime = datetime.datetime.now()

# Print the current date and time
print("Current Date and Time:", current_datetime)  # Output: Current Date and Time: YYYY-MM-DD HH:MM:SS.ssssss
```

### **Step 3: Creating Specific Dates 📆**

You can create specific dates using the `datetime` class.

#### **Example: Creating a Specific Date**
```python
import datetime  # Import the datetime module

# Create a specific date (Year, Month, Day)
specific_date = datetime.datetime(2023, 5, 21)

# Print the specific date
print("Specific Date:", specific_date)  # Output: Specific Date: 2023-05-21 00:00:00
```

---

## **2️⃣ Formatting Dates and Times 📅**

You can format dates and times in various ways using the `strftime()` method. This allows you to display dates in a more readable format.

### **Example: Formatting the Current Date**
```python
import datetime  # Import the datetime module

# Get current date and time
current_datetime = datetime.datetime.now()

# Format the date as "Day-Month-Year Hour:Minute:Second"
formatted_date = current_datetime.strftime("%d-%m-%Y %H:%M:%S")

# Print the formatted date
print("Formatted Date:", formatted_date)  # Output: Formatted Date: DD-MM-YYYY HH:MM:SS
```

### **Common Format Codes:**
- `%Y` - Year (e.g., 2023)
- `%m` - Month (01 to 12)
- `%d` - Day (01 to 31)
- `%H` - Hour (00 to 23)
- `%M` - Minute (00 to 59)
- `%S` - Second (00 to 59)

---

## **3️⃣ Date Arithmetic ➕➖**

You can perform arithmetic operations on dates, such as adding or subtracting days.

### **Example: Adding Days to a Date**
```python
import datetime  # Import the datetime module

# Create a specific date
initial_date = datetime.datetime(2023, 5, 21)

# Add 10 days to the initial date
new_date = initial_date + datetime.timedelta(days=10)

# Print the new date
print("New Date after Adding 10 Days:", new_date)  # Output: New Date after Adding 10 Days: 2023-05-31 00:00:00
```

### **Example: Subtracting Days from a Date**
```python
import datetime  # Import the datetime module

# Create a specific date
initial_date = datetime.datetime(2023, 5, 21)

# Subtract 5 days from the initial date
new_date = initial_date - datetime.timedelta(days=5)

# Print the new date
print("New Date after Subtracting 5 Days:", new_date)  # Output: New Date after Subtracting 5 Days: 2023-05-16 00:00:00
```

---

## **4️⃣ Working with Time Only ⏳**

You can also work with just the time portion using the `time` class.

### **Example: Getting Current Time**
```python
import datetime  # Import the datetime module

# Get current time
current_time = datetime.datetime.now().time()

# Print the current time
print("Current Time:", current_time)  # Output: Current Time: HH:MM:SS.ssssss
```

### **Example: Creating a Specific Time**
```python
import datetime  # Import the datetime module

# Create a specific time (Hour, Minute, Second)
specific_time = datetime.time(14, 30, 15)  # 2:30:15 PM

# Print the specific time
print("Specific Time:", specific_time)  # Output: Specific Time: 14:30:15
```

---

## **5️⃣ Parsing Dates from Strings 📖**

You can convert date strings into `datetime` objects using the `strptime()` method.

### **Example: Parsing a Date String**
```python
import datetime  # Import the datetime module

# Date string
date_string = "21-05-2023"

# Parse the date string into a datetime object
parsed_date = datetime.datetime.strptime(date_string, "%d-%m-%Y")

# Print the parsed date
print("Parsed Date:", parsed_date)  # Output: Parsed Date: 2023-05-21 00:00:00
```

---

## **✅ Summary**

- The `datetime` module provides classes for manipulating dates and times in Python.
- You can get the current date and time, create specific dates, and format dates using `strftime()`.
- Date arithmetic allows you to add or subtract days using `timedelta`.
- The `time` class is used for working with time-only values.
- You can parse date strings into `datetime` objects with `strptime()`.
