Staff Pick campaigns use MoCo mData's which point to the following endpoints:

#### `/ds-routing/campaign-transition`

Used by the "Campaign Start" mData's, to opt member out of Signup MoCo campaign and into the Campaign MoCo campaign.

Expected body params:
* `phone` 
* `mdata_id` - the ID of the mData making the POST request


 

## Deprecated
#### `/ds-routing/tips`
> Retrieve in-order tips.


#### `/ds-routing/handle-start-campaign-response`
> Once in the actual campaign, the first message a user gets is a welcome message with the KNOW, PLAN, DO, and PROVE options. People can text 1-4 to select what they want to do. This handles that.
