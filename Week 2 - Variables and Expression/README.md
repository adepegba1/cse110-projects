# Week 2 - Variables and Expression
## 🔢 Area Calculator
- This is a beginner-friendly Python program that calculates the area of basic geometric shapes:
  - A Square
  - A Rectangle
  - A Circle
- The program asks the user for the necessary dimensions and outputs the calculated area with proper formatting.
  - 📌 **Features**
    - Accepts user input for dimensions
    - Performs area calculations for:
      - Square → side × side
      - Rectangle → length × width
      - Circle → π × r² (using the math module)
    - Displays results with formatted decimal precision
  - 🛠️ **Technologies Used**
    - Python 3
    - math module (for π constant)
  - 🎯 **Purpose**
    - This project demonstrates:
      - Handling user input and type conversion (float)
      - Performing arithmetic operations
      - Using Python’s math library
      - Formatting output to specific decimal places with f-strings
  - 🚀 How It Works
    - _Example Run:_
```
What is the length of a side of the square? 5
The area of the square is: 25.0

What is the length of rectangle? 7
What is the width of the rectangle? 3
The area of the rectangle is: 21.0

What is the radius of the circle? 4
The area of the circle is: 50.27
```
## 🧾 Meal Price Calculator
- This Python program computes the total price of a meal (for children, adults, and drinks), adds sales tax, and calculates the change after payment.
- It simulates a restaurant billing system, making it useful for learning basic arithmetic, user input handling, and formatted financial calculations.
  - 📌 **Features**
    - Takes user input for:
      - Child meal price
      - Adult meal price
      - Drink price
      - Number of children & adults
      - Sales tax rate
      - Customer payment amount
    - Calculates:
      - Subtotal
      - Sales tax
      - Total cost
      - Customer change
      - Uses f-string formatting to display results with 2 decimal places.
  - 🛠️ **Technologies Used**
    - Python 3
  - 🎯 **Purpose**
    - This project demonstrates:
      - Handling different data types (float for money, int for quantities)
      - Performing real-world calculations
      - Formatting financial outputs correctly
      - Basic cash register logic (subtotal → tax → total → change)
  - 🚀 _Example Run_
```
What is the price of a child's meal? 6.5
What is the price of an adult's meal? 10
What is the price of drinks? 2
How many children are there? 2
How many adults are there? 3

Subtotal: $53.00

What is the sales tax rate? 8
Sales Tax: $4.24
Total: $57.24

What is the payment amount? 60
Change: $2.76
```
## 📝 Beginner Python Exercises
- This project contains simple Python programs that demonstrate handling user input, performing calculations, and displaying formatted outputs.
- It is ideal for practicing basic programming concepts like variables, data types, arithmetic operations, and string formatting.
  - 📌 **Features**
    - Age Calculator
      - Prompts for the user’s age.
      - Calculates and displays how old they will be on their next birthday.
    - Egg Carton Calculator
      - Asks for the number of egg cartons.
      - Assumes each carton holds 12 eggs and displays the total.
    - Cookie Distribution
      - Prompts for the number of cookies and people.
      - Divides cookies evenly to determine how many each person gets.
    - Temperature Converter
      - Converts temperature from Fahrenheit → Celsius.
      - Displays the result with 1 decimal place precision.
  - 🎯 **Purpose**
    - This project demonstrates:
      - Working with user input (int, float, string)
      - Performing arithmetic calculations
      - Using f-strings for formatted output
      - Debugging common mistakes (e.g., =+ vs +=)
  - 🚀 _Example Run_
```
How old are you? 20
On your next birthday, you will be 21

How many egg cartons do you have? 2  
You have 24 eggs.

How many cookies do you have? 15
How many people are there? 4
Each person may have 3.75 cookies
     
What is the temperature in Fahrenheit? 100
The temperature is Celsius is 37.8 degrees.

```
