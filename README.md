
This SQL program demonstrates the basic operations of creating a table and inserting student records into a database.

The program creates a "student" table with student ID, name, and marks, and then inserts sample student data into the table.

SQL Operations Used

1. Drop Table

DROP TABLE IF EXISTS student;

This removes the "student" table if it already exists. It prevents an error when creating the table again.

2. Create Table

CREATE TABLE student (
    student_id INT,
    name VARCHAR(20),
    Marks INT
);

The "student" table contains three columns:

Column| Data Type| Description
"student_id"| INT| Stores the student's ID
"name"| VARCHAR(20)| Stores the student's name
"Marks"| INT| Stores the student's marks

3. Insert Records

INSERT INTO student (student_id, name, marks)
VALUES
(1, 'Aman', 80),
(2, 'Riya', 70);

This inserts two student records:

- Aman — 80 marks
- Riya — 70 marks

Purpose

The purpose of this practical is to understand the basic SQL commands:

- "DROP TABLE"
- "CREATE TABLE"
- "INSERT INTO"
- "VALUES"

Expected Data

After executing the SQL code, the "student" table contains:

student_id| name| Marks
1| Aman| 80
2| Riya| 70

How to Run

1. Open a MySQL/SQL database environment.
2. Copy the SQL code into the SQL editor.
3. Execute the commands in order.
4. Use the following command to view the records:

SELECT * FROM student;

Conclusion

This practical demonstrates how to create a simple student table and insert records using SQL.
