### users
|column name| data type | details|
|---|---|---|
|id|integer| not null, primary key|
|username|string| not null, indexed|
|password_digest|string| not null|
|email|string|not null, indexed|
|img_url|string|null|
|session_token|string| not null,indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|



***
### images
|column name| data type | details|
|---|---|---|
|id|integer|not null, primary key|
|img_title|string|not null,indexed|
|img_location|string|not null|
|img_description|string|not null|
|date_taken|datetime|not null,indexed|
|img_category|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

***
### likes
|column name| data type | details|
|---|---|---|
|id|integer|not null, primary key|
|img_id|integer|not null|
|user_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

user_id references users
img_id references images

***
### comments
|column name| data type | details|
|---|---|---|
|id|integer|not null, primary key|
|body|string|not null|
|img_id|integer|not null, indexed|
|user_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

user_id references users
img_id references images

***
### follows
|column name| data type | details|
|---|---|---|
|id|integer|not null, primary key|
|followee_id|integer|not null|
|follower_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|




