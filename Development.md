# Development 

The Gambit chatbot loads content for chat response messages from the Gambit Jr. API:

* [CampaignBots](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots)
* [DonorsChooseBots](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots)

## Branching

We use [gitflow](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch). TLDR: 

* Create your feature branch from `develop`, named per issue, e.g. `issue-491`. 
* Pull requests are opened against `develop`
* Create release branches from `develop`, named per next release, e.g. `release-1.0.3`
* Merge release branch into `master` and tag with our release number 1.0.3
* Deploy 1.0.3 to `master`
* Merge `release-1.0.3` back into `develop`
* Delete the release branch
* Celebrate

For [hotfixes](http://nvie.com/posts/a-successful-git-branching-model/#hotfix-branches) - create a hotfix branch from `master`.

## Testing
Test your branch on our staging environment via the Gambit [Heroku pipeline](https://github.com/DoSomething/gambit/pull/637#event-807401558).

To re-test a CampaignBot signup and reportback for Campaign 789: 
* Delete your Signup for Campaign 789 via the Phoenix admin UI (node/789/unsignup)
* Delete your Reportback for Campaign 789 via the Phoenix admin UI by its Reportback ID (reportback/170978/delete)
* Now that both your Signup and Reportback have been deleted from Phoenix, text in the Clear Cache command to CampaignBot to clear your cached campaign activity and create a new Signup for Campaign 789.

### Local development
Post to your local Gambit API [per docs](https://github.com/DoSomething/gambit/tree/develop/documentation) with a client like Postman or Paw.

To localhost with incoming Mobile Commons requests (we rarely do this, but in case) :
* Run [ngrok](https://ngrok.com/) to create a public URL to your Gambit localhost.

* Update the relevant [staging mDatas with your ngrok URL](https://github.com/DoSomething/ServerConfig/wiki/4.1-Gambit-Staging#mdata), and text in the relevant keyword to DS to test your changes.

* The last and most important step: Change the staging mData's back to the staging URL when you've finished testing. A better way around this might be to log the incoming requests with `logger.verbose`.

* Stop ngrok


## Configuration

* `GAMBIT_API_KEY` - Required for all incoming POST requests

* `GAMBIT_CMD_CLEAR_CACHE` - If set, its the Clear Cache command that a DS staff user may text to CampaignBot to clear their cached Signups and refresh from the DS API.

### DS Services

* `DS_API_POST_SOURCE` - Sets Signup and Reportback `source` value

[Phoenix](https://github.com/DoSomething/phoenix-js)

* `DS_PHOENIX_API_BASEURI`
* `DS_NORTHSTAR_API_BASEURI` - e.g. https://puppet-sloth.dosomething.org/v1
* `DS_NORTHSTAR_API_KEY`

[Northstar](https://github.com/DoSomething/northstar-js)

* `DS_PHOENIX_API_BASEURI` - e. g. https://slothie-boi.dosomething.org/api/v1
* `DS_PHOENIX_API_USERNAME`
* `DS_PHOENIX_API_PASSWORD`

### Third-party

#### Mobile Commons

* `MOBILECOMMONS_AUTH_EMAIL`
* `MOBILECOMMONS_AUTH_PASS`
* `MOBILECOMMONS_COMPANY_KEY`

#### DonorsChoose

* `DONORSCHOOSE_API_KEY`
* `DONORSCHOOSE_API_PASSWORD`
* `DONORSCHOOSE_DEFAULT_EMAIL`
* `DONORSCHOOSE_DONATION_AMOUNT`
* `DONORSCHOOSE_MAX_DONATIONS_ALLOWED`
* `DONORSCHOOSE_MOCO_CAMPAIGN_ID`
* `DONORSCHOOSE_PROPOSALS_OLDERTHAN`
* `DONORSCHOOSEBOT_ID` - The numeric id of the [`DonorsChooseBot`](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots/31) to load response message copy from.

## General Debugging

1. Install node-inspector  
  `$ npm install -g node-inspector`
2. Start the server  
  `$ node-debug server.js`  
  (Optionally you can also run the server in test mode: `$ NODE_ENV=test node-debug server.js`)

## Debugging Mocha Tests

1. Install node-inspector  
  `$ npm install -g node-inspector`
2. Start mocha test with `--debug-brk` flag. Command taken from Makefile.  
  `$ NODE_ENV=test ./node_modules/.bin/mocha --reporter spec test/_init.test.js --debug-brk`
3. Start node-inspector in a separate shell  
  `$ node-inspector`
4. Direct web browser to: `http://localhost:8080/debug?port=5858`

## Notes
Phoenix API requests work because `request` used to escape json body values automatically in v2.34.x. They removed this later: https://github.com/request/request/pull/1396
Context:
https://dosomething.slack.com/archives/phoenix/p1470327207001120
https://dosomething.slack.com/archives/phoenix/p1470328982001125