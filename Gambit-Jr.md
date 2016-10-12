[Gambit Jr.](https://github.com/DoSomething/gambit-jr) is a Wordpress installation set up for editing and delivering the content to be used by the Gambit chatbot.

There are 2 types of chatbots supported in Gambit Jr., `CampaignBots` and `DonorsChooseBots`.

## CampaignBot

* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots/41

Messages to send for completing DS Campaigns.


### Available variables

* `{{br}}` - Line break

#### Commands 

* `{{cmd_reportback}}` - Begins a new Reportback submission
* `{{cmd_member_support}}` - Opts current User out of CampaignBot and into Agent View

#### Campaign 

* `{{title}}` 
* `{{tagline}}` - aka Call to action
* `{{rb_noun}}` 
* `{{rb_verb}}`
* `{{rb_confirmed}}` - Reportback confirmation message 

#### Reportback 

* `{{quantity}}` - Last Reportback quantity the current User has submitted

## DonorsChooseBot

* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots/31

Messages to send for posting donation to a DonorsChoose project on behalf of our member.

### Available variables

* `{{postal_code}}` -- Defined in [mobilecommons.js](https://github.com/DoSomething/gambit/blob/d3141afbc58a8093749cc917fe6c87ba54fb5ef7/lib/mobilecommons.js#L250)