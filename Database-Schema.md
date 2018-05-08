## Users

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| username        | string         | not null      |
| email           | string         | not null      |
| work            | string         |  optional     |
| school          | string         |  optional     |
| hometown        | string         |  optional     |
| image_url       | string         |  optional     |
| password_digest | string         | not null      |
| session_token   | string         | not null      |
| timestamps      | datetime       |               |

## Posts

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| body            | string         | not null      |
| post_image_url  | string         |       |
| author_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |

## Comments

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| body            | string         | not null      |
| author_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |

## Likes

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| post_id         | integer        | not null, foreign key    |
| author_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |

## Friendships

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| friend_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |
