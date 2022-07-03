- Class with constructor function `def __init__`
- the `self` will generated automatically --> in other language like c# is `this`
```python
class Person:
   def __init__(self, name):
      self.name = name

   def talk(self):
       print(f'Hi, I am {self.name}')

#call the class by create an object
bruce = Person("Bruce")
print(bruce.name)
bruce.talk()

lim = Person("Lim")
print(lim.name)
lim.talk()
```





