# **🚀 Machine Learning with Python – A Complete Guide 🎯**  

Machine Learning (ML) is a branch of **Artificial Intelligence (AI)** that allows computers to learn from data without being explicitly programmed. Python is one of the most popular languages for ML due to its powerful libraries like **Scikit-Learn, TensorFlow, and PyTorch**.  

---

## **📌 1. Installing Required Libraries**  

### **✅ Step 1: Set Up a Virtual Environment**  
```sh
python -m venv ml_env
```

### **✅ Step 2: Activate the Environment**  
- **Windows:**  
  ```sh
  ml_env\Scripts\activate
  ```
- **Mac/Linux:**  
  ```sh
  source ml_env/bin/activate
  ```

### **✅ Step 3: Install Required Libraries**  
```sh
pip install numpy pandas matplotlib seaborn scikit-learn
```
✔ Now, you're ready to start ML with Python! 🚀  

---

## **📌 2. Understanding Machine Learning Concepts**  

### **🎯 Supervised Learning**  
✔ **Training with labeled data**  
✔ Example: Predicting house prices  

### **🎯 Unsupervised Learning**  
✔ **Finding patterns in data without labels**  
✔ Example: Customer segmentation  

### **🎯 Reinforcement Learning**  
✔ **Learning through trial and error**  
✔ Example: AI playing chess  

---

## **📌 3. Loading & Exploring a Dataset**  

```python
import pandas as pd

# Load a sample dataset
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv")

# Display first 5 rows
print(df.head())
```
✔ The **Iris dataset** contains information about flower species.  

### **✅ Exploring Data**  
```python
print(df.info())  # Check data types & missing values
print(df.describe())  # Summary statistics
```

---

## **📌 4. Data Visualization**  

### **✅ Scatter Plot**  
```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.scatterplot(x=df["sepal_length"], y=df["sepal_width"], hue=df["species"])
plt.show()
```

### **✅ Histogram**  
```python
df["sepal_length"].hist(bins=20)
plt.show()
```

---

## **📌 5. Data Preprocessing**  

### **✅ Handling Missing Values**  
```python
df = df.dropna()  # Remove missing values
```

### **✅ Encoding Categorical Data**  
```python
df["species"] = df["species"].astype("category").cat.codes  # Convert species to numbers
```

### **✅ Splitting Data into Training & Testing Sets**  
```python
from sklearn.model_selection import train_test_split

X = df.drop("species", axis=1)
y = df["species"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```
✔ **80%** of the data is used for training, **20%** for testing.  

---

## **📌 6. Building a Machine Learning Model**  

### **✅ Step 1: Import & Train a Model**  
```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier()
model.fit(X_train, y_train)
```

### **✅ Step 2: Make Predictions**  
```python
y_pred = model.predict(X_test)
```

### **✅ Step 3: Evaluate Model Performance**  
```python
from sklearn.metrics import accuracy_score

accuracy = accuracy_score(y_test, y_pred)
print(f"Model Accuracy: {accuracy:.2f}")
```
✔ The accuracy score tells us **how well the model predicts** new data.  

---

## **📌 7. Making Predictions on New Data**  

```python
new_data = [[5.1, 3.5, 1.4, 0.2]]  # Example input
prediction = model.predict(new_data)
print(f"Predicted Species: {prediction[0]}")
```

---

## **📌 8. Advanced Machine Learning Topics**  

### **🎯 Hyperparameter Tuning**  
✔ Adjusting model settings for better performance  
✔ Example: **GridSearchCV**  

### **🎯 Deep Learning with TensorFlow/PyTorch**  
✔ Building Neural Networks  
✔ Used for **image recognition & NLP**  

### **🎯 Deployment of ML Models**  
✔ Saving models using **joblib**  
✔ Deploying ML models using **FastAPI/Flask**  



---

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
 4. `Scikit-Learn` - provide conceptional library like desicion tree 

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
     we can use the same command to comment up multiple line of the code
   - to delete the cell press `d``d` in the command mode
   - to add cell press `b` or `a` in the command mode
   - to see the description of the method hover your mouse to the method and press `Shift`+`Tab`
   - to run your code press `Ctrl`+`Enter`
 - In Jupyter you can run one cell or all the cell

