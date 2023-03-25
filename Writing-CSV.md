```python
import csv
# field names
fields = ['field1', 'field2', 'field3']

# data rows of csv file
rows = [
         ['1', 'data1', 'abc1'],
         ['2', 'data2', 'abc2'],
         ['3', 'data3', 'abc3']
       ]

# name of csv file
filename = "Output.csv"

#writing to csv file
with open(filename, 'w') as csvfile:
  # creating a csv writer object
  csvwriter = csv.writer(csvfile)
  # writing the fields
  csvwriter.writerow(fields)
  # writing the data rows
  csvwriter.writerows(rows)
```