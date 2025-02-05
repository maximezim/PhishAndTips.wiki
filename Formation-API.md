### Listing existing formations

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory formations details)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | [{"id": {int}, "name": {string}, "description": {string}}, ...]      |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/formations' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------

### Listing details of the requested formation

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets details about the formation requested)</code></summary>

#### Parameters


> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      | required  | int                     | formation id                                                          |


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | {"id": {int}, "name": {string}, "description": {string}}            |
> | `404`         | N/A                               |                                                                     |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/{id}' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------

### Listing existing quizzes

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory quizzes details)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | [{"id": {int}, "json": {string}}, ...]                              |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quiz' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------

### Listing details of the requested quiz

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets details about the quiz requested)</code></summary>

#### Parameters


> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      | required  | int                     | quiz      id                                                          |


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | {"id": {int}, "json": {string}}                                     |
> | `404`         | N/A                               |                                                                     |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quiz/{id}' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------