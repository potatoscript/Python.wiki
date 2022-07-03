```python
def square(number):
  print(number * number)
```
- reusable function
```python
def emoji_converter(message):
  words = message.split(" ")
  emojis = {
    ":)": "〇",
     ":(": "×"
  }
  output = ""
  for word in words:
     output += emojis.get(word, word) + " "
  return output



```








