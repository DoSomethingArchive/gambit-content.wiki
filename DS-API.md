
The Gambit `/chatbot` (Gambot?) API endpoint receives incoming requests from our [Mobile Commons Chatbot mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata). The chatbot router determines how to reply, and responds to the sender via SMS by sending a POST to the Mobile Commons [`/profile_update` API endpoint](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) (which triggers SMS/MMS delivery).

## Northstar

For any incoming `chatbot` request, Gambit will create a DS account for the sender if an account doesn't exist for the sender's mobile number.
 
Gambit queries Northstar to see if a User for the incoming mobile number. If there's no user, we create a new Northstar User and [pass the `create_drupal_user` query parameter](https://github.com/DoSomething/northstar-js/blob/5cad353cce0ae18c6596b46d15be03c8cf67cae9/lib/northstar-endpoint-users.js#L28) to create a corresponding Phoenix User as well. 

Next, Gambit queries the Northstar Signups endpoint to find the User's current Signup for the CampaignBot Campaign they are in a conversation for. If a Signup doesn't exist, Gambit posts a Signup to the Phoenix API.

## Phoenix

Gambit posts Campaign Signups and Reportbacks to Phoenix API (via [Phoenix JS](https://github.com/dosomething/phoenix-js) for now.  Adding support to [Northstar JS](https://github.com/dosomething/phoenix-js) is blocked by Northstar [issue#429](https://github.com/DoSomething/northstar/issues/429). 


## Quicksilver

Quicksilver posts to the Gambit Signups endpoint for each new Signup `id` and `source` event it processes -- to triggering delivery of a Signup confirmation SMS message. If the Signup source is not equal to the Gambit `DS_API_POST_SOURCE`, the chatbot looks up the given Signup ID and then its corresponding Signup User [from Northstar]((https://github.com/DoSomething/gambit/wiki/Chatbot#mdata)) to deliver the confirmation (if the Signup Campaign is defined in `CAMPAIGNBOT_CAMPAIGNS`).

See [gambit pull#675](https://github.com/DoSomething/gambit/pull/675).
