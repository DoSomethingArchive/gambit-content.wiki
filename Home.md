Welcome to the ds-mdata-responder wiki! The `ds-mdata-responder` is the app which powers all of DoSomething.org's SMS games. It also handles logic for staff pick campaigns. 

###SMS texting games
​
At DoSomething.org I work on our text-message games--roleplaying games themed around social justice issues.
​
We've released [Activist Text](https://www.dosomething.org/campaigns/activist-text), where the user roleplays a day in the life of a young civil rights activist in the 1960s, and [The Bully Text](https://www.dosomething.org/campaigns/bully-text-superstar-edition), where players roleplay anti-bullying techniques in a high school. 
​
The games are designed along a central, empirically-proven thesis: that concrete behavior change in young people can be driven by asking them to imagine actions and outcomes. Here, I'll tell you a bit about how games work on a high level. 
​
###gameplay
What's gameplay like? Generally, the user gets a text message offering a specific scenario, and you text back one of two choices. ("Do you A) take the bus? Or B) walk to school?") And like a 90s choose-your-own-adventure storybook, endgame outcomes are determined by the choices you make. 
​
<img src="{{ site.baseurl }}/images/sms-games-startScienceSleuthGamePlay.png" style="width: 400px; display: block; margin: auto;"/>
​
Most recently, we released [Science Sleuth](https://www.dosomething.org/campaigns/science-sleuth), a game promoting STEM careers for young women. The user's asked to use basic STEM knowledge to solve a mystery at her high school, after which she's given 1) the opportunity to give $10 (donated by the corporate sponsor of the campaign, 3M) to a DonorsChoose.org project in her zipcode, and then 2) is entered in a sequence of text messages to learn about the lives of female scientists and engineers at 3M.
​
<img src="{{ site.baseurl }}/images/sms-games-DonateSTEMRoleModels.png" style="width: 400px; display: block; margin: auto;"/>
​
This past year, we've built out multiplayer features--now, multiple users can play the same game together, with user decisions collectively influencing game outcomes.
 
###how do SMS games work? 
We use [the MobileCommons platform](https://www.mobilecommons.com/) to send and receive text messages to users. Our [web application](https://github.com/DoSomething/ds-mdata-responder) processes the logic of the game (what message should be sent to which user when), and then communicates with the MobileCommons platform which actually sends the messages. (A web application is a piece of software which runs online--which can be as complex as Gmail or Facebook--and can use the the internet to send data and commands to other applications or people.)
​
###A bit more technically
Our game logic application interacts with MobileCommons through its REST-ful API. MobileCommons is fairly flexible, and allows the creation of MDatas--webhooks which listen to certain SMS events (a user texting in a certain keyword, for instance) to send requests to URIs of our choice.
​
A typical flow: a user texts a keyword to our [shortcode](http://en.wikipedia.org/wiki/Short_code) 38383, which then triggers an MData to make a POST request to our game logic app (also known as our "responder"). The body of the POST request contains user-specific data, like her phone number and the content of the text she just sent, which is processed by our responder. It accomplishes some state change (like starting a game, or recording the user's choice), and then responds to MobileCommons with a request to send the user some text. It's a Node.js app with a MongoDB database which stores user data and game state data.

@TODO: add description of stack, what services we use and where? 

* [Setup](https://github.com/DoSomething/ds-mdata-responder/wiki/Setup)
* [Configuration](https://github.com/DoSomething/ds-mdata-responder/wiki/Configuration)
* [Development](https://github.com/DoSomething/ds-mdata-responder/wiki/Development)
* [Troubleshooting](https://github.com/DoSomething/ds-mdata-responder/wiki/Troubleshooting)