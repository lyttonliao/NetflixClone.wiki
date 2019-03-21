## User
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `password_digest` | string | not-null |
| `session_token` | string | not-null, indexed, unique |
| `e-mail` | string | not-null, indexed, unique |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* user `has many` lists
* user `has many` list_movies `through` lists

## Movie
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `title` | string | not-null |
| `year` | integer | not-null |
| `description` | text | not-null |
| `genre_id` | integer | non-null, indexed, foreign_key |
| `thumbnail` | string | not-null | 
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* movie `belongs to` genre
* movie `has many` list_movies


## Genre
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `type` | string | not-null, indexed, unique |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* genre `has many` movies

## List
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `list_name` | string | not-null, unique |
| `user_id` | integer | not-null, indexed, foreign_key |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* list `belongs to` user

## List_Movie
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `list_id` | string | not-null, indexed, foreign_key |
| `movie_id` | integer | not-null, indexed, foreign_key |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* list_movie `belongs to` list
* list_movie `belongs to` movie