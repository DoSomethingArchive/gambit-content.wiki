## CampaignBot

We use a single [Mobile Commons Campaign](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ListCampaigns) to send CampaignBot SMS messages for all DS Campaigns. 

The Mobile Commons Campaign has 2 Opt-in Paths (OIPs):

*  Chat -- `MOBILECOMMONS_OIP_CAMPAIGNBOT`
    * Triggers an mData to POST the incoming Mobile Commons request to Gambit `chatbot` endpoint.

*  End chat -- `MOBILECOMMONS_OIP_AGENTVIEW`
    * Does not trigger an mData, sending all subsequent messages from the User to Mobile Commons Agent View.

Each OIP Conversation displays the saved `{{gambit_chatbot_response}}` Custom Field value on the User's Mobile Commons Profile.  

When our `chatbot` endpoint receives the request and renders the message to respond with back to the User, we POST to the Mobile Commons API [`profile_update`](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) endpoint (passing either `MOBILECOMMONS_OIP_CAMPAIGNBOT` or `MOBILECOMMONS_OIP_AGENTVIEW` depending on our response message), saving the User's `gambit_chatbot_response` Custom Field value to be delivered.

### Screenshots

#### Chat OIP

<img width="563" alt="screen shot 2016-10-04 at 10 01 14 am" src="https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png" style="max-width:100%;">

#### mData

1. Add the Campaign's keywords to the Campaign in Compose (to be completed in #655)

2. Add the new Campaign keywords to the CampaignBot mData:



