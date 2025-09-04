# Week 3 - Decisions
## 🏦 Loan Qualification Program
- This Python program determines whether a user qualifies for a loan based on their responses to key financial factors.
- The decision is made through a set of nested conditional statements that evaluate:
  - Loan amount
  - Credit history
  - Income
  - Down payment
- 📌 **How It Works**
  - The user rates the following (from 1–10):
    - Loan size
    - Credit history
    - Income level
    - Down payment
  - The program then evaluates the responses using the following rules:
    - Large loans (≥ 5):
      - Approved if credit history ≥ 7 and income ≥ 7
      - Approved if either credit history ≥ 7 or income ≥ 7 AND down payment ≥ 5
      - Otherwise, rejected
    - Smaller loans (< 5):
      - Rejected if credit history < 4
      - Approved if income ≥ 7 or down payment ≥ 7
      - Approved if both income ≥ 4 and down payment ≥ 4
      - Otherwise, rejected
- 🎯 **Concepts Demonstrated**
  - Conditional logic (if, elif, else)
  - Nested decision-making
  - User input handling
  - Logical operators (and, or)
  - f-strings for clean output formatting
- 🚀 _Example Run_
```
You are to rate the following question from 1-10
How large is the loan? 6
How good is your credit history? 8
How high is your income? 6
How large is your down payment? 5
Loan: 6, credit history: 8, income: 6, down payment: 5, Decision: Yes

```
## 🌲 Adventure Quest – Text-Based Game
- This is a simple text-based adventure game written in Python. The player is presented with different scenarios and must make choices to progress. Each decision affects the outcome of the story, and some choices lead to treasure, while others end the game.

- 🎮 **How to Play**
  - The game starts at the entrance of a mysterious forest.  
  - You will be presented with options (e.g., LEFT or RIGHT).  
  - Type your choice (not case-sensitive) and press Enter.
  - The story unfolds depending on your decisions.
  - Wrong inputs immediately end the game.  
  - You can quit anytime by typing QUIT.

- 🛠 **Features**
  - ✔️ Multiple branching storylines
  - ✔️ Treasure hunt outcomes
  - ✔️ Case-insensitive input (left, LEFT, or Left all work)
  - ✔️ Quit anytime with QUIT

```
You find yourself at the entrance of a mysterious forest. The path splits in two directions.
Type LEFT to take the path to the left or RIGHT to take the path to the right
Your direction? LEFT or RIGHT: left

You encounter a sparkling stream blocking your way
Type CROSS to attempt to cross the stream or FOLLOW to follow the stream downstream
or QUIT to quit the game
What do you want to do? CROSS or FOLLOW or QUIT: cross

The stream is deeper than it looks and you struggle to cross.
Type SWIM to swim across or TURN BACK to turn back and find another way
or QUIT to quit the game

```
## 🎓 Grade Evaluation Program
- This Python program takes a numerical grade as input and evaluates it according to a grading system with modifiers (+ and -). The program assigns the correct letter grade (A, B, C, D, F) based on percentage ranges and provides modifiers depending on the last digit of the grade.

- 📌**Features**
  - Accepts a grade percentage from the user.
  - Assigns a letter grade (A, B, C, D, or F).
  - Adds + or - based on the last digit of the grade:
    - >= 7 → +
    - < 3 → -
  - Displays whether the student passes or fails the course.

- 🧮 **Grading Scale**
  - A: 90–100
  - B: 80–89
  - C: 70–79
  - D: 60–69
  - F: Below 60
- Example run
```
Enter your grade: 88
B+
You pass the course with 88%

```
