```python 
import pandas as pd
```
- Read the data using `pd.read_csv`
```python
df = pd.read_csv("file.csv")
print(df.shape)
> [out]
```
- We can store our data in `Series` or `DataFrame`.
- none is an object known as `nan`.
- to understand the type of a column use `dtype`.
- `iloc` is row indicates row index.
- `loc` is columns indicates column index.
- While transposing the data use `T`.
- To delete a row use `drop` or `del`.
- Add columns using `rename`.
- `dropna` will remove all the rows which has `NaN` values. 
- Also, We can set column as index we want then `reset_index`.
- To know the value unique use `column.unique`.
- To check the missing values,through `isnull` boolean.
- After using `dropna` to fill nan values use `fillna`.
- `replace` is used fill the value which we want ,Also we can replace using `to_replace` and `value`.
- Using `merge` we can add dataframes.
##### Groupby
- groupby() is a function to split the data into seperate groups to perform better analysis.
- Aggregation methods: Many data points into an aggregated statistic about those data points, 
An example is to take the sum, mean, or median of 10 numbers, where a result is just a single number.
- Filter methods come back to you with a subset of the original DataFrame.Same as we use filter()
#### scale 
- The percentage or grades are known as scale
- They are different type of scales:
- ratio scale-->units are equally spaced, mathmatical operations are valid.Ex=height or weight
- interval scale-->units are equally spaced,but thier is no true zero.
- ordinal scale-->order of units are import,but not evenly spaced.Ex=grades A+,A-
- nominal scale-->categories of data,but categorie have no order one another.

