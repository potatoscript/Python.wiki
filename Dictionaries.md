```python
customer = {
   "name": "Bruce"
   "age": 30,
   "is_human": True
}
# we can access the value with the key in []
print(customer["name"]) # output Bruce

# we also can use `get` to access the value
print(customer.get("name"))
# we can supply the default value for the get()
print(customer.get("birthdate", "Jan 1 2022"))

# We can update the value 
customer["name"] = "Jakson"

#we also can add new value
customer["birthdate"] = "Nov 11 1999"
 ```
```python
phone = input("Phone: ")
digits_mapping = {
  "1": "One",
  "2": "Two",
  "2": "Two",
  "3": "Three",
  "4": "Four",
  "5": "Five",
  "6": "Six",
  "7": "Seven"
}
output = ""
for ch in phone:
  output += digits_mapping.get(ch, "!") + " "
print(output)
```
# we use split to separate the word
```python
message = input(">")
words = message.split(' ')
emojis = {
  ":)": "happy",
  ":(": "sad"
}
output = ""
for word in words:
  output += emojis.get(word, word) + " "

```


