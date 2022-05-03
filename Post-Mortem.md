# Using the log for debugging

For a while there was a bug present in our program, which caused tweets to fail. Initially we thought that this was due to failure during message creation, which in turn lead lead to more unit testing of the message_service module though without yielding any clarification. Since the bug wasn't on the service level, we started looking at the controller level. Mainly we tested the simulator controller and through logs, http responses, and external softwares like postman deduced that the logs and http responses weren't correct for the corresponding GET and POST httprequests for tweet.

