## Users

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| username        | string         | not null      |
| email           | string         | not null      |
| image_url       | string         | not null      |
| password_digest | string         | not null      |
| session_token   | string         | not null      |
| timestamps      | datetime       |               |

## Posts

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| body            | string         | not null      |
| location        | string         | not null      |
| post_image_url  | string         | not null      |
| author_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |

## Likes

| column          | data type      | detail        |
| :---            |     :---:      |          :--- |
| id              | integer        | not null, primary key    |
| post_id         | integer        | not null, foreign key    |
| author_id       | integer        | not null, foreign key    |
| timestamps      | datetime       |               |