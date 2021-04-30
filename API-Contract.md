# API Contracts

Contracts between the `client` and `server` portions of the FinanSeer app

## Authentication
* [signin](https://github.com/aymanjebril2/finanseer/wiki/_new#post-apisignin)
* [register](https://github.com/aymanjebril2/finanseer/wiki/_new#post-apiregister)
* [forgot-password](https://github.com/aymanjebril2/finanseer/wiki/_new#post-apiforgot-password)

### POST /api/signin

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| email     | string  | true     |
| password  | string  | true     |
| remember  | boolean | false    |

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| `user-id`, `user-token` |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 401      | ```{ "success": false, "message": "Invalid username/password combination" }```| |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

* NOTE: We will not 404 on the sign-in page because that reveals information about whether a user has an account, which we don't want to do.

### POST /api/register

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| firstName | string  | true     |
| lastName  | string  | true     |
| email     | string  | true     |
| password  | string  | true     |

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

* NOTE: we will not 401 on the register page if the account already exists, but rather 200 and instruct the user to check their email as normal

### POST /api/forgot-password

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| email     | string  | true     |

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |