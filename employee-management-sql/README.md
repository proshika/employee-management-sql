# Employee Management System

A full-stack Employee Management System built using **Node.js, Express.js, MySQL, HTML, CSS, and JavaScript**. This application provides a dashboard to manage employee records, organize department information, and perform database operations efficiently.

## 🚀 Project Overview

The Employee Management System is designed to simplify employee record management through a web-based dashboard. It uses a RESTful API built with Express.js and a MySQL relational database to store and manage employee information.

The application allows users to perform CRUD operations (Create, Read, Update, Delete) on employee records and retrieve useful information through SQL queries.

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **API:** RESTful APIs
- **Tools:** VS Code, Git, GitHub, MySQL Workbench

## ✨ Key Features

- **Employee Management:** Add, view, update, and delete employee records.
- **Department Management:** Organize employees based on their departments.
- **Database Integration:** Store and retrieve employee information using MySQL.
- **REST API:** Handle frontend and backend communication using Express.js.
- **Relational Database:** Maintain relationships between employees and departments using foreign keys.
- **Dynamic Data Retrieval:** Fetch employee details using SQL queries.
- **Data Validation:** Validate employee information before storing it in the database.

## 🗄️ Database Design

The project uses a relational database with the following tables:

### 1. Employees Table

| Column | Description |
|---|---|
| EmployeeID | Primary Key |
| FirstName | Employee's first name |
| LastName | Employee's last name |
| DateOfBirth | Employee's date of birth |
| Gender | Employee's gender |
| DepartmentID | Foreign Key |
| JobTitle | Employee's designation |
| Salary | Employee's salary |
| HireDate | Employee joining date |

### 2. Departments Table

| Column | Description |
|---|---|
| DepartmentID | Primary Key |
| DepartmentName | Name of department |

**Relationship:** One department can have multiple employees. The `DepartmentID` in the Employees table references the Departments table.

## 🔗 API Endpoints

Example REST API structure:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/:id` | Get employee by ID |
| POST | `/api/employees` | Add a new employee |
| PUT | `/api/employees/:id` | Update employee details |
| DELETE | `/api/employees/:id` | Delete an employee |

*Note: Update these endpoints according to your actual backend implementation.*

## 📊 SQL Concepts Implemented

- Database creation and table relationships
- Primary Key and Foreign Key constraints
- SELECT, INSERT, UPDATE, DELETE operations
- WHERE, ORDER BY, GROUP BY, HAVING clauses
- Aggregate functions (COUNT, SUM, AVG, MAX, MIN)
- Joins (INNER JOIN, LEFT JOIN, RIGHT JOIN)
- Subqueries for data retrieval and analysis

## ⚙️ Installation and Setup

1. Clone the repository:

   ```bash
   git clone github.com/proshika/employee-management-sql
   ```

2. Navigate to the project directory:

   ```bash
   cd employee-management-system
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure your MySQL database and update database credentials in the project configuration.

5. Start the server:

   ```bash
   node server.js
   ```

6. Open the application in your browser using the configured local URL.

## 🎯 Learning Outcomes

- Developed practical experience in full-stack web development.
- Learned to build RESTful APIs using Node.js and Express.js.
- Improved understanding of relational database design and SQL queries.
- Implemented CRUD operations and database relationships.
- Understood frontend and backend integration.

## 👩‍💻 Author

**Proshika Patle**

- GitHub: [ProshikaPatle](github.com/proshika)

