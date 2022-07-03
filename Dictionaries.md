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




