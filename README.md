# littile-leomn-project
about little lemon resturant
little-lemon-booking/
├─ sql/
│  ├─ 1_create_schema.sql
│  ├─ 2_stored_procedures.sql
│
├─ python/
│  └─ manage_bookings.py
│
├─ images/
│  ├─ ERD.png              ← لقطة من مخطط العلاقات في MySQL Workbench
│  └─ tableau_dashboard.png ← لقطة من Tableau dashboard
│
├─ data/
│  └─ LittleLemon_data.xlsx ← (الملف التجريبي إذا توفر)
│
├─ README.md
└─ .gitignore
-- Create Database
CREATE DATABASE IF NOT EXISTS LittleLemonDB;
USE LittleLemonDB;

-- Table: Customers
CREATE TABLE Customers (
    CustomerID INT AUTO_INCREMENT PRIMARY KEY,
    FirstName VARCHAR(50),
    MiddleName VARCHAR(50),
    LastName VARCHAR(50),
    Phone VARCHAR(20),
    Email VARCHAR(100),
    Street VARCHAR(100),
    City VARCHAR(50),
    Country VARCHAR(50),
    FavoriteDish VARCHAR(50)
);

-- Table: Bookings
CREATE TABLE Bookings (
    BookingID INT AUTO_INCREMENT PRIMARY KEY,
    CustomerID INT,
    BookingDate DATE,
    BookingTime TIME,
    TableNumber INT,
    NumOfGuests INT,
    Status VARCHAR(50) DEFAULT 'Confirmed',
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID) ON DELETE CASCADE
);

-- Table: MenuItems
CREATE TABLE MenuItems (
    ItemID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100),
    Category VARCHAR(50),
    Price DECIMAL(8,2)
);

-- Table: Orders
CREATE TABLE Orders (
    OrderID INT AUTO_INCREMENT PRIMARY KEY,
    BookingID INT,
    OrderDate DATE,
    Total DECIMAL(10,2),
    FOREIGN KEY (BookingID) REFERENCES Bookings(BookingID) ON DELETE CASCADE
);

-- Table: OrderDetails
CREATE TABLE OrderDetails (
    OrderDetailID INT AUTO_INCREMENT PRIMARY KEY,
    OrderID INT,
    ItemID INT,
    Quantity INT,
    USE LittleLemonDB;

DELIMITER //

-- Procedure 1: GetMaxQuantity
CREATE PROCEDURE GetMaxQuantity()
BEGIN
    SELECT MAX(Quantity) AS MaxQuantity FROM OrderDetails;
END //

-- Procedure 2: AddBooking
CREATE PROCEDURE AddBooking(
    IN p_customer_id INT,
    IN p_booking_date DATE,
    IN p_booking_time TIME,
    IN p_table_number INT,
    IN p_num_of_guests INT
)
BEGIN
    INSERT INTO Bookings (CustomerID, BookingDate, BookingTime, TableNumber, NumOfGuests)
    VALUES (p_customer_id, p_booking_date, p_booking_time, p_table_number, p_num_of_guests);
END //

-- Procedure 3: UpdateBooking
CREATE PROCEDURE UpdateBooking(
    IN p_booking_id INT,
    IN p_new_status VARCHAR(50)
)
BEGIN
    UPDATE Bookings
    SET Status = p_new_status
    WHERE BookingID = p_booking_id;
END //

-- Procedure 4: CancelBooking
CREATE PROCEDURE CancelBooking(IN p_booking_id INT)
BEGIN
    UPDATE Bookings
    SET Status = 'Cancelled'
    WHERE BookingID = p_booking_id;
END //

-- Procedure 5: ManageBooking
CREATE PROCEDURE ManageBooking(
    IN p_action VARCHAR(50),
    IN p_booking_id INT
)
BEGIN
    IF p_action = 'Cancel' THEN
        CALL CancelBooking(p_booking_id);
    ELSEIF p_action = 'Confirm' THEN
        CALL UpdateBooking(p_booking_id, 'Confirmed');
    ELSE
        SELECT 'Invalid action. Use Cancel or Confirm.' AS Message;
    END IF;
END //

DELIMITER ;
import mysql.connector

# اتصال بقاعدة البيانات
connection = mysql.connector.connect(
    host="localhost",
    user="root",
    password="yourpassword",   # ← استبدلها بكلمة مرور MySQL عندك
    database="LittleLemonDB"
)
cursor = connection.cursor()

# 1. إضافة حجز جديد
cursor.callproc('AddBooking', (1, '2025-11-05', '19:00:00', 12, 4))
connection.commit()
print("✅ Booking added successfully!")

# 2. تحديث حالة حجز
cursor.callproc('UpdateBooking', (1, 'Completed'))
connection.commit()
print("✅ Booking updated successfully!")

# 3. إلغاء حجز
cursor.callproc('CancelBooking', (2,))
connection.commit()
print("✅ Booking cancelled successfully!")

# 4. عرض أعلى كمية طلب
cursor.callproc('GetMaxQuantity')
for result in cursor.stored_results():
    print("📦 Max Quantity:", result.fetchall())

cursor.close()
connection.close()
print("🔚 Connection closed.")
 🍋 Little Lemon Booking System

This project is a *MySQL-based booking system* for Little Lemon restaurant, integrated with *Python* and *Tableau* for analysis.

---

## 📘 Features
- MySQL relational database with multiple connected tables.
- Stored procedures for booking management.
- Python client to interact with the database.
- Tableau dashboard for data visualization.
- ER Diagram and project documentation.

---

## 🗂️ Database Schema
Tables:
- Customers
- Bookings
- MenuItems
- Orders
- OrderDetails

---

## 🧩 Stored Procedures
- GetMaxQuantity()
- AddBooking()
- UpdateBooking()
- CancelBooking()
- ManageBooking()

---

## 🐍 Python Script
The manage_bookings.py script:
- Connects to the database.
- Adds, updates, cancels bookings.
- Fetches data using stored procedures.

---

## 📊 Tableau Integration
After setting up the database:
1. Connect Tableau to your MySQL server.
2. Create visual reports (e.g., top dishes, bookings per day).
3. Export dashboard as PNG and include in /images/.

---

## 🧱 Folder Structure
---

## 🧑‍💻 How to Run
1. Import the SQL files into MySQL Workbench.
2. Run the Python script:
   ```bash
   python python/manage_bookings.py
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ItemID) REFERENCES MenuItems(ItemID)
);
