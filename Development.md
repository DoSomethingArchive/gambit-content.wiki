## Contributing 

Adding a new config variable? Update the [env.example](https://github.com/DoSomething/gambit/blob/develop/.env.example).

## Consolebot

Start Gambit locally and open another terminal window. Run the Gambit root directory, run `node shell`.

The text you enter will post to your local `chatbot` endpoint.

Usage:
* `keyword:[input]` -- Posts input as a keyword, e.g. `keyword:mirrorbot`
* `photo` -- Sends config photo

## Debugging

Our `LOGGING_LEVEL` config variable defaults to `info`. Setting it to `debug` will output more debug information in the console.

## Branching

We use [gitflow](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch) to maintain a `develop` branch and a `master` branch. 

**All deployments are done from `master`** -- making it easy to see current code on production.

Follow the steps for creating and finishing a release branch. http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch

TLDR: 
* Create your feature branch from `develop`, named per issue, e.g. `issue-491`. 
* Pull requests are opened against `develop`
* Create release branches from `develop`, named per next release, e.g. `release-1.0.3`
    * Before creating your release branch, make your local `develop` and `master` branches are up to date to avoid conflicts.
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

## Testing on staging

To test your branch on staging, manually deploy it to the Staging Heroku instance. 
<img width="600" src="https://cloud.githubusercontent.com/assets/1236811/24105965/d64bb6b6-0d43-11e7-9bac-6073d8d7b6b4.png">

If you've opened a pull request for the branch, the deployment will appear:
<img width="600" src="https://cloud.githubusercontent.com/assets/1236811/24105928/b76e8804-0d43-11e7-87f3-aeafa327ba9a.png">
