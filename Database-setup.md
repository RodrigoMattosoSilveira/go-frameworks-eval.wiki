# Introduction
You will use the same base project and [MySQL](https://dev.mysql.com/) database set up for all evaluations.

# Clone and initialize the project
I have a repository including the basic artifacts to kick of our evaluations. I clode my engineering projects to `~/projets`.
```
$ cd ~/projects
git clone git@github.com:RodrigoMattosoSilveira/go-frameworks-eval.git
cd go-frameworks-eval
mkdir bin
mkdir pkg
mkdir src
cd src
go mod init madronetek.com/go-frameworks-eval
```

# Set up a database
Use the [MySQL CLI](https://dev.mysql.com/doc/refman/8.0/en/mysql.html) to define and activate the `fitness` database:

Open a new command prompt:
```
$
```

At the command prompt, log into MySQL:

```
$ mysql -u root -p
Enter password: <<type the root password>>

mysql>
```

At the mysql command prompt, create a database.

```
mysql> create database fitness;
```

Change to the database you just created so you can add tables.

```
mysql> use fitness;
Database changed
```

# Write the SQL script to create our project tables
You will write this script in the `go-frameworks-eval/src/sql` folder
```
$ mkdir sql
```

Use your text editor to write the `create-table.sql` sql script:
`~/projects/go-frameworks-eval/src/sql/setup-fitness-db.sql`
```
DROP TABLE IF EXISTS measurements;
CREATE TABLE measurements (
  id BIGINT AUTO_INCREMENT PRIMARY KEY NOT NULL,
  user_id BIGINT NOT NULL,
  weight FLOAT NOT NULL,
  height FLOAT NOT NULL,
  body_fat FLOAT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_category FOREIGN KEY (user_id) REFERENCES user(id)
);

DROP TABLE IF EXISTS user;
CREATE TABLE user (
  id BIGINT AUTO_INCREMENT PRIMARY KEY NOT NULL,
  name VARCHAR (255) NOT NULL,
  email VARCHAR (255) NOT NULL,
  password VARCHAR (255) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

In this SQL script, you:

* Delete (drop) the `measurements` and `user` tables, in this order; executing this command first makes it easier for you to re-run the script later if you want to start over with the table.
* Create an `user` table with six columns: id, name, email, password, created_at, updated_at. Each row’s id, created_at, and updated_at values are created automatically by the DBMS.
* Create an `measurement` table with seven columns: id, user_id, weight, height, body_fat, created_at updated_at. Each row’s id, created_at, and updated_at values are created automatically by the DBMS.

# Generate the project tables
Execute the just created SQL script in the command prompt"
```
$ mysql > source /path/to/create-tables.sql
```
At your`mysql` command prompt, use a SELECT statement to verify you’ve successfully created the tables:

```
$ mysql > select * from user;
```


```
$ mysql > select * from measurements;
```

# Find and Import the MySQL Driver
Now that you’ve got a database with its tables data, locate and import the MySQL database driver that will translate requests you make through functions in the `database/sql` package into requests the database understands.

In your browser, visit the [SQLDrivers](https://go.dev/wiki/SQLDrivers) wiki page to identify a driver you can use.

Use the list on the page to identify the driver you’ll use. For accessing MySQL in this tutorial, you’ll use [Go-MySQL-Driver](https://github.com/go-sql-driver/mysql/).

Open a different command prompt and, import the driver:
```
$ cd ~/projects/go-frameworks-eval/src
$ go get -u github.com/go-sql-driver/mysql
```

With the driver imported, you’ll start writing code to access the database.