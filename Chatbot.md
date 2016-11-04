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

To override a chatbot message for a specific Campaign, find its `campaigns` document in the Gambit DB and set the `msg` (e.g. `msg_invalid_quantity`, `msg_menu_signedup`) property to override.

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
    "msg_rb_confirmation" : "Score! Thanks for telling people what's up with history.",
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



## Closed Campaigns
If a closed Campaign message is returned, the Campaign's Mobile Commons keyword is still active on the CampaignBot mData.  Ways to fix:

* Remove the keyword from the mData, so it's no longer a Signup keyword.

* Remove the keyword from the closed Campaign document in the Gambit DB `campaigns` collection, and instead define the keyword on an active Campaign currently listed in our `CAMPAIGNBOT_CAMPAIGNS`.



## Networking

The Gambit `/chatbot` (Gambot?) API endpoint receives incoming requests from our [Mobile Commons Chatbot mData](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata). The `config/chatbot-router` determines how to reply, and responds to the sender via SMS by POSTing to the Mobile Commons [`/profile_update` API endpoint](https://mobilecommons.zendesk.com/hc/en-us/articles/202052534-REST-API#ProfileUpdate) (which triggers SMS/MMS delivery).

### DS API
For any incoming `chatbot` request, Gambit will create a DS account for the sender if an account doesn't exist for the sender's mobile number.
 
Gambot checks to see if the sender has a Northstar ID saved on their Mobile Commons Profile (sent as `request.body.profile_northstar_id`). If not, Gambot syncs or registers the sender's DS User account via Northstar API. Gambot also updates their `northstar_id` Mobile Commons Profile field when posting back to Mobile Commons API `/profile_update` to deliver the SMS response.

Gambot posts Campaign Signups and Reportbacks to Phoenix API (via [Phoenix JS](https://github.com/dosomething/phoenix-js) for now.  Adding support to [Northstar JS](https://github.com/dosomething/phoenix-js) is blocked by Northstar [issue#429](https://github.com/DoSomething/northstar/issues/429). 


### Quicksilver

Quicksilver posts every new Signup `id` and `source` to the `chatbot` endpoint, to trigger delivery of a Signup confirmation SMS message. If the Signup source is not equal to the Gambit `DS_API_POST_SOURCE`, the chatbot looks up the given Signup ID and then its corresponding Signup User [from Northstar]((https://github.com/DoSomething/gambit/wiki/Chatbot#mdata)) to deliver the confirmation (if the Signup Campaign is defined in `CAMPAIGNBOT_CAMPAIGNS`).

See [gambit pull#675](https://github.com/DoSomething/gambit/pull/675).
