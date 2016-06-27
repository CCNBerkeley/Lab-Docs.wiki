A better place for notes on commands in terminal, sql, psiturk, etc. than desktop stickies.

### Custom Bash
Command aliases and function definitions can be put in the bashrc profile (see the software and config wiki page).   
* ```cl``` is one such function, which executes cd, clear, and ls. (use like cd)

### MySQL
Starting and checking the server:
* ```mysql.server start``` will start the server from the terminal.
* ```mysql.server status``` shows the status of the mysql server

Server login and interactive use:
* ```mysql -u [username] -p``` allows for interactive server access and prompts for a password
* ```show databases;``` lists databases when interacting with the mysql server
* ```use [database name];``` selects a database to access
* ```show tables;``` lists tables belonging to a database
* ```create table [new table name] like [extant table name];``` creates a new table using an old one as a template
* ```select * from [table name];``` retrieves all data from a table
* ```drop * from [table name];``` removes all data from a table
* ```exit;``` exits interactive access

Database Configuration:
* ```show grants;``` displays a list of users and their read/write privileges
   
Notes:
* User privileges are stored in the mysql database "mysql" as part of the "user" table. 