### `Users`

| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| lastname        | string    | not null, indexed, unique  |
| firstname       | string    | not null, indexed, unique  |
| username        | string    | not null, indexed, unique  |
| email           | string    | not null, indexed, unique  |
| password_digest | string    | not null                   |
| session_token   | string    | not null, indexed, unique  |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

* has_many posts
* has_many likes
* has_many posts
* has_many friends
* has_one wall

### `Posts`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| title        | string    | not null                       |
| message      | text      | not null                       |
| wall_id      | integer   | not null, indexed, foreign key |
| poster_id    | integer   | not null, indexed, foreign key |
| liker_id     | integer   | not null, indexed, foreign key |
| commenter_id | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* belongs_to user
* has_many likes
* has_many comments

### `Comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| body         | text      | not null              |
| author_id    | integer   | not null, foreign key |

* belongs_to user
* has_many likes

### `Likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| owner_id    | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null ,indexed, foreign key |

* belongs_to user


### `Friendships`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* belongs_to user