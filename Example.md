# 🛠️ **Project Examples – Practical Python Projects for Beginners** 🖥️

Building projects is one of the best ways to learn Python. In this section, we will explore several practical Python project examples to help you practice your skills. These projects cover different levels of difficulty, from beginner to intermediate, and provide real-world use cases for the concepts you've learned.

---

## 📌 **1. Calculator Project (Beginner)** ➕ ➖ ✖️ ➗

### **Overview:**
This simple calculator allows users to perform basic arithmetic operations such as addition, subtraction, multiplication, and division. It helps practice fundamental concepts such as functions, user input, and conditional statements.

### **Key Concepts:**
- Functions
- User Input
- If-else statements
- Loops

### **Steps to Build:**
1. **Create a menu:**
   - Ask the user to select an operation (addition, subtraction, multiplication, or division).
   
2. **Get user input:**
   - Use `input()` to get the two numbers the user wants to operate on.
   
3. **Perform the operation:**
   - Use `if-else` statements to check which operation was selected and perform the corresponding arithmetic.

4. **Display the result:**
   - Print the result of the operation to the screen.

### **Sample Code:**

```python
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    return x / y if y != 0 else "Cannot divide by zero!"

def calculator():
    print("Select operation:")
    print("1. Add")
    print("2. Subtract")
    print("3. Multiply")
    print("4. Divide")
    
    choice = input("Enter choice (1/2/3/4): ")
    
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    
    if choice == '1':
        print(f"{num1} + {num2} = {add(num1, num2)}")
    elif choice == '2':
        print(f"{num1} - {num2} = {subtract(num1, num2)}")
    elif choice == '3':
        print(f"{num1} * {num2} = {multiply(num1, num2)}")
    elif choice == '4':
        print(f"{num1} / {num2} = {divide(num1, num2)}")
    else:
        print("Invalid input")

calculator()
```

---

## 📌 **2. To-Do List Application (Intermediate)** 📝 ✅

### **Overview:**
Create a to-do list app where users can add, view, and delete tasks. This project will help you work with lists, functions, and file handling to save tasks persistently.

### **Key Concepts:**
- Lists
- File handling (reading and writing)
- Functions
- Loops
- User input

### **Steps to Build:**
1. **Create an empty list to hold tasks.**
2. **Create a menu with options** like adding a new task, viewing tasks, and deleting tasks.
3. **Add functionality** to allow users to add tasks to the list, view all tasks, and delete tasks by index.
4. **Save the tasks to a file** so the list persists even when the program is closed.

### **Sample Code:**

```python
def load_tasks():
    try:
        with open("tasks.txt", "r") as file:
            return file.readlines()
    except FileNotFoundError:
        return []

def save_tasks(tasks):
    with open("tasks.txt", "w") as file:
        for task in tasks:
            file.write(task)

def add_task(tasks, task):
    tasks.append(task + "\n")
    save_tasks(tasks)

def delete_task(tasks, index):
    try:
        del tasks[index]
        save_tasks(tasks)
    except IndexError:
        print("Invalid task number.")

def view_tasks(tasks):
    if not tasks:
        print("No tasks to display.")
    else:
        for index, task in enumerate(tasks, 1):
            print(f"{index}. {task.strip()}")

def todo_list():
    tasks = load_tasks()
    
    while True:
        print("\n1. Add Task")
        print("2. View Tasks")
        print("3. Delete Task")
        print("4. Exit")
        
        choice = input("Enter choice: ")

        if choice == "1":
            task = input("Enter a task: ")
            add_task(tasks, task)
        elif choice == "2":
            view_tasks(tasks)
        elif choice == "3":
            index = int(input("Enter task number to delete: ")) - 1
            delete_task(tasks, index)
        elif choice == "4":
            break
        else:
            print("Invalid choice!")

todo_list()
```

---

## 📌 **3. Number Guessing Game (Intermediate)** 🎮

### **Overview:**
In this project, you will create a number guessing game where the computer randomly selects a number, and the user has to guess it. The game gives hints like "too high" or "too low" until the user guesses the correct number.

### **Key Concepts:**
- Random module
- Loops
- Conditional statements
- User input

### **Steps to Build:**
1. **Generate a random number** between 1 and 100.
2. **Ask the user to guess** the number.
3. **Give hints** if the guess is too high or too low.
4. **Repeat the process** until the user guesses the correct number.
5. **End the game** and display the number of attempts once the user guesses correctly.

### **Sample Code:**

```python
import random

def number_guessing_game():
    number_to_guess = random.randint(1, 100)
    attempts = 0

    print("Welcome to the Number Guessing Game!")
    
    while True:
        user_guess = int(input("Guess a number between 1 and 100: "))
        attempts += 1
        
        if user_guess < number_to_guess:
            print("Too low! Try again.")
        elif user_guess > number_to_guess:
            print("Too high! Try again.")
        else:
            print(f"Congratulations! You guessed the number in {attempts} attempts.")
            break

number_guessing_game()
```

