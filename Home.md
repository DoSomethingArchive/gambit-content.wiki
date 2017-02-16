Gambit is an Express app with a MongoDB database which stores user and conversation/campaign state data.

We use [Mobile Commons](https://www.mobilecommons.com/) to send and receive text messages to users. Our Gambit responder application processes the logic of the conversation (what message should be sent to which user when), and then posts back to the Mobile Commons API to deliver the message over SMS.

