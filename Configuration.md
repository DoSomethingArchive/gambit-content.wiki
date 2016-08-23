###Background 

Before configuring a campaign, make sure to understand how the flow works. When first starting to work with the responder, it's helpful to walk through the text of a campaign on Mobile Commons. As you read through the messages and see MData calls at the end of flows, click on that MData. Check out the URL, and then match that URL up with the endpoint on the responder it hits. This process will give you a good idea of how both the responder and SMS campaigns work. 

###MDatas 

[MDatas](https://mobilecommons.zendesk.com/hc/en-us/articles/202052304-mData) are API endpoints to MobileCommons that are customizable. They [send to that API endpoint](https://mobilecommons.zendesk.com/hc/en-us/articles/202052494-mData-web-services):
* the phone number of the user who accesses the MData (by hitting a certain point in a text message flow, or by texting a keyword)
* custom properties attached to that user's name
* what the user texts in. 


### Config documents
Our responder first determines what text message should be sent to a user at what time, and then sends a request to the MobileCommons API in order to opt that user into the appropriate message opt-in-path. 

Because the experiences we want to provide our users isn't supported entirely by MobileCommons (their campaigns can't calculate conversation logic, for instance), we have configuration documents which bridge that gap. Our responder thus needs to know the IDs of the text messages it will be telling MobileCommons to send users. These are known as opt-in-path IDs, or simply OIPs. 

There are a number of different types of `config` documents that the responder uses; each has a different schema:

####START_CAMPAIGN_TRANSITIONS
Model for the start campaign transitions configuration document. Each 
object corresponds to one campaign's transition flow which 
* a) opts the user out of the campaign's introductory conversation, and 
* b) opts the user into the main conversation of the campaign. 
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
campaign's yes-no-path configuration. 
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

####REPORTBACKS
Configuration defining a reportback flow.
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
####DONORSCHOOSE
Model for the DonorsChoose SMS configuration document. Each 
object corresponds to one DonorsChoose donation flow.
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

## Deprecated

## Tips
Refs https://github.com/DoSomething/gambit/pull/590

`campaign_start` - Model for the campaign-start SMS configuration document, where the user is first asked for what stage of the campaign she wants to learn more about, and then opted into a conversation explaining that stage. Each object corresponds to one campaign's campaign-start configuration. 

`tips` - Model for the tips configuration document. Each object corresponds to one section of 
the campaign tips flow, for instance: "Birthday Mail 2014 - KNOW". 


## Competitive Stories

Refs https://github.com/DoSomething/gambit/pull/592

`competitive_stories` -- Each object configures one SMS game. 