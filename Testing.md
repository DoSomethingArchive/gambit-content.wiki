Is this thing working?

## API
See https://github.com/DoSomething/gambit/tree/develop/documentation

* Signup Broadcast: post to `chatbot` with `broadcast_id`, passing Yes/No responses
* CampaignBot: post to `chatbot` to mimic entire campaign conversation, using combinations of including/excluding expected body params invalid quantity, invalid caption, no photo sent
* DonorsChooseBot: first post is to `donorschoosebot?start=true` (what the Science Sleuth end game posts to), subsequent posts go to POST `donorschoosebot` (no params). mimic entire donation conversation by including/excluding expected body params 

## Integration

### Create new Northstar User

* Remove your mobile number from your Northstar User via Aurora webform, and also from your Phoenix User via Phoenix user edit webform
* Text a staging keyword to CampaignBot
* Verify a new user is created in Aurora, Phoenix for your mobile number

### Re-testing Campaign Signup

To re-test Signup and Reportback for Campaign 789: 
* Delete your Signup for Campaign 789 via the Phoenix admin UI (node/789/unsignup)
* Delete your Reportback for Campaign 789 via the Phoenix admin UI by its Reportback ID (reportback/170978/delete)
* Text keyword for Campaign 789 and verify new Signup is created

### Closed Campaigns

Desired behavior: User receives a Closed Campaign message if CampaignBot is running a closed Campaign.

* `CAMPAIGNBOT_CAMPAIGNS` contains an ID and keyword XYZ for a closed Campaign
* Mobile Commons chatbot mData also has keyword XYZ  
* Text XYZ and confirm closed message is returned


## DonorsChooseBot

To re-test donations:

* Clear your first name, email, and zip from your Mobile Commons Profile via the web admin UI

* Also remove the value saved for the `ss2016_donation_count` Custom Field

* Text in the (non-public) keyword for Donation to verify you're asked for first name, zip, then email to post a donation

* Also reset profile and verify validation works for each step by submitting invalid values (e.g. submit a photo instead of your first name)

* Go through the flow enough times to verify you can no longer donate after you've donated `DONORSCHOOSE_MAX_DONATIONS_ALLOWED` times 
