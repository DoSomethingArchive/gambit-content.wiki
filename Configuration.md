###Background 

Before configuring a game, make sure to understand how the game works. When first starting to work with the responder, it's helpful to walk through the text of a mobile game on Mobile Commons. As you read through the messages and see MData calls at the end of flows, click on that MData. Check out the URL, and then match that URL up with the endpoint on the responder it hits. This process will give you a good idea of how both the responder and SMS games work. 

###MDatas (or is MData the plural form, and MDatum the singular?)
Why is our app called the "ds-mdata-responder"? Well, young one, it responds to MDatas!

[MDatas](https://mobilecommons.zendesk.com/hc/en-us/articles/202052304-mData) are API endpoints to MobileCommons that are customizable. They send to that API endpoint a) the phone number of the user who accesses the MData (by hitting a certain point in a text message flow, or by texting a keyword), b) custom properties attached to that user's name, and c) what the user texts in. 

DoSomething SMS games require six MDatas to run:
  * solo play - https://secure.mcommons.com/mdatas/12179 (requires updated game ID)
    * hits the `/sms-multiplayer-game/solo` endpoint on the responder. 
    * Makes a request to this app to begin a solo game for a single player. 
  * alpha start - https://secure.mcommons.com/mdatas/11986
    * hits the `/sms-multiplayer-game/alpha-start` endpoint on the responder.
    * Alpha hits this MData to begin the game before all betas have joined. 
  * game action - https://secure.mcommons.com/mdatas/11984
    * hits the `/sms-multiplayer-game/user-action` endpoint on the responder.
    * All players hit this MData when they're actually playing the game. This endpoint receives user input (`A` or `B`), and begins the process of computing game logic.
  * create from mobile - https://secure.mcommons.com/mdatas/12181 (requires updated game ID)
    * hits the `/sms-multiplayer-game/mobile-create` endpoint on the responder. 
    * Player hits this MData when creating a game from mobile. Except for the request sending the alpha name, all subsequent requests during the mobile game creation process (what the phone numbers of the other users are, what their first names are) also go to this end point. 
  * beta join - https://secure.mcommons.com/mdatas/10839
    * hits the `/sms-multiplayer-game/beta-join` endpoint on the responder. 
    * joins a beta player to the game. 
  * create from mobile ask alpha name - https://secure.mcommons.com/mdatas/12209 (requires updated game ID)
    * hits the `/sms-multiplayer-game/mobile-create` endpoint on the responder. 
    * the endpoint that's hit when the alpha texts back her name during the mobile game creation process. 

**You only need to clone and create new MDatas for three of these categories--solo play, create from mobile, and create from mobile ask alpha name.** Why? Note that those three types of MDatas all send the ID of the game as a URL param in the POST request. This game ID--set by you when creating the game document via Intertwine (see below)--is the game's unique identifier. The other three categories of MDatas do not send game-specific data, and so can be reused from game to game. 
### Game configuration
1. Clone the [sms game template](https://secure.mcommons.com/campaigns/129065), and rename it to correspond to your new campaign name. Add new content. 

2. Clone the three required MDatas (mentioned above), and ensure that the other MDatas are set up properly. 

3. To build the configuration document, we can use the [Intertwine](http://tech.dosomething.org/intertwine/) tool. Check out that [repo's wiki](https://github.com/DoSomething/intertwine/wiki) to find instructions on how to use Intertwine. 

4. Lastly, we need make sure that the ["Web Beta Join Ask" opt in path](https://secure.mcommons.com/campaigns/135439/opt_in_paths/181495) is white-listed. That is, since this is the message sent to the user in order to invite her to a created game, we'll request Mobile Commons to make sure that this message isn't blocked as spam. Email support [AT] mobilecommons [DOT] com with the URL of that path requesting that the OIP be white-listed.

###Configuration on the Drupal side
There are three configuration steps on the Drupal side: 

1. First, we need to add a new campaign that's an SMS game, and complete all the required fields. After logging into the Drupal app, click: `content --> add content --> campaign`. 

2. Next, we need to configure which game ID the webform on the campaign page posts to. Click `configuration --> dosomething config --> third party opt-ins`. [https://www.dosomething.org/admin/config/dosomething/opt_in](https://www.dosomething.org/admin/config/dosomething/opt_in).

3. Finally, *if we need to change the URL our Drupal app posts to when first creating a game creation flow,* we go to `configuration --> dosomething config --> dosomething signup`. *NOTE:* we don't need to change this URL between games, since we change the game ID in the post request in the step above. We only need to change this if something about the hostname changes, for instance if we migrate the responder app from one hosting provider to another and the URL changes. (say, `ds-mdata-responder.nodejitsu.com` to `ds-mdata-responder.herokuapp.com`.) 

###What are the configuration documents? 
Our responder first determines what text message should be sent to a user at what time, and then sends a request to the MobileCommons API in order to opt that user into the appropriate message opt-in-path. 

Because the experiences we want to provide our users isn't supported entirely by MobileCommons (their campaigns can't calculate game logic, for instance), we have configuration documents which bridge that gap. Our responder thus needs to know the IDs of the text messages it will be telling MobileCommons to send users. These are known as opt-in-path IDs, or simply OIPs. 

There are a number of different types of configuration documents that the responder uses. The different kinds of configuration documents all have different schemas. Over the course of development of the responder, we've transitioned the config docs from JSON documents hosted **within** the repo to Mongo documents stored within a configuration database.

###Pulling down config documents, updating both our app-hosted config files and local config db
We want to pull down production configuration documents to our local in two situations:
1. When we first initialize our repo, 
2. When we've changed the production config, and want to update our local. 

How to do this?  
Copy the contents of pull_config.conf, paste it in a newly created file `.pull_config.conf`, populate the environmental variables listed in the file, and then run `sh pull_config.conf`. Note that if the specific config document already exists on our local, it will **not** be overwritten--drop this document first, then run ` sh pull_config.conf`. 

(Note that if we set up an environmental variable for the database string of `CONFIG_DB_URI` on our local, our local app could potentially use the production config database. This isn't recommended, we want to minimize the chances of accidentally pushing to the config database during development.)

###How can we update the config docs?
To update config files from the local config to those on production, our current process is to:

1. Log into [Compose.io](compose.io). 
2. Navigate into the `/config` db, and then into the appropriate collection. 
3. Add the appropriate config document. 
4. Test. 

Feel free to refer to the *Configuration Document Models* section below to get more context on what should be within the configuration docs added to Compose.io. 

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
####DONORSCHOOSE
Model for the DonorsChoose SMS configuration document. Each 
object corresponds to one DonorsChoose donation endgame flow.
```
{

  // Reassigning the _id value. 
  _id : Number,

  // Contextual information about the donorschoose donation flow. 
  __comments: String,

  // OIP which begins the donation. 
  start_donation_flow: Number,

  // Error notification OIP. 
  invalid_state_oip: Number,

  // Error notification OIP. 
  invalid_zip_oip: Number,

  // OIP sent after DonorsChoose project found. 
  found_project_ask_name: Number,

  // OIP sent asking for email address to complete transaction. 
  received_name_ask_email: Number,

  // OIP sent after donation is complete. 
  donate_complete: Number,

  // Error notification OIP. 
  error_direct_user_to_restart: Number

}
```
####CAMPAIGN_START
Model for the campaign-start SMS configuration document, where the user is 
first asked for what stage of the campaign she wants to learn more about,
and then opted into a conversation explaining that stage. Each 
object corresponds to one campaign's campaign-start configuration. 
```
{

  // Reassigning the _id value to the unique id of the OIP which asks the user a multiple-choice question. Automatically indexed. 
  _id: Number,

  // Contextual information about the campaign this is configuring. 
  __comments: String,

  // OIP which corresponds to the KNOW conversation of this campaign. 
  know: Number,

  // OIP which corresponds to the PLAN conversation of this campaign.
  plan: Number,

  // OIP which corresponds to the DO conversation of this campaign. 
  do: Number,

  // OIP which corresponds to the PROVE reportback conversation of this campaign.
  prove: Number

}
```
####START_CAMPAIGN_TRANSITIONS
Model for the start campaign transitions configuration document. Each 
object corresponds to one campaign's transition flow which a) opts the 
user out of the campaign's introductory conversation, and b) opts the 
user into the main conversation of the campaign. 
```
{

  // Reassigning the _id value to the unique id of the mData which controls this campaign transitions flow. 
  _id : Number,

  // Which campaign this config doc corresponds to. 
  __comments: String,

  // OIP of the main campaign conversation we're opting the user into. 
  optin: Number,

  // Campaign ID (note, not the OIP) of the intro campaign conversation we're opting the user out of. 
  optout: Number

}
```
####YES_NO_PATHS
Model for the yes-no-paths SMS configuration document. This configures any 
juncture in a campaign flow where the user is asked to respond yes or no, with 
either answer bringing about a separate conversation flow with a unique OIP. The most 
common use case of this yes-no-path is when the user is asked if their phone can send photos 
(has MMS abilities), and she texts back "yes" or "no." Each object corresponds to one 
`campaign's yes-no-path configuration. 
```
{

  // Reassigning the _id value to the incoming OIP--that OIP which asks the user the yes/no question.
  _id: Number,

  // Contextual information about yes/no question this is configuring for which campaign. 
  __comments: String,

  // OIP of the conversation the user's opted into if she texts back "yes".
  yes: Number,

  // OIP of the conversation the user's opted into if she texts back "no".
  no: Number,

}
```
####COMPETITIVE_STORIES
Model for the competitive_stories configuration document. Each object configures one SMS game. 
```
{

  // Reassigning the _id value to our own self-determined competitive story config id. 
  _id : Number,

  // Contextual information about the game. 
  __comments: String,

  // Message sent to the alpha after invites are sent to the beta.
  alpha_wait_oip: Number,

  // After a beta joins, this message is sent to the alpha asking if she wants to start the game. 
  alpha_start_ask_oip: Number,

  // Message sent to beta asking if she'd like to join the game. 
  beta_join_ask_oip: Number,

  // Message sent to beta after she's joined, telling her to wait until the game has begun. 
  beta_wait_oip: Number,

  // Message sent to the beta after she attempts to join a game in progress. Tells her that a solo game will automatically be created for her. 
  game_in_progress_oip: Number, 

  // Message sent to a user in game 1 after another user in game 1 has joined game 2. Tells original user that a solo game will automatically be created for her.  
  game_ended_from_exit_oip: Number,

  // The first message of actual gameplay. (Level 1)
  story_start_oip: Number,

  // A message informing the user about the solo play option. 
  ask_solo_play : Number,

  // Collection of messages corresponding to the create-from-mobile user flow.
  mobile_create: {

    // Message sent to alpha, asking her to provide the phone number of the second beta she wants to invite to the game. (First number was already texted back to the message triggered by the create-from-mobile keyword.)
    ask_beta_1_oip: Number,

    // Asks alpha to provide phone number of third beta. 
    ask_beta_2_oip: Number, 

    // Error message informing alpha she provided an invalid mobile number. 
    invalid_mobile_oip: Number,

    // Error message informing that the alpha has not provided enough numbers (>=1) for the game to begin. 
    not_enough_players_oip: Number,

  },

  // A large object containing configuration for individual levels of gameplay, end-level logic, and end-game logic. 
  story: {}

}
```

####REPORTBACKS
Configuration defining a report back flow.
```
{
  // Mobile Commons ID of the campaign just completed
  campaign_completed_id: Number,

  // Drupal node ID
  campaign_nid: Number,

  // Mobile Commons campaign ID to opt user out of
  campaign_optout_id: Number,

  // Resource name used as endpoint in URL
  endpoint: String,

  // Mobile Commons opt-in path ID for successfully completed report back
  message_complete: Number,

  // Mobile Commons opt-in path ID for when the MMS response doesn't contain a photo
  message_not_a_photo: Number,

  // Mobile Commons opt-in path ID to ask for quantity
  message_quantity: Number,

  // Mobile Commons opt-in path ID to ask why
  message_why: Number
}
```