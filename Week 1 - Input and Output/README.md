# Week 1 - Input and Output
## 💳ID Badge Generator
  - This project is a simple Python program that simulates the process of creating an ID badge such as a student ID or work badge.
  - It demonstrates user input handling, string formatting, and output styling in Python.
    - 📌 **Features**
      - Collects personal details from the user:
      - First & last name
      - Email address
      - Phone number
      - Job title
      - ID number
    - **Formats the information consistently**:
      - Last name in uppercase
      - First name capitalized
      - Job title properly title-cased
      - Email address always in lowercase
      - Outputs the information in a neatly designed badge format.    
    - 🛠️ **Technologies Used**
      - Python 3 (built-in functions only, no external libraries)
    - 🎯 **Purpose**
      - This project is designed to:
      - Practice Python string methods (upper(), capitalize(), title(), lower())
      - Learn how to collect and format user input
      - Show a simple real-world application of Python programming basics
    - 🚀 **How It Works**
      - The program asks the user for their details one by one and then prints a formatted ID badge.
    - *Example Run*:
```
Please enter the following information: 
What is your first name? David
What is your last name? Adepegba
Your email address? AdepegbaDavid@Example.com
Your phone number? +234 812 345 6789
What is your job title? data analyst
What is your ID number? 10245

The card is:
----------------------------------------------------
ADEPEGBA , David
Data Analyst
10245

adepegbadavid@example.com
+234 812 345 6789
-----------------------------------------------------
```
## 📖 Clever Story
- This is a simple Python program that demonstrates how to collect user input and embed it into a predefined story template.
- Inspired by the classic "Mad Libs" word game, the program allows users to create a fun, customized story using their own words.
  - 📌 **Features**
    - Asks the user for different types of words:
      - An adjective
      - An animal
      - Three different verbs
      - An exclamation
      - Dynamically inserts the user’s words into a story template
      - Ensures proper formatting (e.g., capitalization, lowercase) for readability
  - 🛠️ **Technologies Used**
    - Python 3
    - Uses built-in string functions like .capitalize() and .lower()
  - 🎯 **Purpose**
    - This project was built to practice:
    - Collecting user input
    - Using f-strings for string interpolation
    - Applying string methods for consistent formatting
    - Demonstrating a fun, interactive Python application
  - 🚀 **How It Works**
    - The program prompts the user for specific word types, then outputs a personalized story.
  - *Example Run*:
```
Please enter the following: 
What is the adjective of the story? scary
Which animal did your story have? lion
What is the verb of your story? running
What is the exclamation of your story? oh no
What is another verb for your story? jump
What is the last verb for your story? roar

Your story is: 

The other day, I was really in trouble. It all started when I saw a very
scary Lion running down the hallway. "Oh no!" I yelled. But all
I could think to do was to jump over and over. Miraculously,
that caused it to stop, but not before it tried to roar
right in front of my family.
```
