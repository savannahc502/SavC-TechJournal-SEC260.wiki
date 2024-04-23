# Introduction
Now that the MySQL database is installed and I have a LAMP stack configured (completed [Install MySQL Lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Install-MySQL-on-PHP-Server) first), I can play around with the database and its capabilities. 

***
# Basic Operations with MySQL
Here are some basic operations with the MySQL server. SQL Statement Syntax Links to an external site. explains in detail the rich syntax and functionality of the SQL statements that are illustrated below.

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

See [Literal Values](http://dev.mysql.com/doc/refman/5.7/en/literals.html) for how to write string, date, and other kinds of literals in MySQL.

Retrieving records from a table. Use a SELECT statement, and “*” to match all columns:
```
mysql> SELECT * FROM cats;
```

To select specific columns and rows by a certain condition using the WHERE clause:
```
mysql> SELECT name FROM cats WHERE owner = 'Charlie';
```