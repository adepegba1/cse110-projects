# Week 6 - Files
## 📚 Read and Display Books from File
- This Python program reads a list of books from a text file (books.txt) and displays them on the screen.

- 📌 **Features**
  - Opens a file called books.txt.
  - Reads the file line by line.
  - Strips extra spaces (leading/trailing whitespace).
  - Prints each book title to the screen in a clean format.
- 🎯 **Learning Objectives**
  - Work with files in Python.
  - Use the with open(...) statement to handle files safely.
  - Practice string manipulation with .strip().
  - Iterate over file lines using a for loop.
- 🖥️ _Example_
  - books.txt (input file)
```
1 Nephi
2 Nephi
Jacob
Enos
Jarom
Omni
Words of Mormon
Mosiah
Alma
Helaman
3 Nephi
4 Nephi
Mormon
Ether
Moroni
```
## 🌍 Life Expectancy Data Analysis
- This Python program analyzes a life expectancy dataset and provides insights such as:
  - The overall minimum and maximum life expectancy in the dataset.
  - The average, minimum, and maximum life expectancy for a specific year chosen by the user.
  - The average, minimum, and maximum life expectancy for a specific country chosen by the user.

- 📂 **Dataset**
- The program expects a CSV file named life-expectancy.csv with the following structure:
```
  csv
Entity,Code,Year,Life expectancy (years)
Afghanistan,AFG,1950,27.638
Afghanistan,AFG,1951,28.000
```
  - Entity → Country name
  - Code → Country code (not directly used in the program)
  - Year → Year of the record
  - Life expectancy (years) → Life expectancy value

- 📌 **Features**
  - ✔️ Load and process a life expectancy dataset.
  - ✔️ Find the global maximum and minimum life expectancy across all years and countries.
  - ✔️ Allow the user to input a year of interest, then compute:  
    - Average life expectancy across all countries in that year.    
    - Maximum and minimum life expectancy for that year.
  - ✔️ Allow the user to input a country name, then compute:    
    - Average life expectancy for that country.    
    - Maximum and minimum life expectancy for that country including the year.
- 🎯 **Learning Objectives**
  - File handling in Python (with open(...)).
  - String splitting and data parsing.
  - Iterating through dataset line by line.
  - Working with min, max, and average calculations.
  - Using user input to filter and compute statistics.

- 🖥️ _Example Run_
```
Enter the year of interest: 2000
What country did you want to check the life expectancy: Nigeria

The overall max life expectancy is: 86.751 from Japan in 2019
The overall min life expectancy is: 17.76 from Iceland in 1922

For the year 2000:
The average life expectancy across all countries was 67.59
The max life expectancy was in Japan with 81.23
The min life expectancy was in Sierra Leone with 35.21

For the country 'Nigeria:'
The average life expectancy 46.84
The max life expectancy was 54.33 with 2019
The min life expectancy was in 37.44 with 1960
```

## 🧑‍💼 HR System Payroll Processor
- This Python program reads employee payroll data from a file and formats it into a human-readable report. It extracts the employee’s name, ID, job title, and salary, then displays their paycheck details in a structured format.

- 📂 **Input File**
  - The program expects a text file named hr_system.txt with the following structure (space-separated values):
```
txt
Name ID Job_Title Salary
John 1234 Manager 55000
Alice 5678 Engineer 72000
Bob 4321 Analyst 48000
```
  - Name → Employee name  
  - ID → Employee ID number  
  - Job_Title → Position title  
  - Salary → Annual salary (numeric)

- 📌 **Features**
  - ✔️ Iterates through the file line by line.
  - ✔️ Splits each line into fields (name, id, title, salary).
  - ✔️ Converts salary into a bi-monthly paycheck (salary / 24).
  - ✔️ Formats and displays results in this format:
```
Name (ID: id_number), Job_Title - $paycheck
```
  - ✔️ If the employee is an Engineer, they receive a $1000 bonus added to their paycheck.
  - ✔️ Ensures salaries are displayed with two decimal places.
- 🎯 **Learning Objectives**
  - File handling (with open(...)).
  - String splitting and data parsing.
  - Type conversion (float() for salary).
  - Conditional logic (if statement for bonus).
  - String formatting with f-strings and decimal places.
- 🖥️ _Example Run_
  - Input file (hr_system.txt):
```
Name ID Title Salary
John 1234 Manager 55000
Alice 5678 Engineer 72000
Bob 4321 Analyst 48000
```
  - Output:
```
John (ID: 1234), Manager - $2291.67.
Alice (ID: 5678), Engineer - $4000.00.
Bob (ID: 4321), Analyst - $2000.00.
```
