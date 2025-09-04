# Week 5 - Lists
## 🛒 Shopping List Manager
- This is a simple Python shopping list program where users can build a shopping list interactively, view items with indexes, and update items by choosing their index number.

- 📌 **Features**
  - ✅ Accepts multiple shopping list items from the user.
  - ✅ Stops input when the user types quit.
  - ✅ Displays the list twice:
    - Regular display of items.
    - Indexed display (e.g., 0. Milk).
  - ✅ Allows users to replace an item by choosing its index and entering a new item.
  - ✅ Displays the updated list after modification.
- 🎯 **Learning Objectives**
  - Practice while loops for repeated user input.
  - Learn list operations: .append(), .pop(), .insert().
  - Use for loops with indexing (range(len(list))).
  - Apply input validation with quit conditions.
- 🖥️ _Example Run_
```
Please enter the items of the shopping list (type: quit to finish):
Item: milk
Item: rice
Item: sugar
Item: quit

The shopping list is:
Milk
Rice
Sugar

The shopping list with indexes is:
0. Milk
1. Rice
2. Sugar

Which item would you like to change? 0
What is the new item? beans

The shopping list with indexes is:
0. Beans
1. Rice
2. Sugar
```
## 👥 Friends List Program
- This is a simple Python program that allows users to enter the names of their friends into a list. The program keeps asking for names until the user types end, then it displays the full list of friends.

- 📌 **Features**
  - ✅ Accepts multiple friend names from the user.
  - ✅ Stops collecting names when the user types end (case-insensitive).
  - ✅ Ensures "end" is not added to the friends list.
  - ✅ Displays the full list of friends entered by the user.
- 🎯 **Learning Objectives**
  - Practice while loops to repeatedly ask for input.
  - Use lists to store multiple items dynamically.
  - Implement conditional checks to prevent unwanted input ("end") from being stored.
  - Apply for loops to iterate over and display list items.
- 🖥️ _Example Run_
```
Type the name of a friend or type END to stop the loop: John
Type the name of a friend or type END to stop the loop: Mary
Type the name of a friend or type END to stop the loop: Alex
Type the name of a friend or type END to stop the loop: end

Your friends are:
John
Mary
Alex
```
## 🔢 Number List Analyzer
- This is a simple Python program that asks the user for a series of numbers and performs useful calculations on them. The user keeps entering numbers until they type 0, which ends the input process.

- 📌 **Features**
  - ✅ Accepts both positive and negative numbers.
  - ✅ Stores numbers in a list.
  - ✅ Calculates and displays:
    - The list of numbers entered
    - The sum of the numbers
    - The average of the numbers
    - The largest (maximum) number
    - The smallest positive number (closest to zero, but greater than 0)
- 🎯 **Learning Objectives**
  - Practice while loops for continuous input.
  - Work with lists to store numbers dynamically.
  - Use conditionals to check for maximum and minimum values.
  - Perform basic arithmetic operations: sum, average, min, max.
  - Apply filtering logic to find the smallest positive number.
- 🖥️ _Example Run_
```
Enter a list of numbers, type 0 when finished.
Enter a number: 5
Enter a number: 10
Enter a number: -3
Enter a number: 8
Enter a number: 0

The numbers are: [5, 10, -3, 8]
The sum is : 20
The largest number is: 10
The average number is: 5.00
The smallest positive number is: 5

```

## 🛒 Shopping Cart Program
- This is a Python console-based shopping cart system where users can interact with a menu to manage their cart.
- The program allows adding items with prices and quantities, viewing the cart, removing items, computing the total, and quitting the program.

- 📌 **Features**
  - ✅ Add items to the shopping cart with:
    - Item name
    - Price
    - Quantity
  - ✅ View cart contents with details:
    - Item number
    - Price
    - Quantity
    - Total amount per item
  - ✅ Remove items from the cart by selecting their index.
  - ✅ Compute total cost of all items in the cart.
  - ✅ Handles invalid options gracefully (e.g., wrong menu selection or invalid item number).
  - ✅ Keeps showing the menu in a loop until the user chooses to quit.
- 🎯 **Learning Objectives**
  - Practice using while loops for continuous program execution.
  - Work with lists to store related data (items, prices, quantities).
  - Use for loops with indexes for parallel list iteration.
  - Implement basic error handling (invalid menu options, invalid item numbers).
  - Apply arithmetic operations to compute totals dynamically.

- 🖥️ _Example Run_
```
Welcome to the shopping cart option

Please select one of the following: 
1. Add item
2. View cart
3. Remove item
4. Compute total
5. Quit

Please enter an action: 1

What item would you like to add? milk
What is the price of Milk? 2.5
How many quantities of Milk did you want? 3
'Milk' has been added to the cart.

Please select one of the following:
1. Add item
2. View cart
3. Remove item
4. Compute total
5. Quit

Please enter an action: 2
The contents of the shopping cart are:
   Item----------Prices-----Quantities------Amount
1. Milk    -     $2.50     -    3     =    $7.50

Please select one of the following:
1. Add item
2. View cart
3. Remove item
4. Compute total
5. Quit

Please enter an action: 5
Thanks for shopping with us. Goodbye
```
## 👶 Find the Youngest Person
- This is a simple Python program that determines the youngest person from a predefined list of names and ages.

- 📌 **Features**

  - Takes a predefined list of people in the format:
```
"Name Age"
```
  - Splits each entry into name and age.
  - Compares ages to find the youngest person.
  - Prints the youngest person's name and age.
- 🎯 **Learning Objectives**
  - Practice working with lists in Python.
  - Use string splitting to separate names and ages.
  - Learn how to compare values to find the minimum.
  - Store and update values inside a loop.
- _Example Run_
```
python
people = [
    "Stephanie 36",
    "John 29",
    "Emily 24",
    "Gretchen 54",
    "Noah 12",
    "Penelope 32",
    "Michael 2",
    "Jacob 10"
]
```
  - Output
```
The youngest person is Michael and the age is 2
    
