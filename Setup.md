###Getting started
Start a mongo server:
```
# Requires /data/db/ directory to be created
$ mongod

# Or to set your own location for the database
$ mongod --dbpath <location>
ex: $ mongod --dbpath ~/data/db
```

Start the node server. From the ds-mdata-responder root directory:
```
# Get required packages
$ npm install

# Start the node server
$ node server.js
```

By default, the server will listen on port 4711.

###Connecting to a configuration database
We first need to ensure that our app has access to a configuration database so that `smsConfigsLoader` can properly bring the config documents into memory when the app first starts up. 

Check out the wiki's [configuration page](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration)--there are instructions under the *Pulling down config documents* header. 

## Environment variables

```
# Credentials needed for Mobile Commons ops that require authorization
export MOBILECOMMONS_COMPANY_KEY=<company key>
export MOBILECOMMONS_AUTH_EMAIL=<email account>
export MOBILECOMMONS_AUTH_PASS=<account password>

# For StatHat report
export STATHAT_EZ_KEY=<StatHat EZ key>
```

Add these into a `.env` file for local development, and run the app using `heroku local`.
- An alternative to using heroku and a `.env` is to add them your `~/.bash_profile` file.

On the production server, they reside in `/etc/profile.d/ds-mdata-responder.sh` in order to be set in the environment in case of server restart and such.

###Loading environmental variables
To load environment variable changes without restarting the production box:
```
$ source `~/.bash_profile`
```