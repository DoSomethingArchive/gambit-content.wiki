Gambit is an Express app with a MongoDB database which stores conversation state data for DS Users who signup and complete DS Campaigns via SMS/MMS messaging.

## Mobile Commons 

We use [Mobile Commons](https://www.mobilecommons.com/) to receive text messages from our users, and to deliver the reply messages back. Gambit determines what the reply message should be based on the User's incoming message and current state.

When a User requires Member Support, they are placed into Agent View, a Mobile Commons tool used for a DS Staffer to text back and forth with the member directly, sans bot.

<img src="https://cloud.githubusercontent.com/assets/1236811/26091362/914c70f2-39bf-11e7-95f0-8e49f15e5a20.png">

[Link](https://cloud.githubusercontent.com/assets/1236811/26091362/914c70f2-39bf-11e7-95f0-8e49f15e5a20.png)

## Reply Messages

Gambit executes a series of API requests to determine the reply message:
* DS API -- Get User and Campaign State
* Contentful -- Get Message copy to send based on User/Campaign State

This is an example flow chart of when a user texts in a Campaign Signup keyword:

<img src="https://cloud.githubusercontent.com/assets/1236811/26090808/13902bd4-39bc-11e7-8b91-44e0994372c8.png">

[Link](https://cloud.githubusercontent.com/assets/1236811/26090808/13902bd4-39bc-11e7-8b91-44e0994372c8.png)