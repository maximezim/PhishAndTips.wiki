# API Documentation

This documentation provides details about all available endpoints related to formations, quizzes, videos, and badges. Endpoints are grouped into the following categories:

- [Formation Endpoints](#formation-endpoints)
- [Quiz Endpoints](#quiz-endpoints)
- [Video Endpoints](#video-endpoints)
- [Badge Endpoints](#badge-endpoints)

_Note: The user's email is extracted from the JWT, so there is no need to supply it via a header._

---

## Formation Endpoints

<details>
  <summary><code>GET</code> <code><b>/formation/formations</b></code> <code>(gets all in-memory formations details)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type | Response                                                                 |
> |-----------|--------------|--------------------------------------------------------------------------|
> | `200`     | `json`       | `[{"id": int, "name": "string", "description": "string", ...}, ...]`     |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/formations' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/{formationId}</b></code> <code>(gets details about the formation requested)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> | Name         | Type     | Data Type | Description                        |
> |--------------|----------|-----------|------------------------------------|
> | formationId  | required | int       | The specific formation id          |

#### Responses

> | HTTP Code | Content-Type | Response                                                                  |
> |-----------|--------------|---------------------------------------------------------------------------|
> | `200`     | `json`       | `{"id": int, "name": "string", "description": "string", ...}`             |
> | `404`     | `string`     | `Formation not found`                                                     |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/{formationId}' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

---

## Quiz Endpoints

<details>
  <summary><code>GET</code> <code><b>/formation/quizzes</b></code> <code>(gets all in-memory quizzes details)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type | Response                                                                  |
> |-----------|--------------|---------------------------------------------------------------------------|
> | `200`     | `json`       | `[{"id": int, "json": "string", ...}, ...]`                               |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/quizzes' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/quiz/{quizId}</b></code> <code>(gets details about the quiz requested)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | quizId  | required | int       | The specific quiz id             |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `json`       | `{"id": int, "json": "string", ...}`                         |
> | `404`     | `string`     | `Quiz not found`                                             |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/quiz/{quizId}' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/formation/quiz/score</b></code> <code>(save user score for a quiz)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> The request body must be a JSON object containing:
> 
> | Name      | Type     | Data Type | Description                                          |
> |-----------|----------|-----------|------------------------------------------------------|
> | userEmail | required | string    | The email of the user (extracted from JWT)           |
> | quizId    | required | int       | The id of the quiz                                   |
> | score     | required | float     | The score (must be between 0 and 1)                  |

#### Responses

> | HTTP Code | Content-Type | Response                           |
> |-----------|--------------|------------------------------------|
> | `200`     | `string`     | `Score saved successfully`         |
> | `400`     | `string`     | `Invalid request` or `Score must be between 0 and 1` |
> | `500`     | `string`     | `Error saving score`               |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/formation/quiz/score' \
> -H 'Authorization: Bearer {jwt}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"quizId": 1, "score": 0.8}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/quizzes/scores</b></code> <code>(gets all the quiz scores of the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None (User email is extracted from the JWT)

#### Responses

> | HTTP Code | Content-Type | Response                                                                        |
> |-----------|--------------|---------------------------------------------------------------------------------|
> | `200`     | `json`       | `[{"userEmail": "string", "quizId": int, "score": float}, ...]`                  |
> | `404`     | N/A          | Not Found (if no scores exist)                                                  |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/quizzes/scores' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/quiz/score/{quiz_id}</b></code> <code>(gets the selected quiz score of the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> | Name     | Type     | Data Type | Description                                             |
> |----------|----------|-----------|---------------------------------------------------------|
> | quiz_id  | required | int       | The specific quiz id                                    |

#### Responses

> | HTTP Code | Content-Type | Response                                |
> |-----------|--------------|-----------------------------------------|
> | `200`     | `json`       | The score as a float                    |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/quiz/score/{quiz_id}' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

---

## Video Endpoints

<details>
  <summary><code>GET</code> <code><b>/formation/videos</b></code> <code>(gets all in-memory videos details)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None

#### Responses

> | HTTP Code | Content-Type | Response                                                                           |
> |-----------|--------------|------------------------------------------------------------------------------------|
> | `200`     | `json`       | `[{"id": int, "title": "string", "description": "string", "url": "string", ...}, ...]` |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/videos' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/formation/video/watched/{videoId}</b></code> <code>(marks a video as watched for the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                     |
> |---------|----------|-----------|---------------------------------|
> | videoId | required | int       | The specific video id           |

#### Responses

> | HTTP Code | Content-Type | Response          |
> |-----------|--------------|-------------------|
> | `200`     | `string`     | `Video watched`   |
> | `404`     | `string`     | `Video not found` |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/formation/video/watched/1' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/videos/watched</b></code> <code>(gets all videos watched by the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None (User email is extracted from the JWT)

#### Responses

> | HTTP Code | Content-Type | Response                                                         |
> |-----------|--------------|------------------------------------------------------------------|
> | `200`     | `json`       | `[{"id": int, "title": "string", "description": "string", "url": "string", ...}, ...]` |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/videos/watched' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

---

## Badge Endpoints

<details>
  <summary><code>POST</code> <code><b>/formation/badge/claim/{badgeId}</b></code> <code>(claim a badge for the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`
#### Parameters

> | Name    | Type     | Data Type | Description                   |
> |---------|----------|-----------|-------------------------------|
> | badgeId | required | int       | The specific badge id         |

#### Responses

> | HTTP Code | Content-Type | Response                                                       |
> |-----------|--------------|----------------------------------------------------------------|
> | `200`     | `json`       | JSON representation of the claimed badge                       |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/formation/badge/claim/1' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/badge/all</b></code> <code>(gets all badges for the connected user)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> None (User email is extracted from the JWT)

#### Responses

> | HTTP Code | Content-Type | Response                                              |
> |-----------|--------------|-------------------------------------------------------|
> | `200`     | `json`       | `[{"id": int, "name": "string", "description": "string", ...}, ...]` |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/badge/all' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>GET</code> <code><b>/formation/badge/{badgeId}</b></code> <code>(gets details about the badge requested)</code></summary>

#### Allowed Role

> `USER`, `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | badgeId | required | int       | The specific badge id            |

#### Responses

> | HTTP Code | Content-Type | Response                                                        |
> |-----------|--------------|-----------------------------------------------------------------|
> | `200`     | `json`       | `{"id": int, "name": "string", "description": "string", ...}`     |

#### Example cURL

> ```bash
> curl -L -X GET 'http://localhost:8080/formation/badge/1' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

---

## Admin Endpoints

<details>
  <summary><code>PUT</code> <code><b>/admin/formation/quiz/{quizId}</b></code> <code>(update a quiz)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | quizId  | required | int       | The specific quiz id             |
> | quiz    | required | JSON      | The quiz details to update       |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `string`     | `Quiz updated successfully`                                  |
> | `404`     | `string`     | `Quiz not found`                                             |

#### Example cURL

> ```bash
> curl -L -X PUT 'http://localhost:8080/admin/formation/quiz/{quizId}' \
> -H 'Authorization: Bearer {jwt}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"json": "updated quiz details"}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/admin/formation/quiz</b></code> <code>(create a quiz)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | quiz    | required | JSON      | The quiz details to create       |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `string`     | `Quiz created successfully`                                  |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/admin/formation/quiz' \
> -H 'Authorization: Bearer {jwt}' \
> -H 'Content-Type: application/json' \
> --data-raw '{"json": "new quiz details"}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/admin/formation/video/upload</b></code> <code>(upload a video)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name           | Type     | Data Type | Description                      |
> |----------------|----------|-----------|----------------------------------|
> | videoFile      | required | file      | The video file to upload         |
> | thumbnailFile  | required | file      | The thumbnail file to upload     |
> | captionFile    | optional | file      | The caption file to upload       |
> | title          | required | string    | The title of the video           |
> | description    | required | string    | The description of the video     |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `string`     | `Video uploaded successfully`                                |
> | `500`     | `string`     | `Error uploading video`                                      |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/admin/formation/video/upload' \
> -H 'Authorization: Bearer {jwt}' \
> -F 'videoFile=@/path/to/video.mp4' \
> -F 'thumbnailFile=@/path/to/thumbnail.jpg' \
> -F 'captionFile=@/path/to/caption.vtt' \
> -F 'title=Video Title' \
> -F 'description=Video Description'
> ```
</details>

<details>
  <summary><code>DELETE</code> <code><b>/admin/formation/video/{videoId}</b></code> <code>(delete a video)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | videoId | required | int       | The specific video id            |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `string`     | `Video deleted successfully`                                 |
> | `404`     | `string`     | `Video not found`                                            |

#### Example cURL

> ```bash
> curl -L -X DELETE 'http://localhost:8080/admin/formation/video/{videoId}' \
> -H 'Authorization: Bearer {jwt}'
> ```
</details>

<details>
  <summary><code>POST</code> <code><b>/admin/formation/upload</b></code> <code>(upload a file)</code></summary>

#### Allowed Role

> `ADMIN`

#### Parameters

> | Name    | Type     | Data Type | Description                      |
> |---------|----------|-----------|----------------------------------|
> | file    | required | file      | The file to upload               |

#### Responses

> | HTTP Code | Content-Type | Response                                                     |
> |-----------|--------------|--------------------------------------------------------------|
> | `200`     | `string`     | The URL of the uploaded file                                 |
> | `500`     | `string`     | `Error uploading file`                                       |

#### Example cURL

> ```bash
> curl -L -X POST 'http://localhost:8080/admin/formation/upload' \
> -H 'Authorization: Bearer {jwt}' \
> -F 'file=@/path/to/file'
> ```
</details>