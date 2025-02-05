### Listing existing formations, quizzes and videos

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory formations details)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | `[{"id": {int}, "name": {string}, "description": {string}}, ...]`   |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/formations' -H 'Authorization: Bearer {jwt}'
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

