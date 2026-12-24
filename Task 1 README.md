# Menu-Driven Unit Converter

## Project Overview

This project develops a menu-driven Python application that converts temperatures, distances and weights. The conversion logic is separated into reusable functions, while the menu handles user input and displays formatted results.

## Objectives

- Implement Celsius-to-Fahrenheit conversion.
- Implement kilometres-to-miles conversion.
- Implement kilograms-to-pounds conversion.
- Create reusable conversion functions.
- Display results rounded to two decimal places.
- Handle blank, non-numeric and invalid menu inputs.
- Test the implementation using the supplied `check_converter.py` script.

## Tools and Technologies

- Python 3.
- Python standard library.
- `check_converter.py` validation script.

## Conversion Functions

The application should implement the following functions:

- `celsius_to_fahrenheit(value)`
- `km_to_miles(value)`
- `kg_to_pounds(value)`

Each function accepts a numeric value and returns the converted numeric result.

## Project Workflow

1. Implement the three conversion functions.
2. Create a menu that allows users to select a conversion.
3. Request the required numeric input.
4. Validate the input before performing the conversion.
5. Display the converted result rounded to two decimal places.
6. Handle blank input, text input and invalid menu choices.
7. Run the supplied `check_converter.py` script.
8. Correct any failed checks and rerun the script.
9. Record the final test output.

## Evaluation

The application is evaluated using the supplied checker script and by testing valid and invalid inputs. The conversion functions should return numeric values and should work independently of the menu interface.

## Expected Outcome

A functional menu-driven unit converter with three reusable conversion functions, formatted results and appropriate input validation.

## Author

M. Ayshwarya
