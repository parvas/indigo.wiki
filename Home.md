CollabEmail Auth API
===================

Sessions
--------

### GET /accounts/:id/sessions

Get session details by account id.

|**Parameters**|                                  |               |               |
|--------------|----------------------------------|---------------|---------------|
|              |                                  | ***Location***|***Required*** |
|CollabToken     |Collab token in authorization header  |Request Headers  |Yes              |
|id              |The account id to retrieve session of |Request URL      |Yes              |

**Request**
```json
GET /accounts/ac_548b6db93e74b/sessions HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
Status: 200 OK
{
  "account_id" : "ac_548b6db93e74b",
  "email" : "lisa@gmail.com",
  "oauth_token" : {
    "hash" : "ya29.yAAnN_52ubehU6P82d3grVREV9-AQIivCl80s0NdZVbNXaOUvKigdK0a8r1df9hCFcaKf0dnguyDtA",
    "expires" : 1416978496
  },
  "collab_token" : {
    "hash" : "3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5",
    "expires" : 1416978596
  }
}
```
If no active session was found using the specified account id, a `404 Not Found` response is returned:
```json
Status: 404 Not Found
{
  "msg" : "No active session was found under the specified account id."
}
```
If the user making the request tries to access a session of another user,
a `403 Forbidden` response is returned:
```json
HTTP/1.1 403 Forbidden
{
    "msg" : "Action forbidden."
}
```

### PUT /accounts/:email/sessions

Creates a new session. Use this call to get a new Collab token.

|**Parameters**|                                           |               |               |
|--------------|-------------------------------------------|---------------|---------------|
|              |                                           | ***Location***|***Required*** |
|email            |Create a new Collab token for this account |Request URL    |Yes            |

**Request**
The following request creates a new Collab token:
```json
PUT /accounts/parvas.webdev@gmail.com/sessions HTTP/1.1
```

**Response**
```json
Status: 200 OK
{
  "account_id" : "ac_548b6db93e74b",
  "collab_token" : {
    "hash" : "3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5",
    "expires" : 1416978596
  }
}
```
If no account was found under the specified account id, a `404 Not Found` response is returned:
```json
Status: 404 Not Found
{
  "msg" : "No account found under the specified email."
}
```


### PATCH /accounts/:id/sessions

Update session data by account id. Use this call to store a new OAuth token.
Note that this token is not created by the call, but has to be created in advance.

|**Parameters**      |                                     |               |               |
|--------------------|-------------------------------------|---------------|---------------|
|                    |                                     | ***Location***|***Required*** |
|CollabToken         |Collab token in authorization header |Request Headers|Yes            |
|id                  |The account id to update session of  |Request URL    |Yes            |
|oauth_token.hash    |The OAuth token hash                 |Request Body   |Yes            |
|oauth_token.expires |The OAuth token expiration timestamp |Request Body   |Yes            |


**Request**
The following request refreshes the OAuth token:
```json
PATCH /accounts/ac_548b6db93e74b/sessions HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
{
  "oauth_token" : {
    "hash" : "ya29.yQCjDJ72DrGNN8d2qhT9i-idlqQywEJExZQo_WRNU3fYyPjaEKzZN8U2cgn_FTBpRvs8qCZWOfcpGw",
    "expires" : 1416979496
  }
}
```

**Response**
```json
HTTP/1.1 200 OK
{
  "account_id" : "ac_548b6db93e74b",
  "email" : "lisa@gmail.com",
  "oauth_token" : {
    "hash" : "ya29.yQCjDJ72DrGNN8d2qhT9i-idlqQywEJExZQo_WRNU3fYyPjaEKzZN8U2cgn_FTBpRvs8qCZWOfcpGw",
    "expires" : 1416979496
  },
  "collab_token" : {
    "hash" : "ce349d716c76f3fc3d64859341b4ab0fa2b7e181c383b073dfac10c71f8f6783",
    "expires" : 1416978996
  }
}
```

If the PATCH body could not be processed as an entity (eg. invalid JSON),
a `400 Bad Request` response is returned:
```json
HTTP/1.1 400 Bad Request
{
  "msg" : "Body should be a JSON object."
}
```
If the PATCH body is empty or contains invalid fields,
a `422 Unprocessable Entity` response is returned:
```json
HTTP/1.1 422 Unprocessable Entity
{
  "msg" : "oath_token field invalid."
}
```
If no account was found under the specified account id, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No account found under the specified id."
}
```


### DELETE /accounts/:id/sessions

Delete a session by account id. Signs the user out and revokes the OAuth and Collab tokens.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |
|id            |The account id to delete session of  |Request URL    |Yes            |

**Request**
```json
DELETE /accounts/ac_548b6db93e74b/sessions HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 204 No Content
```
If no account was found under the specified account id, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
    "msg" : "No account found under the specified id."
}
```
If the user making the request tries to access a session of another user,
a `403 Forbidden` response is returned:
```json
HTTP/1.1 403 Forbidden
{
    "msg" : "Action forbidden."
}
```

