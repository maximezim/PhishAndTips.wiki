### Listing existing formations, quizzes and videos

<details>
 <summary><code>POST</code> <code><b>/change-password</b></code> <code>(update the user's password associated with the JWT)</code></summary>

#### Parameters

> None

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `Password changed successfully`                                     |
> | `400`         | `string`                          | `New password does not meet security requirements`                  |
> | `401`         | `string`                          | `Current password is incorrect`                                     |
> | `404`         | `string`                          | `User not found`                                                    |

#### Example cURL

> ```javascript
>  curl -L -X POST 'http://localhost:8080/authenticate/change-password' -H 'Authorization: Bearer {JWT}' --data-raw "{"currentPassword": {string}, "newPassword": {string}}"
> ```

</details>

<details>
 <summary><code>POST</code> <code><b>/reset-password?{email}</b></code> <code>(reset the requested user password)</code></summary>

#### Parameters

> | name        |  type     | data type               | description                                                           |
> |-------------|-----------|-------------------------|-----------------------------------------------------------------------|
> | email       | required  | int                     | The specific user email                                               |

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `Password reset successfully`                                       |
> | `404`         | `string`                          | `User not found`                                                    |
> | `500`         | `string`                          | `Error sending email`                                               |

#### Example cURL

> ```javascript
>  curl -L -X POST 'http://localhost:8080/authenticate/reset-password?{email}' -H 'Authorization: Bearer {JWT}' 
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/need-change-password</b></code> <code>(return true if the user associated with the JWT needs to change his password, false otherwise)</code></summary>

#### Parameters

> None

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `True or False`                                                     |
> | `404`         | `string`                          | `User not found`                                                    |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/authenticate/need-change-password' -H 'Authorization: Bearer {JWT}'
> ```

</details>

<details>
 <summary><code>POST</code> <code><b>/delete-user?{email}</b></code> <code>(delete the request user)</code></summary>

#### Allowed role

> `ADMIN`

#### Parameters

> | name        |  type     | data type               | description                                                           |
> |-------------|-----------|-------------------------|-----------------------------------------------------------------------|
> | email       | required  | string                  | The specific user email                                               |

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `User deleted successfully`                                         |
> | `404`         | `string`                          | `User not found`                                                    |

#### Example cURL

> ```javascript
>  curl -L -X POST 'http://localhost:8080/authenticate/delete-user?{email}' -H 'Authorization: Bearer {JWT}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/export-users</b></code> <code>(export users in csv file)</code></summary>

#### Allowed role

> `ADMIN`

#### Parameters

> None

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `csv`                             | `Users' info`                                                       |
> | `500`         | `string`                          | `Error exporting users: {error message}`                            |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/authenticate/export-users' -H 'Authorization: Bearer {JWT}'
> ```

</details>

<details>
 <summary><code>POST</code> <code><b>/register</b></code> <code>(register a new user)</code></summary>

#### Allowed role

> `ADMIN`

#### Parameters

> None

#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `User registered successfully`                                      |
> | `409`         | `string`                          | `User already exists`                                               |
> | `500`         | `string`                          | `Error sending email`                                               |

#### Example cURL

> ```javascript
>  curl -L -X POST 'http://localhost:8080/authenticate/register' -H 'Authorization: Bearer {JWT}' --body-raw "{'firstName': {string}, 'lastName': {string}, 'email': {string}, 'position': {string}, 'role': {ADMIN or USER}}"
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/get-user</b></code> <code>(return the user's infos associated with the JWT)</code></summary>

#### Parameters

> None

#### Responses

> | http code     | content-type                      | response                                                                        |
> |---------------|-----------------------------------|---------------------------------------------------------------------------------|
> | `200`         | `json`                            | `{"id": {int}, "firstName": {string}, "lastName": {string}, "email": {string}, "position": {string}, "role": {ADMIN or USER}}`                                                                                         |
> | `404`         | `string`                          | `User not found`                                                                |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/authenticate/get-user' -H 'Authorization: Bearer {JWT}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/{formationId}</b></code> <code>(gets details about the formation requested)</code></summary>

#### Parameters


> | name        |  type     | data type               | description                                                           |
> |-------------|-----------|-------------------------|-----------------------------------------------------------------------|
> | formationId | required  | int                     | The specific formation id                                             |


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | `{"id": {int}, "name": {string}, "description": {string}}`          |
> | `404`         | N/A                               |                                                                     |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/{formationId}' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------
