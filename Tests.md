## Chatbot

### New Signup

* Text a keyword
    * Verify the Gambit Signup Menu is returned

* Send something OTHER THAN the Start command, like "Dogs"
    * Verify an Invalid Signup Menu Command Message is returned

* Send the Start command
    * Verify the Ask Quantity Message is returned, asking for the number of Reportback Nouns the member has Verbed

* Send a non-numeric response, like "Cats", or an image
    * Verify an Invalid Quantity Message is returned

* Send a numeric response
    * Verify the Ask Photo Message is returned

* Send a text response (without image)
    * Verify the Did Not Send Photo Message is returned

* Send an image
    * Verify the Ask Caption Message is returned

* Send a numeric response
    * Verify the response says "Sorry, I didn't understand that" along with the repeated Ask Caption Message
    * Repeat this step with alphabetic characters, but only 2 letters. The validation rules for captions (and why participated) is that it must be longer than 3 characters.

* Send a text response
    * Verify the Ask Why Participated Message is returned
 
* Test text validation: Sending through numbers or abc with length < 3 as Why Participated
    * Verify the response says "Sorry I didn't understand that" along with the repeated Why Participated Message

* Send a text response
    * Verify the Completed Menu Message is returned, including the value of Quantity you submitted

* Repeat the steps, except returning users will not be asked Why Participated.
    * Verify the Completed Menu Message is returned after successfully sending a Caption.

### Repeat Reportbacks

* Text keyword
    * Verify the Completed Menu Message is returned, including the value of Quantity you submitted

### Closed Campaigns

* Text keyword of a Closed Campaign
    * Verify the Closed Menu Message is returned


### Member Support

* Text the Member Support Command at any time
    * Verify the Member Support message is returned, along with the keyword to return to the Campaign
    * Verify messages you send do not trigger a Gambit response (they should be in the Agent View queue, waiting for a human to respond)

### Broadcasts

TBD

## External Signups

You'll need to find a Signup Id for your User, to verify messages are sent to your phone. (This is important -- don't pick any random Signup, because it will send a text to that User)

* **POST** `/v1/signups` with id and type: `external`
    * Verify the External Signup Menu Message is sent

* **POST** `/v1/signups` with id and type: `sms-mobilecommons`
    * Verify the External Signup Menu Message is NOT sent -- Gambit response code should be a 208  


## Campaign Messages

* **POST** `/v1/campaigns/:id/message` with type: `scheduled_relative_to_signup_date`
    * Verify the Relative Reminder: Signup Date Message is sent

* **POST** `/v1/campaigns/:id/message` with type: `scheduled_relative_to_reportback_date`
    * Verify the Relative Reminder: Reportback Date Message is sent

* **POST** `/v1/campaigns/:id/message` with type: `should_fail`
    * Verify Gambit returns a 500 code, as the type is not valid

### Campaigns

* Test with a Campaign that doesn't have the Relative Reminder fields set. Gambit should return the copy set on the Default Campaign.

* Test with a Campaign with Id X that DOES have the Relative Reminder fields set. Verify Gambit returns the copy defined on Campaign X.