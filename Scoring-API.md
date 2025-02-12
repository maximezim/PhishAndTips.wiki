# API Documentation

This documentation provides details about all available scoring endpoints. Endpoints are grouped by their functionality.
For every endpoint, the request is routed through the gateway, thus the Bearer token must be included in the request header.

The request header should include the following key-value pair:
- `Authorization: Bearer <token>`
- `Content-Type: application/json`  
Even if the header email is asked in the doc, if you're querying through the gateway, you **must** use the `Authorization` header instead of the `email` one.

If you were to expose the ports of this API to curl it directly, you would need to instead of using the Bearer token, use the header `email` with the value of the user's email when told in the endpoint description. 

---

## General Scoring Endpoints

<details>
  <summary><code>GET</code> <code><b>/scoring/ping</b></code> <code>(check service health)</code></summary>

**Description:**  
Returns a simple "pong" response confirming the service is running.

**Responses:**

| HTTP Code | Content-Type       | Response  |
|-----------|--------------------|-----------|
| `200`     | `text/plain`       | `pong`    |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/ping'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/osint-results</b></code> <code>(retrieve OSINT scan result count)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                    |
|-----------|----------------------|---------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "resultCount": int }` |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/osint-results' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/formations</b></code> <code>(retrieve user quiz scores)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                            |
|-----------|----------------------|-------------------------------------|
| `200`     | `application/json`   | Array of quiz score objects         |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/formations' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/gophish-actions</b></code> <code>(retrieve Gophish actions for the user)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                    |
|-----------|----------------------|---------------------------------------------|
| `200`     | `application/json`   | Array of Gophish action events              |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/gophish-actions' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/gophish-score</b></code> <code>(retrieve Gophish overall score)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                  |
|-----------|----------------------|-------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "score": number }` |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/gophish-score' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/osint-score</b></code> <code>(retrieve OSINT score)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                    |
|-----------|----------------------|---------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "osintScore": number }` |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/osint-score' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/formation-average</b></code> <code>(retrieve formation average score)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                      |
|-----------|----------------------|-----------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "formationAverage": number }` |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/formation-average' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/total-score</b></code> <code>(retrieve total score for the user)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                      |
|-----------|----------------------|-----------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "totalScore": number }` |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/total-score' \
-H 'email: user@example.com'
```
</details>

<details>
  <summary><code>GET</code> <code><b>/scoring/gophish-actions-count</b></code> <code>(retrieve Gophish action counts)</code></summary>

**Parameters:**  
- Header: `email` (required, string)

**Responses:**

| HTTP Code | Content-Type         | Response                                                                              |
|-----------|----------------------|---------------------------------------------------------------------------------------|
| `200`     | `application/json`   | `{ "Submitted Data": "x/y", "Clicked Link": "x/y", "Email Opened": "x/y" }`             |

**Example cURL:**
```bash
curl -L -X GET 'http://localhost:8080/scoring/gophish-actions-count' \
-H 'email: user@example.com'
```
</details>

---

## Admin Scoring Endpoints

All admin endpoints expect the request body to contain a JSON object with the key `email`.

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/total-score</b></code> <code>(retrieve total score for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type   | Data Type | Description                      |
|-------|--------|-----------|----------------------------------|
| email | required | string  | The target user's email          |

**Responses:**

| HTTP Code | Content-Type         | Response                                      |
|-----------|----------------------|-----------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "totalScore": number }` |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/total-score' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/gophish-actions</b></code> <code>(retrieve Gophish actions for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type     | Data Type | Description                      |
|-------|----------|-----------|----------------------------------|
| email | required | string    | The target user's email          |

**Responses:**

| HTTP Code | Content-Type         | Response                                  |
|-----------|----------------------|-------------------------------------------|
| `200`     | `application/json`   | Array of Gophish action events            |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/gophish-actions' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/gophish-score</b></code> <code>(retrieve Gophish overall score for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type     | Data Type | Description                      |
|-------|----------|-----------|----------------------------------|
| email | required | string    | The target user's email          |

**Responses:**

| HTTP Code | Content-Type         | Response                                  |
|-----------|----------------------|-------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "score": number }` |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/gophish-score' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/osint-score</b></code> <code>(retrieve OSINT score for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type     | Data Type | Description                     |
|-------|----------|-----------|---------------------------------|
| email | required | string    | The target user's email         |

**Responses:**

| HTTP Code | Content-Type         | Response                                        |
|-----------|----------------------|-------------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "osintScore": number }` |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/osint-score' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/gophish-actions-count</b></code> <code>(retrieve Gophish action counts for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type     | Data Type | Description                      |
|-------|----------|-----------|----------------------------------|
| email | required | string    | The target user's email          |

**Responses:**

| HTTP Code | Content-Type         | Response                                                                              |
|-----------|----------------------|---------------------------------------------------------------------------------------|
| `200`     | `application/json`   | `{ "Submitted Data": "x/y", "Clicked Link": "x/y", "Email Opened": "x/y" }`             |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/gophish-actions-count' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>

<details>
  <summary><code>POST</code> <code><b>/scoring/admin/formation-average</b></code> <code>(retrieve formation average score for a specified email)</code></summary>

**Parameters (Request Body):**

| Name  | Type     | Data Type | Description                      |
|-------|----------|-----------|----------------------------------|
| email | required | string    | The target user's email          |

**Responses:**

| HTTP Code | Content-Type         | Response                                      |
|-----------|----------------------|-----------------------------------------------|
| `200`     | `application/json`   | `{ "email": "user@example.com", "formationAverage": number }` |

**Example cURL:**
```bash
curl -L -X POST 'http://localhost:8080/scoring/admin/formation-average' \
-H 'Content-Type: application/json' \
-d '{"email": "user@example.com"}'
```
</details>
