###What are the configuration documents? 
Our responder first determines what text message should be sent to a user at what time, and then sends a request to the MobileCommons API in order to opt that user into the appropriate message opt-in-path. 

Because the experiences we want to provide our users isn't supported entirely by MobileCommons (their campaigns can't calculate game logic, for instance), we have configuration documents which bridge that gap. Our responder thus needs to know the IDs of the text messages it will be telling MobileCommons to send users. These are known as opt-in-path IDs, or simply OIPs. 

There are a number of different types of configuration documents that the responder uses. The different kinds of configuration documents all have different schemas. Over the course of development of the responder, we've transitioned the config docs from JSON documents hosted **within** the repo to Mongo documents stored within a configuration database.

###Pulling down config documents
We want to pull down production configuration documents to our local in two situations:
1. When we first initialize our repo, 
2. When we've changed the production config, and want to update our local. 

How to do this?  
Copy the contents of pull_config.conf, paste it in a newly created file `.pull_config.conf`, populate the environmental variables listed in the file, and then run `pull_config.conf`. 

(Note that if we set up an environmental variable for the database string of `CONFIG_DB_URI` on our local, our local app could potentially use the production config database. This isn't recommended, we want to minimize the chances of accidentally pushing to the config database during development.)

###How can we update the config docs?
To update config files from the local config to those on production, our current process is to:

1. Log into [Compose.io](compose.io). 
2. Navigate into the `/config` db, and then into the appropriate collection. 
3. Add the appropriate config document. 
4. Test. 

Currently, there's not a one-step process or script to update production config files with those hosted locally. We did this, because there currently is no specific or obvious use case for bulk uploading config documents from local to production. 

###What if something catastrophic happens? What if I drop the production config database? 
Luckily, [Compose.io backs up all our databases once every 24 hours.](https://docs.compose.io/backups/overview.html)

###Configuration document models
####TIPS
Model for the tips configuration document. Each object corresponds to one section of 
the campaign tips flow, for instance: "Birthday Mail 2014 - KNOW". 
```
{

  // Reassigning the _id value to the unique id of the mData which controls the tips flow. Automatically indexed. 
  _id : Number,

  // Contextual information about the campaign. For instance: "Fifth Harmony #ImABoss 2014 - DO". 
  __comments: String,

  // Name of this stage in the tips flow. Also corresponds to the name of the mData. 
  name : String,

  // Array of optin path IDs corresponding to the messages sent to the user by the tips mData.
  optins : [Number],

}
```