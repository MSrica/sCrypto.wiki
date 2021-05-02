# User database

The first step was finding a place to put the database for testing. Local MySQL database was chosen as a first step. [MySQL Workbench](https://www.mysql.com/products/workbench/) was chosen to host a database on a localhost. A [dependency](https://mvnrepository.com/artifact/mysql/mysql-connector-java) was also added to the project.

## Simple actions
Actions such as viewing data in the database and adding a user in database were added. The user database contains user's username, password, API key and API secret.