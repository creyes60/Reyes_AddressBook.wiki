$${\color{green}SECTION-A}$$ 
### Description: 
The Address Book Application is designed to manage a collection of contacts through various operations such as loading, adding, removing, finding, listing, and quitting. It consists of several classes, each serving a specific purpose. The system relies on a menu-driven approach to interact with users and execute their desired operations.

### Section (A1) State of System: 
Loading:

The system loads entries from a file. This operation assumes that the file structure is well-formatted and the data can be successfully parsed.

Addition:

Users are prompted for information to create a new AddressEntry. This process assumes correct input validation and object creation.

Removal:

The removal operation involves finding and removing an AddressEntry from the AddressBook. 

Find:

Users are prompted for the beginning of the last name, and the system returns matching entries.

Listing:

Addresses are listed in alphabetical order by the person's last name. Debugging involves validating the sorting algorithm's correctness and efficiency.

Quit:

Exits the application.

### Section (A2) List of Classes:
AddressBookApplication:

Purpose:

* Main application class responsible for managing the overall flow of the program.
Uses the Menu class and AddressBook class.


AddressBook:

Purpose:

* Represents a list of AddressEntry objects. Allows operations such as searching, adding, removing, and listing entries. The choice of a data structure used are ArrayList and Linked List. 


AddressEntry:

Purpose:

* Represents a single address/contact information entry in the AddressBook. Class variables hold contact information. O(1) for construction and accessing/modifying class variables.


Menu:

Purpose:

* Displays menu options to the user and handles user input. Calls appropriate methods based on user choices. Uses standard I/O for user input. O(1) for displaying menu options and capturing user input.



$${\color{green}SECTION-B}$$ 
### JavaDoc URL: 
file:///Users/chrisreyes/Desktop/AddressEntry.html


$${\color{green}SECTION-C}$$ 
### UML Class Diagram

![uml](https://github.com/creyes60/Reyes_AddressBook/assets/142647746/cfcb2da6-1071-4f04-b4bc-33b7844b2e2b)

