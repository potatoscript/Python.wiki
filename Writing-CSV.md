# **📊 Working with CSV Files in Python 📊**


## **🔹 What Is a CSV File? 🤔**

A CSV file is a simple text file that uses commas to separate values. Each line in a CSV file represents a row in a table, and each value in that row is separated by a comma. For example:

```
Name, Age, City
Alice, 30, New York
Bob, 25, Los Angeles
Charlie, 35, Chicago
```

In this example, the first row contains the headers (Name, Age, City), and the following rows contain the corresponding data.

---

## **1️⃣ Reading a CSV File 📖**

To read a CSV file in Python, you can use the built-in `csv` module. Here’s how to do it step by step.

### **Step 1: Import the `csv` Module**
```python
import csv  # Import the csv module
```

### **Step 2: Open the CSV File**
Use the `open()` function to open the CSV file in read mode.
```python
file = open("data.csv", "r")  # Open the CSV file for reading
```

### **Step 3: Create a CSV Reader**
Use the `csv.reader()` function to create a reader object that will iterate over the rows of the file.
```python
reader = csv.reader(file)  # Create a CSV reader object
```

### **Step 4: Read the Rows**
You can loop through the reader object to read each row of the CSV file.
```python
for row in reader:
    print(row)  # Print each row
```

### **Step 5: Close the File**
Always close the file after you're done reading it.
```python
file.close()  # Close the file
```

### **Complete Example: Reading a CSV File**
```python
import csv  # Import the csv module

# Open the CSV file for reading
file = open("data.csv", "r")

# Create a CSV reader object
reader = csv.reader(file)

# Read and print each row
for row in reader:
    print(row)  # Print the row

# Close the file
file.close()  # Close the file
```

---

## **2️⃣ Writing to a CSV File ✍️**

You can also write data to a CSV file using the `csv` module.

### **Step 1: Open the CSV File in Write Mode**
Use the `open()` function to open the file in write mode.
```python
file = open("output.csv", "w", newline='')  # Open a CSV file for writing
```
- The `newline=''` argument is important to prevent blank lines between rows in some environments.

### **Step 2: Create a CSV Writer**
Use the `csv.writer()` function to create a writer object.
```python
writer = csv.writer(file)  # Create a CSV writer object
```

### **Step 3: Write the Header Row**
You can write a header row (the first row) using the `writerow()` method.
```python
writer.writerow(["Name", "Age", "City"])  # Write the header row
```

### **Step 4: Write Data Rows**
Use the `writerow()` method to write individual rows of data.
```python
writer.writerow(["Alice", 30, "New York"])  # Write a data row
writer.writerow(["Bob", 25, "Los Angeles"])  # Write another data row
```

### **Step 5: Close the File**
Always close the file after you're done writing to it.
```python
file.close()  # Close the file
```

### **Complete Example: Writing to a CSV File**
```python
import csv  # Import the csv module

# Open the CSV file for writing
file = open("output.csv", "w", newline='')

# Create a CSV writer object
writer = csv.writer(file)

# Write the header row
writer.writerow(["Name", "Age", "City"])

# Write data rows
writer.writerow(["Alice", 30, "New York"])
writer.writerow(["Bob", 25, "Los Angeles"])

# Close the file
file.close()  # Close the file
```

---

## **3️⃣ Appending to a CSV File ➕**

If you want to add new data to an existing CSV file, you can open it in append mode.

### **Example: Appending to a CSV File**
```python
import csv  # Import the csv module

# Open the CSV file in append mode
file = open("output.csv", "a", newline='')  # Open the file for appending

# Create a CSV writer object
writer = csv.writer(file)

# Append new data rows
writer.writerow(["Charlie", 35, "Chicago"])  # Append a new row
writer.writerow(["Diana", 28, "Miami"])  # Append another new row

# Close the file
file.close()  # Close the file
```

---

## **4️⃣ Reading a CSV File into a List 📋**

You can read a CSV file into a list of dictionaries, where each row is a dictionary with keys corresponding to the column headers.

### **Example: Reading into a List of Dictionaries**
```python
import csv  # Import the csv module

# Open the CSV file for reading
with open("data.csv", "r") as file:
    reader = csv.DictReader(file)  # Create a CSV DictReader object
    data = [row for row in reader]  # Read into a list of dictionaries

# Print the data
print(data)  # Print the list of dictionaries
```

---

## **✅ Summary**

