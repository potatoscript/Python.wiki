# **📦 Classes & Objects in Python 📦**


## **🔹 What Are Classes and Objects? 🤔**

- **Class**: A class is like a blueprint for creating objects. It defines a set of attributes (properties) and methods (functions) that the created objects will have.
- **Object**: An object is an instance of a class. It represents a specific item or entity with its own unique data.

### **Why Use Classes and Objects?**

- **Encapsulation**: Bundles data and methods that operate on the data, improving code organization and readability.
- **Reusability**: Classes can be reused to create multiple objects, reducing code duplication.
- **Inheritance**: Classes can inherit properties and methods from other classes, allowing for hierarchical relationships.

---

## **1️⃣ Defining a Class 🏗️**

To define a class in Python, use the `class` keyword followed by the class name (conventionally written in CamelCase).

### **Basic Class Definition:**

```python
class Dog:
    # Class attribute
    species = "Canis familiaris"

    # Initializer method
    def __init__(self, name, age):
        self.name = name  # Instance attribute
        self.age = age    # Instance attribute

    # Method to display dog information
    def bark(self):
        return f"{self.name} says Woof!"
```

### **Explanation of the Example:**

- **Class Attribute**: `species` is shared by all instances of the class.
- **Initializer Method (`__init__`)**: This special method is called when an object is created. It initializes the object's attributes (`name` and `age`).
- **Instance Method (`bark`)**: A method that operates on the instance of the class (the object).

---

## **2️⃣ Creating Objects 🐕**

To create an object (or instance) of a class, simply call the class like a function.

### **Example: Creating Dog Objects**

```python
# Creating objects of the Dog class
dog1 = Dog("Buddy", 3)
dog2 = Dog("Max", 5)

# Accessing attributes and methods
print(dog1.bark())  # Output: Buddy says Woof!
print(f"{dog2.name} is {dog2.age} years old.")  # Output: Max is 5 years old.
```

### **Key Points:**
- Each object can have different attribute values, while sharing the same methods defined in the class.
- Objects `dog1` and `dog2` have their own `name` and `age`, but both can call the `bark` method.

---

## **3️⃣ Inheritance 🌳**

Inheritance allows a class (child class) to inherit attributes and methods from another class (parent class).

### **Example: Inheriting from a Parent Class**

```python
class Puppy(Dog):  # Puppy class inherits from Dog
    def __init__(self, name, age, training_level):
        super().__init__(name, age)  # Call the initializer of the parent class
        self.training_level = training_level  # Additional attribute

    def bark(self):
        return f"{self.name} (a puppy) says Yip!"

# Creating a Puppy object
puppy1 = Puppy("Bella", 1, "Beginner")

print(puppy1.bark())  # Output: Bella (a puppy) says Yip!
print(f"{puppy1.name} is {puppy1.age} years old and is a {puppy1.training_level} puppy.")
```

### **Explanation of Inheritance:**

- **`super().__init__(name, age)`**: This line calls the parent class's initializer to set the inherited attributes.
- The `Puppy` class can override methods from the `Dog` class, allowing for specific behavior for puppy objects.

---

## **4️⃣ Class and Instance Methods 📅**

Classes can have different types of methods:

### **Instance Methods:**
- Operate on the instance of the class (like the `bark` method).

### **Class Methods:**
- Defined with the `@classmethod` decorator and take `cls` as the first parameter.
- Can be called on the class itself, not just on instances.

```python
class Dog:
    species = "Canis familiaris"

    @classmethod
    def get_species(cls):
        return cls.species

print(Dog.get_species())  # Output: Canis familiaris
```

### **Static Methods:**
- Defined with the `@staticmethod` decorator and do not take `self` or `cls` as parameters.
- Can perform tasks that are related to the class but do not require access to instance or class attributes.

```python
class Dog:
    @staticmethod
    def info():
        return "Dogs are loyal pets."

print(Dog.info())  # Output: Dogs are loyal pets.
```

---

## **✅ Summary**

- Classes are blueprints for creating objects, defining attributes and methods.
- Objects are instances of classes, each with unique data.
- Inheritance allows classes to share functionality and extend behavior.
- Classes can have instance methods, class methods, and static methods.



---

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
- Example
```python
from Question import Question


question_prompts = [
   "What color are apples? \n(a) Red/Green\n(b) Purple\n(c) Orange\n\n",
   "What color are Bananas? \n(a) Teal\n(b) Magenta\n(c) Yellow\n\n",
   "What color are strawberries? \n(a) Yellow\n(b) Red\n(c) Blue\n\n"
]

questions = [
    Question(question_prompts[0], "a"),
    Question(question_prompts[1], "c"),
    Question(question_prompts[2], "b")
]


def run_test(questions):
    score = 0
    for question in questions:
        answer = input(question.prompt)
        if answer == question.answer:
            score += 1
    print("You got " + str(score) + "/" + str(len(questions)) + " correct")


run_test(questions)
```
- Question.py
```python
class Question:
    def __init__(self, prompt, answer):
       self.prompt = prompt
       self.answer = answer


```









