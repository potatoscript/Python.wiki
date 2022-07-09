- Iterate a string
```python
for item in "Python":
  print(item)
```
- Iterate array
```python
for item in [1,2,3]:
  print(item)
```
- use range()
```python
for item in range(10)
  print(item)
```
```python
for item in range(5, 10):
  print(item)
# output 5 6 7 8 9
```
- use step in range(start, end, step)
```python
for item in range(5, 10, 2)
  print(item)
# output 5 7 9
```
- Example
```python
prices = [10, 20, 30]
total = 0
for price in prices:
    total += price
print(f"Total: {total}")
```
- Translate example
```python
def translate(phrase):
    translation = ""
    for letter in phrase:
       if letter.lower() in "aeiou":
          if letter.isupper():
                translation = translation + 'G'
          else:
              translation = translation + 'g'
                
       else:
          translation = translation + letter
    return translation

print(translate(input("Enter a phrase: ")))
```








