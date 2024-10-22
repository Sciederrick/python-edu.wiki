<img src="https://github.com/Sciederrick/python-edu/blob/main/capstone-project-header-image.jpg" width="100%" style="object-fit:cover;"/>


# Project Brief: Expense Tracker in Python

**Project Overview:**
This project will guide you through building a simple Python application that tracks daily expenditures. It is suitable for complete beginners and will introduce you to fundamental concepts like variables, conditionals, loops, and file handling. As your skills improve, you'll extend the project to include more advanced features like a graphical user interface (GUI) using a library like Tkinter.

## Stage 1: Simple Command-Line Expense Tracker

**Objective:** Build a command-line application to log, view, and summarize daily expenses.

**Features:**
- **Log Expenses:** The user can input the name of the item, amount spent, and date.
- **View Expenses:** The user can view a list of all expenses they’ve logged.
- **Summarize Expenses:** The user can see the total amount spent over a specific period (e.g., daily, weekly, or monthly).

**Core Concepts Covered:**
- Variables and Data Types (strings, integers)
- Conditionals (if-else)
- Lists or Dictionaries for storing data
- Loops for navigating the menu and listing expenses
- Functions to structure the code
- Basic file handling (saving and reading expenses)

**Sample Code Snippet**

<details>
<summary>Stuck? Click to view example</summary>

```Python
import os

expenses = []

def log_expense():
    item = input("Enter the item name: ")
    amount = float(input("Enter the amount spent: "))
    date = input("Enter the date (YYYY-MM-DD): ")
    expenses.append({'item': item, 'amount': amount, 'date': date})
    print(f"Expense for {item} logged.")

def view_expenses():
    if not expenses:
        print("No expenses logged yet.")
        return
    for expense in expenses:
        print(f"Item: {expense['item']}, Amount: {expense['amount']}, Date: {expense['date']}")

def summarize_expenses():
    total = sum([expense['amount'] for expense in expenses])
    print(f"Total expenses: {total}")

def main():
    while True:
        print("\n1. Log an expense")
        print("2. View expenses")
        print("3. Summarize expenses")
        print("4. Exit")
        
        choice = input("Choose an option: ")
        
        if choice == '1':
            log_expense()
        elif choice == '2':
            view_expenses()
        elif choice == '3':
            summarize_expenses()
        elif choice == '4':
            break
        else:
            print("Invalid choice. Please select a valid option.")

if __name__ == "__main__":
    main()
```

</details>

**Next Steps**
- **Save to a file:** Implement a feature to save expenses to a file (`expenses.txt`) so that they persist between sessions.
- **Load from a file:** Load the expenses from a file when the program starts.

--------------------------------------------------------------------------------------------------------------------------------------------

## Stage 2: Extend to a File-Based System

**Objective:** Enhance the application by saving and loading expense data from a file, ensuring that data persists between sessions.

**New Features:**
- **Save Expenses to File:** Store each logged expense in a text file (`expenses.txt`).
- **Load Expenses from File:** When the program starts, load existing expenses from the file into memory.
- **Delete an Expense:** Allow users to delete an expense by selecting it from the list.

**Core Concepts Covered:**
- File handling: Reading from and writing to files.
- Error handling (e.g., handling invalid inputs, missing files).
- Refactoring code into functions for better organization.

**Sample Code Snippet for File Handling:**

<details>
<summary>Stuck? Click to view example</summary>

```Python
import os

expenses = []

# Load expenses from file when the program starts
def load_expenses():
    if os.path.exists('expenses.txt'):
        with open('expenses.txt', 'r') as f:
            for line in f:
                item, amount, date = line.strip().split(',')
                expenses.append({'item': item, 'amount': float(amount), 'date': date})

# Save expenses to file
def save_expenses():
    with open('expenses.txt', 'w') as f:
        for expense in expenses:
            f.write(f"{expense['item']},{expense['amount']},{expense['date']}\n")

# Other functions like log_expense(), view_expenses() remain the same

def main():
    load_expenses()  # Load expenses when program starts
    while True:
        # Menu options remain the same
        pass
    save_expenses()  # Save expenses before exiting

if __name__ == "__main__":
    main()
```

</details>

---------------------------------------------------------------------------------------------------------------------------------------------

## Stage 3: Graphical User Interface (GUI) with Tkinter

**Objective:** Transform the command-line application into a desktop application using Tkinter, a Python GUI library.

**New Features:**
- **User Interface:** Create a window with buttons for logging expenses, viewing them, and summarizing them.
- **Input Fields:** Replace text input with entry fields for logging expenses.
- **Expense Table:** Display the list of expenses in a table format.
- **Summary:** Show the total expenses in a label when clicked.

**Core Concepts Covered:**
- Event-driven programming
- Basic GUI design with Tkinter (creating windows, buttons, labels, and entry widgets)
- Handling user input via GUI forms
- Displaying tabular data in the GUI

**Sample Code Snippet for Tkinter GUI:**

<details>
<summary>Stuck? Click to view example</summary>

```Python
import tkinter as tk
from tkinter import messagebox

expenses = []

def log_expense():
    item = item_entry.get()
    amount = amount_entry.get()
    date = date_entry.get()

    try:
        expenses.append({'item': item, 'amount': float(amount), 'date': date})
        item_entry.delete(0, tk.END)
        amount_entry.delete(0, tk.END)
        date_entry.delete(0, tk.END)
        messagebox.showinfo("Success", "Expense logged successfully!")
    except ValueError:
        messagebox.showerror("Error", "Invalid amount entered.")

def summarize_expenses():
    total = sum([expense['amount'] for expense in expenses])
    summary_label.config(text=f"Total Expenses: {total}")

root = tk.Tk()
root.title("Expense Tracker")

# Input fields for logging expenses
item_label = tk.Label(root, text="Item")
item_label.pack()
item_entry = tk.Entry(root)
item_entry.pack()

amount_label = tk.Label(root, text="Amount")
amount_label.pack()
amount_entry = tk.Entry(root)
amount_entry.pack()

date_label = tk.Label(root, text="Date (YYYY-MM-DD)")
date_label.pack()
date_entry = tk.Entry(root)
date_entry.pack()

# Log button
log_button = tk.Button(root, text="Log Expense", command=log_expense)
log_button.pack()

# Summary button
summary_button = tk.Button(root, text="Summarize Expenses", command=summarize_expenses)
summary_button.pack()

# Summary label
summary_label = tk.Label(root, text="Total Expenses: 0")
summary_label.pack()

root.mainloop()
```

</details>

**Next Steps:**
- **Improve UI:** Add more UI elements like tables for displaying expenses, buttons for deleting expenses, and dropdowns for selecting categories.
- **Category Management:** Implement categories for expenses (e.g., food, transport) and summarize by category.
- **Data Persistence:** Save and load data from a file (using JSON, CSV, or SQLite for better data management).

---------------------------------------------------------------------------------------------------------------------------------------------

## Stage 4: Extend to a Full-Fledged Application with SQLite

**Objective:** Add a proper database (SQLite) to store expenses, enabling advanced data queries and data persistence.

**New Features:**
- **Database Integration:** Use SQLite to store expenses, instead of saving them in a text file.
- **Advanced Queries:** Allow users to filter expenses by date, category, or amount.
- **Monthly Budgeting:** Add features to set a monthly budget and warn users when they’re close to exceeding it.

**Core Concepts Covered:**
- Introduction to databases and SQL queries.
- Integrating SQLite with Python.
- Structuring a more complex application with multiple files and modules.