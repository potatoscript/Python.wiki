```python
class Mammal:
   def walk(self):
      print("walk")

# in python we cannot have a empty class
# to make python happy we give a `pass` to it
class Dog(Mammal):
   pass


class Cat(Mammal):
   def meow(self):
      print("meow")


dog1  = Dog()
dog1.walk()
```






