## Users
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `password_digest` | string | not-null |
| `session_token` | string | not-null, indexed, unique |
| `e-mail` | string | not-null, indexed, unique |
| `profileIds` | array | not-null, unique |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `profileIds, unique: true`

## Profiles
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not-null, primary_key |
| `user_id` | integer | not-null, indexed, unique |
| `username` | string | not-null |

* `user_id` references `users`

## Movies
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `title` | string | not-null, indexed |
| `year` | integer | not-null |
| `genreIds` | array | not-null |
| `description` | text | not-null |
| `thumbnail` | string | not-null | 
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* index on `title`

## Genres
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not-null, primary_key |
| `type` | string | not-null, indexed, unique |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* index on `type, unique: true`

## Movie_Genres
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not-null, primary_key |
| `movie_id` | integer | not-null, foreign_key, indexed |
| `genre_id` | integer | not-null, foreign_key, indexed |

* `genre_id` references `genres`
* `movie_id` references `movies`
* `index` on `genre_id, unique: true`
* `index` on `movie_id, unique: true`

## Lists
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `list_name` | string | not-null, unique |
| `profile_id` | integer | not-null, indexed, foreign_key, unique |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* `profile_id` references `profiles`
* index on `profile_id, unique: true`

## List_Movies
| column name | data type | details |
| :--- | :--- | :--- |
| `id` | string | not-null, primary_key |
| `list_id` | string | not-null, indexed, foreign_key |
| `movie_id` | integer | not-null, indexed, foreign_key |
| `created at` | datetime | not-null |
| `updated at` | datetime | not-null |

* `list_id` references `lists`
* `movie_id` references `movies`