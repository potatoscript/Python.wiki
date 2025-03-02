# **🔹 Databases in Python (SQLite & PostgreSQL) 🗄️**  

Databases store and manage large amounts of data efficiently. Python provides built-in and external libraries to interact with databases like **SQLite** and **PostgreSQL**.  

---

## **📌 1. SQLite – Lightweight Database**  
SQLite is a **lightweight, serverless database** built into Python. It’s ideal for small applications and local storage.  

### **✅ Installing SQLite (if needed)**  
SQLite comes pre-installed with Python. To check if you have it:  
```sh
python -c "import sqlite3; print('SQLite is available!')"
```
✔ If it prints `SQLite is available!`, you’re good to go!  

---

## **🔹 1.1 Creating & Connecting to an SQLite Database**  
To use SQLite in Python, import the `sqlite3` module.  

```python
import sqlite3

# Connect to (or create) a database file
conn = sqlite3.connect("my_database.db")

# Create a cursor to execute SQL commands
cursor = conn.cursor()

print("Connected to SQLite database!")  
```
✔ **If the file `my_database.db` doesn’t exist, Python will create it automatically!**  

---

## **🔹 1.2 Creating a Table**  
Let’s create a `users` table with `id`, `name`, and `age`.  

```python
cursor.execute('''
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    age INTEGER
)
''')
conn.commit()  # Save changes
print("Table created successfully!")
```
✔ `PRIMARY KEY AUTOINCREMENT` ensures unique `id` values.  
✔ `TEXT NOT NULL` means `name` cannot be empty.  

---

## **🔹 1.3 Inserting Data**  
We can add users to the database like this:  

```python
cursor.execute("INSERT INTO users (name, age) VALUES (?, ?)", ("Alice", 25))
cursor.execute("INSERT INTO users (name, age) VALUES (?, ?)", ("Bob", 30))
conn.commit()  # Save the changes
print("Users added!")
```
✔ `?` placeholders prevent SQL injection attacks.  

---

## **🔹 1.4 Retrieving Data**  
We can fetch and display all users from the database:  

```python
cursor.execute("SELECT * FROM users")
users = cursor.fetchall()

for user in users:
    print(user)  # Each user is a tuple (id, name, age)
```
✔ `.fetchall()` gets all rows from the query result.  

---

## **🔹 1.5 Updating Data**  
Let’s update Bob’s age:  

```python
cursor.execute("UPDATE users SET age = ? WHERE name = ?", (32, "Bob"))
conn.commit()
print("User updated!")
```

---

## **🔹 1.6 Deleting Data**  
To remove Alice from the database:  

```python
cursor.execute("DELETE FROM users WHERE name = ?", ("Alice",))
conn.commit()
print("User deleted!")
```
✔ The **comma in `("Alice",)`** is necessary for a single-item tuple.  

---

## **🔹 1.7 Closing the Connection**  
Always **close the database connection** after work is done.  

```python
conn.close()
print("Database connection closed!")
```

---

## **📌 2. PostgreSQL – Advanced Database**  
PostgreSQL is a **powerful, open-source database** suited for larger applications.  

### **✅ Installing PostgreSQL**  
1️⃣ Install PostgreSQL:  
   - **Windows**: [Download](https://www.postgresql.org/download/) and install.  
   - **Mac/Linux**: Install via package manager (`brew install postgresql`).  
2️⃣ Install the `psycopg2` Python module to connect PostgreSQL with Python:  
```sh
pip install psycopg2
```

---

## **🔹 2.1 Connecting to PostgreSQL**  
First, connect to a **PostgreSQL database**.  
```python
import psycopg2

conn = psycopg2.connect(
    dbname="my_database",
    user="my_user",
    password="my_password",
    host="localhost",
    port="5432"
)
cursor = conn.cursor()
print("Connected to PostgreSQL!")
```
✔ Replace `"my_database"`, `"my_user"`, and `"my_password"` with your actual PostgreSQL credentials.  

---

## **🔹 2.2 Creating a Table in PostgreSQL**  
```python
cursor.execute('''
CREATE TABLE IF NOT EXISTS employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10, 2)
)
''')
conn.commit()
print("Table created!")
```
✔ `SERIAL` automatically generates unique `id` values.  
✔ `VARCHAR(100)` limits the name to 100 characters.  
✔ `DECIMAL(10, 2)` stores salaries with 2 decimal places.  

---

## **🔹 2.3 Inserting Data in PostgreSQL**  
```python
cursor.execute("INSERT INTO employees (name, salary) VALUES (%s, %s)", ("John Doe", 50000))
conn.commit()
print("Employee added!")
```
✔ `%s` is a **safe placeholder** that prevents SQL injection.  

---

## **🔹 2.4 Retrieving Data from PostgreSQL**  
```python
cursor.execute("SELECT * FROM employees")
employees = cursor.fetchall()

for emp in employees:
    print(emp)  # Each employee is a tuple (id, name, salary)
```

---

## **🔹 2.5 Updating Data in PostgreSQL**  
```python
cursor.execute("UPDATE employees SET salary = %s WHERE name = %s", (55000, "John Doe"))
conn.commit()
print("Salary updated!")
```

---

## **🔹 2.6 Deleting Data in PostgreSQL**  
```python
cursor.execute("DELETE FROM employees WHERE name = %s", ("John Doe",))
conn.commit()
print("Employee deleted!")
```

---

## **🔹 2.7 Closing the PostgreSQL Connection**  
```python
cursor.close()
conn.close()
print("Database connection closed!")
```

---

## **📌 Summary**  
✔ **SQLite** is lightweight and built into Python, suitable for small applications.  
✔ **PostgreSQL** is a powerful, scalable database for complex applications.  
✔ Python provides **sqlite3** for SQLite and **psycopg2** for PostgreSQL.  
✔ Use **parameterized queries (`?` in SQLite, `%s` in PostgreSQL)** to prevent SQL injection.  

