Name Iqra Asghar
Class mcs1 mornng
Roll no 04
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

