| username   | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

##Users

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
username | string | not null, unique
profile_image | string |
banner_image | string |
password_digest | string | not null
session_token | string | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

##Photos

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
title | string | not null, unique
image_url | string | not null
uploader_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null



##Likes

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
liker_id | integer | not null, indexed, foreign key
photo_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null


##Follows

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
liker_id | integer | not null, indexed, foreign key
user_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

