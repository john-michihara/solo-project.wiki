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
| title | string | not null |
| coverUrl | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table

## `notes`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| notebookId | integer | not null |
| title | string | not null |
| content | string | not null |
| color | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table
* `notebookId` references `notebooks` table

## `tags`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| name | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references `users` table

## `usedTags`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| tagId | integer | not null |
| noteId | integer | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `tagId` references `tags` table
* `noteId` references `notes` table