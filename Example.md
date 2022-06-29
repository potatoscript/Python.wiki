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