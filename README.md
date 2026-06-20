# 🏥 Hospital Management System

A robust, console-based **Hospital Management System** built with **Java** and **MySQL**. This application provides a streamlined interface for managing patient records, viewing doctors and their specializations, and booking patient-doctor appointments with automatic availability checks.

It demonstrates key software engineering concepts including **JDBC database connectivity**, **Prepared Statements** to prevent SQL injection, and **object-oriented modular design**.

---

## 🚀 Features

*   **➕ Patient Registration:** Register new patients with details like name, age, and gender.
*   **📋 View Patients:** Retrieve and display a formatted tabular list of all registered patients.
*   **🩺 View Doctors:** Retrieve and display a list of all doctors and their medical specializations.
*   **📅 Book Appointments:** Schedule appointments between patients and doctors on a specific date, checking the doctor's real-time availability.
*   **🔒 Secure Operations:** Uses SQL parameterized queries (Prepared Statements) to secure database operations.

---

## 🛠️ Tech Stack & Prerequisites

*   **Language:** Java (JDK 17 or higher recommended, tested on JDK 25)
*   **Database:** MySQL Server (v8.0 or newer)
*   **Database Connector:** MySQL Connector/J (v9.7.0 included in `lib/`)
*   **IDE/Editor:** VS Code, IntelliJ IDEA, or any terminal-based workspace

---

## 📂 Project Structure

```text
hospital-management-main/
│
├── lib/
│   └── mysql-connector-j-9.7.0.jar   # MySQL JDBC Driver
│
├── src/
│   ├── HospitalManagement.java       # Application entry point & menu logic
│   ├── Patient.java                  # Patient management class
│   ├── Doctors.java                  # Doctor management class
│   └── TestConnection.java           # DB connectivity test script
│
├── .gitignore                        # Git exclusion rules
└── README.md                         # Documentation
```

---

## 💾 Database Setup

To run the application, you need to set up the MySQL database and tables. Open your MySQL Command Line Client or Workbench and run the following queries:

### 1. Create the Database
```sql
CREATE DATABASE hospital;
USE hospital;
```

### 2. Create the Tables
```sql
-- Patients Table
CREATE TABLE patients (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    age INT NOT NULL,
    gender VARCHAR(50) NOT NULL
);

-- Doctors Table
CREATE TABLE doctors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    specialization VARCHAR(100) NOT NULL
);

-- Appointments Table
CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_date DATE NOT NULL,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);
```

### 3. Seed Initial Doctor Data (Recommended)
Since the app doesn't have an option to add doctors directly from the CLI, seed some initial doctor records so you can view them and book appointments:
```sql
INSERT INTO doctors (name, specialization) VALUES 
('Dr. Avinash Gupta', 'Cardiologist'),
('Dr. Sarah Connor', 'Neurologist'),
('Dr. Rajesh Sharma', 'Pediatrician'),
('Dr. Emily Watson', 'Orthopedic');
```

---

## ⚙️ Configuration & Running the Application

### Step 1: Update Database Credentials
Before compiling, update your database connection details in `src/HospitalManagement.java` and `src/TestConnection.java`:

```java
private static final String url = "jdbc:mysql://localhost:3306/hospital";
private static final String username = "your_mysql_username";
private static final String password = "your_mysql_password";
```

### Step 2: Verify Connection (Optional but Recommended)
Compile and run the database connection tester:
```powershell
# Compile
javac -cp ".;lib/mysql-connector-j-9.7.0.jar" src/TestConnection.java

# Run
java -cp ".;lib/mysql-connector-j-9.7.0.jar;src" TestConnection
```
*Expected Output: `Connected Successfully!`*

### Step 3: Compile and Run the Main App
Compile all source files and run the main application:

```powershell
# Compile all source files
javac -cp ".;lib/mysql-connector-j-9.7.0.jar" src/*.java

# Run the application
java -cp ".;lib/mysql-connector-j-9.7.0.jar;src" HospitalManagement
```

---

## 🖥️ Usage Walkthrough

1. Run the system to see the main dashboard menu:
   ```text
   Connection successful!
   HOSPITAL MANAGEMENT SYSTEM
   1. Add Patient
   2. View Patients
   3. View Doctors
   4. Book Appointment
   5. Exit
   ```
2. **Add a Patient:** Select Option `1`, then enter the name, age, and gender of the patient.
3. **Check Patients/Doctors:** Select Options `2` or `3` to display formatted tables of registered patients and doctors.
4. **Book Appointment:** Select Option `4`, input the Patient ID, Doctor ID, and desired appointment date (format: `YYYY-MM-DD`). The system automatically validates if the doctor has any conflicting appointments on that date.
5. **Exit:** Select Option `5` to terminate the application and safely close the database connection.

---

## 🎯 Learning Objectives

*   **JDBC API:** Connects Java applications to relational databases using a driver manager.
*   **PreparedStatements:** Prevents SQL injection attacks and handles variables dynamically.
*   **Relational Schema Integrity:** Restricts booking appointments for invalid doctor/patient IDs using foreign keys.
*   **Modular OOP Design:** Separation of concerns between patient management (`Patient.java`), doctor directory (`Doctors.java`), and routing flow (`HospitalManagement.java`).

---

## ⚖️ License & Contributions
This project is open-source and intended for learning purposes. Pull requests, issues, and feature suggestions are welcome!