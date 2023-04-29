```python
import csv
import Config
from Config import schemas, HeaderTable, Sheet_Max_Row, downloadFileDirectory
import tkinter as tk
from tkinter import ttk
import tkinter.messagebox as messagebox
import psycopg2
from psycopg2 import Error, connect

class CreateObjects(tk.Frame):
  def __init__(self, DT, master=None, *args, **kwargs):
     tk.Frame.__init__(self, master, *args, **kwargs)
     self.DT = DT
     self.filter_var = tk.StringVar()
     self.filter_var.trace("w", self.filter_items)

     # create a treeview widget
     # the show=headings will hide the ID column at he left-most side
     self.tree = ttk.Treeview(self, show="headings")  
     if self.DT[0]["TableName"] == "td_ldd":
       #defile the columns
       self.tree["columns"] = (
           self.DT[1]["DIE_X"],
           self.DT[1]["DIE_Y"],
           self.DT[1]["WID"],
           self.DT[1]["DATA"])
       #set the size
       self.tree.column(self.DT[1]["DIE_X"], minwidth=0, width=100 stretch=tk.NO, anchor="center")    
```









