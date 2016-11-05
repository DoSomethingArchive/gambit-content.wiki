The `donorschoosebot` route handles conversations with the DonorsChooseBot, used to donate to a Donors Choose project closest to the member's zip code. A donation requires first name, email, and zip code (to find the closest project to the zip code).

The DonorsChooseBot retrieves and saves the User's first name, email, and zip in their Mobile Commons Profile. This endpoint was built before the `CampaignBot`, so we didn't have a `User` or DS API integration built out yet.

## Science Sleuth

The DonorsChooseBot is used by the DS SMS Game, [Science Sleuth](https://www.dosomething.org/us/campaigns/science-sleuth). Upon completing the SMS game, the player is opted into the DonorsChooseBot Mobile Commons Campaign to begin donation conversation.

The final Opt-in Path of the SMS Game needs to trigger the **DonorsChooseBot: Start** mData.
   * Troubleshooting: If the OIP is set to trigger the incorrect mData, DonorsChooseBot: Chat, the user will receive a invalid zip message back. 

## Mobile Commons

* DonorsChooseBot Mobile Commons Campaign with OIPs:

    * Chat -- used to trigger the DonorsChooseBot mData
    * Agent View -- used when member has completed a donation, or if an error occurs.

* 2 DonorsChooseBot mData's:

    * DonorsChooseBot: Start -- used to initiate the conversation, posting to Gambit `/v1/donorschoose?start=true`. The end of the SMS Game should trigger this mData.
    * DonorsChooseBot: Chat -- inspects incoming message from user to continue conversation