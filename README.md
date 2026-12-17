# Student 22 - FSD-II Practical Exam

## Program 1 (E02): Create a Student Table and Insert a Record

Folder: `Student22_P1`

Create a Java JDBC program that creates a Student table in MySQL with student_id (primary key), roll_no, student_name, course, semester and city. Accept one student's details from the console and insert the record using PreparedStatement. Validate mandatory fields and display the number of rows inserted. If the table already exists, handle the situation gracefully.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.

## Program 2 (H07): Employee Directory Web Application Using Servlet and JDBC

Folder: `Student22_P2`

Create a web-based Employee Directory using JSP, Servlet, JDBC and MySQL. Implement add employee, view all employees, search by employee ID, update employee details and delete an employee. Use a model class and DAO for database operations, PreparedStatement for SQL, and JSP pages for forms and tabular output. Validate salary and required fields, handle duplicate IDs and missing records, and display operation-specific success/error messages. Keep JDBC code out of JSP pages.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
