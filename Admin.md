### Add Campaign

* Contentful: find or create a Campaign entry for the DS Campaign ID. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23179899/6044973c-f824-11e6-8ec0-6c69000ffcd5.png)

* Contentful: find or create the Keyword entry that members will text to signup for the Campaign.
    * The Environment field should be set to `production`, unless you're looking to create a test Thor keyword.

* Mobile Commons: Add the keyword to the Chatbot Production mData (or Thor, if adding test keywords).

* Heroku: Add the Campaign ID to the `GAMBIT_CHATBOT_CAMPAIGNS` config setting once the DS Campaign is configured with its Current Run in Phoenix. Changing the config setting will restart Gambit, which creates the relevant Doing/Completed Groups in Mobile Commons.

* Alert the Quicksilver team via Slack that the Quicksilver Messaging Groups must be reset (this is a manual process)

### Remove Campaign

* Mobile Commons: Remove each keyword for the Campaign from the Chatbot mData

* Heroku: Remove the Campaign ID from the `GAMBIT_CHATBOT_CAMPAIGNS` config setting 

* Contentful: Unpublish each keyword's Keyword entry in Contentful. 

### Add Broadcast
A Signup Broadcast supports signing up a Member for a given Campaign based on whether they respond with a Yes or No message. 

* Mobile Commons: Create the Broadcast in the Chatbot Mobile Commons Campaign

* Contentful: Create and publish a new Broadcast entry, setting the Broadcast ID as its Mobile Commons Broadcast. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23180327/f04b57ca-f825-11e6-9e60-34d3c93d1cc8.png)
    * Set the Campaign that the Broadcast should Signup the Member for.
    * Set the Declined Message, the message sent if the Member responds with a No. When a User responds with a No, they are placed into Agent View; the chatbot no longer responds to them.