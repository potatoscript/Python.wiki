```python
numbers = [5, 2, 5, 2, 2]
for x_count in numbers:
  print('x' * x_count)
  #method 2
  output = ''
  for count in range(x_count):   #use range() to generate a sequence of number from 0 up to x_count
    output += 'x'
  print(output)

```