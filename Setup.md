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
We first need to ensure that our app has access to a configuration database so that `smsConfigsLoader` can properly bring the config documents into memory when the app first starts up. Note that our app can either connect to the local config database at `mongodb://localhost/config`, or the remote production database specified at (database connection strings specified at `app/config/index.js`)

In order for our local app to function, we either need to 1) set up an environmental variable for the database string of `CONFIG_DB_URI`, and set it to the a production database **or** 2) pull down the contents of the production config database to populate our local database.

We recommend to the second option: to pull down the contents of the production config database to populate our local. (This will minimize the chance of accidentally pushing to the config database while developing.) To do this, copy the contents of pull_config.conf, paste it in a newly created file `.pull_config.conf`, populate the environmental variables listed in the file, and then run `pull_config.conf`. 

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