[Link to the DB schema](https://dbdiagram.io/d/62b04f4769be0b672c01984b)
![Untitled (1)](https://user-images.githubusercontent.com/77973029/174585417-05a81848-1f66-45cb-819d-28ae678b398b.png)
- ### users



| field      | type      | null | key | default | extra          | note        |
|------------|-----------|------|-----|---------|----------------|-------------|
| id         | int       | no   | pk  | null    | auto_increment |             |
| username   | varchar   | no   |     | null    |                |             |
| password   | varchar   | no   |     | null    |                |             |
| introduction        | varchar   | no   |     | null    |                |             |
| email      | varchar   | no   |     | null    |                |             |
| profileImg      | varchar   | no   |     | null    |                |             |
| created_at | timestamp | no   |     | null    |                |             |
| update_at | timestamp | no   |     | null    |                |             |
| is_admin   | tinyint   | no   |     | null    |                |             |
- ### saved

| field   | type | null | key | default | extra          | note |
|---------|------|------|-----|---------|----------------|------|
| id      | int  | no   | pk  | null    | auto_increment |      |
| user_id | int  | no   | fk  | null    |                |      |
| post_id | int  | no   | fk  | null    |                |      |
- ### posts

| field      | type      | null | key | default | extra          | note            |
|------------|-----------|------|-----|---------|----------------|-----------------|
| id         | int       | no   | pk  | null    | auto_increment |                 |
| user_id    | int       | no   | fk  | null    |                |                 |
| user_order | int       | no   |     | null    |                | user's nth post |
| title      | varchar   | no   |     | null    |                |                 |
| day        | date      | no   |     | null    |                |                 |
| created_at | timestamp | no   |     | null    |                |                 |
- ### points

| field   | type    | null | key | default | extra          | note |
|---------|---------|------|-----|---------|----------------|------|
| id      | int     | no   | pk  | null    | auto_increment |      |
| post_id | int     | no   | fk  | null    |                |      |
| diary   | varchar | no   |     | null    |                |      |
| address | varchar | no   |     | null    |                |      |
- ### photos

| field     | type    | null | key | default | extra          | note |
|-----------|---------|------|-----|---------|----------------|------|
| id        | int     | no   | pk  | null    | auto_increment |      |
| point_id  | int     | no   | fk  | null    |                |      |
| image     | varchar | no   |     | null    |                |      |
| is_sample | boolean | no   |     | null    |                |      |
- ### posts_hashtags

| field      | type | null | key | default | extra          | note |
|------------|------|------|-----|---------|----------------|------|
| id         | int  | no   | pk  | null    | auto_increment |      |
| post_id    | int  | no   | fk  | null    |                |      |
| hashtag_id | int  | no   | fk  | null    |                |      |
- ### hashtags

| field   | type    | null | key | default | extra          | note |
|---------|---------|------|-----|---------|----------------|------|
| id      | int     | no   | pk  | null    | auto_increment |      |
| content | varchar | no   |     | null    |                |      |