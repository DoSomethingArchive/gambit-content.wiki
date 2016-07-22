Heisenberg Signup: https://secure.mcommons.com/campaigns/146507
* For staff picks, you join this campaign upon signing up for corresponding DS campaign on web.
* message says something like "Text KEYWORD to start"

Hesienbug Campaign: https://secure.mcommons.com/campaigns/146509
- has various different opt-in paths, "Campaign Start", Reportback 

To transition from MC Signup campaign to MC Campaign Campaign:
* Next, we add a mData to ds-routing/campaign-transition, adding our KEYWORD keyword
* Add entry to `start_campaign_transitions`
    * id: mData (13153)
    * optin: opt in path we want to join (Heisenberg Start)
    * optout: campaign ID you're opting out of (the signup)


* Configure Reportback YES/NO opt-in, select the generic Reportback MMS YES NO


## Documents

* Yes No config
- comments is the campaign anme
- ID Reportback start keyword (opt in path)
- yes: Heisenberg Can send MMS opt in path id's 
- no: Heisenberg Cannot send MMS opt in path id

* Reportback config
- endpoint: campaignName
- message_caption (reportback caption opt-in path)
- message_complete: message you should be receiving when you've completed and submitted, 210199 -- this is where we're seeing users not getting the message back
- message_not_a_photo MMS Not Received 
- campaign out out: campaign opting out of (heisenberg campaign)
- camapaign opting into: camapign completed ID

Restart heroku app
