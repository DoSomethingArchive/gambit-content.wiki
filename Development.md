## Contributing 

Per release [4.9.2](https://github.com/DoSomething/gambit/releases/tag/4.9.2), we follow wunder.io's Git workflow:  **[Wunderflow](http://wunderflow.wunder.io/)**. Going forward, contributions to this repo must adhere to the steps in the linked guide.

Adding a new config variable? Update the [env.example](https://github.com/DoSomething/gambit/blob/develop/.env.example).

## Debugging

The `LOGGING_LEVEL` config variable defaults to `info`. Setting it to `debug` will output more debug information in the console.


## Running locally

* `sudo mongod`
* `heroku local`

Post to your local Gambit API [per docs](https://github.com/DoSomething/gambit/tree/develop/documentation) with a client like Postman or Paw.

## Testing on staging

To test your branch on staging, manually deploy it to the Staging Heroku instance. 
<img width="600" src="https://cloud.githubusercontent.com/assets/1236811/24105965/d64bb6b6-0d43-11e7-9bac-6073d8d7b6b4.png">

If you've opened a pull request for the branch, the deployment will appear:
<img width="600" src="https://cloud.githubusercontent.com/assets/1236811/24105928/b76e8804-0d43-11e7-87f3-aeafa327ba9a.png">
