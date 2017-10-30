## Contributing 

Starting in release[4.9.2](https://github.com/DoSomething/gambit/releases/tag/4.9.2) we follow wunder.io's Git workflow:  **[Wunderflow](http://wunderflow.wunder.io/)**. Going forward, contributions to this repo must adhere to the steps in the linked guide.


Adding a new config variable? Update the [env.example](https://github.com/DoSomething/gambit/blob/develop/.env.example).

## Consolebot

Start Gambit locally and open another terminal window. Run the Gambit root directory, run `node shell`.

The text you enter will post to your local `chatbot` endpoint.

Usage:
* `keyword:[input]` -- Posts input as a keyword, e.g. `keyword:mirrorbot`
* `photo` -- Sends config photo

## Debugging

Our `LOGGING_LEVEL` config variable defaults to `info`. Setting it to `debug` will output more debug information in the console.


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
