## Users

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
username | string | not null, unique
profile_image_id | string | indexed, foreign key
banner_image_id | string | indexed, foreign key
password_digest | string | not null
session_token | string | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

## Photos

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
title | string | not null, unique
image | string | paperclip attachment, presence: true
uploader_id | integer | not null, indexed, foreign key
preferred_order | integer | default: null
created_at | datetime | not null
updated_at | datetime | not null

## Follows

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
follower_id | integer | not null, indexed, foreign key
followee_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

## Likes
(This table may not be necessary)

column name | data type | details
------------------- | ------------- | --------------------------
id | integer | not null, primary key
liker_id | integer | not null, indexed, foreign key
liked_photo_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

## Seeded Profiles

Grab seeds from Pexels. The database will reset to these seeds every 24 hours.

* Nature Boy (lake, river, forest, night sky, mountains)
* City Girl (bridge, skyscraper, road, urban buildings/architecture)
* Animal Lover (dogs, cats, horses, birds, fish)
* People Person (love, family, sports, music)
* Food Obsessed (coffee, kitchen, restaurant, bar)
* Demo User (random photos)