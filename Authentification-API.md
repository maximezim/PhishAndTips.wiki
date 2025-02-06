# API Documentation

This documentation provides details about all available endpoints. Endpoints are grouped by their functionality.

---

### Authentication Endpoints

<details>
  <summary><code>POST</code> <code><b>/authenticate</b></code> <code>(authenticate user and obtain JWT token)</code></summary>

#### Parameters

> | Name     | Type     | Data Type | Description                      |
> |----------|----------|-----------|----------------------------------|
> | email    | required | string    | The user's email address         |
> | password | required | string    | The user's password              |

#### Responses

> | HTTP Code | Content-Type         | Response                                                                         |
> |-----------|----------------------|----------------------------------------------------------------------------------|
> | `200`     | `application/json`   | `{"token": "jwt_token_string"}`                                                  |
> | `401`     | `string`             | `User does not exist` or `Invalid credentials provided`                          |
> | `500`     | `string`             | `An error occurred during authentication`                                        |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/authenticate' \
> -H 'Content-Type: application/json' \
> --data-raw '{"email": "user@example.com", "password": "password"}'
> ```
</details>

---

### User Management Endpoints

<details>
  <summary><code>POST</code> <code><b>/change-password</b></code> <code>(update the user's password associated with the JWT)</code></summary>

#### Parameters

> The request body should contain:
>
> | Name            | Type     | Data Type | Description                                     |
> |-----------------|----------|-----------|-------------------------------------------------|
> | currentPassword | required | string    | The user's current password                     |
> | newPassword     | required | string    | The new password that meets security criteria   |

#### Responses

> | HTTP Code | Content-Type | Response                                                         |
> |-----------|--------------|------------------------------------------------------------------|
> | `200`     | `string`     | `Password changed successfully`                                  |
> | `400`     | `string`     | `New password does not meet security requirements`               |
> | `401`     | `string`     | `Current password is incorrect`                                  |
> | `404`     | `string`     | `User not found`                                                 |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/authenticate/change-password' \
> -H 'Authorization: Bearer {JWT}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"currentPassword": "currentPass", "newPassword": "NewPass123"}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/reset-password?{email}</b></code> <code>(reset the requested user password)</code></summary>

#### Parameters

> | Name  | Type     | Data Type | Description                   |
> |-------|----------|-----------|-------------------------------|
> | email | required | string    | The specific user email       |

#### Responses

> | HTTP Code | Content-Type | Response                      |
> |-----------|--------------|-------------------------------|
> | `200`     | `string`     | `Password reset successfully` |
> | `404`     | `string`     | `User not found`              |
> | `500`     | `string`     | `Error sending email`         |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/authenticate/reset-password?email=user@example.com' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/need-change-password</b></code> <code>(return true if the user associated with the JWT needs to change his password, false otherwise)</code></summary>

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type | Response             |
> |-----------|--------------|----------------------|
> | `200`     | `string`     | `True` or `False`    |
> | `404`     | `string`     | `User not found`     |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/authenticate/need-change-password' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/delete-user?{email}</b></code> <code>(delete the requested user)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name  | Type     | Data Type | Description            |
> |-------|----------|-----------|------------------------|
> | email | required | string    | The specific user email |

#### Responses

> | HTTP Code | Content-Type | Response                    |
> |-----------|--------------|-----------------------------|
> | `200`     | `string`     | `User deleted successfully` |
> | `404`     | `string`     | `User not found`            |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/authenticate/delete-user?email=user@example.com' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/export-users</b></code> <code>(export users in csv file)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type | Response                                           |
> |-----------|--------------|----------------------------------------------------|
> | `200`     | `csv`        | `Users' info in CSV format`                        |
> | `500`     | `string`     | `Error exporting users: {error message}`           |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/authenticate/export-users' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/register</b></code> <code>(register a new user)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> The request body should contain:
>
> | Name      | Type     | Data Type                | Description                                             |
> |-----------|----------|--------------------------|---------------------------------------------------------|
> | firstName | required | string                   | The first name of the new user                          |
> | lastName  | required | string                   | The last name of the new user                           |
> | email     | required | string                   | The email of the new user                               |
> | position  | required | string                   | The position/job title of the new user                  |
> | role      | required | `ADMIN` or `USER`        | The role for the new user                               |

#### Responses

