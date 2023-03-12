This package provide several function for printing elements. This page describe the function to used for choice display in the output terminal.

<p align="center" style="padding-bottom:0; margin-bottom: 0;">
<img src="https://user-images.githubusercontent.com/58667575/224542708-97f0583b-e594-4618-bc36-2390a9a27f63.png" alt="choices"/>
</p>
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
	1: "Random position, velocity and acceleration",
	2: "Sinusoid position",
	6: "Noised Sinusoid position (no filtering)",
	7: "Noised Sinusoid position (butterworth)",
	10: "Real values from file"
})

# If the user entered 4 for example, 
# then r_value = 7

# ... the rest of you program ...
```