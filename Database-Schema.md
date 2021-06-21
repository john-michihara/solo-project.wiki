## `users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `notebooks`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| coverUrl | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `notes`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| notebookId | integer | not null |
| title | string | |
| content | string | |
| color | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `tags`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| name | string | not null |

## `usedTags`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| tagId | integer | not null |
| noteId | integer | not null |