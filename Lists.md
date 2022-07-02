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























