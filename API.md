# User Endpoint

## Login & Logout

### Request 

```js
{
    username: "username",
    password: "password"
}
```

### Login Response

```js
{
    username: "username",
    email: "email@email.com",
    avatar: "www.image_url.com",
    follows: [ "username1", "username2", ...,  "usernamex" ]
}
```

### Status Codes

- `500`: When the JSON request could not be parsed

## Register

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
{
    error: ""
}
```

## Timeline

Path: `/msgs/{username}`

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

## Follow

`/fllw/{username}`

## Unfollow

`/unfllw/{username}`
