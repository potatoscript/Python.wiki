```python
is_good = True
is_bad = False
price = 100
down_payment = 0 

if is_good:
  down_payment = price*0.1
  print("they need to put down 10%")
elif is_bad:  # elif = elseif
  down_payment = price*0.2
  print("they need to put down 20%")
else:
  print("forget it")
print(f"The down payment is ${down_payment}")
```
