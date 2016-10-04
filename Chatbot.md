## CampaignBot

We use a Mobile Commons Campaign called CampaignBot to deliver CampaignBot conversations over SMS. Our CampaignBot Mobile Commons Campaign has a single Opt-in Path, used to post responses back to the Gambit `chatbot` endpoint.

[Screen shot]

Members sign up for a DS Campaign by texting in a keyword. Each DS Campaign needs a unique mData that sends its unique `campaign` ID in the query string to our `chatbot` endpoint:

[Screen shot]