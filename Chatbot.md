## CampaignBot

We use a single [Mobile Commons Campaign](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ListCampaigns) to send CampaignBot SMS messages for all DS Campaigns. 

The Mobile Commons Campaign has 2 Opt-in Paths (OIPs):

*  Chat -- `MOBILECOMMONS_OIP_CAMPAIGNBOT`
    * Triggers an mData to POST the incoming Mobile Commons request to Gambit `chatbot` endpoint.

*  End chat -- `MOBILECOMMONS_OIP_AGENTVIEW`
    * Does not trigger an mData, sending all subsequent messages from the User to Mobile Commons Agent View.

Each OIP Conversation displays the saved `{{gambit_chatbot_response}}` Custom Field value on the User's Mobile Commons Profile.  

When the Gambit `chatbot` endpoint receives the request and renders the message to respond with back to the User, our `CampaignBotController` POSTs to the Mobile Commons `profile_update` API endpoint (passing either `MOBILECOMMONS_OIP_CAMPAIGNBOT` or `MOBILECOMMONS_OIP_AGENTVIEW` depending on our response message) and saving the User's `gambit_chatbot_response` Custom Field value to be delivered.

### Screenshots

#### Chat OIP

<img width="563" alt="screen shot 2016-10-04 at 10 01 14 am" src="https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png" style="max-width:100%;">

#### mData

<img width="767" alt="screen shot 2016-10-04 at 10 11 45 am" src="https://cloud.githubusercontent.com/assets/1236811/19084437/751515a0-8a1b-11e6-8d41-aa45d66578db.png" style="max-width:100%;">

