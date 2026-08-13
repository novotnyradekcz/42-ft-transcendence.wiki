# 🌐 Public REST API Reference

This page provides the complete technical documentation for the **`ft_transcendence` (FT_BBS)** REST API, including authentication headers, request/response models, and endpoint catalogs.

---

## 🔒 API Authentication & Base URL

All REST API endpoints are served under the `/api` prefix and proxied through Nginx:

* **Base URL**: `https://localhost/api` (Local) or `https://transcendence.spaceorange.eu/api` (Production)
* **Content-Type**: `application/json`

### Authorization Header
Protected routes require a valid JSON Web Token (JWT) passed in the HTTP `Authorization` header:

```http
Authorization: Bearer <base64_encoded_access_token>
```

---

## 🔑 1. User & Authentication Endpoints (`/users`)

### 1.1 Register User
Creates a new user account.

* **Endpoint**: `POST /register`
* **Access**: Public
* **Request Body**:
  ```json
  {
    "name": "alice",
    "email": "alice@example.com",
    "password": "s3cr3tPassword"
  }
  ```
* **Response (`201 Created`)**:
  ```json
  {
    "id": 1,
    "name": "alice",
    "email": "alice@example.com",
    "bio": "",
    "avatar_url": "",
    "friends": ""
  }
  ```

---

### 1.2 User Login
Authenticates credentials and returns an Access Token and Refresh Token pair.

* **Endpoint**: `POST /users/login`
* **Access**: Public / Basic Auth
* **Response (`200 OK`)**:
  ```json
  {
    "access_token": "eyJhbGciOiJIUzI1Ni...",
    "refresh_token": "eyJhbGciOiJIUzI1Ni...",
    "token_type": "Bearer",
    "expires_in": 600
  }
  ```

---

### 1.3 Refresh Access Token
Exchanges an unexpired, single-use refresh token for a new access & refresh token pair.

* **Endpoint**: `POST /refresh`
* **Access**: Public (Authenticated by refresh token payload)
* **Request Body**:
  ```json
  {
    "refresh_token": "eyJhbGciOiJIUzI1Ni..."
  }
  ```
* **Response (`200 OK`)**: Returns new `access_token` and `refresh_token`.

---

### 1.4 Logout
Revokes the current access token and refresh token, adding both to the server-side blacklist.

* **Endpoint**: `POST /users/logout`
* **Access**: Protected (Bearer Token)
* **Request Body** (Optional):
  ```json
  {
    "refresh_token": "eyJhbGciOiJIUzI1Ni..."
  }
  ```
* **Response (`200 OK`)**: `{"message": "Logged out successfully"}`

---

### 1.5 List Users & User Details
* **`GET /users/show`**: Returns an array of all registered users.
* **`GET /users/show/{id}`**: Returns user record for user `{id}`.
* **`GET /users/me`**: Returns profile object for the currently authenticated user.

---

## 🎮 2. Games & Leaderboards Endpoints (`/games`)

### 2.1 List Uploaded Games
* **Endpoint**: `GET /games/show`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**:
  ```json
  [
    {
      "id": 1,
      "author": 101,
      "name": "Classic ASCII Pong",
      "body": "-- Lua script content..."
    }
  ]
  ```

---

### 2.2 Upload Custom Game
Uploads a custom ASCII game script authored in Lua 5.4.

* **Endpoint**: `POST /games/create`
* **Access**: Protected (Bearer Token)
* **Request Body**:
  ```json
  {
    "name": "ASCII Space Invaders",
    "body": "function on_click(x,y) draw_cell(x,y,'*','red') end"
  }
  ```
* **Response (`201 Created`)**: Returns created `GameInfo` object.

---

### 2.3 User Match History
* **Endpoint**: `GET /games/history?user_id={id}`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**: Array of match history objects (`player1`, `player2`, `winner_id`, `played_at`).

---

### 2.4 Global Leaderboard
* **Endpoint**: `GET /games/leaderboard`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**: Array of Top 10 ranked players (`rank`, `user_name`, `wins`, `losses`, `draws`, `win_loss_ratio`).

---

## 💬 3. Discussions Endpoints (`/discussions`)

### 3.1 List Discussion Threads
* **Endpoint**: `GET /discussions/show`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**: Array of discussion topics with post counts (`nPosts`).

---

### 3.2 View Thread Details & Posts
* **Endpoint**: `GET /discussions/show/{id}`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**: Single topic object containing nested `posts` array.

---

### 3.3 Create Discussion Topic
* **Endpoint**: `POST /discussions/create`
* **Access**: Protected (Bearer Token)
* **Request Body**:
  ```json
  {
    "name": "Retro Terminal Customization",
    "info": "Share your custom ASCII color schemes and CRT themes"
  }
  ```

---

### 3.4 Post Reply to Thread
* **Endpoint**: `POST /discussions/show/{id}/posts`
* **Access**: Protected (Bearer Token)
* **Request Body**:
  ```json
  {
    "body": "I personally love the amber CRT glow theme!"
  }
  ```

---

## 📬 4. Direct Mail Endpoints (`/mail`)

### 4.1 Get User Inbox & Outbox
* **Endpoint**: `GET /mail/show?userId={id}`
* **Access**: Protected (Bearer Token)
* **Response (`200 OK`)**: Array of private messages sent or received by user `{id}`.

---

### 4.2 Send Direct Mail
* **Endpoint**: `POST /mail/create`
* **Access**: Protected (Bearer Token)
* **Request Body**:
  ```json
  {
    "recipient": 102,
    "title": "Match Invitation",
    "body": "Hey, let's play a 1v1 match on the games terminal!"
  }
  ```

---

## ⚠️ Standard Error Responses

When an error occurs, endpoints return a JSON object with a descriptive message:

| HTTP Code | Error Type | Cause |
| :--- | :--- | :--- |
| `400 Bad Request` | Missing / Invalid JSON | Malformed payload or missing required query parameter |
| `401 Unauthorized` | Invalid / Expired Token | Missing `Authorization` header or revoked JWT |
| `404 Not Found` | Resource Missing | Invalid ID parameter |
| `500 Internal Error` | Server Exception | Database connection or internal error |

```json
{
  "message": "Invalid credentials or expired token"
}
```
