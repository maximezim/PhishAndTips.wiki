### Listing existing formations, quizzes and videos

<details>
 <summary><code>POST</code> <code><b>/</b></code> <code>(change the user's password)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `string`                          | `Password changed successfully`                                     |
> | `400`         | `string`                          | `New password does not meet security requirements`                  |
> | `401`         | `string`                          | `Current password is incorrect`                                     |



#### Example cURL

> ```javascript
>  curl -L -X POST 'http://localhost:8080/authenticate/change-password' -H 'Authorization: Bearer {jwt} --data'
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
