# Synchronizing Serial Counters after a Restore

When restoring from dumps data is inserted so that the SERIAL types do no stay synchronized. To fix this run the following commands:

1. Access psql on the database instance `docker exec -it database psql -U postgres`
2. `\c minitwit`
3. `\ds` to see all availabe sequences.

For each sequence (e.g `users_id_seq`) execute the following commands for the relevant tables:

1. `SELECT MAX(id) FROM users;`. Observe the output and use it in the next command
2. `ALTER SEQUENCE users_id_seq RESTART <max id>;`


