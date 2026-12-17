<div align="center">

# 📊 Pandas Analyzer & Data Visualization

### Sales Data Analysis Program using Python, Pandas & Data Visualization

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)

**Load • Explore • Analyze • Visualize**

</div>

---

## 📌 About the Project

**Pandas Analyzer & Data Visualization** is a Python project developed in Jupyter Notebook. It allows users to load a sales dataset, explore its contents, perform DataFrame operations, handle missing data, generate descriptive statistics, and create visualizations through a menu-driven program.

## 🎯 Project Objectives

- Load a CSV sales dataset.
- Explore rows, columns, data types, and basic information.
- Perform DataFrame operations.
- Identify and handle missing values.
- Generate descriptive statistical summaries.
- Create and save data visualizations.

## ✨ Main Features

| Feature | Description |
|---|---|
| 📂 Load Dataset | Load a CSV file by entering its path |
| 🔎 Explore Data | Display first/last rows, column names, data types, and basic info |
| 🧮 DataFrame Operations | Perform operations on the dataset |
| 🧹 Handle Missing Data | Display, fill, drop, or replace missing values |
| 📊 Descriptive Statistics | Generate statistical summaries |
| 📈 Data Visualization | Create plots from selected dataset columns |
| 💾 Save Visualization | Save a generated plot as an image |
| 🚪 Exit | Close the program safely |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 📁 Project Structure

```text
Pandas-Analyzer-Data-Visualization/
│
├── Pandas_Analyzer.ipynb
├── data/
│   └── sales_data.csv
├── scatter_plot.png
└── README.md
```

*Your actual folder and file names may vary. In the program, enter the correct path to your CSV file.*

## ▶️ How to Run

1. Open Jupyter Notebook.
2. Open `Pandas_Analyzer.ipynb`.
3. Run the notebook cells in order.
4. When the main menu appears, enter the required option.
5. To load the dataset, enter its CSV path (for example, `data/sales_data.csv`).
6. Follow the on-screen prompts to explore, analyze, and visualize the data.

## 🖥️ Sample Program Output

The following console-style examples are based on the outputs shown while running the project.

### 1. Load Dataset & Main Menu

```text
Enter your choice: 1

== Load Dataset ==
Enter the path of the dataset (CSV file):
data/sales_data.csv
Dataset loaded successfully!

========== Data Analysis & Visualization Program ==========
Please select an option:
1. Load Dataset
2. Explore Data
3. Perform DataFrame Operations
4. Handle Missing Data
5. Generate Descriptive Statistics
6. Data Visualization
7. Save Visualization
8. Exit
===========================================================
```

### 2. Explore Data – First 5 Rows

```text
Enter your choice: 2

== Explore Data ==
1. Display the first 5 rows
2. Display the last 5 rows
3. Display column names
4. Display data types
5. Display basic info

Enter your choice: 1

   SalesID    Product       Region       Sales   Year
0      101    Product A    North          500    2023
1      102    Product B    East           600    2023
2      103    Product C    West Coast     700    2023
3      104    Product D    South          800    2023
4      105    Product E    Central        550    2023
```

*The terminal screenshot shows these columns and records; additional columns may be present outside the visible screen area.*

### 3. Handle Missing Data

```text
Enter your choice: 4

== Handle Missing Data ==
1. Display rows with missing values
2. Fill missing values with mean
3. Drop rows with missing values
4. Replace missing values with a specific value

Enter your choice: 1

No missing values found in the dataset!
```

### 4. Data Visualization – Scatter Plot

```text
Enter your choice: 6

== Data Visualization ==
1. Bar Plot
2. Line Plot
3. Scatter Plot
4. Pie Chart
5. Histogram
6. Stack Plot

Enter your choice: 3

== Scatter Plot ==
Enter x-axis column name: Sales
Enter y-axis column name: Year
Generating scatter plot...
Scatter plot displayed successfully!
```

### 5. Save Visualization

```text
Enter your choice: 7

== Save Visualization ==
Enter file name to save the plot (e.g., scatter_plot.png):
scatter_plot.png

Visualization saved as scatter_plot.png successfully!
```

### 6. Exit Program

```text
Enter your choice: 8

Exiting the program. Goodbye!
```

## 📈 Visualizations Included

The project provides the following six plot options:

| Plot | Purpose |
|---|---|
| Bar Plot | Compare values across categories |
| Line Plot | Display trends |
| Scatter Plot | Explore the relationship between two columns |
| Pie Chart | Show category proportions |
| Histogram | Display the distribution of values |
| Stack Plot | Compare cumulative values |

## 🧠 Concepts Practised

- Reading CSV files using Pandas
- Exploring DataFrames
- Selecting and working with columns
- DataFrame operations
- Detecting and handling missing values
- Descriptive statistics
- Creating plots using Python libraries
- Saving visualizations as image files
- Building a menu-driven program

## 👨‍💻 Author

**Prince Shah**

## 👨‍🏫 Guided By

**Girish Gondaliya**

## 🙏 Acknowledgement

I would like to express my sincere gratitude to **Girish Gondaliya** for the guidance and support throughout this project.

---

<div align="center">

**PR. 9 – Pandas Analyzer & Data Visualization**

*Made with Python, Pandas & Jupyter Notebook* 💙

</div>
