- use `Path()` for current directory
- use `exists()` to check the existing of the directory
- use `mkdir()` to create the directory
- use `rmdir()` to remove the directory
- use `glob()` to list the files and directory in the currently Path()
```python
from pathlib import Path

path = Path("emails")
print(path.exists()) #output true or false
#print(path.mkdir())
print(path.rmdir())
```
- `*.*` for all files
```python
from pathlib import Path

path = Path()
for file in path.glob('*.py'):
    print(file)
```
- `open("myFile.txt", "r")` mean you just want to read the file
- `open("myFile.txt", "w")` mean you can write and edit the file
- `open("myFile.txt", "a")` mean you append information to the end of the file
- `open("myFile.txt", "r+")` mean you can read and write to the file you got the total power over the file
- normally when you open a file you got to close the file as well.
```python
  employee_file = open("employee.txt", "r")
  print(employee_file.readable()) #this will return the boolean value to check whether the file is readable
  print(employee_file.readline()) #this will read the individual line in the file
  print(employee.file.readlines()) #this will read the file and taking the each line into an array
  print(employee.file.readlines()[1]) #this will print out the file line of the file
  
  for employee in employee_file.readlines():
    print(employee)

  employee_file.close()
```
- Writing and appending to the existing file
```python
  employee_file = open("employee.txt", "a")
  employee_file.write("\nnew employee - Human Resources") #use the \n to make a new line for the new input value
  print(employee_file.read())
  employee_file.close()
```
- by using the `w` you will overwrite the entire file
- you also can create a new file with the `w`
```python
  employee_file = open("employee.txt", "w")
  employee_file.write("\nnew employee - Human Resources") #use the \n to make a new line for the new input value
  print(employee_file.read())
  employee_file.close()
```









