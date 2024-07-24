## Database Schema:

![image](https://github.com/user-attachments/assets/b0c4ad3e-8813-48fb-b4cd-cbb1a0b4624c)

## _users_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| password | string | not null |
| created\_at | date |     |
| updated\_at | date |     |

## _boards_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| owner\_id | integer | not null |
| name | string | not null, unique |
| description | string |     |
| created\_at | date |     |
| updated\_at | date |     |

## _users_in_board_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| board\_id | integer | not null |
| user\_id | integer | not null |
| created\_at | date |     |
| updated\_at | date |     |

## _lists_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| name | string | not null |
| board\_id | integer | not null |
| created\_at | date |     |
| updated\_at | date |     |

## _cards_ 

| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| title | string | not null |
| list\_id | integer | not null |
| description | string | not null |
| created\_at | date |     |
| updated\_at | date |     |

## _card_tasks_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| card\_id | integer | not null |
| description | string | not null |
| completed | boolean | not null |
| created\_at | date |     |
| updated\_at | date |     |

## _comments_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| user\_id | integer | not null |
| card\_id | integer | not null |
| content | string | not null |
| description | string | not null |
| created\_at | date |     |
| updated\_at | date |     |