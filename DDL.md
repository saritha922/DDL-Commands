**Create a new database named company\_db and use it for the subsequent tasks**



create database company\_db;

Query OK, 1 row affected (0.0474 sec)

&#x20;MySQL  localhost:3306 ssl  college\_db  SQL > use company\_db;

Default schema set to `company\_db`.

Fetching global names, object names from `company\_db` for auto-completion... Press ^C to stop.

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL >



Create the following tables:

employees with columns id, name, department\_id, and salary



create table employees

&#x20;-> (emp\_id int primary key,emp\_name varchar(50),department varchar(30),salary decimal(10,2));

Query OK, 0 rows affected (0.0739 sec)

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc employees;

+------------+---------------+------+-----+---------+-------+

| Field      | Type          | Null | Key | Default | Extra |

+------------+---------------+------+-----+---------+-------+

| emp\_id     | int           | NO   | PRI | NULL    |       |

| emp\_name   | varchar(50)   | YES  |     | NULL    |       |

| department | varchar(30)   | YES  |     | NULL    |       |

| salary     | decimal(10,2) | YES  |     | NULL    |       |

+------------+---------------+------+-----+---------+-------+                    



**departments with columns id, name, and location**



create table departments

&#x20; -> (id int,name varchar(50),location varchar(30));

Query OK, 0 rows affected (0.0633 sec)

&#x20;                                         

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc departments;

+----------+-------------+------+-----+---------+-------+

| Field    | Type        | Null | Key | Default | Extra |

+----------+-------------+------+-----+---------+-------+

| id       | int         | YES  |     | NULL    |       |

| name     | varchar(50) | YES  |     | NULL    |       |

| location | varchar(30) | YES  |     | NULL    |       |

+----------+-------------+------+-----+---------+-------+               



**projects with columns id, name, department\_id, and budget**



create table projects

\-> (id int,name varchar(50),dep\_id int, budget decimal(10,2));

Query OK, 0 rows affected (0.0665 sec)

MySQL  localhost:3306 ssl  company\_db  SQL > desc projects;

+--------+---------------+------+-----+---------+-------+

| Field  | Type          | Null | Key | Default | Extra |

+--------+---------------+------+-----+---------+-------+

| id     | int           | YES  |     | NULL    |       |

| name   | varchar(50)   | YES  |     | NULL    |       |

| dep\_id | int           | YES  |     | NULL    |       |

| budget | decimal(10,2) | YES  |     | NULL    |       |

+--------+---------------+------+-----+---------+-------+               



**Add primary key constraints to the id columns of each table**



alter table departments

\-> add primary key (id);

Query OK, 0 rows affected (0.1311 sec)



Records: 0  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc departments;

+----------+-------------+------+-----+---------+-------+

| Field    | Type        | Null | Key | Default | Extra |

+----------+-------------+------+-----+---------+-------+

| id       | int         | NO   | PRI | NULL    |       |

| name     | varchar(50) | YES  |     | NULL    |       |

| location | varchar(30) | YES  |     | NULL    |       |

+----------+-------------+------+-----+---------+-------+           



**Create an index on the name column of the employees table**



create index idx\_emp\_name

\-> on employees (emp\_name);

Query OK, 0 rows affected (0.0672 sec)



Records: 0  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc employees;

+------------+---------------+------+-----+---------+-------+

| Field      | Type          | Null | Key | Default | Extra |

+------------+---------------+------+-----+---------+-------+

| emp\_id     | int           | NO   | PRI | NULL    |       |

| emp\_name   | varchar(50)   | YES  | MUL | NULL    |       |

| department | varchar(30)   | YES  |     | NULL    |       |

| salary     | decimal(10,2) | YES  |     | NULL    |       |

+------------+---------------+------+-----+---------+-------+         



**Write DDL commands to modify the salary column of the employees table to have a default value of 50000**



&#x20;alter table employees

&#x20;-> modify salary decimal(10,2)default 50000;

Query OK, 0 rows affected (0.0505 sec)



Records: 0  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc employees;

+------------+---------------+------+-----+----------+-------+

| Field      | Type          | Null | Key | Default  | Extra |

+------------+---------------+------+-----+----------+-------+

| emp\_id     | int           | NO   | PRI | NULL     |       |

| emp\_name   | varchar(50)   | YES  | MUL | NULL     |       |

| department | varchar(30)   | YES  |     | NULL     |       |

| salary     | decimal(10,2) | YES  |     | 50000.00 |       |

+------------+---------------+------+-----+----------+-------+       

&#x20;     

**Write DDL commands to drop the location column from the departments table** 



alter table departments

\-> drop column location;

Query OK, 0 rows affected (0.1063 sec)



Records: 0  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc departments;

+-------+-------------+------+-----+---------+-------+

| Field | Type        | Null | Key | Default | Extra |

+-------+-------------+------+-----+---------+-------+

| id    | int         | NO   | PRI | NULL    |       |

| name  | varchar(50) | YES  |     | NULL    |       |

+-------+-------------+------+-----+---------+-------+          



**Write DDL commands to rename the budget column of the projects table to allocated\_budget**



alter table projects

&#x20;                                          -> rename column budget to allocated\_budget;

Query OK, 0 rows affected (0.0638 sec)



Records: 0  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  company\_db  SQL > desc projects;

+------------------+---------------+------+-----+---------+-------+

| Field            | Type          | Null | Key | Default | Extra |

+------------------+---------------+------+-----+---------+-------+

| id               | int           | YES  |     | NULL    |       |

| name             | varchar(50)   | YES  |     | NULL    |       |

| dep\_id           | int           | YES  |     | NULL    |       |

| allocated\_budget | decimal(10,2) | YES  |     | NULL    |       |

+------------------+---------------+------+-----+---------+-------+





