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





