The DoSomething Message Broker, Quicksilver, interacts with Gambit to implement several platform features.

### Terminology
* **Gambit Campaign** -- A DS Campaign currently running on Gambit (it has a live keyword defined in Mobile Commons / Contentful)
* **External Signup** -- A Signup that did not originate from texting in a keyword to Gambit, e.g. a signup from the web, or a Niche user

## Campaigns Cache

Quicksilver makes a **GET** request to the Gambit `/campaigns` endpoint to determine the ID's of current Gambit campaigns, and caches these results. 

### Frequency
This process is done manually anytime campaigns are added/removed from Gambit (usually once a month). 

### How to flush Quicksilver cache: 
* [Log into MBC PHP](https://github.com/DoSomething/ServerConfig/wiki/2.2-Quicksilver-PHP-Apps#ssh-access)
* Restart `mbc-registration-mobile` and `messaging-groups-consumer`:
 
```
ssh mbc-php
_upstart_jobs | grep mbc-registration-mobile | sort | xargs -n1 sudo restart
_upstart_jobs | grep messaging-groups-consumer | sort | xargs -n1 sudo restart
```

## External Signup Confirmation Messages

When a user signs up for a Gambit Campaign externally (not through a Gambit keyword) and we have their phone number stored in Northstar, they should receive a text with the External Signup Menu Message for the Campaign.

Quicksilver makes a **POST** request to the Gambit `/signups` endpoint for each External Signup, passing:
* `id` -- Signup ID
* `source` -- Signup source, e.g. `niche`

When the message is delivered, the user is placed into the Chatbot Mobile Commons Campaign: all replies will be sent to Gambit via the Chatbot mData.

### Frequency
Happens on demand per created Signup. We'll see a spike of these requests when an import like Niche runs, that's creating bulk signups per Campaign.

## Scheduled Relative Messages
Quicksilver posts to the `/campaigns/:id/message` endpoint for Gambit Campaigns relative to the dates of certain Campaign events:

### Relative to Signup 
If a user has signed up for a Gambit Campaign and has not completed it within 24 hours, they should receive a text with the Scheduled Relative to Signup Date Message for the Campaign.

### Relative to Reportback
If a user has reported back for a Gambit Campaign, they should receive a text with the Scheduled Relative to Reportback Date Message for the Campaign 24 hours after the Reportback Date.

### Request

For each member in the Doing or Completed Group of a Gambit Campaign, Quicksilver makes a **POST** request to the Gambit `/campaigns/:id/message` endpoint if the date matches criteria above, passing data:

* `phone` -- Phone number of the member to send message to
* `type` -- Type of message to send, `scheduled_relative_to_signup_date` or `scheduled_relative_to_reportback_date`

When the message is delivered, the user is placed into Agent View. The Scheduled Relative Message copy should contain the corresponding keyword to use to begin a new chatbot conversation.

### Frequency
The Relative Reminders are sent daily around 3 PM EST.

### Prioritization

If a member signs up for multiple campaigns in the same day, the campaign for which they receive a relative reminder is determined by the order the node id appears in the [Gambit **GET** `/campaigns` response](http://ds-mdata-responder.herokuapp.com/v1/campaigns).  

So, if a user signs up for 2178, 3590, and 7483 on the same day, they will receive a relative reminder to signup for campaign 2178.
```
// http://ds-mdata-responder.herokuapp.com/v1/campaigns

{
  "data": [
    {
      "id": "2178",
      "title": "Give a Spit About Cancer",
      "status": "active",
      ...
    {
      "id": "3590",
      "title": "Shower Songs",
      "status": "active",
      ...
    },
    {
      "id": "7483",
      "title": "Rinse, Recycle, Repeat",
      "status": "active",
      ...
    },
```
There is currently no sort order defined, as the Gambit `campaigns` router queries keywords first, and compiles then analyzes to compile the list of the unique campaigns.

* We'd need to add a new field like Priority to the Contentful Campaign content type to enforce a sort order, and make a code change in the `campaigns` router to sort by it.

* Previously, the sort order was set by the heroku variable `CAMPAIGNBOT_CAMPAIGNS`. This was deprecated in https://github.com/DoSomething/gambit/pull/802 (didn't know at the time of development+deploy that the sort order was used by Quicksilver)
