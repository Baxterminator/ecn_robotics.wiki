This package provide several function for printing elements. This page describe the function to used for choice display in the output terminal.

![header](https://user-images.githubusercontent.com/58667575/224541911-0a690ded-6e85-4f26-8a2e-f9fc8efdf761.png)
<p align="center" style="color: #999999; margin: 0; padding: 0;">Example of a header<br> See <a href="#Example">below</a> for the code</p>

This function is located in the _display_ module. To import this function please use:

```python
from robot_analysis.display import print_choices
```

## Function signature

```python
print_choices(choices: dict) -> int
```

### Parameters
- **choices** _< dict >_ : a dictionnary mapping result values to a choice

### Results
- _< int >_ : the result value corresponding to the choice made by the user

## Example
Here is the code for the example image:
```python
from robot_analysis.display import print_choices

r_value = print_choices({
	1: 
})

# ... the rest of you program ...
```