# Modular Event Management System

A Java-based console application demonstrating Object-Oriented Programming (OOP), modular architecture, package organization, and sequential execution.

## Project Overview

The Modular Event Management System is a foundational Java application designed to simplify basic event planning operations. It allows users to register guests, calculate estimated event expenses, and generate a consolidated event summary.

The application follows a modular architecture, separating guest management, budget management, and the main execution logic into distinct classes.

## Features

- **Guest Management:** Register multiple guests dynamically using Java's ArrayList.
- **Budget Management:** Calculate venue rental and catering expenses.
- **Event Summary:** Generate a consolidated report containing guest details and estimated expenses.
- **Modular Design:** Separate application responsibilities into dedicated classes.
- **Sequential Execution:** Process guest registration and budget calculation in a predictable order.

## Project Architecture

The application consists of three main classes:

### 1. Budget
Responsible for:
- Accepting venue rental costs.
- Accepting catering costs.
- Calculating the total estimated budget.
- Displaying the financial summary.

### 2. GuestList
Responsible for:
- Accepting the number of invited guests.
- Registering guest names.
- Storing names using `ArrayList<String>`.
- Displaying the guest list and total guest count.

### 3. EventManagement
The main controller responsible for:
- Creating objects of the helper classes.
- Managing user input through a shared Scanner.
- Coordinating application execution.
- Displaying the final event report.

## Technologies Used

- Java
- Object-Oriented Programming
- Java Collections Framework
- ArrayList
- Scanner
- Java Packages

## OOP and Programming Concepts Demonstrated

- **Encapsulation:** Organizing related data and operations within dedicated classes.
- **Modularity:** Dividing the application into independent functional components.
- **Separation of Concerns:** Keeping financial operations separate from guest registration.
- **Object Creation:** Instantiating and using helper class objects.
- **Collections:** Using ArrayList for dynamic guest storage.
- **Sequential Execution:** Executing operations in a predefined order.

## Execution Flow

1. Initialize the application.
2. Register event guests.
3. Enter venue and catering expenses.
4. Calculate the total estimated budget.
5. Display the final event plan.

## How to Run

### Prerequisites
- Java Development Kit (JDK) installed.
- A Java-compatible IDE or terminal.

### Steps

1. Clone or download this repository.
2. Navigate to the project directory.
3. Compile the Java source file:

   `javac -d out src/eventproject/EventManagement.java`

4. Run the application:

   `java -cp out eventproject.EventManagement`

## Project Architecture

**Execution Model:** Sequential / Synchronous

This version processes guest registration before budget calculation. It does not implement concurrent execution or multithreading.

## Project Status

Completed foundational implementation.

## Future Enhancements

- Event date and venue management.
- Guest search and removal.
- Input validation and exception handling.
- Persistent storage of event information.
- Multithreaded processing in a future version.

## License

To be determined.
