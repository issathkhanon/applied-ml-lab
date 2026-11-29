# Applied ML Lab

A hands-on machine learning course in Python. Each lesson explains one idea with a small example, then repeats that idea on a data file.

Open the notebooks in order and run the cells from top to bottom. The markdown before each cell is the explanation. The code cell is the demonstration.

## Unit 1: Data Analysis Foundations

Folder: `labs/01_data_analysis_foundations/`

| Order | Notebook | What you learn |
| --- | --- | --- |
| 1 | `01_numpy_array_basics.ipynb` | Arrays, shape, reshape, indexing, slicing, and vectorized maths |
| 2 | `02_pandas_dataframe_basics.ipynb` | Series, DataFrames, selection, filters, grouping, joins, then a CSV |
| 3 | `03_data_cleaning_and_preprocessing.ipynb` | Missing values, messy text, dates, duplicates, then a messy orders file |
| 4 | `04_data_visualization.ipynb` | Line, bar, histogram, scatter, box, density, and heatmap charts |

### 1. NumPy Array Basics

File: `labs/01_data_analysis_foundations/01_numpy_array_basics.ipynb`

This lesson uses numbers written in the notebook. It does not read a CSV.

- Turn a Python list into a NumPy array
- Read `ndim`, `shape`, `size`, and `dtype`
- Build a two-dimensional array and reshape it
- Create arrays with `arange`, `ones`, `zeros`, and `eye`
- Select one value or a slice
- Update a copy of an array
- Add, compare, and filter values without a loop
- Center scores around their average

### 2. Pandas DataFrame Basics

File: `labs/01_data_analysis_foundations/02_pandas_dataframe_basics.ipynb`

The first examples are a Series and a four-row table. `students.csv` is used only after those steps.

- Build a Series from a list and from a dictionary
- Build a DataFrame from columns and from rows
- Inspect shape, column names, data types, and `describe`
- Select columns and cells with `loc`, `iloc`, `at`, and `iat`
- Add a column and drop a column
- Filter and sort rows
- Group rows and calculate an average
- Join two small tables with an inner join and an outer join
- Repeat the same steps on `students.csv`

`students.csv` has 24 students, four cities, and three subjects. Columns: `student_id`, `name`, `age`, `city`, `subject`, `score`, `passed`.

### 3. Data Cleaning and Preprocessing

File: `labs/01_data_analysis_foundations/03_data_cleaning_and_preprocessing.ipynb`

Each cleaning problem is shown on a tiny table first. `customer_orders_dirty.csv` is the practice file after that.

- Find and fill missing values
- Make city and status text consistent with `strip` and `title`
- Convert numbers and dates to the right type
- Find and remove duplicate rows
- Inspect the messy orders file before changing it
- Clean text, fill missing numbers, parse dates, and drop repeated orders
- Check the result, then summarize it

`customer_orders_dirty.csv` has 25 orders with missing values, inconsistent labels, a mixed date format, a zero amount, and repeated order facts. Columns: `order_id`, `customer_name`, `city`, `age`, `order_amount`, `category`, `order_date`, `payment_status`.

### 4. Data Visualization

File: `labs/01_data_analysis_foundations/04_data_visualization.ipynb`

The first charts use short Python lists. `cafe_sales.csv` is used when a chart needs several columns.

From lists, using Matplotlib:

- A line plot, a styled line, and two lines on one chart
- A bar chart for categories
- A histogram for one set of numbers
- A scatter plot for two number columns

From `cafe_sales.csv`, using seaborn:

- Scatter plot of units and revenue
- Line plot of daily revenue by shift
- Bar plot of average units by item and shift
- Box plot of the spread inside each item
- Histogram with a density curve
- Separate density curves for each item
- Correlation heatmap for the numeric columns

`cafe_sales.csv` has 36 rows: 6 days, 2 shifts, and 3 items. Columns: `date`, `day`, `shift`, `item`, `units`, `revenue`, `rating`.

## Lesson Files

```text
labs/01_data_analysis_foundations/
├── 01_numpy_array_basics.ipynb
├── 02_pandas_dataframe_basics.ipynb
├── 03_data_cleaning_and_preprocessing.ipynb
├── 04_data_visualization.ipynb
├── students.csv
├── customer_orders_dirty.csv
└── cafe_sales.csv
```

## How to Study

1. Start with `01_numpy_array_basics.ipynb`.
2. Read the markdown, then run the code cell under it.
3. Use the "Try this" section at the end of each notebook before moving on.
4. Keep the notebook's folder as the working directory when you run it, so the CSV paths resolve.
