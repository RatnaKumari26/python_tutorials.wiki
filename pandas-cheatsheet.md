```python 
import pandas as pd
```
- Read the data using `pd.read_csv`
- We can store our data in `Series` and `DataFrame`.
- none is an object known as `nan`.
- Here we call datatypes as `dtype`.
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
- 