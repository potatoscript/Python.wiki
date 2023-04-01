# home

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



