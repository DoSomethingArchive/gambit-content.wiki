###What are the configuration documents? 
Our responder first determines what text message should be sent to a user at what time, and then sends a request to the MobileCommons API in order to opt that user into the appropriate message opt-in-path. 

Because the experiences we want to provide our users isn't supported entirely by MobileCommons (their campaigns can't calculate game logic, for instance), we have configuration documents which bridge that gap. Our responder thus needs to know the IDs of the text messages it will be telling MobileCommons to send users. These are known as opt-in-path IDs, or simply OIPs. 

There are a number of different types of configuration documents that the responder uses. The different kinds of configuration documents all have different schemas. Over the course of development of the responder, we've transitioned the config docs from JSON documents hosted **within** the repo to Mongo documents stored within a configuration database.

###How can we update the config docs?
To update config files from the local config to those on production, our current process is to:

1. Log into [Compose.io](compose.io). 
2. Navigate into the `/config` db, and then into the appropriate collection. 
3. Add the appropriate config document. 
4. Test. 

Currently, there's not a one-step process or script to update production config files with those hosted locally. We did this, because there currently is no specific or obvious use case for bulk uploading config documents from local to production. 

###When might we want to pull the config docs down from production to our local? 

###How can we pull the config docs down from production to our local? 
We can do this by running the `pull_config.sh` shell script. 

###What if something catastrophic happens? What if I drop the production config database? 
Luckily, [Compose.io backs up all our databases once every 24 hours.](https://docs.compose.io/backups/overview.html)