Accounts
--------

### GET /account

Get account details of currently authorized account.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |

**Request**
```json
GET /account HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 200 OK
{
    "id" : "ac_548b6db93e74b",
    "email" : "john@gmail.com",
    "name" : "John Doe",
    "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
    "signup_type" : "register",
    "status" : "logged-on"
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
    "msg" : "User is not authorized, please ask for a new Collab token."
}
```


### GET /accounts/:email

Get account details by account id. The difference between this call and `GET /account`
is that `GET /accounts/:id` does not return sensitive information about the user.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |
|email            |The email of the account to retrieve    |Request URL    |Yes            |

**Request**
```json
GET /accounts/john@gmail.com HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 200 OK
{
  "email" : "john@gmail.com",
  "name" : "John Doe",
  "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg"
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If no account was found under the specified email, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No account was found under the specified account email."
}
```


### POST /accounts

Create a new account. Make this call when a user signs up.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|email         |The account's email address          |Request Body   |Yes            |
|signup_type   |The way the user created the account*       |Request Body   |Yes            |
|name          |The account owner's full name        |Request Body   |No             |
|pic           |The full URL to the account's avatar |Request Body   |No             |

\* See https://github.com/HumanWorks/collabemail/tree/master/auth#user-statuses

**Request**
```json
POST /accounts HTTP/1.1
{
  "email" : "john@gmail.com",
  "name" : "John Doe",
  "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
  "signup_type" : "register"
}
```

**Response**
```json
HTTP/1.1 201 Created
Location: https://auth.api.collab.email/account
{
  "email" : "john@gmail.com",
  "name" : "John Doe",
  "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
  "signup_type" : "register",
  "status" : "registered"
}
```
If the POST body could not be processed as an entity (eg. invalid JSON),
a `400 Bad Request` response is returned:
```json
HTTP/1.1 400 Bad Request
{
  "msg" : "Body should be a JSON object."
}
```
If the POST body contains invalid fields, a `422 Unprocessable Entity` response is returned:
```json
HTTP/1.1 422 Unprocessable Entity
{
  "msg" : "email field invalid or missing."
}
```


### PATCH /account

Update account data by account id. One or more of the request body parameters should be given.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |
|status        |The new account's status             |Request Body   |No             |
|name          |The account owner's full name        |Request Body   |No             |
|pic           |The full URL to the account's avatar |Request Body   |No             |

**Request**
```json
PATCH /account HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
{
  "name" : "John Doe",
  "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg"
}
```

