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

###Mobile Commons API environmental variables
In order to execute certain operations against the Mobile Commons API, some
values need to be set in your development environment.
```
# Credentials needed for Mobile Commons ops that require authorization
export MOBILECOMMONS_COMPANY_KEY=<company key>
export MOBILECOMMONS_AUTH_EMAIL=<email account>
export MOBILECOMMONS_AUTH_PASS=<account password>

```

###StatHat tracking environmental variables
Similarly for StatHat tracking you'll need to set the StatHat EZ key which can be retrieved from your StatHat account.
```
# For StatHat report
export STATHAT_EZ_KEY=<StatHat EZ key>
```
These additions can be added to your `~/.bash_profile` file for local dev.

On the production server, they reside in `/etc/profile.d/ds-mdata-responder.sh` in order to be set in the environment in case of server restart and such.

###Loading environmental variables
To load environment variable changes without restarting the production box:
```
$ source `~/.bash_profile`
```