- **CSV (Comma-Separated Values)** files are simple text files used for storing tabular data.
- Use the `csv` module to read from and write to CSV files in Python.
- You can create a CSV reader and writer, and also read and write data in different formats, such as lists or dictionaries.
- Always remember to close files after you're done working with them.


---

### home

* [Convert CSV to EXCEL](#CSV-to-XLSX)
* [Writing CSV file](#Write-CSV-File)
* [Read CSV data](#Read-CSV)
* [Replace string](#Replace-String)


### Write-CSV-File
```python
import csv
# field names
fields = ['field1', 'field2', 'field3']

# data rows of csv file
rows = [
         ['1', 'data1', 'abc1'],
         ['2', 'data2', 'abc2'],
         ['3', 'data3', 'abc3']
       ]

# name of csv file
filename = "Output.csv"

#writing to csv file
with open(filename, 'w') as csvfile:
  # creating a csv writer object
  csvwriter = csv.writer(csvfile)
  # writing the fields
  csvwriter.writerow(fields)
  # writing the data rows
  csvwriter.writerows(rows)
```
- Create the rows data from the database
```python
import os
import csv
from psycopg2 import Error, connect
from openpyxl.workbook import workbook
from openpyxl import load_workbook
from VarData import connection, downloadFilename, tableFields, searchID

try:
 cur = connection.cursor()
 wb = load.workbook(searchID)
 ws = wb.active
 Sheet_Max_Row = ws.max_row
 Sheet_Max_Clm = ws.max_column
 
 query = "select * from table where (field1 = '"+str(ws.cell(row=1, column=2).value)+"')"
 #Loop
 for i in range(2, Sheet_Max_Row + 1):
    query += " OR (field1 = '"+str(ws.cell(row=i, column=2).value)+"')"
 
 cur.execute(query)
 
 # initial the multi dimension array
 rows = [[0]*3 for k in range(Sheet_Max_Row)]
 i = 0
 for row in cur:
   rows[i][0] = row[0]
   rows[i][1] = row[1]
   rows[i][2] = row[2]
   i = i+1

 with open(downloadFilename, 'w') as csvfile:
   # use lineterminator to write csv file without line space
   csvwriter = csv.writer(csvfile, lineterminator='\n')
   csvwriter.writerow(tableFields)
   csvwriter.writerows(rows)
 
 connection.commit()

except(Exception, Error) as error:
  print("Error", error)

finally:
  if connection:
    cur.close()
    connection.clonse()

```
- VarData.py
```python
import psycopg2

database = "posgres"
host = "localhost"
user = "postgres"
password = "pims"
port = "5432"
connection = psycopg2.connect(database=database, host=host, user=user, password=password, port=port)
downloadFilename = "c:\MyProject\Output.csv"
tableFields = ["Header1", "Header2", "Header3"]
searchID = "c:\MyProject\SearchID.csv"
uploadFileDirectory = "c:\MyProject\UploadFile\"
```

[home](#home)

### CSV-to-XLSX
```python
import os
import glob
import csv
from xlsxwriter.workbook import Workbook

# Read all the csv file in the same folder
for csvfile in glob.glob(os.path.join('.', '*.csv')):
  workbook = Workbook(csvfile[:-4]+'.xlsx')
  worksheet = workbook.add_worksheet()
  with open(csvfile, 'rt', encoding='utf8') as f:
     reader =csv.reader(f)
     for r, row in enumerate(row):
         worksheet.write(r, c, col)
  workbook.close()
```
[home](#home)

### Read-CSV
```python
import pandas as pd
 df = pd.read_csv('test.csv')
print(df.columns)
```
- `header=None`とすると連番が列名columnsに割り当こられる。
```python
df = pd.read_csv('test.csv', headder=None)
```
- names=('A','B','C')のように任意の値を列名として設定することもできる
```python
df = pd.read.csv('test.csv', names=('A','B','Bruce'))
```
- 指定の列を除外して読み込む
```python
df = pd.read.csv('test.csv', usecols=lambda x: x is not 'b')
```
[home](#home)

### Replace String
```python
mport pandas as pd

df=pd.read_csv('test.csv')
# declare 2D array -> rows = [[0,0,0],[0,0,0]...[0,0,0]]
rows = [[0]*3]*8000
# replace empty space into comma
new_str = str(df.values[0]).replace(" ", ",")
```
[home](#home)



