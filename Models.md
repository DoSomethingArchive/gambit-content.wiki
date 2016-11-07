This page lists our database models, with notes on Gambit-specific fields and/or collections.

Full list of fields can be found in [`app/models`](https://github.com/DoSomething/gambit/tree/master/app/models).


## Campaign

`campaigns` - models a DS Campaign

* `_id` -- DS Campaign ID
* `keywords` -- Array of Signup keywords, corresponding to keywords defined on the CampaignBot mData
* [Any `CampaignBot` message overrides](https://github.com/DoSomething/gambit/wiki/Chatbot#overriding-responses), e.g. `msg_ask_quantity`
* `mobilecommons_group_doing`* -- The Mobile Commons Group ID for Users with mobile numbers who have signed up but not yet reported back
* `mobilecommons_group_completed`* -- The Mobile Commons Group ID for Users with mobile numbers who have reported back

*These properties are not used in any Gambot logic, they're stored on Campaigns temporarily in Gambit API to expose to Quicksilver while we find better place to store

## CampaignBot
`campaignbots` -- models a Gambit Jr. CampaignBot

Stores conversation messages for signing up for and completing a DS Campaign via chatting with the Gambit API `chatbot` endpoint.

Gambit currently uses a single CampaignBot (id 41) for all Campaigns, defined by the `CAMPAIGNBOT_ID` config variable. Multiple CampaignBots could come in handy one day for language translations, or to support celebrity "take-overs", where the Campaign(s) conversations should have a different set of defaults.


## DonorsChooseBot
`donorschoosebots` -- models a Gambit Jr. DonorsChooseBot

Like CampaignBot, except for the end of our SMS game, Science Sleuth, to post a DonorsChoose donation on behalf of the game player.

### DonorsChooseDonation

`donorschoose_donations` -- models a successful donation transaction posted from DonorsChooseBot conversation

## Reportback Submission 

`reportback_submissions` -- models data posted to the DS Reportbacks API.

* `_id` -- Internal Mongo ObjectId of the Reportback Submission
* `quantity` -- Total nouns verbed
* `photo` -- URL of image sent
* `caption`
* `why_participated` -- Only collected for User's first Reportback for a Campaign
*  `submitted_at` -- Date of successful post to DS Reportbacks API
* `failed_at` -- Date of failed post to DS Reportbacks API. **NOTE** There is currently not a queue in place to resubmit in case of failure, but the next time the User continues/initiates a CampaignBot conversation for the Campaign, CampaignBot will resubmit the failed reportback.

## Signup

`signups` -- models a DS Signup.

* `_id` -- DS Signup ID
* `campaign`
* `draft_reportback_submission` -- Reportback Submission ID of a Reportback in progress via CampaignBot conversation.
* `keyword` -- Keyword that User texted to signup for the Campaign
* `reportback` - DS Reportback ID
* `total_quantity_submitted` - Corresponds to the DS Reportback quantity property
* `user`

## User

`users` -- models a DS User.

* `_id` -- DS User ID (Northstar)
* `current_campaign` -- The Campaign ID of current CampaignBot conversation.
