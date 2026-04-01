# 📊 Task 02: Data Cleaning and Preparation

## 📌 Objective

The objective of this task is to perform data cleaning on a dataset by handling missing values, removing duplicates, and converting data types using Python.

---

## 🛠️ Tools Used

* Python 🐍
* Pandas Library
* Visual Studio Code (VS Code)

---

## 📂 Dataset

* Dataset used: **Global Superstore Dataset**
* File format: CSV

---

## 🚀 Steps Performed

### 1. Import Library

Imported the Pandas library to work with data.

### 2. Load Dataset

Loaded the dataset into Python using `read_csv()`.

### 3. Explore Data

* Viewed first 5 rows using `head()`
* Checked structure using `info()`

### 4. Handle Missing Values

* Checked missing values using `isnull().sum()`
* Removed missing values using `dropna()`

### 5. Remove Duplicates

* Removed duplicate rows using `drop_duplicates()`

### 6. Convert Data Types

* Converted the **Order Date** column into datetime format

### 7. Save Cleaned Data

* Saved the cleaned dataset as a new CSV file

---

## 💻 Code

```python
import pandas as pd

df = pd.read_csv("Global_Superstore.csv")

df = df.dropna()
df = df.drop_duplicates()

if 'Order Date' in df.columns:
    df['Order Date'] = pd.to_datetime(df['Order Date'])

df.to_csv("Cleaned_Data.csv", index=False)
```

---

## ▶️ How to Run (VS Code)

1. Open the project folder in VS Code
2. Place `Global_Superstore.csv` in the same folder
3. Create a Python file (e.g., `task02.py`)
4. Paste the code
5. Run the file using terminal:

```
python task02.py
```

---

## ✅ Output

* Cleaned dataset saved as **Cleaned_Data.csv**

---

## 📌 Conclusion

The dataset was successfully cleaned by removing missing values and duplicates, and by converting data types. This improves the quality of data for further analysis## 🙌 Author

* Your Name
