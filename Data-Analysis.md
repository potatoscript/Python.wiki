# **📊 Data Analysis with Python – A Complete Guide 🚀**  

Data analysis is the process of **cleaning, transforming, and interpreting data** to gain insights. Python provides powerful libraries like **Pandas, NumPy, and Matplotlib** to make data analysis easy and efficient.  

---

## **📌 1. Installing Required Libraries**  

Before we start, install the necessary libraries:  

```sh
pip install pandas numpy matplotlib seaborn
```

✅ Now you're ready to analyze data! 🚀  

---

## **📌 2. Loading & Exploring a Dataset**  

### **✅ Step 1: Import Required Libraries**  
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### **✅ Step 2: Load a Sample Dataset**  
```python
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv")
```

### **✅ Step 3: Display the First Few Rows**  
```python
print(df.head())
```
✔ This dataset contains restaurant **bill amounts, tips, gender, and day of the week**.  

---

## **📌 3. Exploring Data**  

### **✅ Step 1: Check Data Information**  
```python
print(df.info())  # Check data types & missing values
```

### **✅ Step 2: Get Summary Statistics**  
```python
print(df.describe())  # Mean, median, min, max, etc.
```

### **✅ Step 3: Check for Missing Values**  
```python
print(df.isnull().sum())  # Count missing values in each column
```

---

## **📌 4. Data Cleaning & Preprocessing**  

### **✅ Handling Missing Values**  
```python
df = df.dropna()  # Remove missing values
```

### **✅ Handling Duplicates**  
```python
df = df.drop_duplicates()
```

### **✅ Changing Data Types**  
```python
df["day"] = df["day"].astype("category")  # Convert categorical data
```

---

## **📌 5. Data Visualization**  

### **✅ Histogram (Distribution of Total Bill)**  
```python
df["total_bill"].hist(bins=20)
plt.show()
```

### **✅ Scatter Plot (Bill vs. Tip Amounts)**  
```python
sns.scatterplot(x=df["total_bill"], y=df["tip"])
plt.show()
```

### **✅ Box Plot (Comparing Tips by Gender)**  
```python
sns.boxplot(x="sex", y="tip", data=df)
plt.show()
```

---

## **📌 6. Grouping & Aggregations**  

### **✅ Finding Average Tip by Day**  
```python
avg_tip_per_day = df.groupby("day")["tip"].mean()
print(avg_tip_per_day)
```

### **✅ Finding Maximum Bill by Gender**  
```python
max_bill = df.groupby("sex")["total_bill"].max()
print(max_bill)
```

---

## **📌 7. Filtering Data**  

### **✅ Find Large Bills (Greater than $30)**  
```python
high_bills = df[df["total_bill"] > 30]
print(high_bills)
```

### **✅ Find Female Customers Who Tipped More than $5**  
```python
big_tippers = df[(df["sex"] == "Female") & (df["tip"] > 5)]
print(big_tippers)
```

---

## **📌 8. Correlation Analysis**  

### **✅ Find Relationship Between Columns**  
```python
print(df.corr())
```

### **✅ Visualizing Correlations**  
```python
sns.heatmap(df.corr(), annot=True, cmap="coolwarm")
plt.show()
```
✔ **Tip and Total Bill** are highly correlated!  

