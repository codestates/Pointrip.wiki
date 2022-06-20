[Link to the DB schema](https://dbdiagram.io/d/62b04f4769be0b672c01984b)
![Untitled (2)](https://user-images.githubusercontent.com/77973029/174591308-a85a7c27-446f-4718-8f31-1b2a8fab3b93.png)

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
| user_Id    | int       | no   | fk  | null    |                |                 |
| address | varchar       | no   |     | null    |                | user's nth post |
| title      | varchar   | no   |     | null    |                |                 |
| day        | date      | no   |     | null    |                |                 |
| diary     | varchar   | no   |     | null    |                |                 |

| latitude      | varchar   | no   |     | null    |                |                 |

| longitude      | varchar   | no   |     | null    |                |                 |

| created_at | timestamp | no   |     | null    |                |                 |
| update_at | timestamp | no   |     | null    |                |                 |




- ### photos

| field     | type    | null | key | default | extra          | note |
|-----------|---------|------|-----|---------|----------------|------|
| id        | int     | no   | pk  | null    | auto_increment |      |
| post_Id  | int     | no   | fk  | null    |                |      |
| image1     | varchar | no   |     | null    |                |      |
| image2     | varchar | no   |     | null    |                |      |
| image3     | varchar | no   |     | null    |                |      |
| image4     | varchar | no   |     | null    |                |      |
| image5     | varchar | no   |     | null    |                |      |


- ### posts_hashtags
