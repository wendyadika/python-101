
# Python 101: Your Complete Beginner's Guide from Setup to Running Programs


## About This Project

Welcome to my **Python 101: Your Complete Beginner's Guide from Setup to Running Programs** repository.

This repository accompanies my technical article, which introduces beginners to Python programming. It provides practical code examples that demonstrate the fundamental concepts of Python, starting with writing the first program and progressing to variables, data types, comments, mathematical operations, and a simple calculator.

The goal is to help someone with little or no programming experience understand how to set up Python, write code, execute programs, and begin their programming journey.

## Read the Full Article

https://dev.to/wendy_adika_e0949a228a269/python-101-your-complete-beginners-guide-from-setup-to-running-programs-149b


## Project Objectives

By exploring this repository, learners should be able to:

- Understand what Python is and its applications.
- Install Python on their computers.
- Set up Visual Studio Code for Python development.
- Verify a Python installation using the terminal.
- Create and execute Python files.
- Understand variables and basic data types.
- Use comments to explain code.
- Perform basic mathematical operations.
- Develop a simple calculator program.
- Identify and troubleshoot common beginner errors.

## Requirements and Tools

The following tools are used in this project:

| Tool | Purpose |
|---|---|
| Python 3 | Programming language and interpreter |
| Visual Studio Code | Writing and editing Python code |
| Python VS Code Extension | Python development support |
| Command Prompt / Terminal | Executing Python programs |
| Git and GitHub | Version control and code sharing |

### Installation

**1. Install Python**

Download Python from:

https://www.python.org/downloads/

Verify the installation:

```
python --version
```

On Windows, you can also use:

```
py --version
```

**2. Install Visual Studio Code**

Download VS Code from:

https://code.visualstudio.com/

Install the Python extension published by Microsoft from the Extensions Marketplace.


## Repository Structure

```
python-101-beginners-guide/
│
├── hello.py
├── variables.py
├── data_types.py
├── comments.py
├── basic_operations.py
├── simple_calculator.py
│
└── README.md
```

## Code Examples

### 1. Hello World

```
print("Hello, World!")
```

Run the program on terminal :

```
python hello.py
```

### 2. Variables

Demonstrates how to create variables and assign values.

```
name = "Wendy"
age = 25

print(name)
print(age)
```

### 3. Data Types
Introduces strings, integers, floats, and Boolean values.

```
name = "Wendy"
age = 25
height = 1.65
is_learning_python = True

print(type(name))
print(type(age))
print(type(height))
print(type(is_learning_python))
```

### 4. Comments

Demonstrates how to write comments using the `#` symbol.

```
# This is my first Python comment

print("I am learning Python")
```

### 5. Basic Mathematical Operations

Demonstrates addition, subtraction, multiplication, and division.

```
first_number = 20
second_number = 5

print(first_number + second_number)
print(first_number - second_number)
print(first_number * second_number)
print(first_number / second_number)
```

### 6. Simple Calculator
A practical example that calculates the total cost of products purchased.

```
product_name = "Notebook"
quantity = 3
price = 150

total_cost = quantity * price

print("Product:", product_name)
print("Quantity:", quantity)
print("Price per item: KSh", price)
print("Total cost: KSh", total_cost)
```

Expected output:

```
Product: Notebook
Quantity: 3
Price per item: KSh 150
Total cost: KSh 450
```

## How to Run the Programs

1. Ensure Python is installed on your computer.
2. Download or clone this repository.
3. Open the project folder in Visual Studio Code.
4. Open the Python file you want to execute.
5. Open the integrated terminal.
6. Run the file using:

```
python filename.py
```

Replace `filename.py` with the name of the Python file you want to run.

For example:

```
python simple_calculator.py
```

If you are using Windows and the `python` command is unavailable, try:

```
py simple_calculator.py
```

## What I Learned

Through this project, I gained practical experience in:

- Installing and configuring a Python development environment.
- Writing and executing Python scripts.
- Working with variables and different data types.
- Using built-in Python functions.
- Performing mathematical calculations.

- Understanding common programming errors.
- Organising project files and sharing code through GitHub.

## Future Improvements

As I continue learning Python, I intend to explore more advanced concepts, including:

- Conditional statements.
- Loops and iterations.
- Functions.

- Lists, tuples, and dictionaries.
- File handling.
- Exception handling.
- Python libraries for data analysis, particularly Pandas and NumPy.


