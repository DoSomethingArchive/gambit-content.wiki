
## Branching

We use [gitflow](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch). TLDR: 

* Create your feature branch from `develop`, named per issue, e.g. `issue-491`. 
* Pull requests are opened against `develop`
* Create release branches from `develop`, named per next release, e.g. `release-1.0.3`
* Update package.json to bump version number, commit to release branch
* Merge release branch into `master` and tag with our release number 1.0.3
* Deploy 1.0.3 to `master`
* Merge `release-1.0.3` back into `develop`
* Delete the release branch
* Celebrate

For [hotfixes](http://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches) - create a hotfix branch from `master`.

## Running locally

* `sudo mongod`
* `heroku local`

Post to your local Gambit API [per docs](https://github.com/DoSomething/gambit/tree/develop/documentation) with a client like Postman or Paw.

To post from Mobile Commons to your localhost (should rarely do this, but in case we need to inspect incoming requests):

* Run [ngrok](https://ngrok.com/) to create a public URL to your Gambit localhost.

* Update the relevant [staging mDatas with your ngrok URL](https://github.com/DoSomething/ServerConfig/wiki/4.1-Gambit-Staging#mdata), and text in the relevant keyword to DS to test your changes.

* The last and most important step: Change the staging mData's back to the staging URL when you've finished testing. A better way around this might be to log the incoming requests with `logger.verbose`.

* Stop ngrok


## Config

* `GAMBIT_API_KEY` - Required for all incoming POST requests

* `CAMPAIGNBOT_ID` - The [CampaignBot](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots) to use for default DS Campaign messaging.

* `GAMBIT_CMD_CLEAR_CACHE` - If set, its the Clear Cache command that a DS staff user may text to CampaignBot to clear their cached Signups and refresh from the DS API.

* `GAMBIT_CMD_MEMBER_SUPPORT` - Opts Member into AgentView OIP

* `GAMBIT_CMD_REPORTBACK` - Begins a new Reportback Submission

* `MOBILECOMMONS_OIP_AGENTVIEW` 

* `MOBILECOMMONS_OIP_CHATBOT` 

### Gambit Microservices
* `DS_MESSAGING_GROUPS_API_URI` - e.g. `https://messaging-groups-prod.herokuapp.com/api/v1`
* `DS_MESSAGING_GROUPS_API_KEY`

### DS API

* `DS_API_POST_SOURCE` - Sets Signup and Reportback `source` value


[Northstar](https://github.com/DoSomething/northstar-js)

* `DS_NORTHSTAR_API_BASEURI` - e.g. https://puppet-sloth.dosomething.org/v1
* `DS_NORTHSTAR_API_KEY`


[Phoenix](https://github.com/DoSomething/phoenix-js)

* `DS_PHOENIX_API_BASEURI` - e. g. https://slothie-boi.dosomething.org/api/v1
* `DS_PHOENIX_API_USERNAME`
* `DS_PHOENIX_API_PASSWORD`


### DonorsChoose Donations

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


### Third-party

#### Mobile Commons

* `MOBILECOMMONS_AUTH_EMAIL`
* `MOBILECOMMONS_AUTH_PASS`
* `MOBILECOMMONS_COMPANY_KEY`

#### New Relic

* `NEW_RELIC_APP_NAME`
* `NEW_RELIC_ENABLED`
* `NEW_RELIC_LICENSE_KEY`
* `NEW_RELIC_LOGGING_LEVEL`
