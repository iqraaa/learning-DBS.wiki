Name Iqra Asghar
Class mcs1 morning
Roll number 04

DDL
 Data Definition Language, DDL is a computer language that is used to define data structures. In Database Management Systems (DBMS), it is used to specify a database scheme as a set of definitions . In SQL, the Data Definition Language (DDL) allows you to create, alter, and destroy database objects.


DDL Statements
DDL refers to "Data Definition Language", a subset of SQL statements that change the structure of the database schema in some way, typically by creating, deleting, or modifying schema objects such as databases, tables, and views. Most Impala DDL statements start with the keywords CREATE, DROP, or ALTER.

The Impala DDL statements are:

ALTER TABLE Statement
ALTER VIEW Statement
COMPUTE STATS Statement
CREATE DATABASE Statement
CREATE FUNCTION Statement
CREATE ROLE Statement 
CREATE TABLE Statement
CREATE VIEW Statement
DROP DATABASE Statement
DROP FUNCTION Statement
DROP ROLE Statement 
DROP TABLE Statement
DROP VIEW Statement
GRANT Statement 
REVOKE StateTment




Data manipulation language

A data manipulation language similar to a computer programming language used for selecting, inserting, deleting and updating data in a database. 

A popular data manipulation language is that of Structured Query Language (SQL), which is used to retrieve and manipulate data in a relational database. Other forms of DML are those used by IMS/DLI, CODASYL databases, such as IDMS and others.

  these verbs are:

SELECT ... FROM ... WHERE ...
INSERT INTO ... VALUES ...
UPDATE ... SET ... WHERE ...
DELETE FROM ... WHERE ...



Difference  between DDL,  DML 

DDL – Data Definition Language: statements used to define the database structure or schema. Some examples:
CREATE – to create objects in the database
ALTER – alters the structure of the database
DROP – delete objects from the database
TRUNCATE – remove all records from a table, including all spaces allocated for the records are removed
COMMENT – add comments to the data dictionary
RENAME – rename an object
They are called Data Definition since they are used for defining the data. That is the structure of the data is known through these DDL commands.


DML – Data Manipulation Language: statements used for managing data within schema objects. Some examples:
SELECT – retrieve data from the a database
INSERT – insert data into a table
UPDATE – updates existing data within a table
DELETE – deletes all records from a table, the space for the records remain


DML commands are used for data manipulation. Some of the DML commands
insert,select,update,delete etc. 

DML are not auto-commit. i.e. you can roll-back the operations, but DDL are auto-commit


Data types in mysql.

data types

in mysql there are main three types:text,number,and data\time types.

text type

CHAR (size)

VARCHAR (size)

TINYTEXT

TEXT

BLOB

MEDIUMTEXT

MEDIUMBLOB

LONGTEXT

LONGBLOB

ENUM (x,y,z,etc)

SET

Number type

Data types

TINYINT(size)

SMALLINT(size)

MEDIUMINT(size)

Float(size,d)

Double(size,d)

DECIMAL(size,d)

Date types

DATE()

DATETIME()

TIMESTAMP

TIME



