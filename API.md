Staff Pick campaigns use MoCo mData's which POST to the following endpoints:

#### `/ds-routing/campaign-transition`

Used by the "Campaign Start" mData's, to opt member out of Signup MoCo campaign and into the Campaign MoCo campaign.

Expected body params:
* `phone` 
* `mdata_id` - the ID of the mData making the POST request


#### `/ds-routing/yes-no-gateway`

Used by the "Reportback MMS Check" mData's, to opt member into relevant MoCo opt-in-path based on their response.

Expected body params:
* `phone` 
* `args` - What the member texts back
* `opt_in_path_id` - the incoming opt-in-id that fired the mData, making the request



## Deprecated

### Tips

See [gambit#542](https://github.com/DoSomething/ds-mdata-responder/issues/542)

#### `/ds-routing/tips`
> Retrieve in-order tips.


#### `/ds-routing/handle-start-campaign-response`
> Once in the actual campaign, the first message a user gets is a welcome message with the KNOW, PLAN, DO, and PROVE options. People can text 1-4 to select what they want to do. This handles that.
