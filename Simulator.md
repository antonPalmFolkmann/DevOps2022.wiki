# Routes

## /latest

HTTP Status codes: 200

Verbs: GET

Parameters:

- `request`: HTTP request
- `request.args.get("latest", type=int, default=-1)`: Gets latest value in system.

### Description

1. Run the update_latest method.
2. update_latest gets latest value from request. If it is not -1, it returns the previous LATEST value.
3. Return lates value as JSON payload.

## /register

HTTP Status codes: 204, 400

Verbs: POST

Parameters: None

### Description

1. Runs the update_latest method to get latest request.
2. Gets request payload.
3. If "POST", check if username, password, and email are valid.
    1. If Error, return 404 error as JSON payload.
    2. If valid, insert into database.
4. No else statement.

## /msgs

HTTP Status codes: 200

Parameters:

- `request.args.get("no", type=int, default=100)`: An integer indicating the number of messages to return

Verbs: GET

### Description

1. Update the latest request
2. Check if the request comes from the simulator. Send standard response if not.
3. Query the database for the first `no` messages orderedy by publishing date descending
4. Return these messages as a JSON payload

## /msgs/{username}

HTTP Status codes: 204, 404

Verbs: GET, POST

Parameters:

- `request.args.get("no", type=int, default=100)`: An integer indicating the number of messages to return

Payload:

```json
{
    "content": "..."
}
```

### Description

1. Update the latest request
2. Check if the request comes from the simulator. Send standard response if not
3. If GET then:
    1. Query the database for the first `no` messages orderedy by publishing date descending
    2. Return these messages as JSON payload
4. If POST then:
    1. Read data from request's JSON body (message `content`)
    2. Return 204

## /fllws/{username}

HTTP Status codes: 204, 404

Verbs: GET, POST

Parameters:

- `request.args.get("no", type=int, default=100)`: An integer indicating the number of followers to return

### Description

1. Update the latest request
2. Check if the user exists
3. If POST
    1. If request "follow"
        1. If the specified user is already followed
            1. Return 404
        2. Else 
            1. Add specified user to the table of followed users
            2. Return 204
    2. if "unfollow"
        1. If the specified user is not followed
            1. Return 404
        2. Else 
            1. Add specified user to the table of followed users
            2. Return 204
4. If GET
    1. Query the database for the users that `{username}` follows
    2. Limit the list of results via the parameter
    2. Return the usernames of all the users that `{username}` follows as JSON payload