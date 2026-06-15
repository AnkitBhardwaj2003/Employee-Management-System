# Employee Management System

## Project Description

Employee Management System is a Java EE web application developed using JSP, Servlets, JDBC, MySQL, and Apache Tomcat.

The system allows users to:

- Login securely
- Add new employees
- View employee records
- Update employee details
- Delete employees
- Sort employees by salary
- Send email notifications after employee registration

---

## Technologies Used

- Java
- JSP
- Servlets
- JDBC
- MySQL
- Apache Tomcat 9
- Eclipse IDE
- HTML
- CSS

---

## Project Structure

src/main/java

- com.ems.dao
- com.ems.model
- com.ems.servlet
- com.ems.util

src/main/webapp

- login.jsp
- index.jsp
- dashboard.jsp
- employeeList.jsp
- editEmployee.jsp
- success.jsp
- error.jsp

---

## Required Software

1. JDK 21 or above
2. Eclipse IDE for Enterprise Java Developers
3. Apache Tomcat 9
4. MySQL Server
5. MySQL Workbench

---

## Database Setup

1. Open MySQL Workbench.
2. Create a database:

```sql
CREATE DATABASE employee_db;
```

3. Execute the SQL queries provided in:

```
database.sql.txt
```

---

## Configuration

### MySQL Configuration

File:

```
src/main/java/com/ems/util/DBConnection.java
```

Update:

```java
String username = "root";
String password = "your_mysql_password";
```

---

### Email Configuration

File:

```
src/main/java/com/ems/util/EmailUtility.java
```

Update:

```java
final String fromEmail = "yourgmail@gmail.com";
final String password = "your_gmail_app_password";
```

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/AnkitBhardwaj2003/Employee-Management-System.git
```

2. Import the project into Eclipse.

3. Configure Tomcat 9.

4. Configure MySQL database.

5. Update database credentials.

6. Update Gmail App Password.

7. Right Click Project → Run As → Run on Server.

8. Open:

```
http://localhost:8080/Employee_Management_System/
```

---

## Features

- User Login
- Add Employee
- View Employees
- Edit Employee
- Delete Employee
- Sort Employees by Salary
- Email Notification
- Dashboard Navigation

---

## Author

Ankit Bhardwaj

GitHub:
https://github.com/AnkitBhardwaj2003
