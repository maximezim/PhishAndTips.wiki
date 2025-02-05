### Listing existing formations

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory formation details)</code></summary>

#### Parameters

> None


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | [{"id": .., "name": .., "description": ..}, ...]                    |

##### Example cURL

> ```javascript
>  curl --location 'http://localhost:8080/formation/formations' --header 'Authorization: Bearer {jwt}'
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


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `json`                            | {"id": .., "name": .., "description": ..}                           |
> | `404`         | N/A                               | N/A                                                                 |

##### Example cURL

> ```javascript
>  curl --location 'http://localhost:8080/formation/{id}' --header 'Authorization: Bearer {jwt}'
> ```

</details>

------------------------------------------------------------------------------------------