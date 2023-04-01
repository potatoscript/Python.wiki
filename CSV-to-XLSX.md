```python
import os
import glob
import csv
from xlsxwriter.workbook import Workbook

# Read all the csv file in the same folder
for csvfile in glob.glob(os.path.join('.', '*.csv')):
  workbook = Workbook(csvfile[:-4]+'.xlsx')
  worksheet = workbook.add_worksheet()
  with open(csvfile, 'rt', encoding='utf8') as f:
     reader =csv.reader(f)
     for r, row in enumerate(row):
         worksheet.write(r, c, col)
  workbook.close()
```