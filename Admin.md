The DS Campaigns running on Gambit are defined by the published keywords in [Contentful](https://www.contentful.com/). We use Contentful to manage: 
* **Campaigns**: The message content that Gambit sends to support DS Campaign signup and completion
* **Keywords**: Associates a Mobile Commons keyword with its corresponding DS Campaign
* **Broadcasts**: Associates a Mobile Comons Signup broadcast with its corresponding DS Campaign

### Add Campaign

* Contentful: find or create a Campaign entry for the DS Campaign ID. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23179899/6044973c-f824-11e6-8ec0-6c69000ffcd5.png)

   * Add any overrides specific to the Campaign from its entry, e.g. overriding its Scheduled Message Relative to Signup Date. See Campaign Defaults section below for more info.

* Contentful: find or create the Keyword entry that members will text to signup for the Campaign. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23181220/02437018-f829-11e6-91b1-9b8380f462c2.png)
    * Add the keyword in all lowercase.
    * The Environment field should be set to `production`, unless you're looking to create a test Thor keyword.

* Mobile Commons: Add the keyword to the Chatbot Production mData (or Thor, if adding test keywords).

* Alert the Messaging team via Slack that the Quicksilver Gambit Campaigns cache must be flushed ([this is a manual process](https://github.com/DoSomething/gambit/wiki/Quicksilver#how-to-flush-quicksilver-cache))

### Remove Campaign

* Mobile Commons: Remove each keyword for the Campaign from the Chatbot mData

* Contentful: Unpublish each keyword's Keyword entry in Contentful. 

* Alert the Messaging team via Slack that the Quicksilver Gambit Campaigns cache must be flushed ([this is a manual process](https://github.com/DoSomething/gambit/wiki/Quicksilver#how-to-flush-quicksilver-cache))

### Add Broadcast
A Signup Broadcast supports signing up a Member for a given Campaign based on whether they respond with a Yes or No message. 

* Mobile Commons: Create the Broadcast in the Chatbot Mobile Commons Campaign

* Contentful: Create and publish a new Broadcast entry, setting the Broadcast ID as its Mobile Commons Broadcast. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23180327/f04b57ca-f825-11e6-9e60-34d3c93d1cc8.png)
    * Set the Campaign that the Broadcast should Signup the Member for.
    * Set the Declined Message, the message sent if the Member responds with a No. When a User responds with a No, they are placed into Agent View; the chatbot no longer responds to them.


### Campaign Defaults

There's a Contentful Campaign entry with Campaign ID `default`. This entry contains the default copy to use for all Campaign messages. [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/23181245/1cf9c20e-f829-11e6-9fd8-e19f14193653.png)

To override any of these fields for a specific Campaign with id 123, set the override on the desired field of the entry with the Campaign ID 123.

### Available variables

* `{{title}}` 
* `{{tagline}}` - aka Call to action
* `{{fact_problem}}` - aka Problem Fact / Problem Statement
* `{{rb_noun}}` 
* `{{rb_verb}}`
* `{{rb_confirmation_msg}}` - Reportback confirmation message 
* `{{keyword}}` - The Campaign Signup keyword

#### Reportback 

* `{{quantity}}` - Last Reportback quantity the current User has submitted

#### Commands 

* `{{cmd_reportback}}` - Begins a new Reportback submission
* `{{cmd_member_support}}` - Opts current User out of CampaignBot and into Agent View

These command values are defined as [Heroku config variables](https://cloud.githubusercontent.com/assets/1236811/19730271/7db27178-9b4e-11e6-97d6-b16659b13532.png).