---

## 📌 **4. Flashcard App (Intermediate/Advanced)** 🃏

### **Overview:**
Create a flashcard app that allows users to study by providing them with flashcards, asking questions, and letting them test their knowledge. This project can be expanded to store flashcards in a file or even a database for a more complex solution.

### **Key Concepts:**
- Dictionaries
- Loops
- User input
- File handling (optional)

### **Steps to Build:**
1. **Create a dictionary** where keys are questions and values are the answers.
2. **Display each question** to the user and allow them to input an answer.
3. **Check if the user's answer is correct** and give feedback.
4. **Allow users to try multiple flashcards** and show their progress.

### **Sample Code:**

```python
def flashcard_app():
    flashcards = {
        "What is the capital of France?": "Paris",
        "What is 2 + 2?": "4",
        "What is the color of the sky?": "Blue"
    }
    
    score = 0
    
    for question, correct_answer in flashcards.items():
        print(f"Question: {question}")
        user_answer = input("Your answer: ")
        
        if user_answer.strip().lower() == correct_answer.lower():
            print("Correct!")
            score += 1
        else:
            print(f"Wrong! The correct answer is: {correct_answer}")
    
    print(f"\nYou got {score}/{len(flashcards)} correct!")

flashcard_app()
```

---

## 📌 **5. Weather Application Using an API (Advanced)** 🌤️

### **Overview:**
In this advanced project, you’ll learn how to fetch weather data using an API and display it to the user. This project requires you to interact with an API, parse JSON data, and present it in a user-friendly way.

### **Key Concepts:**
- APIs (Application Programming Interfaces)
- HTTP requests
- JSON parsing
- Error handling

### **Steps to Build:**
1. **Sign up for a free API key** at a weather service like [OpenWeatherMap](https://openweathermap.org/).
2. **Use the `requests` library** to fetch weather data.
3. **Parse the returned JSON data** and extract relevant information (temperature, humidity, etc.).
4. **Display the weather information** to the user.

### **Sample Code:**

```python
import requests

def get_weather(city):
    api_key = "YOUR_API_KEY"
    base_url = "http://api.openweathermap.org/data/2.5/weather?"
    complete_url = f"{base_url}q={city}&appid={api_key}"

    response = requests.get(complete_url)
    data = response.json()
    
    if data["cod"] != "404":
        main = data["main"]
        temperature = main["temp"]
        pressure = main["pressure"]
        humidity = main["humidity"]
        weather = data["weather"][0]["description"]

        print(f"Weather in {city}:")
        print(f"Temperature: {temperature - 273.15:.2f}°C")
        print(f"Pressure: {pressure} hPa")
        print(f"Humidity: {humidity}%")
        print(f"Description: {weather}")
    else:
        print("City not found!")

city = input("Enter city name: ")
get_weather(city)
```


---

1. Guessing Game
```python
secret_number = 9
guess_count = 0
guess_limit = 3
while guess_count < guess_limit:
    guess = int(input('Guess: '))
    guess_count += 1
    if guess == secret_number:
        print("You won!")
        break #this will immediate terminate the loop
else: # this will executed if the while loop was completed without the break
    print("Sorry, you failed! ")
```

2. Weight Converter
```python
weight = int(input('Weight: '))
unit = input('(L)bs or (K)g: ')
if unit.upper() == "L":
    converted = weight * 0.45
    print(f'You are  {converted} kilos')
else:
    converted = weight / 0.45
    print(f'You are {converted} pounds')
```

3. Car Game
- `command = input("> ").lower()` we use lower() at the input so that we no need to repeat the lower() at every command 
- we can replace the `while command != "quit":` to `while True:` as long as we got the `break` statement
```python
command = ""
started = False
stopped = False
while True:
    command = input("> ").lower()
    if command == "start":
        if started:
            print("Car is already started!")
        else:
            started = True
            stopped = False
            print("Car started...")
    elif command == "stop":
        if stopped:
            print("Car is already stopped!")
        else:
            stopped = True
            started = False
            print("Car stopped.")
    elif command == "help":
        print('''
start - to start the car
stop - to stop the car
quit - to quit
        ''')
    elif command == "quit":
        break
    else:
        print("Sorry, I don't understand that!")
```
- we could we `if not` to simplify our code
```python
    if command == "start":
        if started:
            print("Car is already started!")
        else:
            started = True
            print("Car started...")
    elif command == "stop":
        if not started:
            print("Car is already stopped!")
        else:
            started = False
            print("Car stopped.")
```

4. Random from the python modules
```python
import random

for i in range(3):
    print(random.random())
    print(random.randint(10, 30))
```
```python
import random

members = ['John', 'Sary', 'Mary', 'Bob', 'Bruce']
leader = random.choice(members)
print(leader)
```
```python
import random

class Dice:
    def roll(self):
        first = random.randint(1, 6)
        second = random.randint(1, 6)
        return first, second


dice = Dice()
print(dice.roll())
```





