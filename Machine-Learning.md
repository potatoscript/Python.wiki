- Steps
 1. Import the Data - normally come in the `csv` file
 2. Clean the Data - involving deleting the duplicated or irrelevant data from the model to make sure our input data is good and clean
 3. Split the Data into Training/Test Sets - one is to training our model and the other is to test it to make sure our model produce the right result
 4. Create a Model - this involve selecting an algorithm to build our Model normally we will use the algorithm from the library provided
 5. Train the Model
 6. Make Predictions
 7. Evaluate and Improve the Predictions by go back to our Model algorithm to fine tone he parameter inside the algorithm

- Libraries
 1. `Numpy`        - provide the multiple dimension of array
 2. `Pandas`       - data analysis library called dat-frame it is two dimensional array same as excel spreadsheet
 3. `MatPlotLib`   - two dimensional plotting library to create graph 
 4. `Scikit-Learn` - provide conceptional library like processing tree 

- Tools
 1. `Jupyter` - ideal code editor for machine learning project. It is easy for you to inspect the code
 2. To install `Jupyter` we use a platform called `anaconda` at https://anaconda.com/download/#macos
    Installing `anaconda` will auto included the `Jupyter` and other popular libraries like `Numpy` `Pandas` and so on into your machine
 3. Run the Jupyter in the anaconda terminal : `jupyter notebook` this will start the `notebook server` in your machine

- Your first project in Machine Learning
  `Files`->`New`->`Python 3`
  - Importing a Data Set
  - Download a data set from https://www.kaggle.com in `csv` format example video game sales `vgsales.csv`
  - Next from the Jupyter read the `vgsales.csv` file 
```python
  import pandas as pd
  df = pd.read_csv('vgsales.csv')
  df
```
 - use the command `.shape` to check the table size
```python
  df.shape # will output (16598, 11) mean 16598 data with 11 columns
```
 - use `describe()` to get the overview of the data statistic
```python
  df.describe()
```
 - `df.values` will return 2 dimensional arrays
 - Shortcut in Jupyter - press `Esc` key to turn the mode into command mode in blue and press the `h` key
   to show the list of the shortcut key
   - to comment the code press `Ctrl`+`/` and press the same command again to remove the comment
   - to delete the cell press `d``d` in the command mode
   - to add cell press `b` or `a` in the command mode
 - In Jupyter you can run one cell or all the cell
 














