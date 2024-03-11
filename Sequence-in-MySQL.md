#  **SEQUENCE IN MY SQL**

## **1.1 Sequence :**
1. A sequence is a user created database object that can be shared by multiple users to generate integers.
2. Can automatically generate unique numbers.
3. It is a shareable object.
4. Used to create primary key values.


A sequence in MySQL is an arrangement of integers generated in the ascending order (1, 2, 3, and so on) on specific demand. Sequences are used in the databases to generate unique numbers. Many applications require each row of a table to contain a distinct value, such as student roll number in student_table, employee numbers in HR, customer ID in CRM, etc. To fulfill this type of arrangement, we use sequences that provide an easy way to generate them.
MySQL does not provide any built-in function to create a sequence for a table's rows or columns. But we can generate it via [SQL](https://www.javatpoint.com/sql-tutorial) query. In this article, we are going to describe how to create a sequence in MySQL using SQL query.

## **1.2 Syntax:**

1. CREATE SEQUENCE sequence_name
2. START WITH initial_value
3. INCREMENT BY increment_value
4. MINVALUE minimum value
5. MAXVALUE maximum value
6. CYCLE|NOCYCLE 
7. CACHE|NOCYCLE;
8. INSERT into table_name VALUES (sequence_name.nextval);

## **1.3 Example:**

1. CREATE SEQUENCE seq_2
2. start with 100
3. increment by -1
4. minvalue 1
5. maxvalue 100
6. cycle ;
6. INSERT into student VALUES (seq_1.nextval);