> | HTTP Code | Content-Type | Response                    |
> |-----------|--------------|-----------------------------|
> | `200`     | `string`     | `User registered successfully` |
> | `409`     | `string`     | `User already exists`       |
> | `500`     | `string`     | `Error sending email`       |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/authenticate/register' \
> -H 'Authorization: Bearer {JWT}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"firstName": "John", "lastName": "Doe", "email": "john.doe@example.com", "position": "Manager", "role": "ADMIN"}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/get-user</b></code> <code>(return the user's infos associated with the JWT)</code></summary>

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type       | Response                                                                                                                                          |
> |-----------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
> | `200`     | `application/json` | `{"id": int, "firstName": "string", "lastName": "string", "email": "string", "position": "string", "role": "ADMIN" or "USER"}`                    |
> | `404`     | `string`           | `User not found`                                                                                                                                  |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/authenticate/get-user' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/get-all-users</b></code> <code>(retrieve all users in Gophish DTO format)</code></summary>

#### Allowed Role

> `ADMIN`

#### Responses

> | HTTP Code | Content-Type       | Response                                                                                                                                          |
> |-----------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
> | `200`     | `application/json` | An array of user objects in Gophish DTO format. For example: `[{"id": 1, "firstName": "John", "lastName": "Doe", "email": "john.doe@example.com", "position": "Manager", "role": "ADMIN"}, ...]` |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/get-all-users' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

---

### Scan Endpoints

<details>
  <summary><code>GET</code> <code><b>/my-scan</b></code> <code>(retrieve the authenticated user's scan result)</code></summary>

#### Allowed Roles

> `USER`, `ADMIN`

#### Responses

> | HTTP Code | Content-Type       | Response                                                          |
> |-----------|--------------------|-------------------------------------------------------------------|
> | `200`     | `application/json` | JSON representation of the scan result                            |
> | `404`     | `string`           | `No scan result found for {email}`                                |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/my-scan' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/admin/scan</b></code> <code>(retrieve scan result for a specified email)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name  | Type     | Data Type | Description                                      |
> |-------|----------|-----------|--------------------------------------------------|
> | email | required | string    | The email address for which to retrieve the scan |

#### Responses

> | HTTP Code | Content-Type       | Response                                                         |
> |-----------|--------------------|------------------------------------------------------------------|
> | `200`     | `application/json` | JSON representation of the scan result                           |
> | `400`     | `string`           | `Email must be provided`                                           |
> | `404`     | `string`           | `No scan result found for {email}`                                 |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/admin/scan' \
> -H 'Authorization: Bearer {JWT}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"email": "user@example.com"}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/my-scan/new</b></code> <code>(initiate a new scan for the authenticated user)</code></summary>

#### Allowed Roles

> `USER`, `ADMIN`

#### Responses

> | HTTP Code | Content-Type | Response                                                                   |
> |-----------|--------------|----------------------------------------------------------------------------|
> | Varies    | Varies       | Proxy response from the Spiderfoot API based on scan initiation            |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/my-scan/new' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/admin/scan/new</b></code> <code>(initiate a new scan for a specified email)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name  | Type     | Data Type | Description                                      |
> |-------|----------|-----------|--------------------------------------------------|
> | email | required | string    | The email address to initiate the scan for       |

#### Responses

> | HTTP Code | Content-Type | Response                                                                   |
> |-----------|--------------|----------------------------------------------------------------------------|
> | Varies    | Varies       | Proxy response from the Spiderfoot API based on scan initiation            |
> | `400`     | `string`     | `Email must be provided`                                                   |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/admin/scan/new' \
> -H 'Authorization: Bearer {JWT}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"email": "user@example.com"}'
> ```
</details>

---

### Testing Endpoints

<details>
  <summary><code>GET</code> <code><b>/welcome</b></code> <code>(verify if JWT is valid)</code></summary>

#### Responses

> | HTTP Code | Content-Type | Response                                                        |
> |-----------|--------------|-----------------------------------------------------------------|
> | `200`     | `string`     | `Welcome! You are successfully authenticated.`                  |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/welcome' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/test-user</b></code> <code>(user test endpoint)</code></summary>

#### Allowed Roles

> `USER`, `ADMIN`

#### Responses

> | HTTP Code | Content-Type | Response                      |
> |-----------|--------------|-------------------------------|
> | `200`     | `string`     | `This is an user endpoint`    |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/test-user' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/test-admin</b></code> <code>(admin test endpoint)</code></summary>

#### Allowed Role

> `ADMIN`

#### Responses

> | HTTP Code | Content-Type | Response                       |
> |-----------|--------------|--------------------------------|
> | `200`     | `string`     | `This is an admin endpoint`    |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/test-admin' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/test-both</b></code> <code>(user &amp; admin test endpoint)</code></summary>

#### Responses

> | HTTP Code | Content-Type | Response                                  |
> |-----------|--------------|-------------------------------------------|
> | `200`     | `string`     | `This is an user & admin endpoint`        |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/test-both' \
> -H 'Authorization: Bearer {JWT}'
> ```
</details>
