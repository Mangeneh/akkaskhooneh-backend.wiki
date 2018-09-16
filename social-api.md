# GET /social/profile/\<str:username>/

## Response

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| username         | string |
| fullname         | string |
| bio              | string |
| following        | int    |
| followers        | int    |
| email            | string |
| profile_picture  | string |
| following_status | int    |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/profile/

## Response

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| username         | string |
| fullname         | string |
| bio              | string |
| following        | int    |
| followers        | int    |
| email            | string |
| profile_picture  | string |
| following_status | int    |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/change-pic/

## Request

| parameter      | type    | required |
| ---------------| :-----: | :------: |
| profile_picture| file  | yes      |

## Response

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/pictures/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| post_picture     | string |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/pictures/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| post_picture     | string |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/create-new-post/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| picture      | file    | yes      |
| caption      | string  | no       |
| tag_list     | list    | no       |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 201_Created

# GET /social/boardsdetails/\<int:board_id>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| post_picture     | string |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/create-new-board/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| name         | string  | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| id        | int     |

**is_authenticated:** true

**Status code:** 201_Created

# GET /social/boards/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter | type      |
| --------- | --------- |
| id        | int       |
| name      | string    |
| count     | int       |
| last_pics | list_file |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/boards/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter | type      |
| --------- | --------- |
| id        | int       |
| name      | string    |
| count     | int       |
| last_pics | list_file |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/addnewposttoboard/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| post_id      | int     | yes      |
| board_id     | int     | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string     |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/deletepostfromboard/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| post_id      | int     | yes      |
| board_id     | int     | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/deleteboard/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| board_id     | int     | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/post/\<int:id>/

## Response

| parameter        | type     |
| ---------------- | -------- |
| id               | int      |
| post_picture     | string   |
| caption          | string   |
| is_liked         | bool     |
| likes_count      | int      |
| comments_count   | int      |
| tags_list        | list     |
| profile_picture  | string   |
| owner_username   | string   |
| time             | string   |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/search/user/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |
| search       | string  | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| username         | string  |
| is_private       | bool    |
| profile_picture  | string  |
| fullname         | string  |
| following_status | int     |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/feed/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type     |
| ---------------- | -------- |
| id               | int      |
| post_picture     | string   |
| caption          | string   |
| is_liked         | bool     |
| likes_count      | int      |
| comments_count   | int      |
| profile_picture  | string   |
| owner_username   | string   |
| time             | string   |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/search/tags/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |
| search       | string  | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| tag_id           | string  |
| tag_name         | string  |
| profile          | file    |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/search/followers/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |
| search       | string  | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| username         | string  |
| is_private       | bool    |
| profile_picture  | string  |
| fullname         | string  |
| following_status | int     |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/search/following/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |
| search       | string  | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| username         | string  |
| is_private       | bool    |
| profile_picture  | string  |
| fullname         | string  |
| following_status | int     |

**is_authenticated:** true

**Status code:** 200_OK

# METHOD /social/followers/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| username         | string  |
| is_private       | bool    |
| profile_picture  | string  |
| fullname         | string  |
| following_status | int     |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/following/\<str:username>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type    |
| ---------------- | ------- |
| username         | string  |
| is_private       | bool    |
| profile_picture  | string  |
| fullname         | string  |
| following_status | int     |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/tophashtag/

## Request

Noting.

**is_authenticated:** true

## Response

| parameter        | type    |
| ---------------- | ------- |
| total_pages      | integer |
| count            | integer |
| results          | list    |

### results list:

| parameter        | type    |
| ---------------- | ------- |
| tag_id           | integer |
| tag_name         | string  |
| picture          | string  |

**Status code:** 200_OK

# POST /social/request/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter                  | type      |
| -------------------------- | --------- |
| id                         | int       |
| requester_username         | string    |
| requester_username_picture | string    |
| request_time               | string    |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/tag/\<int:tag_id>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | integer | no       |

**is_authenticated:** true

## Response

| parameter   | type    |
| ----------- | ------- |
| count       | integer |
| total_pages | integer |
| results     | list    |

### Results list:

| parameter       | type    |
| --------------- | ------- |
| id              | integer |
| owner_username  | string  |
| profile_picture | string  |
| post_picture    | string  |
| caption         | string  |
| likes_count     | integer |
| comments_count  | integer |
| time            | string  |
| is_liked        | boolean |

**Status code:** 200_OK

# POST /social/request/accept/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| username     | string  | yes      |
| accept       | boolean | yes      |

**is_authenticated:** true

## Response

| parameter | type    |
| --------- | ------- |
| liked     | boolean |

**Status code:** 200_OK

# METHOD /social/followrequest/

###### TODO #31

# POST /social/like/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| post_id      | integer | yes       |

**is_authenticated:** true

## Response

| parameter | type    |
| --------- | ------- |
| liked     | boolian |

**Status code:** 200_OK

# POST /social/comment/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| post_id      | integer | yes      |
| content      | string  | no       |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 201_CREATED

# GET /social/comment/\<int:post_id>/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type   |
| ---------------- | ------ |
| id               | int    |
| profile_picture  | string |
| username         | string |
| comment          | string |
| time             | string |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/request/delete/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| username     | string  | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 200_OK

# POST /social/unfollow/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| username     | string  | yes      |

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**is_authenticated:** true

**Status code:** 200_OK

# GET /social/notification/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| page         | int     | no       |

## Response

| parameter        | type   |
| ---------------- | ------ |
| count            | int    |
| total_pages      | int    |
| results          | list   |

### Results list

| parameter        | type   |
| ---------------- | ------ |
| subject_user     | string |
| notif_type       | int    |
| profile_picture  | string |
| time             | string |
| data             | json   |

**is_authenticated:** true

**Status code:** 200_OK


