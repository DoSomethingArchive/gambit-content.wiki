#DS Campaigns

Staff Pick DS campaigns use MoCo mData's that **POST** to the following endpoints:

## MoCo Campaign transition
`````
POST /ds-routing/campaign-transition
`````

The "Campaign Start" mData's **POST** to this endpoint to opt member out of a Signup MoCo Campaign and into the corresponding Campaign MoCo Campaign.

##### Required body params:
* `phone` 
* `mdata_id` - mData ID making the incoming POST request. This value is used to query for the corresponding [`start_campaign_transitions` config document](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration#start_campaign_transitions) and find the next oip to opt user into. e.g. the mData ID of "Heisenberg - Start". 

## Yes No
````
POST /ds-routing/yes-no-gateway
````

The "Reportback MMS Check" mData's **POST** to this endpoint to opt member into relevant MoCo opt-in-path based on their response.

##### Required:
* `phone` 
* `args` - What the member texts back
* `opt_in_path_id` - the oip that fired the mData, making the incoming POST request. This value is used to query for the corresponding [`yes_no_path` config document](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration#yes_no_paths) and find the next oip to opt user into. e.g. the OIP of "Reportback Start Keyword" in the Campaign MoCo Campaign. 

## Reportback
````
POST /reportback/:campaignName
````

The "Campaign - Reportback" mData's **POST** to this endpoint to upsert a `reportback` document for the member/campaign, and eventually post the data to the [Phoenix `campaign/:campaignId/reportback` endpoint](https://github.com/DoSomething/phoenix/blob/dev/documentation/endpoints/campaigns.md#campaign-reportback) after collecting all required fields.

The `:campaignName` in the URL must match the `endpoint` property set for the campaign's [relevant `reportback` document in the `config` database](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration#reportbacks).

##### Required:
* `phone`

##### Optional:
* `args` - What the member texts back
* `mms_image_url` - URL of photo member has sent


To test locally, make requests in the following order:
1. with `mms_image_url` set to an [image URL](https://i.ytimg.com/vi/8rhge-os-18/maxresdefault.jpg), don't include `args`. don't send any more `mms_image_url` params after you've sent this one
2. `args`: caption for photo
3. `args`: numeric quantity
4> `args:` why participated

The reportback should then post to Phoenix upon the 4th request with why participated.

##### Note:
The `reportback` endpoint supports query string variables `save_to` and `config_override` to save reportback property values in via query string. It's a feature that is not commonly used, see [pull#516](https://github.com/DoSomething/ds-mdata-responder/pull/516).

# Donations

We currently only support donations to DonorsChoose.org STEM projects, called from [Science Sleuth](https://github.com/DoSomething/ds-mdata-responder/wiki/Science-Sleuth) mData's.

## Bot
````
POST /v2/donations/donors-choose
````

### Parameters
* `start` - boolean. Optional. If set to `true`, start a new conversation (refs [#580])(https://github.com/DoSomething/gambit/pull/580)).

### Input

##### Required:
* `phone`

##### Optional:
* `args`
* `profile_email`
* `profile_first_name`
* `profile_postal_code`
* `profile_ss_2016_donation_count` -- This property name may change upon subsequent runs of Science Sleuth. Was introduced in 2016 in [#573](https://github.com/DoSomething/gambit/pull/573)

## Sync bots

````
POST /v2/donations/donors-choose/sync
````
Loads `donorschoose_bot` conversation response messages from Gambit Jr. API for each `donorschoose_bot` we have a configuration document for in the `config.donorschoose_bots` collection.

# Deprecated

## Donations
See [pull#573](https://github.com/DoSomething/gambit/pull/573)
````
POST /donations/donors-choose/start
POST /donations/donors-choose/retrieve-firstname
POST /donations/donors-choose/retrieve-email
POST /donations/donors-choose/retrieve-location
POST /donations/donors-choose/retrieve-zip
````
## Tips

See [issue#542](https://github.com/DoSomething/ds-mdata-responder/issues/542)

`````
POST /ds-routing/tips
````
> Retrieve in-order tips.

`````
POST /ds-routing/handle-start-campaign-response
````
> Once in the actual campaign, the first message a user gets is a welcome message with the KNOW, PLAN, DO, and PROVE options. People can text 1-4 to select what they want to do. This handles that.
