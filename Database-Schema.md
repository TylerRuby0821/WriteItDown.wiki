Schema for PostgresQL using Sequelize ORM


***

# Users
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|username       | string    |not null, indexed, unique
|email	        | string    |not null, indexed, unique
|hashedPassword | string    |not null
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Unique index on Username
* Unique index on Email

# NoteBooks
| column name   | data type | details
|---------------|-----------|----------|
|notebookId	| integer   |not null, primary key
|userId         | integer   |not null, indexed, foreign key
|name           | string    |not null, unique
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

# Notes
| column name   | data type | details
|---------------|-----------|----------|
|noteId	        | integer   |not null, primary key
|notebookId	| integer   |foreign key
|userId         | integer   |not null, indexed, foreign key
|title          | string    |not null
|noteContent    | TEXT      |not null
|tags           | string    |not null
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

