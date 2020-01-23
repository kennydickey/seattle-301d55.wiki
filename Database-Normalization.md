There are three common forms of database normalization: 1st, 2nd, and 3rd normal form. They are also abbreviated as 1NF, 2NF, and 3NF respectively. 

1st Normal Form

From https://www.essentialsql.com/get-ready-to-learn-sql-8-database-first-normal-form-explained-in-simple-english/ (Links to an external site.)

The first step to constructing the right SQL table is to ensure that the information is in its first normal form. When a table is in its first normal form, searching, filtering and sorting information is easier. The rules to satisfy the 1st normal form are:

When the data is in a database table (Links to an external site.).  The table stores information in rows and columns where one or more columns, called the primary key, uniquely identify each row.
Each column contains atomic values, and should be not repeating groups of columns.
2nd Normal Form

From https://www.essentialsql.com/get-ready-to-learn-sql-10-database-second-normal-form-explained-in-simple-english/ (Links to an external site.)

A table is in 2nd Normal Form if:

The table is in 1st normal form, and
All the non-key columns are dependent on the table’s primary key.
We already know about the 1st normal form, but what about the second requirement?  Let me try to explain.

The primary key provides a means to uniquely identify each row in a table. When we talk about columns depending on the primary key, we mean, that in order to find a particular value, such as what color is Kris’ hair, you would first have to know the primary key, such as an EmployeeID, to look up the answer.

3rd Normal Form

From https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/ (Links to an external site.)

A table is in third normal form if:

A table is in 2nd normal form.
It contains only columns that are non-transitively dependent on the primary key