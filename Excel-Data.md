# home

* [Convert columns into dictionary](#Columns-to-Dictionary)

### Columns-to-Dictionary
```python
my_dict = {}
for i in range(1, worksheet.nroows):
   row = workshet.row_values(i)
   my_dict[row[0]] = row[1]

print(my_dict)
```

[home](#home)