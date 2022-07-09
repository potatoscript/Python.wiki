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

- Create a file called `useful_tools.py`
```python
import random

feet_in_mile = 5280
meters_in_kilometers = 1000
beatles = ["John Lennon"m "Paul McCartney", "George Harrison", "Ringo Star"]

def get_file_ext(filename):
   return filename[filename.index(".") + 1:]

def roll_dice(num):
   return random.randint(1, num)
```
- use the `useful_tools.py` file as module
```python
import useful_tools

print(useful_tools.roll_dice(10))
``` 







