# POST /auth/login/

## Request

| parameter | type    | required |
| --------- | :-----: | :------: |
| email     | string  | yes      |
| password  | string  | yes      |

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

## Response

| parameter | type    |
| --------- | ------- |
| refresh   | string  |
| access    | string  |

**Status code:** 201_Created