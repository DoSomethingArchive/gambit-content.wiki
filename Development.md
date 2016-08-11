# Development 

## Branching

Starting with our 1.0.0 release, we've been adhering to the [Gitflow](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch) convention of branching. 

Feature branches should branch from `develop`, and named according to issues, like `issue-491`. Open pull requests against `develop` when ready to merge in.

Release branches are created from `develop`, and named according to the next release, e.g. `release-1.0.3`. These branches are merged into `master` per http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch.

## Testing locally
* Install [ngrok](https://ngrok.com/) to expose your local server to the interwebs. Careful now.
* Update the relevant [staging mDatas with your ngrok URL](https://github.com/DoSomething/ServerConfig/wiki/4.1-Gambit-Staging#mdata), and text into the staging keyword accordingly.
* 🔥 Make sure to change the staging mData's back to the standard staging URL when you've finished testing 🔥 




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