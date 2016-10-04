## CampaignBot

We use a Mobile Commons Campaign called CampaignBot to deliver CampaignBot conversations over SMS. Our CampaignBot Mobile Commons Campaign has a single Opt-in Path, used to post responses back to the Gambit `chatbot` endpoint.

### Mobile Commons campaign

<img width="563" alt="screen shot 2016-10-04 at 10 01 14 am" src="https://cloud.githubusercontent.com/assets/1236811/19084278/c2e8057c-8a1a-11e6-84db-db5591b3c56a.png" style="max-width:100%;">

### CampaignBot mData

<img width="767" alt="screen shot 2016-10-04 at 10 11 45 am" src="https://cloud.githubusercontent.com/assets/1236811/19084437/751515a0-8a1b-11e6-8d41-aa45d66578db.png" style="max-width:100%;">

### Campaign Signup keywords / mData's

Each DS Campaign needs a unique mData that sends its unique `campaign` ID in the query string to our `chatbot` endpoint. Members sign up for a DS Campaign by texting in the keyword defined on this mData:

<img width="793" alt="screen shot 2016-10-04 at 10 12 09 am" src="https://cloud.githubusercontent.com/assets/1236811/19084441/78e56ffe-8a1b-11e6-942b-c0ff3c9b2b21.png" style="max-width:100%;">