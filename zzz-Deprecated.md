Documentation for code that's been removed from the repo.

* [Legacy DS campaign endpoints](https://github.com/DoSomething/code-graveyard/wiki/Gambit-legacy)

## DonorsChooseBot

The `donorschoosebot` route handles conversations with the DonorsChooseBot, used to donate to a DonorsChoose.org project closest to the User's zip code. A donation requires first name, email, and zip code (to find the closest project to their zip code and then donate to it).

The DonorsChooseBot retrieves and saves the User's first name, email, and zip in their Mobile Commons Profile. This endpoint was built before the `CampaignBot`, so we didn't have a `User` or DS API integration built out yet.

Each successful Donation transaction creates a [DonorsChooseDonation](https://github.com/DoSomething/gambit/blob/develop/app/models/DonorsChooseDonation.js) model.


## Mobile Commons
The User's number of donations is stored on the Custom Field `ss2016_donation_count`. A User is only able to donate up to whatever the `DONORSCHOOSE_MAX_DONATIONS_ALLOWED` config var is set to.

### Configuration

See https://github.com/DoSomething/gambit/wiki/Mobile-Commons for information on required configurations when using Mobile Commons Opt-in Path and mDatas

DonorsChooseBot uses a single Mobile Commons Campaign with 2 OIPs:

* Chat -- used to trigger the DonorsChooseBot mData. The user is opted into this OIP until they have entered all required information and completed a donation.

    * Defined by `MOBILECOMMONS_OIP_DONORSCHOOSEBOT`

* Agent View -- User is opted into this has completed a donation, or if there are no DonorsChoose projects found for the user's zip code.

    * Defined by `MOBILECOMMONS_OIP_DONORSCHOOSEBOT_END`

It also requires 2 mData's:

* **DonorsChooseBot: Start** --  posts to Gambit `/v1/donorschoose?start=true`. Used to send message to User to begin DonorsChooseBot conversation (and ignoring whatever they sent). Opt-in paths should trigger this mData to start the donation conversation.

* **DonorsChooseBot: Chat** -- posts to Gambit `/v1/donorschoosebot`. Inspects incoming message from User to continue conversation.

## Science Sleuth

The DonorsChooseBot is used by the DS SMS Game, [Science Sleuth](https://www.dosomething.org/us/campaigns/science-sleuth). Upon completing the SMS game, the player is opted into the DonorsChooseBot Mobile Commons Campaign to begin donation conversation.

The final Opt-in Path of the SMS Game needs to trigger the **DonorsChooseBot: Start** mData. We don't need to make Gambit code changes to turn donations on or off -- the change is made by the last OIP of the SMS Game, whether it triggers the DonorsChooseBot Start mData.

   * Troubleshooting: If the OIP is set to trigger the incorrect mData, DonorsChooseBot: Chat, the user will receive a invalid zip message back. 

### Re-opening 

The Donation Count is currently stored in a Mobile Commons Profile Field, `ss2016_donation_count`.

To re-run Science Sleuth:
* Delete the `ss2016_donation_count` if we don't need it anymore
* Create a new custom field to store Donation Count for the new run of Science Sleuth
* Set the `DONORSCHOOSE_DONATION_COUNT_FIELDNAME` to new field created
