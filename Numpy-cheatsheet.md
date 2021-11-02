- `import numpy as np`
- Numpy is a Numerical python library.
- We can print an image, for example.
```python
from PIL import Image
from IPython.display import display
im=Image.open('file name')
display(im)
```
- Also we can modify the image through an array.
- Here we to print data,we use `genfromtxt` is a function and it it seperated by `delimiter`.
- To open a file and read
```python
with open("file name") as file:
    wiki=file.read()
wiki
```
- `\w`Any word character
- `a.`for a single character
- `a\d` for any digit
- `\s` for any whitespace

