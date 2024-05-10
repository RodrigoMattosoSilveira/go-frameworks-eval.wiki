# Introduction
You will use the same base project and [MySQL](https://dev.mysql.com/) database set up for all evaluations.

# Clone and initialize the project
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

# Write the SQL script to create our project tables
You will write this script in the `go-frameworks-eval/src/sql` folder
```
$ mkdir sql
```

Use your text editor to write the `create-table.sql` sql script:
```
DROP TABLE IF EXISTS user;
CREATE TABLE user (
  id INT AUTO_INCREMENT PRIMARY KEY NOT NULL,
  name VARCHAR (255) NOT NULL,
  email VARCHAR (255) NOT NULL,
  password VARCHAR (255) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

DROP TABLE IF EXISTS measurements;
CREATE TABLE measurements (
  id INT AUTO_INCREMENT PRIMARY KEY NOT NULL,
  user_id INTEGER NOT NULL,
  weight FLOAT NOT NULL,
  height FLOAT NOT NULL,
  body_fat FLOAT NOT NULL,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
  primary key (id),
  FOREIGN KEY (user_id) REFERENCES user(id)
);

```

In this SQL script, you:

* Delete (drop) the `user` and `measurements` tables; executing this command first makes it easier for you to re-run the script later if you want to start over with the table.
* Create an `user` table with six columns: id, name, email, password, created_at, updated_at. Each row’s id, created_at, and updated_at values are created automatically by the DBMS.
* Create an `measurement` table with seven columns: id, user_id, weight, height, body_fat, created_at updated_at. Each row’s id, created_at, and updated_at values are created automatically by the DBMS.

# Generate the project tables
Execute the just created SQL script in the command prompt"
```
```