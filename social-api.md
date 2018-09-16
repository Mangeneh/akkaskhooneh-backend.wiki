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

**Status code:** 200_OK

# POST /social/change-pic/

## Request

| parameter       | type |
| --------------- | ---- |
| profile_picture | file |

## Response

**Status code:** 200_OK

# METHOD /social/pictures/

###### TODO #9

# METHOD /social/pictures/\<str:username>/

###### TODO #10

# METHOD /social/create-new-post/

###### TODO #11

# METHOD /social/boardsdetails/\<int:board_id>/

###### TODO #12

# METHOD /social/create-new-board/

###### TODO #13

# METHOD /social/boards/

###### TODO #14

# METHOD /social/boards/\<str:username>/

###### TODO #15

# METHOD /social/addnewposttoboard/

###### TODO #16

# METHOD /social/deletepostfromboard/

###### TODO #17

# METHOD /social/deleteboard/

###### TODO #18

# METHOD /social/post/\<int:id>/

###### TODO #19

# METHOD /social/search/user/

###### TODO #20

# METHOD /social/feed/

###### TODO #21

# METHOD /social/search/tags/

###### TODO #22

# METHOD /social/search/followers/\<str:username>/

###### TODO #23

# METHOD /social/search/following/\<str:username>/

###### TODO #24

# METHOD /social/followers/\<str:username>/

###### TODO #25

# METHOD /social/following/\<str:username>/

###### TODO #26

# METHOD /social/tophashtag/

###### TODO #27

# POST /social/request/

###### TODO #28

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
| request_id   | integer | yes      |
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
