Gambit is an Express app with a MongoDB database which stores user and conversation/campaign state data.

## SMS

We use [Mobile Commons](https://www.mobilecommons.com/) to send and receive text messages to users. Our Gambit responder application processes the logic of the conversation (what message should be sent to which user when), and then posts back to the Mobile Commons API to deliver the message over SMS.

When Gambit doesn't know how to respond to an incoming message, the user is placed into Agent View, a Mobile Commons tool used for our Member Support team to text back and forth with the member directly.

## Analytics

Login credentials can be found in LastPass.

* [Dashbot](dashbot.io)
