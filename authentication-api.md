# API info
#### In all api if is_authenticated : true
###### request header:
- **Authorization:** Bearer your_access_token

# POST /auth/login/

## Request

| parameter | type    | required |
| --------- | :-----: | :------: |
| email     | string  | yes      |
| password  | string  | yes      |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| refresh   | string  |
| access    | string  |

**Status code:** 200_OK

# POST /auth/register/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| email        | string  | yes      |
| username     | string  | yes      |
| password     | string  | yes      |
| fullname     | string  | no       |
| bio          | string  | no       |
| phone_number | integr  | no       |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| refresh   | string  |
| access    | string  |

**Status code:** 201_Created

# PUT /auth/changepassword/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| old_password | string  | yes      |
| new_password | string  | yes      |

**is_authenticated:** true

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**Status code:** 200_OK

# POST /auth/editprofile/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| bio          | string  | no       |
| fullname     | string  | no       |

**is_authenticated:** true

## Response

Noting.

**Status code:** 200_OK

# POST /auth/token/refresh/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| refresh      | string  | yes      |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| access    | string  |

**Status code:** 200_OK

# POST /auth/token/verify/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| token        | string  | yes      |

**is_authenticated:** false

## Response

Noting.

**Status code:** 200_OK

# POST /auth/checkemail/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| email        | string  | yes      |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| message   | string  |

**Status code:** 200_OK

# POST /auth/forgotpassword/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| email        | string  | yes      |

**is_authenticated:** false

## Response

Noting.

**Status code:** 201_CREATED

# POST /auth/forgotpassword/verify/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| token        | string  | yes      |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**Status code:** 200_OK

# POST /auth/forgotpassword/complete/

## Request

| parameter    | type    | required |
| ---------    | :-----: | :------: |
| token        | string  | yes      |
| password     | string  | yes      |

**is_authenticated:** false

## Response

| parameter | type    |
| --------- | ------- |
| details   | string  |

**Status code:** 200_OK

# POST /auth/change/status/

This api use for switching beetween private or public saccount status.

## Request

Noting.

**is_authenticated:** true

## Response

Noting.

**Status code:** 200_OK
