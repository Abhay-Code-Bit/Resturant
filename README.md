# Smart Restaurant Billing System

A simple Java Swing desktop application built with MVC architecture, SQLite, and JDBC for a hackathon-style restaurant billing demo.

## Features
- Login with fixed credentials: admin / admin123
- Dashboard with today's sales and bill count
- Create new orders with live cart updates
- Generate and save bills
- View previous bills and open receipts
- Search and delete bills

## Project Structure
- src/model - Models such as FoodItem, Order, OrderItem, Customer, Bill
- src/database - SQLite connection and DAO classes
- src/service - BillingService for business logic
- src/ui - Swing UI screens
- src/Main.java - Application entry point

## How to Run
1. Make sure Java 17+ is installed.
2. Open a terminal in the project folder.
3. Compile:
   ```bash
   mkdir out
   javac -cp lib/sqlite-jdbc-3.46.1.0.jar -d out @sources.txt
   ```
4. Run:
   ```bash
   java -cp out;lib\sqlite-jdbc-3.46.1.0.jar Main
   ```

On first run, the database file restaurant.db will be created automatically and the menu will be seeded.
