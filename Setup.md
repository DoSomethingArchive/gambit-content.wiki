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
# Mobile Commons
MOBILECOMMONS_COMPANY_KEY=< ... >
MOBILECOMMONS_AUTH_EMAIL=< ... >
MOBILECOMMONS_AUTH_PASS=< ... >

# DS Content API
DS_CONTENT_API_PASSWORD=< ... >
DS_CONTENT_API_PASSWORD_KEY=< ... >
DS_CONTENT_API_USER_REGISTRATION_SOURCE=sms
DS_CONTENT_API_USERNAME=< ... >

# Mongo
DB_URI=mongodb://localhost:27017

# StatHat
STATHAT_EZ_KEY=< ... >
```

Add these into a `.env` file for local development, and run the app using `heroku local`.
- An alternative to using heroku and a `.env` is to add them your `~/.bash_profile` file, adding an `export`: e.g. `export STATHAT_EZ_KEY=< ... >`.