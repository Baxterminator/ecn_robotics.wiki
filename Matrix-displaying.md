This package provide several function for printing elements. This page describe the function to used for matrix display in the output terminal.

![integ_obs](https://user-images.githubusercontent.com/58667575/224541506-0794ac8f-d021-46d0-a70f-612470b31143.png)
<p align="center" style="color: #999999; margin: 0; padding: 0;">Example of a shown matrix<br> See <a href="#Example">below</a> for the code</p>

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
- 
## Example
Here is the code for the example image:
```python
from robot_analysis.display import print_matrix

M = ... # Define your matrix here

print_matrix(matrix=M,
			 name="Obs ER",
			xaxis=["zz1", "mx1", "m1", "Ia1", "zz2", "mx2", "m2", "Ia2", "Fs1", "o1", "Fv1", "Fs2", "o2", "Fv2"],
			yaxis=[f"i" in range(1, 15)]
)

# ... the rest of you program ...
```