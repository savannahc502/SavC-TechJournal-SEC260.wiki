# Introduction
Now that the MySQL database is installed and I have a LAMP stack configured (completed [Install MySQL Lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Install-MySQL-on-PHP-Server) first), I can play around with the database and its capabilities. 

***
# Basic Operations with MySQL
Here are some basic operations with the MySQL server. [SQL Statement Syntax](https://www.w3schools.com/sql/sql_syntax.asp) explains in detail the rich syntax and functionality of the SQL statements that are illustrated below.

Log into your MySQL Server:
```
#> mysql -u root -p
```

Showing existing databases: 
```
mysql> SHOW DATABASES;
```


Creating a new database: 
```
mysql> CREATE DATABASE pets;
```

Check if the database has been created with `SHOW DATABASES;`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/80c5592c-0337-42d7-a5a4-691406151a06)

***
# Table Creation 

Creating a table inside a database.  First, pick the database in which you want to create the table with a USE: 
```
mysql> USE pets
```

The USE statement tells MySQL to use pets as the default database for subsequent statements. Next, create a table with a CREATE TABLE statement:
```
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
  name            VARCHAR(150) NOT NULL,                # Name of the cat
  owner           VARCHAR(150) NOT NULL,                # Owner of the cat
  birth           DATE NOT NULL,                        # Birthday of the cat
  PRIMARY KEY     (id)                                  # Make the id the primary key
);
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/80c4d959-b4c2-4aa6-8851-17b5f2544679)

Data types you can use in each column are explained in [Data Types ](http://dev.mysql.com/doc/refman/5.7/en/data-types.html) [Using Primary Keys](http://dev.mysql.com/doc/refman/5.7/en/data-types.html) explains the concept of a primary key. What follows a `#` on each line is a comment, which is ignored by the mysql client; see [Comment Syntax](http://dev.mysql.com/doc/refman/5.7/en/optimizing-primary-keys.html) for other comment styles.

Check if the table has been created with a SHOW TABLES statement:
```
mysql> SHOW TABLES;
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1ec567fe-96fd-4346-94e0-70f31caa6fdb)

***
DESCRIBE shows information on all columns of a table:
```
mysql> DESCRIBE cats;
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/796a1858-8d5b-4440-ba3d-a96dce35b7f4)

***
# Table Records

Adding records into a table.  Use, for example, an INSERT...VALUES
```
INSERT INTO cats ( name, owner, birth) VALUES
  ( 'Siggy', 'Harold', '2018-01-05' ),
  ( 'Freya', 'Gutenberg', '2017-11-10' ),
  ( 'Patches', 'Charlie', '2015-05-15' );
```


![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/d1950d3c-a973-4a29-943d-4cb5c399d768)
* See [Literal Values](http://dev.mysql.com/doc/refman/5.7/en/literals.html) for how to write string, date, and other kinds of literals in MySQL.

Retrieving records from a table. Use a SELECT statement, and “*” to match all columns:
```
mysql> SELECT * FROM cats;
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/08de6c23-52e0-4a59-b91f-64ecabe35d2e)

To select specific columns and rows by a certain condition using the WHERE clause:
```
mysql> SELECT name FROM cats WHERE owner = 'Charlie';
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9bc4ce24-4eef-418e-99df-a6d3795c15f6)

***
# Deleting in Tables 

Use a DELETE statement to delete a record from a table, specifying the criterion for deletion with the WHERE clause:
```
mysql> DELETE FROM cats WHERE name='Freya';
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/acc05713-7b23-430b-a76c-43b9f6121000)

***
# Adding or deleting a column from a table

Use an ALTER TABLE...ADD statement to add a column. You can use, for example, an AFTERclause to specify the location of the new column:
```
mysql> ALTER TABLE cats ADD gender CHAR(1) AFTER name;
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9be74ea1-d61f-400c-be46-63d10bdcca4d)

***
[SHOW CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/show-create-table.html) shows a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/show-create-table.html) statement, which provides even more details on the table:
```
mysql> SHOW CREATE TABLE cats\G
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2ba8d057-2b93-4001-8913-2fd6aaabf511)

***
Use ALTER TABLE...DROP to delete a column:
```
mysql> ALTER TABLE cats DROP gender;
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ee89c26a-dccd-408f-b0b0-4ddd6afc954c)

