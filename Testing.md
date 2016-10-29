## Development

`npm test` will lint the codebase using our DS [ESLint config](https://github.com/DoSomething/eslint-config]).

Test your branch on our staging environment via the Gambit [Heroku pipeline](https://github.com/DoSomething/gambit/pull/637#event-807401558).

Unit tests to be added.

## Integration

### Sync existing Northstar User

* Remove your `northstar_id` Custom Field value on your Mobile Commons profile
* Text a staging keyword to CampaignBot
* Verify your Mobile Commons profile is updated with your `northstar_id`

### Create new Northstar User

* Remove your `northstar_id` Custom Field value on your Mobile Commons profile
* Remove your mobile number from your Northstar User via Aurora webform, and also from your Phoenix User via Phoenix user edit webform
* Text a staging keyword to CampaignBot
* Verify a new user is created in Aurora, Phoenix, and its Northstar ID exists on your Mobile Commons profile

### Re-testing Campaign Signup

To re-test Signup and Reportback for Campaign 789: 
* Delete your Signup for Campaign 789 via the Phoenix admin UI (node/789/unsignup)
* Delete your Reportback for Campaign 789 via the Phoenix admin UI by its Reportback ID (reportback/170978/delete)
* Now that both your Signup and Reportback have been deleted from Phoenix, text in the Clear Cache command to CampaignBot to clear your cached campaign activity and create a new Signup for Campaign 789.

## Error handling

### Handle when CampaignBot Campaigns contains a closed Campaign:
Desired behavior: User receives a Closed Campaign message.

* `CAMPAIGNBOT_CAMPAIGNS` contains an ID and keyword XYZ for a closed Campaign
* Mobile Commons chatbot mData also has keyword XYZ  
* Text XYZ and confirm closed message is returned


