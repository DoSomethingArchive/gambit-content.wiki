## Running
* `sudo mongod`
* `heroku local`


## Config

* `GAMBIT_API_KEY` - Required for all incoming POST requests

* `CAMPAIGNBOT_ID` - The [CampaignBot](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots) to use for default DS Campaign messaging.

* `GAMBIT_CMD_CLEAR_CACHE` - If set, its the Clear Cache command that a DS staff user may text to CampaignBot to clear their cached Signups and refresh from the DS API.

* `GAMBIT_CMD_MEMBER_SUPPORT` - Opts Member into AgentView OIP

* `GAMBIT_CMD_REPORTBACK` - Begins a new Reportback Submission

* `MOBILECOMMONS_OIP_AGENTVIEW` 

* `MOBILECOMMONS_OIP_CHATBOT` 


## DS API

* `DS_API_POST_SOURCE` - Sets Signup and Reportback `source` value


[Northstar](https://github.com/DoSomething/northstar-js)

* `DS_NORTHSTAR_API_BASEURI` - e.g. https://puppet-sloth.dosomething.org/v1
* `DS_NORTHSTAR_API_KEY`


[Phoenix](https://github.com/DoSomething/phoenix-js)

* `DS_PHOENIX_API_BASEURI` - e. g. https://slothie-boi.dosomething.org/api/v1
* `DS_PHOENIX_API_USERNAME`
* `DS_PHOENIX_API_PASSWORD`


## DonorsChoose Donations

* `DONORSCHOOSEBOT_ID` - The [DonorsChooseBot](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots) to use for DonorsChoose donation messaging.

* `MOBILECOMMONS_OIP_DONORSCHOOSEBOT` - OIP that triggers mData to post back to `api/v1/chatbot?bot_type=donorschoosebot`

* `MOBILECOMMONS_OIP_DONORSCHOOSEBOT_SUCCESS` - OIP to stop listening for responses and log a successful donation

* `MOBILECOMMONS_OIP_DONORSCHOOSEBOT_ERROR`- OIP to stop listening for responses and log that an error has occurred

* `DONORSCHOOSE_DONATION_AMOUNT`

* `DONORSCHOOSE_MAX_DONATIONS_ALLOWED`

* `DONORSCHOOSE_PROPOSALS_OLDERTHAN` -- see [#626](https://github.com/DoSomething/gambit/pull/626)

* `DONORSCHOOSE_API_KEY`

* `DONORSCHOOSE_API_PASSWORD`

* `DONORSCHOOSE_DEFAULT_EMAIL`


## Third-party

### Mobile Commons

* `MOBILECOMMONS_AUTH_EMAIL`
* `MOBILECOMMONS_AUTH_PASS`
* `MOBILECOMMONS_COMPANY_KEY`

### New Relic

* `NEW_RELIC_APP_NAME`
* `NEW_RELIC_ENABLED`
* `NEW_RELIC_LICENSE_KEY`
* `NEW_RELIC_LOGGING_LEVEL`