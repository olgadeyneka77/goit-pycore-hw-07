Personal Assistant Bot (Address Book) 📱
A professional console-based assistant bot designed to manage your contacts efficiently. Built with Python, this application allows you to store names, multiple phone numbers, and birthdays, while providing automated reminders for upcoming celebrations.


Key Features
💾 Contact Management: Add new contacts or update existing ones with multiple phone numbers.

🎂 Birthday Tracking: Store birthdays and retrieve them with a single command.

📅 Smart Reminders: Automatically calculates congratulation dates for the next 7 days, adjusting weekend birthdays to the following Monday.

✅ Data Validation: Built-in validation for phone numbers (strict 10-digit format) and dates (DD.MM.YYYY).

🧱 Modular Architecture: Organized into models.py, handlers.py, and main.py for better maintainability and clean code.


Command,Description,Example
hello,Receive a friendly greeting,hello
add,Add a contact or a new phone,add Hanna 0954656234
change,Replace an old phone number,change Hanna 0954656234 0991234567
phone,Display phones for a contact,phone Hanna
all,Show all contacts in the book,all
add-birthday,Set a birthday for a contact,add-birthday Hanna 10.05.1990
show-birthday,View a contact's birthday,show-birthday Hanna
birthdays,Show upcoming birthdays (next 7 days),birthdays
close / exit,Terminate the application,exit


### Project Structure

main.py: The entry point of the application. Contains the main loop and command routing.

handlers.py: Contains logic for processing user input and the @input_error decorator.

models.py: Defines core data structures (AddressBook, Record, Field) and business logic.



### How to Install and Run
Clone the repository (or copy the project files to your local machine).

Ensure you have Python 3 installed.

Navigate to the project directory and run:
```bash
python main.py
```

