[Link to the DB schema](https://dbdiagram.io/d/628d1f51f040f104c18c14a1)
![PoinTrip-DB-schema](https://user-images.githubusercontent.com/81558906/170643300-ea8ff0e6-8dfb-42f3-ae4f-2f034da69afd.png)
- ### users

| field      | type      | null | key | default | extra          | note        |
|------------|-----------|------|-----|---------|----------------|-------------|
| id         | int       | no   | pk  | null    | auto_increment |             |
| nickname   | varchar   | no   |     | null    |                |             |
| password   | varchar   | no   |     | null    |                |             |
| bio        | varchar   | no   |     | null    |                |             |
| email      | varchar   | no   |     | null    |                |             |
| phone      | varchar   | no   |     | null    |                |             |
| image      | varchar   | no   |     | null    |                |             |
| created_at | timestamp | no   |     | null    |                |             |
| is_admin   | boolean   | no   |     | null    |                |             |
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