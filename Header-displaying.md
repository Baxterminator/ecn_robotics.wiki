This package provide several function for printing elements. This page describe the function to used for header display in the output terminal.

![header](https://user-images.githubusercontent.com/58667575/224541911-0a690ded-6e85-4f26-8a2e-f9fc8efdf761.png)
<p align="center" style="color: #999999; margin: 0; padding: 0;">Example of a header<br> See <a href="#Example">below</a> for the code</p>

This function is located in the _display_ module. To import this function please use:

```python
from robot_analysis.display import print_header
```

## Function signature

```python
print_header(txt: str or list, width: int = 120) -> None
```

### Parameters
- **txt** _< string | list >_ : the text to print
	- if a string is given, it will print a single line
	- if a list is given, each element will be print on a new line
- **width** _< int >_ : the width of the whole header in pixel

### Results
- None

## Example
Here is the code for the example image:
```python
from robot_analysis.display import print_header

print_header(txt=[
				  "2R Robot groups identification script",
				  "Code by Côte Geoffrey - 2023"
])

# ... the rest of you program ...
```