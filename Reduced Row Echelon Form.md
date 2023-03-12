This package provide a function to compute the reduced row echelon form of a matrix. 

It's located in the _math_ module. To import this function please use:

```python
from robot_analysis.math import ech_red
```

## Function signature

```python
ech_red(matrix: np.ndarray, show_step=False) -> numpy.ndarray
```

### Parameters
- **matrix** _< np.ndarray >_ : a ndarray instance that represent the matrix the computation will be based on
- **show_step** _< boolean >_ : whether the steps of the computation should be printed to the output

### Results
- _< np.ndarray >_ : a ndarray instance representing the corresponding reduced row echelon form of the given matrix