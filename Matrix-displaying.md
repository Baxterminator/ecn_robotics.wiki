This package provide several function for printing elements. This page describe the function to used for matrix display in the output terminal.

![integ_obs](https://user-images.githubusercontent.com/58667575/224541506-0794ac8f-d021-46d0-a70f-612470b31143.png)

This function is located in the _display_ module. To import this function please use:

```python
from robot_analysis.display import print_matrix
```

## Function signature

```python
print_matrix(matrix: np.ndarray, xaxis: list = None, yaxis: list = None, name: str = "", width: int = 11) -> None
```

### Parameters
- **matrix** _< np.ndarray >_ : a ndarray instance that represent the matrix to be shown
- **xaxis** _< list >_ : a list containing the column names
- **yaxis** _< list >_ : a list containing the row names
- **name** _< string >_ : a custom name for the table, by default its name will be "Table X", with X being the number of unnamed table previously shown in the script
- **width** _< int >_ : the width of a column in pixel

### Results
- None