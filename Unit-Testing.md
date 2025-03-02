# **✅ Unit Testing in Python 🧪**  

## **🔹 What is Unit Testing?**  
Unit testing is a way to **test individual pieces (units) of code** to ensure they work correctly. It helps catch bugs early and makes code more reliable.  

Python provides a built-in module called **`unittest`** for unit testing.  

---

## **1️⃣ Writing Your First Unit Test 📝**  

Let's test a simple function that adds two numbers:  

```python
# my_math.py (A simple module with a function to test)
def add(a, b):
    return a + b
```

### **🔹 Creating a Test Case**
A **test case** is a special function that checks if the code behaves as expected.  

```python
import unittest  # Import the unittest module
from my_math import add  # Import the function to test

class TestMathOperations(unittest.TestCase):  
    def test_add(self):
        self.assertEqual(add(2, 3), 5)  # Check if add(2,3) returns 5
        self.assertEqual(add(-1, 1), 0)  # Check if add(-1,1) returns 0

if __name__ == '__main__':
    unittest.main()  # Run the tests
```

### **🔹 Explanation**  
✔ `unittest.TestCase`: A class that contains test methods.  
✔ `self.assertEqual(add(2, 3), 5)`: Checks if `add(2, 3)` returns `5`.  
✔ `if __name__ == '__main__': unittest.main()`: Runs all tests when executed.  

🔹 **Running the test:**  
Save the test file as `test_my_math.py` and run:  
```
python test_my_math.py
```
✅ If all tests pass, it prints:  
```
OK
```
❌ If a test fails, it shows the error message.

---

## **2️⃣ Using More Assertions 🧐**  
Python’s `unittest` module provides many assertion methods:  

| Method | Description | Example |
|---------|------------|------------|
| `assertEqual(a, b)` | Checks if `a == b` | `assertEqual(3+2, 5)` |
| `assertNotEqual(a, b)` | Checks if `a != b` | `assertNotEqual(3+2, 6)` |
| `assertTrue(x)` | Checks if `x` is `True` | `assertTrue(5 > 3)` |
| `assertFalse(x)` | Checks if `x` is `False` | `assertFalse(5 < 3)` |
| `assertRaises(Exception, function, args)` | Checks if a function raises an exception | `assertRaises(ZeroDivisionError, divide, 5, 0)` |

Example:  
```python
def divide(a, b):
    return a / b

class TestMath(unittest.TestCase):
    def test_divide(self):
        self.assertRaises(ZeroDivisionError, divide, 5, 0)  # Check if dividing by 0 raises an error
```

---

## **3️⃣ Testing Classes & Methods 🏛️**  
If you have a class, you can test its methods like this:  

```python
# my_calculator.py
class Calculator:
    def add(self, a, b):
        return a + b

    def multiply(self, a, b):
        return a * b
```

### **🔹 Creating a Test Case for a Class**
```python
import unittest
from my_calculator import Calculator

class TestCalculator(unittest.TestCase):
    def setUp(self):
        """Set up a Calculator object before each test."""
        self.calc = Calculator()

    def test_add(self):
        self.assertEqual(self.calc.add(3, 4), 7)

    def test_multiply(self):
        self.assertEqual(self.calc.multiply(3, 4), 12)

if __name__ == '__main__':
    unittest.main()
```

🔹 **What is `setUp()`?**  
✔ `setUp()` runs **before each test** and creates a new `Calculator` instance.  
✔ This avoids repeating code inside test methods.  

---

## **4️⃣ Running Multiple Tests Automatically 🚀**  
You can **discover and run all tests** in a directory by running:  
```
python -m unittest discover
```
This finds and executes all test files starting with `test_*.py`.  

---

## **5️⃣ Mocking in Unit Tests 🎭**  
If your function depends on external resources (like databases or APIs), use **mocking** to simulate their behavior.  

Example using `unittest.mock`:  
```python
from unittest.mock import patch

def get_data():
    return "Real Data"

class TestMocking(unittest.TestCase):
    @patch('__main__.get_data', return_value="Fake Data")
    def test_mocking(self, mock_get):
        self.assertEqual(get_data(), "Fake Data")  # Mocked value is returned
```
✔ `@patch()` replaces `get_data()` with a **fake function** returning `"Fake Data"`.  

---

## **✅ Summary**  
✅ `unittest` helps test functions, classes, and methods.  
✅ `assertEqual()`, `assertTrue()`, `assertRaises()`, etc., check conditions.  
✅ `setUp()` initializes objects before running tests.  
✅ `unittest.mock` helps simulate external dependencies.  
✅ `unittest discover` finds and runs all tests in a directory.  

