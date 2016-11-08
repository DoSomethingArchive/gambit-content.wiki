We use Mobile Commons as our SMS provider to send and receive messages for completing DS Campaigns.

## Mobile Commons Campaign

The Gambot receives sends SMS messages using a single [Mobile Commons Campaign](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ListCampaigns) configured with 2 Opt-in Paths (OIPs):

*  [Chat (`MOBILECOMMONS_OIP_CAMPAIGNBOT`)](https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png) -- triggers our Gambit chatbot [mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata).


*  End chat (`MOBILECOMMONS_OIP_AGENTVIEW`) -- Does not trigger an mData, sending all subsequent messages from the User to Mobile Commons Agent View.

Each OIP Conversation displays the saved `{{gambit_chatbot_response}}` Custom Field value on the User's Mobile Commons Profile. 

When our `chatbot` endpoint receives the request and renders the message to respond with back to the User, we POST to the Mobile Commons API [`profile_update`](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) endpoint (passing either `MOBILECOMMONS_OIP_CAMPAIGNBOT` or `MOBILECOMMONS_OIP_AGENTVIEW` depending on our response message), saving the User's `gambit_chatbot_response` Custom Field value to be delivered.

### Required configuration

*  [If a subscriber opts in again, resend conversation](https://cloud.githubusercontent.com/assets/1236811/19402111/f95bf4b4-9213-11e6-8bf7-089c8db69f7a.png). If it is not, the sender will not receive subsequent response messages (only the first).

* The Chat Conversation (or any OIP that displays `gambit_chatbot_response`) needs to be set to "Force MMS" to avoid truncation of chatbot response messages. By default, Mobile Commons will send the custom field as SMS, which will truncate strings longer than 160 characters. The maximum length a Mobile Commons Custom Field can store is 2,550 characters (not documented -- was confirmed by Mobile Commons)

## mData

We use 2 mData's to post to the Gambit API.

### Chat

Our [Mobile Commons Campaign Chat OIP]([Mobile Commons Campaign](https://github.com/DoSomething/gambit/wiki/Chatbot#campaign)) is set to trigger our CampaignBot mData, which posts the user's response to the Gambit `/v1/chatbot` endpoint. 

<img width="621" alt="screen shot 2016-10-07 at 1 54 11 pm" src="https://cloud.githubusercontent.com/assets/1236811/19206693/9f2f8786-8c9f-11e6-862e-cb295ba80227.png">

#### Keywords
The Chat mData is also triggered by all the Mobile Commons keywords we define on it, which correspond to keywords used to signup for DS Campaigns. [Each keyword needs to also manually added into the Gambit `campaigns` document's `keyword` property](https://github.com/DoSomething/gambit/wiki/Chatbot#adding-campaigns) on the DS Campaign it should post a Signup for. 

### Signup Broadcast

When we send a Signup Broadcast, the Conversation needs to trigger the CampaignBot Signup Broadcast mData. This mData looks a lot like our Chat OIP, except it adds `broadcast=true` query string parameter, posting to `/v1/chatbot?broadcast=true`.

It should **not** have any keywords defined -- this mData is only for use with Signup Broadcasts.


### Required configuration
We aim to prevent cloning mData's as much as we can, because they need to be configured just right:

* Check "Use Advanced Request Builder", and pass `x-gambit-api-key` in "Custom request headers"
* "Just text a keyword" should be selected for How users interact
* "Send all future replies to this mData, even without a keyword.":
    * For chat mData's (CampaignBot Chat, DonorsChooseBot Chat) this *needs* to be checked
    * For start/broadcast mData's (CampaignBot Signup Broadcast, DonorsChooseBot Start), this should **NOT** be checked -- we don't want any replies to this mData going back to it

The more mData's we add, the more `x-gambit-api-key`'s we'll need to manually change (or ask Mobile Commons to run an update query for all mData's).

## Broadcasts

We use Mobile Commons Broadcasts to send two types of broadcasts: Campaign Signups and Reminders.

### Signups

A Signup Broadcast prompts members to signup for the current Broadcast Campaign.

**Required configuration**

* The Signup Broadcast Conversation needs to trigger the [CampaignBot Signup Broadcast mData](https://github.com/DoSomething/gambit/wiki/Mobile-Commons#signup-broadcast) to handle the user's response as a Yes/No to signing up for the Broadcast Campaign.

* When sent, "Yes" responses to the Signup Broadcast Campaign will post Signups to whatever the [Gambit `CAMPAIGNBOT_BROADCAST_CAMPAIGN` is set to](https://github.com/DoSomething/gambit/wiki/Chatbot#broadcast-campaign).
    * If a broadcast is to be sent for Campaign 46 on Wednesday 4PM -- make sure `CAMPAIGNBOT_BROADCAST_CAMPAIGN=46` on Wednesday at 4 PM! Otherwise YES responses to the sent Signup broadcast may create Signups for the wrong Campaign.


* Update the [CampaignBot `msg_signup_broadcast_declined`](https://github.com/DoSomething/gambit/wiki/Chatbot#no-responses) property to set what message to send to No responses. No responses are placed into Agent View.
