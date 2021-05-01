# API Contracts

Contracts between the `client` and `server` portions of the FinanSeer app

* [Authentication endpoints](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#authentication)
* [Finance endpoints](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#finance)

## Authentication
* [signin](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#post-apisignin)
* [register](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#post-apiregister)
* UNUSED [verify](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#post-apiverify)
* [forgot-password](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#post-apiforgot-password)
* [reset-password](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#post-apireset-password)
* [logout](https://github.com/aymanjebril2/finanseer/wiki/API-Contract#delete-apilogout)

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
| 200      | ```{ "success": true, "email": email, "firstName": firstName, "lastName": lastName }```| `user-id`, `user-token` |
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

### POST /api/verify

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |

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

### POST /api/reset-password

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| email     | string  | true     |
| password  | string  | true     |
| token     | string  | true     |

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

### DELETE /api/logout

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| clears `user-id`, `user-token` |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

## Finance
* [get overview](https://github.com/aymanjebril2/finanseer/wiki/API-Contract/#get-apifinanceoverview)
* UNUSED [get monthly data](https://github.com/aymanjebril2/finanseer/wiki/API-Contract/#get-apifinancemonthlyyearmonth)
* [add item](https://github.com/aymanjebril2/finanseer/wiki/API-Contract/#post-apifinancetype)
* UNUSED [update item](https://github.com/aymanjebril2/finanseer/wiki/API-Contract/#post-apifinanceid)
* [delete item](https://github.com/aymanjebril2/finanseer/wiki/API-Contract/#delete-apifinanceid)

### GET /api/finance/overview

Requires user authentication cookies to find a response

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true, "transactions": [ITEM] }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

### GET /api/finance/monthly/:year/:month

Requires user authentication cookies to find a response

#### Path Parameters:
| Parameter | Type    | Format |
|-----------|---------|--------|
| year      | string  | YYYY   |
| month     | string  | MM     |

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true, "month": MONTH, "year": YEAR, "total": number, "income": [ITEM], "expenses": [ITEM] }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |
| 404      | ```{ "success": false, "message": "data not found" }```| removes any stale authentication cookies if present |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

### POST /api/finance/:type

Requires user authentication cookies to find a response

#### Path Parameters:
| Parameter | Type    | Format |
|-----------|---------|--------|
| type      | enum    | `income \| expense` |

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| name      | string  | true     |
| amount    | number  | true     |
| timestamp | number  | true     |
| category  | string  | false    |


#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true, "month": MONTH, "year": YEAR, "total": number, "income": [ITEM], "expenses": [ITEM] }```| |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

### POST /api/finance/:id

Requires user authentication cookies to find a response

#### Path Parameters:
| Parameter | Type    |
|-----------|---------|
| id        | string  | 

#### Request Body:
| Parameter | Type    | Required |
|-----------|---------|----------|
| name      | string  | false    |
| value     | number  | true     |
| timestamp | number  | true     |
| category  | string  | false    |


#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 400      | ```{ "success": false, "message": [FAILURE REASON] }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |

### DELETE /api/finance/:id

Requires user authentication cookies to find a response

#### Path Parameters:
| Parameter | Type    |
|-----------|---------|
| id        | string  | 

#### Responses
| Response | Body | Cookies |
|----------|------|---------|
| 200      | ```{ "success": true }```| |
| 401      | ```{ "success": false, "message": "user authentication failed" }```| removes any stale authentication cookies if present |
| 500      | ```{ "success": false, "message": [FAILURE REASON] }```| |
