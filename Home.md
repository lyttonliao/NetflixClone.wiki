## Users
| column name | data type | details |
| :--- | :--- | :--- |
| id | string | not-null, primary_key |
| password_digest | string | not-null |
| session_token | string | not-null |
| e-mail | string | not-null, indexed, unique |
| created at | datetime | not-null |
| updated at | datetime | not-null |