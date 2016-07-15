The `ds-mdata-responder` is a Node.js app with a MongoDB database which stores user and conversation/campaign state data.
​

We use [the MobileCommons platform](https://www.mobilecommons.com/) to send and receive text messages to users. Our responder application processes the logic of the conversation (what message should be sent to which user when), and then communicates with the MobileCommons platform through its REST-ful API. MobileCommons is fairly flexible, and allows the creation of MDatas--webhooks which listen to certain SMS events (a user texting in a certain keyword, for instance) to send requests to URIs of our choice.


## A typical flow
A user texts a keyword to our [shortcode](http://en.wikipedia.org/wiki/Short_code) 38383, which then triggers an MData to make a POST request to our conversation logic app (also known as our "responder"). The body of the POST request contains user-specific data, like her phone number and the content of the text she just sent, which is processed by our responder. It accomplishes some state change (like starting a conversation/campaign, or recording the user's choice), and then responds to MobileCommons with a request to send the user some text. 

* [Setup](https://github.com/DoSomething/ds-mdata-responder/wiki/Setup)
* [Configuration](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration)
* [Development](https://github.com/DoSomething/ds-mdata-responder/wiki/Development)
* [Troubleshooting](https://github.com/DoSomething/ds-mdata-responder/wiki/Troubleshooting)