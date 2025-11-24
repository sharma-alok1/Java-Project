🏧 Java Console ATM Simulation

🌟 Overview of the Project

#This project is a simple, command-line ATM (Automated Teller Machine) simulation implemented in Java. It allows a user to perform basic bank transactions like viewing the current balance, depositing funds, and withdrawing funds through an interactive console menu. The application is designed to be straightforward and demonstrates basic Object-Oriented Programming (OOP) concepts in Java.

✨ Features
1) The ATM simulation offers the following functionalities:

2) View Balance: Check the current account balance.

3) Deposit: Add a specified amount to the account balance.

4) Withdraw: Deduct a specified amount from the account balance, including a check for insufficient funds.

5) Interactive Menu: A user-friendly, loop-based menu for selecting transactions.

6) Exit: Option to gracefully terminate the application.

🛠️ Technologies/Tools Used

Language: Java (JDK 8 or later recommended)

Tools: Any standard Java IDE (like IntelliJ IDEA, Eclipse, VS Code) or a text editor and the Java Compiler/Runtime environment.

🚀 Steps to Install & Run the Project
Follow these steps to get the project running on your local machine:

1. Save the Code
Save the provided Java code into a single file named Main.java.

2. Compile the Code
Open your terminal or command prompt, navigate to the directory where you saved Main.java, and compile the file using the Java compiler:

javac Main.java

3. Run the Application
Execute the compiled class file using the Java runtime:

java Main


✅ Instructions for Testing
When the application starts, you'll be greeted with the welcome message and the main menu.

1) Start: Run the application using the command java Main.

2) View Initial Balance:

Enter 1 and press Enter.

The initial balance should be Rs.0.0.

3) Deposit Funds:

Enter 2 and press Enter.

Enter an amount (e.g., 5000) and press Enter.

You will see a success message.

4) Check Balance After Deposit:

Enter y to continue to the main menu.

Enter 1 and press Enter. The balance should now be Rs.5000.0.

5) Withdraw Funds (Successful):

Enter y to continue to the main menu.

Enter 3 and press Enter.

Enter an amount less than the balance (e.g., 1000) and press Enter.

You will see a success message.

6) Withdraw Funds (Insufficient Balance):

Enter y to continue to the main menu.

Enter 3 and press Enter.

7) Enter an amount greater than the current balance (e.g., 10000) and press Enter.

You should see the message: "Not enough balance!!!"

Exit:

Enter y to continue to the main menu.

Enter 4 and press Enter to exit the main menu.