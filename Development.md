# Development 

Gambit loads content for chatbot response messages from the Gambit Jr. API and caches it in our `config` collection.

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

Run `npm test` locally to lint your changes with our [DoSomething ESLint config](https://github.com/DoSomething/eslint-config).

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
