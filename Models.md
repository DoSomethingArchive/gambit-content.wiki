## User
Models a DS User, cached from Northstar API. Stores Gambit specific `campaigns` and `current_campaigns` properties:

* `_id` -- Northstar ID
* `current_campaign` -- The Campaign ID of current Chatbot conversation.

Example:
````
{
    "_id" : "5547be89469c64ec7d8b518d",
    "role" : "admin",
    "phoenix_id" : 1176550,
    "email" : "aschachter@dosomething.org",
    "first_name" : "Aaron",
    "mobile" : "12125551211",
    "__v" : 0,
    "current_campaign" : 2900
}
````
## Campaign

Models a DS Campaign, cached from Phoenix API. Stores [overrides](https://github.com/DoSomething/gambit/wiki/Chatbot#overriding-responses) for `CampaignBot` messages, and Mobile Commons specific properties like [`keywords`](https://github.com/DoSomething/gambit/wiki/Chatbot#mdata).

````
{
    "_id" : 2070,
    "rb_verb" : "created",
    "rb_noun" : "bumble bands",
    "msg_rb_confirmation" : "Oh, honey! Thanks for helping out the bees, and by extension, EVERYONE IN THE WORLD.",
    "title" : "Bumble Bands",
    "tagline" : "Give bees a safe haven by planting bumble bands.",
    "status" : "active",
    "__v" : 0,
    "keywords" : [ 
        "BEESWAX"
    ]
}
````