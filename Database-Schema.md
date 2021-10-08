![](https://raw.githubusercontent.com/jdrichardsappacad/mod-5-extra-resources/main/assets/dbschemas/evernote.jpg)

## Users
| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| userName        | string    | not null              |
| email           | string    | not null, unique      |
| hashedPassword  | string    | not null              |


## Notes
| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| userId          | integer   | not null, foreign key |
| notebookId      | integer   | not null, foreign key |
| title           | varchar   | not null              |
| content         | text      | not null              |
* `userId` references `users` table
* `notebookId` references the 'notebook'table


## Notebook
| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| userId          | integer   | not null, foreign key |
| title           | varchar   | not null              |
* `userId` references `users` table