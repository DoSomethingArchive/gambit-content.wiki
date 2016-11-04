We use Mobile Commons as our SMS provider to send and receive messages for completing DS Campaigns.

## Mobile Commons Campaign

We use a single [Mobile Commons Campaign](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ListCampaigns) and mData to send CampaignBot SMS messages for all DS Campaigns. 

The Mobile Commons Campaign has 2 Opt-in Paths (OIPs):

*  [Chat (`MOBILECOMMONS_OIP_CAMPAIGNBOT`)](https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png) -- triggers our Gambit chatbot [mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata).

    * :loudspeaker: ***NOTE:*** This OIP needs to [configured specifically to resend conversation if a subscriber opts in again](https://cloud.githubusercontent.com/assets/1236811/19402111/f95bf4b4-9213-11e6-8bf7-089c8db69f7a.png). If it is not, the sender will not receive subsequent response messages (only the first).

    * The OIP Conversation needs to be set to "Force MMS" to avoid truncation of chatbot response messages. By default, Mobile Commons will send the custom field as SMS, which will truncate strings longer than 160 characters. The maximum length a Mobile Commons Custom Field can store is 2,550 characters (not documented -- was confirmed by Mobile Commons)

*  End chat (`MOBILECOMMONS_OIP_AGENTVIEW`) -- Does not trigger an mData, sending all subsequent messages from the User to Mobile Commons Agent View.

Each OIP Conversation displays the saved `{{gambit_chatbot_response}}` Custom Field value on the User's Mobile Commons Profile. 

When our `chatbot` endpoint receives the request and renders the message to respond with back to the User, we POST to the Mobile Commons API [`profile_update`](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) endpoint (passing either `MOBILECOMMONS_OIP_CAMPAIGNBOT` or `MOBILECOMMONS_OIP_AGENTVIEW` depending on our response message), saving the User's `gambit_chatbot_response` Custom Field value to be delivered.

## mData

A single mData POSTs to our `chatbot` endpoint. It's triggered from the Chat OIP on our Chatbot [Mobile Commons Campaign](https://github.com/DoSomething/gambit/wiki/Chatbot#campaign), and from all Mobile Commons keywords we defined on it:

<img width="621" alt="screen shot 2016-10-07 at 1 54 11 pm" src="https://cloud.githubusercontent.com/assets/1236811/19206693/9f2f8786-8c9f-11e6-862e-cb295ba80227.png">

Required mData configuration:
* **POST** to Gambit `/v1/chatbot`
* Check "Use Advanced Request Builder", and pass `x-gambit-api-key` in "Custom request headers"
* "Just text a keyword" should be selected for How users interact
* "Send all future replies to this mData, even without a keyword." should be checked


## Broadcasts

We use Mobile Commons Broadcasts to send two types of broadcasts: Signups and Reminders.

### Signups

A Signup Broadcast prompts members to signup for the current Broadcast Campaign.

To add a Signup Broadcast:

* Go to the production CampaignBot campaign
* Schedule new broadcast. The broadcast will need to be sent in conjunction with whatever the desired Broadcast Campaign is set to.