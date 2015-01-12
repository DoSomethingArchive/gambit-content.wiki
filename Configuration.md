##Overview
Our responder first determines what text message should be sent to a user at what time, and then sends a request to the MobileCommons API in order to opt that user into the appropriate message opt-in-path. 

Because the experiences we want to provide our users isn't supported entirely by MobileCommons (their campaigns can't calculate game logic, for instance), we have configuration documents which bridge that gap. Our responder thus needs to know the IDs of the text messages it will be telling MobileCommons to send users. These are known as opt-in-path IDs, or simply OIPs. 

There are a number of different types of configuration documents that the responder uses. The different kinds of configuration documents all have different schemas. Over the course of development of the responder, we've transitioned the config docs from JSON documents hosted **within** the repo to Mongo documents stored within a configuration database. 

##Updating configuration files
