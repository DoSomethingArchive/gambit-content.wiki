The list of active Gambot campaigns is defined in the Gambit `CAMPAIGNBOT_CAMPAIGNS` config var, expecting a comma separated string of campaign ID's.
````
CAMPAIGNBOT_CAMPAIGNS=362,2900,2070
````

## Adding Campaigns

To add a new DS Campaign:

1. Add its Campaign id (711) by changing the Gambit app's Heroku Settings >  `CAMPAIGNBOT_CAMPAIGNS` config var (click the "Reveal Config Vars" to edit):
    > ````
    > CAMPAIGNBOT_CAMPAIGNS=362,2900,2070,711
    > ````

2. Changing this variable restarts the Gambit app, which upserts a `campaigns` DB document for Campaign `_id = 711`. Find and open it using a tool like Robomongo (or in the Compose web admin)

3. Add the Campaign Signup keyword(s) to the document `keywords` property.  The `keywords` are stored as array, even if we only use 1 Signup keyword for the Campaign. Then restart to load the new `app.locals.keywords` for the Campaign. Examples:
    > ````
    > "keywords": ["zombie"],
    > ````
    > ````
    > "keywords": ["alligator", "crocs", "dundee", "dingo"],
    > ````


4. In Mobile Commons, add each new Campaign keyword on the CampaignBot [mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata).

5. Tell Sergii the campaign IDs of each new campaign so that he can reset the messaging groups in Quicksilver. 

## Broadcast Campaign
The [CampaignBot Signup Broadcast mData](https://github.com/DoSomething/gambit/wiki/Mobile-Commons#signup-broadcast) will prompt members who receive a Signup Broadcast for whatever Campaign the `CAMPAIGNBOT_BROADCAST_CAMPAIGN` Heroku config variable is set to.

````
CAMPAIGNBOT_BROADCAST_CAMPAIGN=2900
````
**REQUIRED**
* The Broadcast Campaign must also be included in `CAMPAIGNBOT_CAMPAIGNS`
* The Broadcast Campaign needs to be active in Phoenix, otherwise users who reply Yes will receive the CampaignBot `msg_campaign_closed` message.

### No responses
If a member texts back a No response to the Signup Broadcast, the CampaignBot will deliver its `msg_signup_broadcast_declined` message and placed into Agent View.

## Overriding responses 
The [default Chatbot responses](http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots/41) are maintained via [Gambit Jr](https://github.com/DoSomething/gambit-jr). :hatching_chick:

To override a chatbot message for a specific Campaign, find its `campaigns` document in the Gambit DB and set the `msg` (e.g. `msg_invalid_quantity`, `msg_menu_signedup`) property to override. You can find each variable to override in Gambit Jr. If you wish to override the reportback confirmation message, paste the variable "msg_menu_completed" to the campaign document in Robomongo.

Example to override the `msg_ask_quantity` (How many nouns did you verb?) message for Campaign 2900:
````
{
    "_id" : 2900,
    "rb_verb" : "collected",
    "rb_noun" : "historical figures",
    "title" : "Get Excellent",
    "tagline" : "Stash our time travelling phone booth literally with the historical figures.",
    "status" : "active",
    "keywords" : [ 
        "BILLANDTEDSEXCELLENTADVENTURE"
    ],
    "__v" : 0,
    "msg_menu_completed" : "Score! Thanks for telling people what's up with history.",
    "msg_ask_quantity": "G'day mate! How many {{rb_noun}} would you say you have {{rb_verb}}, old chap?"
}
````

The Gambit app will need to be restarted for the copy to update (clearing the Campaign's cached data).

### Available variables

* `{{br}}` - Line break

#### Campaign 

* `{{title}}` 
* `{{tagline}}` - aka Call to action
* `{{fact_problem}}` - aka Problem Fact / Problem Statement
* `{{rb_noun}}` 
* `{{rb_verb}}`
* `{{rb_confirmation_msg}}` - Reportback confirmation message 

#### Reportback 

* `{{quantity}}` - Last Reportback quantity the current User has submitted

#### Commands 

* `{{cmd_reportback}}` - Begins a new Reportback submission
* `{{cmd_member_support}}` - Opts current User out of CampaignBot and into Agent View

These command values are defined as [Heroku config variables](https://cloud.githubusercontent.com/assets/1236811/19730271/7db27178-9b4e-11e6-97d6-b16659b13532.png).

## Removing Campaigns
To remove a Campaign from CampaignBot:

* Remove the keyword from the mData, so it's no longer a Signup keyword.
* Remove the Campaign ID from the `CAMPAIGNBOT_CAMPAIGNS`.
    * Note: It's not necessary to remove the corresponding document in the `campaigns` collection. Leaving it in tact can serve as a reference of what the Signup keyword(s) for the Campaign was set to.

## Closed Campaigns
If a closed Campaign message is returned, the Campaign status in Phoenix is set to closed. If the Campaign status is active in Phoenix but closed in Gambit, restart the app -- Gambit only updates its cache upon app start.

