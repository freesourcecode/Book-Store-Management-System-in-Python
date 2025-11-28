# Book Store Management System Python Project with Source Code

The **Book Store Management System Project is written in Python Programming Language**, this Book Store Management System Using Python is an interesting project.

The user can add the number of book details and you can see the details stored in the list form.

A **Book Shop Management System Project Report** about the features of this system, the user can make a list of books with their authors, and year, and keep them as records.

You just have to type the book information in the text fields and click on the add button to add the information to the record.

This Book Store Management System In Python also includes a downloadable Source Code for FREE, just find the downloadable source code below and click to start downloading.

To start creating a Book Store Management System Python Project, make sure that you have PyCharm IDE installed on your computer.

By the way, if you are new to Python programming and don’t know what Python IDE is, I have here a list of the **[Best Python IDE for Windows, Linux, and Mac OS](https://itsourcecode.com/blogs/best-python-ide-for-windows-2021/)** that will suit you. 

## How to create a Book Store Management System in Python?

1. **Create a project Name**.

First, open Pycharm IDE and then create a “project name.” After creating a project name click the “create” button.

<img width="780" height="461" alt="image" src="https://github.com/user-attachments/assets/308a7c03-88d9-4fa9-b4ca-4060b25812d4" />

2. **Create a python file**.

Second, after creating a project name, “right click” your project name and then click “new” After that click the “python file”.

<img width="1367" height="767" alt="image" src="https://github.com/user-attachments/assets/11c62853-6c2c-498c-aaba-1cac6be24e5c" />

3. **Name your python file**.

Third, after creating a Python file, Name your Python file after that click “enter“.

4. **The actual code**.

You are free to copy the code given below and download the full source code below.

### The Code Given Below Is For Importing Libraries

```
from tkinter import *
import backend
```
The code given is importing the given libraries.

### The Code Given Below Is For The View Command Module

```
def view_command():
list1.delete(0,END)
    for row in backend.view():
        list1.insert(END, row)
```

In this module which is the module for view command.

### The Code Given Below Is for the Get Selected Row Module

```
def get_selected_row(event):
    try:
        global select_tup
        index=list1.curselection()[0]
        select_tup = list1.get(index)
        e1.delete(0,END)
        e1.insert(END, select_tup[1])
        e2.delete(0,END)
        e2.insert(END, select_tup[2])
        e3.delete(0,END)
        e3.insert(END, select_tup[3])
        e4.delete(0,END)
        e4.insert(END, select_tup[4])
    except IndexError:
        pass
```

This module is the module for getting the data in the database.


### The Code Given Below Is For The Search Module

```
def search_command():
    list1.delete(0,END)
    for row in backend.search(title_text.get(),author_text.get(),year_text.get(), isbn_text.get()):
        list1.insert(END,row)

```
This module is the module for searching the data.

### The Code Given Below Is For The Add Book Module

```
def add_book():
    backend.insert(title_text.get(),author_text.get(),year_text.get(), isbn_text.get())
    list1.delete(0,END)
    list1.insert(END,(title_text.get(),author_text.get(),year_text.get(), isbn_text.get()))
```

This module is the module for adding the book to the database.

### The Code Given Below Is For The Delete Module

```
def delete_book():
    backend.delete(select_tup[0])
```
This module is the module for deleting the data from the database.

### The Code Given Below Is For The Modify Module

```
def update_book():
    backend.update(select_tup[0], title_text.get(),author_text.get(),year_text.get(), isbn_text.get())
```
### 📌 Here's the full documentation for the [Book Store Management System Python](https://itsourcecode.com/free-projects/python-projects/book-store-management-system-python-project-with-source-code/)
