Rail Reservation System
(https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/Hamza24089/Rail-Reservation-System)

This is a console-based Railway Reservation System written in C++. It provides a dual-user interface for an administrator and a regular user to manage train reservations, stations, and user accounts. The system persists data locally using binary and text files.

 Features
Admin Panel
*   **Station Management**: Add new railway stations to the system or remove existing ones.
*   **Station Listing**: Display a list of all available stations.
*   **View Reservations**: Browse through all the reservations made by users.
*   **Fare Updates**: Set and update the base fare for tickets.
*   **Booking Confirmation**: Process and confirm pending seat reservations submitted by users.

User Panel

*   **Seat Reservation**: Book a ticket by selecting a source, destination, travel class, and date. Bookings are added to a pending queue for admin approval.
*   **Reservation Cancellation**: Cancel an existing reservation using the ticket number.
*   **Search Reservations**: Search for specific reservations by ticket number, source, destination, or passenger name.
*   **Modify Reservation**: Update details of an existing booking, such as source, destination, travel class, or date.
*   **View Pending Bookings**: Check the number of their bookings that are awaiting admin confirmation.
System Features

*   **User Authentication**: Secure login system for both admin and user roles. New users can register.
*   **Data Persistence**: System data including user credentials, station lists, and reservations are saved locally to files (`user.dat`, `adm.bin`, `resrv.txt`).
*   **Password Security**: Passwords are encrypted before being stored.
*   **Dynamic Ticket Generation**: Ticket numbers are automatically generated based on the source, destination, date, and travel class.

 Getting Started

 Prerequisites
*   A C++ compiler (e.g., g++, MinGW).
*   A Windows-based operating system (due to the use of `Windows.h`, `conio.h`, and `system("CLS")`).

 How to Compile and Run
1.  Clone the repository or download the source files.
2.  Open a terminal or command prompt in the project directory.
3.  Compile the source files using a C++ compiler. For example, with g++:
    ```sh
    g++ main.cpp rsrc.cpp -o rail_system.exe
    ```
4.  Run the compiled executable:
    ```sh
    ./rail_system.exe
    ```
5.  **First-Time Setup**: On the first run, the system will detect that no user data exists. It will guide you to first register an **admin** user and then a **regular user**.
6.  After the initial setup, you can log in with the created credentials to access the admin or user panels.

File Structure

*   `main.cpp`: The main entry point of the application. Contains the primary logic for the user interface, login/registration, and navigation between admin and user menus.
*   `rsrc.h`: The header file that defines the data structures and classes used throughout the project, including `user`, `contact`, `date`, and `reservation`. It also declares function prototypes.
*   `rsrc.cpp`: The implementation file for the functions and methods declared in `rsrc.h`. It contains the logic for data manipulation, I/O operations, and booking queue management.
*   `user.dat`: A binary file used to store the encrypted credentials for the admin and regular user.
*   `adm.bin`: A binary file that stores the list of all railway stations and the current base fare.
*   `resrv.txt`: A text file that stores the details of all confirmed reservations in a human-readable format.
