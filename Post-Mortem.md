# Using the log for debugging

## Recollection of events

For a while there was a bug in our program that caused tweets to fail as seen on the course's simulator activity:
<img width="173" alt="Screenshot 2022-05-09 at 16 11 21" src="https://user-images.githubusercontent.com/73228675/167428960-347da6dd-f8ee-4acb-be78-cb027a7c0710.png">

At first we thought that the bug was due to our program failing to create messages, which as thoroughly investigated through unittesting. This didn't yield much clarification because it seemed that the backend was working properly. Therefore we started investigating the logs and after testing locally through software such as __Postman__, we realised that the GET request of tweets and POST request of tweets didn't give the expected response. We realised that the GET and POST request had been swapped accidently in the *simulator_controller*. After swapping them back such that the helper methods were used coherently, we were able to identify through logs some underlying bugs:

![image](https://user-images.githubusercontent.com/73228675/167430211-c8b46d80-a75f-4514-92c2-6710db0c9b67.png)

Now that the logs started returning more clarifying statements, we were able to fix the underlying bugs with some effort.

## Reflection upon events

As a group we have used githubs pull request as means of code reviewing. This means that the original pull request for the simulator controller was reviewed by the team, approved and finally deployed. In hindsight, the *simulator_controller* was an important compoment of the program and was not thouroughly tested before being merged into main. Had this happened the bug would probably not have been overseen. 

The logs were a huge help in finding the root cause of the bug but were also very late as we found it difficult to implement. We will definitely learn from this experience and going forward implement logging in the early stages of future programs.