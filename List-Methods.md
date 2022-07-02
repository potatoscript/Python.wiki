```python
numbers = [1, 2, 3, 7, 5, 20]
numbers.append(30) # 30 will added to the end of the list
numbers.insert(0, 30) # 30 will be added in the beginner of the list, the first parameter is the index
numbers.insert(1, 30) # 30 will be added in the index 1 of the list
numbers.remove(5) # item with the value 5 will be removed from the list
numbers.clear() # will remove all the item in the list
numbers.pop() # this will remove the last item  in the list
numbers.index(3) # check the index of the value - output 2
numbers.count(5) # this will check the number of value in the list -> 1
numbers.sort() # this will sort the value in the List 
numbers.reverse() # will reverse your sort list value
numbers2 = numbers.copy() #  copy the list to another list
```
- we also can check the existing of the value in the list by using `in`
```python
numbers = [1,2,3,4,5,67,8]
print(50 in numbers) # output -> False
```
-Example
```python
numbers = [2, 2, 4, 6, 3, 4, 6, 1]
uniques = []
for number in numbers:
    if number not in uniques:
       uniques.append(number)
print(uniques) # output -> 2,4,6,3,1
```




