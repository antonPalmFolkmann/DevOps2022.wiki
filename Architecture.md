# 3-Tier Architecture

![image](https://user-images.githubusercontent.com/74768013/158079843-a5057fb0-3d15-4f33-b505-604e81b16f25.png)

## Program Functions

- Create and connect to a database
- Query the database 
- Have some middleware: To connect to database, close database per request
- Add a new message to the system
- Sessions check out Gorilla's sessions

## Storage

SQL statements are storage layer

### Entities

- Message (Create, Read )
    - MesssageCreateDTO
    - Get by user id
- User (Create, Read )
- FollowsRelationship (User m-m User) (Create, Read, Delete)

## Business Logic

Validating user input

- Password hashing
- Validating credentials on register
- Update the session with the logged in user (add user_id / remove user_id)
- Determine if a user is currently logged in (especially with regards to the correct timeline to display)
- Pagination of messages (maintain offset and total results)
- Set-up the routes
- Interface with the Gravatar API

## Front-end

Parsing user input (?)
Expect structs. of the form that currently is ___Data (e.g. timelineData)

- Produce templates (login, register, timeline)
    - Structs to support the templates
- Serve CSS on a route
- Report offset and total results to client
