💡 Problem Statement

Many newcomers to object-oriented programming (OOP) and Java struggle to apply fundamental concepts like classes, objects, methods, and basic conditional logic to build a complete, functional application.

The core problem addressed by this project is the need for a simple, practical application that effectively demonstrates how to:

1) Model real-world entities (like an ATM and a bank account) using Java classes (ATM, MenuDisplay).

2) Implement interactive command-line interfaces using the Scanner class.

3) Apply basic financial logic, including balance tracking and insufficient fund checks.

🎯 Scope of the Project

The project scope defines what is included and, importantly, what is excluded from this simulation.

Included:
Core Transactions: View Balance, Deposit, and Withdraw operations.

Account State: Maintaining a single, persistent (for the duration of the program run) balance for the simulated account.

User Interface: A text-based, interactive menu displayed in the console.

Error Handling: Basic validation for insufficient funds during withdrawals and handling of invalid menu choices.

Excluded (Out of Scope):
Database/Persistence: The balance is reset every time the program starts; no data is saved to a file or database.

Security Features: No user authentication, PIN validation, or multiple user accounts.

Advanced Features: No transaction history logging, fee structures, or complex banking services (e.g., transfers, loans).

Graphical User Interface (GUI): The application is strictly console-based.

👤 Target Users

The primary audience for this project falls into the following categories:

1) Beginner Java Developers: Individuals learning core Java syntax, OOP principles, and basic I/O operations.

2) Computer Science Students: Students looking for a simple, ready-to-run project to solidify their understanding of class design and method implementation.

3) Code Reviewers/Instructors: Those who need a clear, minimal example of a functional console application written in Java.

🚀 High-Level Features

1) The Java Console ATM Simulation provides the following key functionalities:

2) Transaction Management: The application handles the three essential banking operations: Deposit, Withdrawal, and Balance Inquiry.

3) Balance Tracking: It maintains a single, real-time floating-point balance for the account, which is initialized to zero when the program starts.

4) Insufficient Fund Check: The system includes critical logic to prevent withdrawal attempts that exceed the current account balance, displaying an appropriate error message to the user.

5) Interactive Menu: A user-friendly, numbered menu is displayed in the console to guide the user and accept their transaction choice.

6) Looping Mechanism: A continuous loop allows the user to perform multiple transactions sequentially before choosing the explicit Exit option to terminate the program.