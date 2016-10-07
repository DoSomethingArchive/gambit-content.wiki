## Mobile Commons

To add a new DS Campaign:

1. Add its Campaign id to the `CAMPAIGNBOT_CAMPAIGNS` config var

2. Restart Gambit to upsert the corresponding document in Gambit's `config.campaigns` MongoDB collection 

3. Update the Campaign's keywords via Compose (to be completed in #655)

4. Define the new Campaign keywords on the CampaignBot [mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata) in Mobile Commons.

 
### Setup

#### Campaign

We use a single [Mobile Commons Campaign](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ListCampaigns) and mData to send CampaignBot SMS messages for all DS Campaigns. 

The Mobile Commons Campaign has 2 Opt-in Paths (OIPs):

*  Chat -- `MOBILECOMMONS_OIP_CAMPAIGNBOT`
    * Triggers our Gambit chatbot [mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata)  ([screenshot](https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png))

*  End chat -- `MOBILECOMMONS_OIP_AGENTVIEW`
    * Does not trigger an mData, sending all subsequent messages from the User to Mobile Commons Agent View.

Each OIP Conversation displays the saved `{{gambit_chatbot_response}}` Custom Field value on the User's Mobile Commons Profile. 

When our `chatbot` endpoint receives the request and renders the message to respond with back to the User, we POST to the Mobile Commons API [`profile_update`](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) endpoint (passing either `MOBILECOMMONS_OIP_CAMPAIGNBOT` or `MOBILECOMMONS_OIP_AGENTVIEW` depending on our response message), saving the User's `gambit_chatbot_response` Custom Field value to be delivered.

#### mData

A single mData POSTs to our `chatbot` endpoint. It's triggered from the Chat OIP on our Chatbot [Mobile Commons Campaign](https://github.com/DoSomething/gambit/wiki/Chatbot#campaign)  , and from all the Mobile Commons keywords we defined on it:

<img width="621" alt="screen shot 2016-10-07 at 1 54 11 pm" src="https://cloud.githubusercontent.com/assets/1236811/19206693/9f2f8786-8c9f-11e6-862e-cb295ba80227.png">