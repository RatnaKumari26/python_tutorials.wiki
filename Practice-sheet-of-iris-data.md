```python
import pandas as pd
# read the data
df=pd.read_csv("/Users/ratnakumari/Downloads/ds/data_science/iris.csv")
df.head()
# To know how many rows and columns in the data use
df.shape
# To know the columns in data.
df.columns
# Head is to know first top entires.
df.head(5)
#Also we place any number did how many entires we want.
# tail is to know last entires.
df.tail(5)
# Find values column here is a example.
df['sepal_length'].values
# Mean of the column
df['sepal_length'].mean()
# median of the column
df['sepal_length'].median()
# standard deviation of the column
df['sepal_length'].std()
# describing a column gives a statistical data.
df['sepal_length'].describe()
# datatype of column
df.dtypes
# Create a new column petal_area which is to equal multipy of petal_length and petal_width
df['petal_area']=df['petal_length']*df['petal_width']
df.head()
# To count the values in a column
df['species'].value_counts()
#Indexing
df.index
#single indexing
setosa=df[df["species"]=="virginica"]
setosa.shape
#multi indexing
sepal_length_mean = df["sepal_length"].mean()
setosa_gt_mean = df[(df["species"] == "virginica")]
setosa_gt_mean.shape, sepal_length_mean
# row and column selection
petal_width = df[["species", "petal_width"]]
petal_width.head()
##row_selection
row_sel = df.iloc[30:50,:] 
row_sel
## column selcection
petal_column = df.iloc[:,2:5]
petal_column.head(),petal_column.shape
```
