# Week 7 - Functions
## 🔢 Shape Area Calculator
- This Python program allows users to compute the area of squares, rectangles, and circles using functions.
- It demonstrates modular programming, where each calculation is done inside a function that returns a value instead of printing it directly.

- 📌 **Features**
  - ✔️ Functions to compute the area of:  
    - Square → using side length.  
    - Rectangle → using length × width.  
    - Circle → using π × r².
  - ✔️ Uses a loop so the user can repeatedly compute areas of different shapes.
  - ✔️ Input validation → prompts user again if they type an invalid shape.
  - ✔️ The program ends when the user types quit.
  - ✔️ Demonstrates function reusability (square area can be computed via rectangle function).
- 🎯 **Learning Objectives**
  - Define and call functions in Python.
  - Return values instead of printing directly.
  - Use loops and conditionals for user interaction.
  - Apply mathematical formulas for geometric calculations.
  - Demonstrate code reusability (square area via rectangle).
- 🖥️ _Example Run_
```
What shape would you like to find the area? Square, Rectangle or Circle: 
or type 'quit' to stop the program: square
What is the side of the square: 5
The area of the square is 25.00
What shape would you like to find the area? Square, Rectangle or Circle: 
or type 'quit' to stop the program: rectangle
What is the length of the rectangle? 8
What is the width of the rectangle? 3
The area of a rectangle is 24.00
What shape would you like to find the area? Square, Rectangle or Circle: 
or type 'quit' to stop the program: circle
What is the radius of the circle? 4
The area of the circle is 50.27
What shape would you like to find the area? Square, Rectangle or Circle:
or type 'quit' to stop the program: quit
```
## 📝 String Display Functions
- This Python program demonstrates how to use functions to process strings in different ways.
- It defines three functions that take a message as input and display it in regular, uppercase, and lowercase formats.

- 📌 **Features**
  - ✔️ display_regular(message) → prints the message exactly as received.
  - ✔️ display_uppercase(message) → converts the message to uppercase and prints it.
  - ✔️ display_lowercase(message) → converts the message to lowercase and prints it.
  - ✔️ Uses user input so the message can be customized each run.
- 🎯 **Learning Objectives**
  - Define and use functions in Python.
  - Pass arguments to functions.
  - Use built-in string methods like .upper() and .lower().
  - Demonstrate reusability of code for different transformations.

- 🖥️ _Example Run_
```
What is your message? Hello World!

Hello World!
hello world!
HELLO WORLD!

```

## 🌡️ Wind Chill Calculator
- This Python program calculates and displays wind chill values for various wind speeds at a user-specified temperature.
- It supports both Fahrenheit (F) and Celsius (C) inputs, converting Celsius to Fahrenheit if needed.

- 📌 **Features**
  - ✔️ Accepts temperature input in either Fahrenheit or Celsius.
  - ✔️ Converts Celsius to Fahrenheit automatically.
  - ✔️ Computes wind chill using the National Weather Service formula.
  - ✔️ Displays wind chill values for wind speeds from 5 to 60 mph (in steps of 5).
  - ✔️ Validates input and informs the user if the temperature scale is invalid.
- 🎯 **Learning Objectives**
  - Work with functions to perform modular programming.
  - Apply mathematical formulas in Python.
  - Handle user input validation.
  - Demonstrate loops for repeated calculations.
  - Understand unit conversion between Celsius and Fahrenheit.

- 🖥️ _Example Run_
```
What is the temperature? 10
Fahrenheit or Celsius (F/C)? c
At temperature 50.0F, and wind speed 5 mph, the windchill_answer is: 48.22F 
At temperature 50.0F, and wind speed 10 mph, the windchill_answer is: 46.04F
At temperature 50.0F, and wind speed 15 mph, the windchill_answer is: 44.64F
At temperature 50.0F, and wind speed 20 mph, the windchill_answer is: 43.60F
At temperature 50.0F, and wind speed 25 mph, the windchill_answer is: 42.76F
At temperature 50.0F, and wind speed 30 mph, the windchill_answer is: 42.04F
At temperature 50.0F, and wind speed 35 mph, the windchill_answer is: 41.43F
At temperature 50.0F, and wind speed 40 mph, the windchill_answer is: 40.88F
At temperature 50.0F, and wind speed 45 mph, the windchill_answer is: 40.38F
At temperature 50.0F, and wind speed 50 mph, the windchill_answer is: 39.93F
At temperature 50.0F, and wind speed 55 mph, the windchill_answer is: 39.52F
At temperature 50.0F, and wind speed 60 mph, the windchill_answer is: 39.14F
```
