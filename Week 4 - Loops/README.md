# Week 4 - Loops
## 🔁 For Loop Practice in Python
- This Python program demonstrates different uses of for loops to iterate over lists, number ranges, and custom sequences. It’s a beginner-friendly exercise for understanding iteration in Python.

- 📌 **Features**
  - Iterates through a list of colors and prints each on a new line.  
  - Prints the numbers 1–8 using a for loop.  
  - Prints the even numbers from 2 to 20 using step values in range().
- 🎯 **Learning Objectives**
  - Understand how to use for loops in Python.
  - Learn to iterate through lists and ranges.
  - Practice controlling loop steps with the range(start, stop, step) function.
## 🎲 Guess My Number Game
- This is a simple Python game where the computer randomly selects a number, and the player tries to guess it. After each guess, the program provides hints until the correct number is guessed.

- 📌 **Features**  
  - Generates a random number between 1 and 100.  
  - Provides hints if the guess is too high or too low.  
  - Tracks the number of attempts it takes the player to guess correctly.  
  - Allows the user to replay the game multiple times.  
  - Clean exit with a farewell message.
    
- 🎯 **Learning Objectives**
  - Practice with loops (while) in Python.
  - Use of the random module for generating random numbers.
  - Handling user input and conditions.
  - Implementing replay logic in a game loop.
- ▶️ _Example Gameplay_
```
What is your guess: 50
Guess lower number
What is your guess: 25
Guess higher number
What is your guess: 30
You guessed it!
It took you 3 guesses
Would you like to play again (yes/no)? no
Thank you for playing. Goodbye.
```
## 🔡 Favorite Letter Word Highlighter
- This program allows users to interact with a pre-programmed word and see how their favorite letter is highlighted and then hidden. It demonstrates how to work with loops, conditionals, and string manipulation in Python.

- 📌 **Features**
  - Asks the user for their favorite letter.  
  - Loops through the programmed word (commitment).  
  - Prints the favorite letter in uppercase while all others remain in lowercase.  
  - On a second pass, it hides the favorite letter by replacing it with _ while showing the rest in lowercase.
    
- 🎯 **Learning Objectives**
  - Practice with for loops.
  - Learn string comparison while ignoring case.
  - Explore string transformation (uppercase, lowercase, hiding with _).
  - Develop interactive console programs.
```
What is your favourite letter? m
coMMitMent
co__it_ent
```
## 🔁 While Loop Practice in Python
- This project contains two simple programs that demonstrate the use of while loops to handle user input and repeated actions until conditions are met.

- 📌 **Features**
  - Positive Number Checker
    - Continuously prompts the user to enter a positive number (>= 0).
    - If the user enters a negative number, the program informs them and asks again.
    - Stops once a valid positive number is entered and displays it.
  - Candy Request Simulation
    - Simulates a child asking their parent for candy.
    - Keeps asking "May I have a candy?" until the user answers "yes".
    - Once "yes" is entered, the program ends with "Thank you.".
      
- 🎯 **Learning Objectives**
  - Understand how while loops work in Python.
  - Practice input validation by checking conditions before accepting values.
  - Learn how to simulate repetitive interactions until a condition is satisfied.
- ▶️ _Example Run_
  - Positive Number Checker:
```
Please type a positive number: -5
Sorry that is a negative number. Please try again.
Please enter a positive number: -2
Sorry that is a negative number. Please try again.
Please enter a positive number: 10
The number is : 10
```
  - Candy Request Simulation:
```
May I have a candy? no
May I have a candy? not yet
May I have a candy? yes
Thank you.
```
## 🔤 Word Guessing Game
- This is an interactive word guessing game in Python where the player tries to guess a secret word. After each guess, the program gives hints to help the player get closer to the answer. The game continues until the correct word is guessed, then asks if the player would like to play again.

- 📌 **Features**
  - ✅ Randomly selects a secret word from categories:
    - Animals 🐶
    - Countries 🌍
    - Colours 🎨
  - ✅ Displays underscores (_) representing the hidden word length.
  - ✅ User guesses until the word is correctly identified.
  - ✅ Provides hints for each guess:
  - _ (underscore) → letter not in the word
  - lowercase letter → letter in the word, but wrong position
  - UPPERCASE letter → letter in the correct position
  - ✅ Validates guess length (must match secret word’s length).
  - ✅ Tracks and displays number of attempts.
  - ✅ Option to play again after winning.
    
- 🎯 **Learning Objectives**
  - Understand while loops for repeated gameplay.
  - Use string manipulation and indexing for hints.
  - Practice random selection with Python’s random.choice.
  - Learn input validation and user interaction in a game loop.
- 🖥️ _Example Run_
```
Welcome to the word guessing game!
What choice did you want to guess name: animal, country, colour: colour

Your guess is _ _ _ 
What is your guess? 
blue
Sorry, the guess must have the same number of letters as the secret word

Your guess is _ _ _ 
What is your guess?
red
Your guess hint is RED

You won! The word was Red
Number of guesses is 2

Would you like to play again(yes/no)?: no
Thank you for playing!!!
```
