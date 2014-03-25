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
$ node ds-mdata-responder.js
```

By default, the server will listen on port 4711.

In order to execute certain operations against the Mobile Commons API, some
values need to be set in the environment.
```
# Credentials needed for Mobile Commons ops that require authorization
export MOBILECOMMONS_COMPANY_KEY=<company key>
export MOBILECOMMONS_AUTH_EMAIL=<email account>
export MOBILECOMMONS_AUTH_PASS=<account password>

# Specifically used by the Pregnancy Text
export MOBILECOMMONS_PREGTEXT_COMPANY_KEY=<Pregnancy Text(PT) company key>
export MOBILECOMMONS_PREGTEXT_AUTH_EMAIL=<PT email account>
export MOBILECOMMONS_PREGTEXT_AUTH_PASS=<PT account password>

# For loader.io testing
export LOADERIO_VERIFY_KEY=<loader-io key>
```
These additions can be added to your `~/.bash_profile` file for local dev.

On the production server, they reside in `/etc/profile.d/ds-mdata-responder.sh` in order to be set in the environment in case of server restart and such.