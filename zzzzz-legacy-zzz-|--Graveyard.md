Archive of deprecated code, refs https://github.com/DoSomething/gambit/tree/1.0.0

## Tips
Refs https://github.com/DoSomething/gambit/pull/590

`campaign_start` - Model for the campaign-start SMS configuration document, where the user is first asked for what stage of the campaign she wants to learn more about, and then opted into a conversation explaining that stage. Each object corresponds to one campaign's campaign-start configuration. 

`tips` - Model for the tips configuration document. Each object corresponds to one section of 
the campaign tips flow, for instance: "Birthday Mail 2014 - KNOW". 

## SMS Games

Refs https://github.com/DoSomething/gambit/pull/592

1.0.0 supported a multi-player game feature where multiple users can play the same SMS game together, with user decisions collectively influencing game outcomes. We are no longer supporting this feature; players would usually end up playing the game solo instead of waiting for friends to join (couldn't start a game without someone else joining). SMS Games are currently run entirely through Mobile Commons configuration.

### Configuration

`config.competitive_stories` -- Each object configures one SMS game. 

DoSomething SMS games require six MDatas to run:
  * solo play - https://secure.mcommons.com/mdatas/12179 (requires updated game ID)
    * hits the `/sms-multiplayer-game/solo` endpoint on the responder. 
    * Makes a request to this app to begin a solo game for a single player. 
  * alpha start - https://secure.mcommons.com/mdatas/11986
    * hits the `/sms-multiplayer-game/alpha-start` endpoint on the responder.
    * Alpha hits this MData to begin the game before all betas have joined. 
  * game action - https://secure.mcommons.com/mdatas/11984
    * hits the `/sms-multiplayer-game/user-action` endpoint on the responder.
    * All players hit this MData when they're actually playing the game. This endpoint receives user input (`A` or `B`), and begins the process of computing game logic.
  * create from mobile - https://secure.mcommons.com/mdatas/12181 (requires updated game ID)
    * hits the `/sms-multiplayer-game/mobile-create` endpoint on the responder. 
    * Player hits this MData when creating a game from mobile. Except for the request sending the alpha name, all subsequent requests during the mobile game creation process (what the phone numbers of the other users are, what their first names are) also go to this end point. 
  * beta join - https://secure.mcommons.com/mdatas/10839
    * hits the `/sms-multiplayer-game/beta-join` endpoint on the responder. 
    * joins a beta player to the game. 
  * create from mobile ask alpha name - https://secure.mcommons.com/mdatas/12209 (requires updated game ID)
    * hits the `/sms-multiplayer-game/mobile-create` endpoint on the responder. 
    * the endpoint that's hit when the alpha texts back her name during the mobile game creation process. 

**You only need to clone and create new MDatas for three of these categories--solo play, create from mobile, and create from mobile ask alpha name.** Why? Note that those three types of MDatas all send the ID of the game as a URL param in the POST request. This game ID--set by you when creating the game document via Intertwine (see below)--is the game's unique identifier. The other three categories of MDatas do not send game-specific data, and so can be reused from game to game. 
### Game configuration
1. Clone the [sms game template](https://secure.mcommons.com/campaigns/129065), and rename it to correspond to your new campaign name. Add new content. 

2. Clone the three required MDatas (mentioned above), and ensure that the other MDatas are set up properly. 

3. To build the configuration document, we can use the [Intertwine](http://tech.dosomething.org/intertwine/) tool. Check out that [repo's wiki](https://github.com/DoSomething/intertwine/wiki) to find instructions on how to use Intertwine. 

4. Lastly, we need make sure that the ["Web Beta Join Ask" opt in path](https://secure.mcommons.com/campaigns/135439/opt_in_paths/181495) is white-listed. That is, since this is the message sent to the user in order to invite her to a created game, we'll request Mobile Commons to make sure that this message isn't blocked as spam. Email support [AT] mobilecommons [DOT] com with the URL of that path requesting that the OIP be white-listed.
 
#### Phoenix
There are three configuration steps on the Phoenix side: 

1. First, we need to add a new campaign that's an SMS game, and complete all the required fields. After logging into the Drupal app, click: `content --> add content --> campaign`. 

2. Next, we need to configure which game ID the webform on the campaign page posts to. Click `configuration --> dosomething config --> third party opt-ins`. [https://www.dosomething.org/admin/config/dosomething/opt_in](https://www.dosomething.org/admin/config/dosomething/opt_in).

3. Finally, *if we need to change the URL our Drupal app posts to when first creating a game creation flow,* we go to `configuration --> dosomething config --> dosomething signup`. *NOTE:* we don't need to change this URL between games, since we change the game ID in the post request in the step above. We only need to change this if something about the hostname changes, for instance if we migrate the responder app from one hosting provider to another and the URL changes. (say, `ds-mdata-responder.nodejitsu.com` to `ds-mdata-responder.herokuapp.com`.)


### Troubleshooting

### Problems caused by lingering database documents
What are some examples of these problems? 
In the past, we've had issues with sms game documents remaining open, even after players have lost interest and stopped playing. This has caused some unwanted side-effects--for instance, if a user is invited into game B (but was previously in game A, two weeks ago, which was never closed), the other players of Game A will all receive the message. 
Clearing the database usually helps to resolve errors caused by lingering database documents. 

We've since solved for this problem by only querying for game docs created after a certain time interval. But this problem may show up in the future in other cases which also use game docs. 