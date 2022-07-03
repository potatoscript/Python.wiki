- Create a file `module` called `converters.py`
```python
def lbs_to_kg(weight):
   return weight * 0.45

def kg_to_lbs(weight):
   return weight / 0.45
```
- in our app.py let import the module into it
- next we can use the dot operator to access our method
```python
import converters

converters.kg_to_lbs(80)
```
- we also can import specific method from that module
- you can press `ctrl`+`spare` to list out the methods
- after that you can call the function directly 
```python
from converters import kg_to_lbs

kg_to_lbs(200)

```
- Example
```python
# utils.py
def find_max(numbers):
   max = numbers[0]
   for number in numbers:
      if number > max:
         max = number
   return max
```
```python
# app.py
import utils
from utils import find_max

numbers = [10, 3, 6, 2]
# max = find_max(numbers)
print(max(numbers))

```










