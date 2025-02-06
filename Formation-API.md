### Listing existing formations, quizzes and videos

<details>
 <summary><code>GET</code> <code><b>/formations</b></code> <code>(gets all in-memory formations details)</code></summary>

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

<details>
 <summary><code>GET</code> <code><b>/quizzes</b></code> <code>(gets all in-memory quizzes details)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | `[{"id": {int}, "json": {string}}, ...]`                            |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quizzes' -H 'Authorization: Bearer {jwt}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>quiz/{quizId}</b></code> <code>(gets details about the quiz requested)</code></summary>

#### Parameters


> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | quizId    | required  | int                     | The specific quiz id                                                  |


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | `{"id": {int}, "json": {string}}`                                   |
> | `404`         | N/A                               | N/A                                                                 |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quiz/{quizId}' -H 'Authorization: Bearer {jwt}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/quizzes/scores</b></code> <code>(gets all the quiz scores of the connected user)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | [{"userEmail": {string}, "quizId": {int}, "score": {float}}, ...]   |
> | `404`         | N/A                               | N/A                                                                 |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quizzes/scores' -H 'Authorization: Bearer {jwt}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>quiz/score/{quizId}</b></code> <code>(gets the selected quiz score of the connected user)</code></summary>

#### Parameters


> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | quizId    | required  | int                     | The specific quiz id                                                  |


#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `float`                           | The corresponding float                                             |
> | `404`         | N/A                               | N/A                                                                 |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/quiz/score/{quizId}' -H 'Authorization: Bearer {jwt}'
> ```

</details>


<details>
 <summary><code>GET</code> <code><b>/videos</b></code> <code>(gets all in-memory videos details)</code></summary>

#### Parameters

> None


#### Responses

> | http code     | content-type                      | response                                                                          |
> |---------------|-----------------------------------|-----------------------------------------------------------------------------------|
> | `200`         | `json`                            | [{"id": {int}, "title": {string}, "description": {string}, "url": {string}}, ...] |

#### Example cURL

> ```javascript
>  curl -L -X GET 'http://localhost:8080/formation/videos' -H 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------

### Post / Update scores and quizzes, videos attributes

<details>
 <summary><code>POST</code> <code><b>/quiz/score/{quiId}</b></code> <code>(set the score of the selected quiz for the connected user)</code></summary>

#### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | quizId    | required  | int                     | The specific quiz id                                                  |



#### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | string                            | Score saved successfully                                            |
> | `500`         | string                            | Error saving score                                                  |
> | `400`         | `json`                            | `{"timestamp": {string}, "status": 400, "error": "Bad Request", "path": "/formation/quiz/score"}`                                                 |


#### Example cURL

> ```javascript
>  curl -L -X POST "http://localhost:8080/formation/quiz/score" -H "Authorization: Bearer {jwt}" -H "Content-Type: application/json" --data-raw "{\"userEmail\": \"email.test@gmail.com\",\"quizId\": 1,\"score\": 2}"
> ```

</details>



------------------------------------------------------------------------------------------
