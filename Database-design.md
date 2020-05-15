## Users Table

| Column Data Type   |  Id int NOT NULL AUTO_INCREMENT | Email VARCHAR(40) NOT NULL  | Username VARCHAR(30)  | Password VARCHAR(30) NOT NULL |
|--------------|-----------------------------|-----------------------|-------------------------------|------------|
| Example Data | 123450 |‘johncitizen@google.com’    | John117               | MyPa55w0RD                    |

The primary key of the users table is the email, as a user should only be able to make 1 account using 1 email.

## Posts Table

| Column Data Type       | Id int NOT NULL AUTO_INCREMENT | Title VARCHAR(30)         | Content TEXT |Date posted | Owner |
|--------------|--------------------------------|---------------------------|--------------|-----------------|------------|
| Example Data | '5'                            | 'Programming at swinburne'| 'programming at swinburne starts in the first year...'  | '23:04:2020' | 123450 |

The primary key of the posts table is the Id
## SQL Commands for DB Creation
```SQL
CREATE DATABASE voces_db

CREATE TABLE Users (
	Id INT NOT NULL AUTO_INCREMENT,
	Email VARCHAR(40) NOT NULL UNIQUE,
	Username VARCHAR(30),
	Password VARCHAR(30) NOT NULL,
	Date_Joined DATE NOT NULL,
	image_url VARCHAR(40),
	PRIMARY KEY (Id)
);

CREATE TABLE Posts (
	Id int NOT NULL AUTO_INCREMENT,
	Title VARCHAR(30),
	Content TEXT,
	Date_posted DATE,
	OwnerId Int NOT NULL,
	Draft BOOLEAN NOT NULL,
	image_url VARCHAR(40),
	PRIMARY KEY (Id),
	FOREIGN KEY (OwnerId) REFERENCES Users(Id)
);
```

## SQL Commands for DB Data Retrieval
The first command you should run to make sure you are using the correct table and DB is:
```SQL
USE VOCES_DB;
```
To retrieve all user data from the users table:
```SQL
SELECT Id,Username,Password,Email FROM Users;
```
To retrieve all post data, use this query:
```SQL
SELECT Id,Title,Content,Date_posted,OwnerId FROM Posts;
```

## SQL Commands for DB Data Insertion
To insert a row into the users table:
```SQL
INSERT INTO Users (Id,Username,Password,Email,Date_Joined)
VALUES ("1","John117","pa55w0Rd","john@gmail.com", "2020-05-06");
```
To insert a row into the posts table:
```SQL
INSERT INTO Posts (Id,Title,Content,Date_posted,OwnerId,Draft)
VALUES ("1","Programming at swinburne","Programming at swinburne is good","05/05/05","1",True);
```
Please note that the OwnerId for the post should refer to the Id of a user in the database.