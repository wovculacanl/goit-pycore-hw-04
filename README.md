# Homework: Python Core Module 4

This repository contains a set of scripts completed as part of a hands-on project to learn file handling, data parsing, and exception management in Python. The project consists of 3 separate tasks that demonstrate working with text files, string manipulation, and standard data structures (tuples, lists, and dictionaries).

## Project structure

- `task_01/task_01.py` — Calculate the total and average salary of developers from a text file.
- `task_02/task_02.py` — Parse information about cats from a text file into a structured list of dictionaries.
- `task_04/task_04.py` — A simple Command Line Interface (CLI) assistant bot for managing a contact book.


## Detailed task description

### Task 1: Calculating total and average salaries (`task_01.py`)

The script contains the function `calculate_salary_stats(file_path).`, which analyzes a text file containing developers' names and their monthly salaries, and returns the total and average salary sum.

**Main characteristics:**
* **Input data:** A string or `Path` object representing the path to the text file. Each line in the file indicates one developer in the format `Name,Salary` (e.g., `Alex Korp,3000`).
* **Output:** A tuple containing two numbers (floats) : the total sum of all salaries and the average salary.
* **Error handling:** Robust error handling is implemented using a `try/except` block. The program safely catches cases where the file is missing (`FileNotFoundError`) or the data format is corrupted/empty, returning `(0, 0)` without crashing.
* **Modules used:** `pathlib`.

**Test usage of the function:**
```python
total, average = calculate_salary_statsy("task_01/salary.txt")
print(f"Загальна сума заробітної плати: {total}, Середня заробітна плата: {average}")
```

### Task 2:  Structuring cat information (task_02.py)

**Main characteristics:**
* **input data:** A string or Path object representing the path to the text file. Each line contains a unique ID, the cat's name, and its age, separated by commas (e.g., 60b90c1c13067a15887e1ae1,Tayson,3).
* **Output:** A list of dictionaries, where each dictionary contains the keys "id", "name", and "age"
* **Data processing:** The function utilizes the context manager with for safe file opening and the split(',') method to unpack string data. If the file is missing, or has an invalid format or encoding, the function returns an empty list [].
* **Modules used:** `pathlib`.

```python
[
    {
        "id": "60b90c1c13067a15887e1ae1",
        "name": "Tayson",
        "age": "3"
    },
    {
        "id": "60b90c2413067a15887e1ae2",
        "name": "Vika",
        "age": "1"
    },
    {
        "id": "60b90c2e13067a15887e1ae3",
        "name": "Barsik",
        "age": "2"
    }
]
```

### Task 4: Console Assistant Bot (task_04.py)

A prototype of a console assistant application that recognizes commands entered from the keyboard and manages a simple contact book using a Command Line Interface (CLI).

**Main characteristics:**
* **Architecture:** The application follows a modular structure consisting of a command parser (parse_input), command handlers (e.g., add_contact, show_all_contacts), and a main request-response loop (main).
* **Separation of concerns:** All UI interactions:** Are strictly isolated within the main() function. Handler functions only process data and return strings.
* **Data storage:** Contacts are stored in memory using a Python dictionary (contacts = {}).

 **Supported Commands:** :
* hello - Greets the user.
* add [name] [phone] - Saves a new contact.
* change [name] [new_phone] - Updates an existing contact's phone number.
* phone [name] - Displays the phone number of the specified contact.
* all - Displays all saved contacts.
* close or exit - Terminates the application.

**Test usage of the function:**
```python
Welcome to the assistant bot!
Enter a command: hello
How can I help you?
Enter a command: add John 1234567890
Contact added.
Enter a command: change John 0987654321
Contact updated.
Enter a command: phone John
0987654321
Enter a command: all
John: 0987654321
Enter a command: exit
Good bye!
```