**Response**
```json
HTTP/1.1 200 OK
{
  "email" : "john@gmail.com",
  "name" : "John Doe",
  "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
  "signup_type" : "register",
  "status" : "registered"
}
```
If the PATCH body could not be processed as an entity (eg. invalid JSON),
a `400 Bad Request` response is returned:
```json
HTTP/1.1 400 Bad Request
{
  "msg" : "Body should be a JSON object."
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If the PATCH body is empty or contains invalid fields,
a `422 Unprocessable Entity` response is returned:
```json
HTTP/1.1 422 Unprocessable Entity
{
  "msg" : "pic attribute should be a valid url."
}
```


### DELETE /account

Delete currently authorized user account.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |

**Request**
```json
DELETE /account HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 204 No Content
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```

Teams
-----

### GET /teams/:id

Get team details by team id.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |
|id            |The team id                          |Request URL    |Yes            |

**Request**
```json
GET /teams/te_548b6db93e74b HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 200 OK
{
  "id" : "te_548b6db93e74b",
  "name" : "Project",
  "admin" : "john@gmail.com",
  "member_count": 2,
  "members": [
    {
      "email" : "john@gmail.com",
      "name" : "John Doe",
      "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
      "user_status" : "logged_on"
    },
    {
      "email" : "lisa@gmail.com",
      "name" : "Lisa Jones",
      "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntdd0/photo.jpg",
      "user_status" : "logged_on"
    }
  ]
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
    "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If no team was found under the specified id, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No team was found under the specified team id."
}
```


### POST /teams

Create a new team. Initially, the user/account who created this team will be the only member by default.

|**Parameters**|                                     |               |               |
|--------------|-------------------------------------|---------------|---------------|
|              |                                     | ***Location***|***Required*** |
|CollabToken   |Collab token in authorization header |Request Headers|Yes            |
|User-Id       |The account id creating the team     |Request Headers|Yes            |
|name          |The team name                        |Request body   |No             |

**Request**
```json
POST /teams HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
{
    "name" : "Project"
}
```

**Response**
```json
HTTP/1.1 201 Created
Location: https://auth.api.collab.email/teams/te_548b6db93e74b
{
  "id" : "te_548b6db93e74b",
  "name" : "Project",
  "member_count" : 1,
  "admin" : "john@gmail.com",
  "members": [
    {
      "email" : "john@gmail.com",
      "name" : "John Doe",
      "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
      "user_status" : "logged_on"
    }
  ]
}
```
If the POST body could not be processed as an entity (eg. invalid JSON),
a `400 Bad Request` response is returned:
```json
HTTP/1.1 400 Bad Request
{
  "msg" : "Body should be a JSON object."
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If the POST body contains invalid fields, a `422 Unprocessable Entity` response is returned:
```json
HTTP/1.1 422 Unprocessable Entity
{
  "msg" : "name field invalid or missing."
}
```


### PATCH /teams/:id

Update team data by team id. One or more of the request body parameters should be given.

|**Parameters**|                                  |               |               |
|--------------|----------------------------------|---------------|---------------|
|              |                                  | ***Location***|***Required*** |
|CollabToken     |Collab token in authorization header  |Request Headers  |Yes              |
|id              |The team id                           |Request URL      |Yes              |
|name            |The new team name                     |Request Body     |No               |
|new_members     |Email array of members to add to team |Request Body     |No               |

**Request**
```json
PATCH /teams/te_548b6db93e74b HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
{
    "name" : "New Project",
    "new_members" : [
        "parvas.webdev@gmail.com"
    ]
}
```

**Response**
```json
HTTP/1.1 200 OK
{
    "id" : 1,
    "name" : "New project",
    "member_count" : 3,
    "admin" : "john@gmail.com",
    "members": [
      {
          "email" : "john@gmail.com",
          "name" : "John Doe",
          "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntLI0/photo.jpg",
          "user_status" : "logged-on"
      },
      {
          "email" : "lisa@gmail.com",
          "name" : "Lisa Jones",
          "pic" : "https://lh4.googleusercontent.com/-7s_OaFpWZ5c/AAAAAAAAAAI/AAAAAAAAALo/imSRqLntdd0/photo.jpg",
          "user_status" : "logged-on"
      },
      {
          "email" : "parvas.webdev@gmail.com",
          "user_status" : "invited"
      }
    ]
}
```
If the PATCH body could not be processed as an entity (eg. invalid JSON),
a `400 Bad Request` response is returned:
```json
HTTP/1.1 400 Bad Request
{
  "msg" : "Body should be a JSON object."
}
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If the PATCH body is empty or contains invalid fields, a `422 Unprocessable Entity` response is returned:
```json
HTTP/1.1 422 Unprocessable Entity
{
  "msg" : "name field invalid."
}
```
If no team was found under the specified id, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No team was found under the specified account id."
}
```
If the user making the request tries to access a team he is not a member of,
a `403 Forbidden` response is returned:
```json
HTTP/1.1 403 Forbidden
{
    "msg" : "Action forbidden."
}
```


### DELETE /teams/:id

Delete a team by team id. Team members still exist as accounts.

|**Parameters**|                                 |               |               |
|--------------|---------------------------------|---------------|---------------|
|              |                                 | ***Location***|***Required*** |
|CollabToken     |Collab token in authorization header |Request Headers  |Yes              |
|id              |The team id                          |Request URL      |Yes              |

**Request**
```json
DELETE /teams/te_548b6db93e74b HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 204 No Content
```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If no team was found under the specified id, a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No team was found under the specified id."
}
```
If the user making the request tries to access a team he is not a member of,
a `403 Forbidden` response is returned:
```json
HTTP/1.1 403 Forbidden
{
    "msg" : "Action forbidden."
}
```


### DELETE /teams/:id/accounts/:email

Delete a team member by team id and member email. Team member still exist as an account.

|**Parameters**|                                        |               |               |
|--------------|----------------------------------------|---------------|---------------|
|              |                                        | ***Location***|***Required*** |
|CollabToken     |Collab token in authorization header         |Request Headers  |Yes              |
|id              |The team id                                  |Request URL      |No               |
|email           |The email of the account to remove from team |Request URL      |Yes              |

**Request**
```json
DELETE /teams/te_548b6db93e74b/accounts/parvas.webdev@gmail.com HTTP/1.1
Authorization: CollabToken 3d2ff51e7f2f7f70e0db9420b9f25fcd4e4f6c09dc3a12df704f7497eff488d5
```

**Response**
```json
HTTP/1.1 204 No Content

```
If the user making the request could not be authorized based on their Collab token,
a `401 Unauthorized` response is returned:
```json
HTTP/1.1 401 Unauthorized
{
  "msg" : "User is not authorized, please ask for a new Collab token."
}
```
If no team or team member was found under the specified id/email,
a `404 Not Found` response is returned:
```json
HTTP/1.1 404 Not Found
{
  "msg" : "No team member was found under the specified account email."
}
```
If the user making the request tries to access a team he is not a member of,
a `403 Forbidden` response is returned:
```json
HTTP/1.1 403 Forbidden
{
    "msg" : "Action forbidden."
}
```