- Machine Learning Project - as the model to make prediction 
 1. Import the Data
   - download the data from http://bit.ly/music-csv
   - read the csv
     ```python
        import pandas as pd
        music_data = pd.read_csv('music.csv')
        music_data
     ``` 
  2. Prepare our data
```python
import pandas as pd
music_data = pd.read_csv('vgsales.csv')
X = music_data.drop(columns=['Genre'])
y = music_data['Genre']
```  
  3. Learning and Predicting
     - we going to use an algorithm called `decision tree`
```python
import pandas as pd
from sklearn.tree import DecisionTreeClassifier

music_data = pd.read_csv('music.csv')
X = music_data.drop(columns=['Genre'])
y = music_data['Genre']

model = DecisionTreeClassifier()
model.fit(X, y)
predictions = model.predict([[20, 1], [22, 0]])
predictions
```
  4. Calculating the Accuracy
     - we have to split our model into 2 section one for training one for testing
```python
from sklearn.model_selection import train_test_split
from  sklearn.metrics import accuracy_score

music_data = pd.read_csv('music.csv')
X = music_data.drop(columns=['Genre'])
y = music_data['Genre']
#next we can unpackage the following tuple into 4 variables
X_train, X_test, y_train, y_test = train_test_split(X,y, test_size=0.2) #mean we allocated 20% of our data for testing and 80% for training

model = DecisionTreeClassifier()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
#to calculate the accuracy we need to use `from  sklearn.metrics import accuracy_score`
```
      - the following output 0.3333 mean the accuracy of the dataset is about 30%
        low accuracy mean we don't have enough data to train
```python
import pandas as pd
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from  sklearn.metrics import accuracy_score

music_data = pd.read_csv('music.csv')
X = music_data.drop(columns=['Genre'])
y = music_data['Genre']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

model = DecisionTreeClassifier()
model.fit(X_train, y_train)
predictions = model.predict(X_test)

score = accuracy_score(y_test, predictions)
score
```
  5. Persisting Models
     - we train the data and save it to a file and next time we can reuse it for prediction so we don't need to retrain it  
     - we use `from sklearn.externals import joblib` which dump our training data into a file for future use
```python
import pandas as pd
from sklearn.tree import DecisionTreeClassifier
from sklearn.externals import joblib

music_data = pd.read_csv('music.csv')
X = music_data.drop(columns={'genre'})
y = music_data['genre']

model = DecisionTreeClassifier()
model.fit(x, y)

joblib.dump(model, 'music-recommender.joblib') #save the model into a file called `music-recommender.joblib` 

# predictions = model.predict([[21, 1]]) we comment out this line because we don't want to make predictions we just want to store the model
```
     - to load your joblib file to do predictions
```python
import pandas as pd
from sklearn.tree import DecisionTreeClassifier
from sklearn.externals import joblib

model = joblib.load('music-recommender.joblib') 

predictions = model.predict([[21, 1]])
```
  6. Visualizing a Decision Tree
     - to export our model in the visual format
```python
import pandas ass pd
from sklearn.tree import DecisionTreeClassifier
from sklearn import tree #this let us export our model into graphical method

music_data = pd.read_csv('music.csv')
X = music_data.drop(columns=['genre'])
y = music_data['genre']

model = DecisionTreeClassifier()
model.fit(X, y)

tree.export_graphviz(model, out_file='music-recommender.dot', 
                     feature_names=['age', 'gender'],
                     class_names=sorted(y.unique()),  #y.unique will unique the data y without repeating the data
                     label='all',
                     rounded=True,
                     filled=True)  
``` 
      - next press `Ctrl`+`Enter` to run the code above and it will create the file called `music-recommender.dot` for you
      - to open the file you drag and drop the file into your VS code window
      - to visualize the data in a graph you need to install extension in the VS code
         - type `dot` and select `Graphviz(dot)language support for Visual Studio Code` 
         - after install the extension select the `...` on your top right side and select `Open Preview to the Side`
           and a `binary tree will builded for you` 















