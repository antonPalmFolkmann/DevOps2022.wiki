# Users

## `/register`

### Request

```js
{
    username: "username",
    email: "email@email.com",
    password: "password"
}
```

### Response

Empty string if there are no errors, otherwise a string describing the error

```js
"error message"
```
#### Status Codes

- `500`: When the JSON body could not be parsed
- `400`: When the JSON body is malformed
- `500`: When the User entity could not be created in the Database
- `201`: When everything went well


## `/login` and `/logout`

### Request 

```js
{
    username: "username",
    password: "password"
}
```

### `/login` Response

```js
{
    username: "username",
    email: "email@email.com",
    avatar: "www.image_url.com",
    follows: [ "username1", "username2", ...,  "usernamex" ]
}
```

#### Status Codes

- `500`: When the JSON body could not be parsed, or when the cookie store could not be updated with the `username` and `isAuthenticated`
- `400`: When the JSON body is malformed
- `404`: When the username of the user trying to login does not exist
- `403`: When the password is incorrect
- `200`: When the user is logged in

### `/logout` Response

There is no body in the response.

#### Status Codes

- `200`: When the user is logged out


## `/msgs/{username}`

### Response 

```js
{
    username: "username",
    email: "email@email.com",
    avatar: "www.image_url.com"
    msgs: [
        ...,
        {
             authorName: "name",
             text: "contents",
             pubDate: "timestamp",
             flagged: false
        },
        ...,
    ]
}
```

#### Status Codes

- `400`: When there is no username in path
- `404`: When the user corresponding the username does not exist
- `500`: When the messages for the user could not be read from the database, or when the messages could not be marshaled as a JSON object
- `200`: When there is content in the body

## `/fllw/{username}`

#### Status Codes

- `403`: When there is no user logged in
- `400`: When there is no username in path
- `404`: When the username in path does not exist in the database
- `500`: When the follow operation fails for any reason
- `200`: When the user that is logged in now follows the username in path

## `/unfllw/{username}`

#### Status Codes

- `403`: When there is no user logged in
- `400`: When there is no username in path
- `404`: When the username in path does not exist in the database
- `500`: When the follow operation fails for any reason
- `200`: When the user that is logged in no longer follows the username in path

# Messages

## `/`

### Request

- An empty `GET`

### Reponse

```js
{
    msgs: [
        ...,
        {
             authorName: "name",
             text: "contents",
             pubDate: "timestamp",
             flagged: false
        },
        ...,
    ]
}
```

## `/public`

```js
{
    msgs: [
        ...,
        {
             authorName: "name",
             text: "contents",
             pubDate: "timestamp",
             flagged: false
        },
        ...,
    ]
}
```

## `/add_message`

### Request

```json
{
    "authorName": "the author of the message",
    "text": "the contents of the message"
}
```

### Response

- `403` if there is no user authenticated
- `500` if the JSON cannot be parsed for any reason, or if there is some error adding the message
- `400` if the JSON request body can be parsed, but it is malformed 
- `201` on success