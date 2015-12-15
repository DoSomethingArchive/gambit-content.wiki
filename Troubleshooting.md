### When testing an SMS flow, a user is able to receive a message the first time, but not again after opting the user into that flow again. 

This is most likely due to a settings misconfiguration. Navigate to that opt-in-path, click `SETTINGS`, and underneath the heading **When a current campaign subscriber opts in again**, select the option "Resend the conversation." 

![image of mobile commons screenshot](https://photos-4.dropbox.com/t/2/AACzWYDThf19IPMpXPwbetVhzhuCgv1bFPl45fCKyLc-dw/12/6968343/png/32x32/3/1450213200/0/2/Screenshot%202015-12-15%2011.43.52.png/EJWhlgUYmIkyIAIoAg/tI720VHl6KPjAASF4Doe3YelC4ztleZuVBF1MEHu8NQ?size_mode=3&size=1024x768)

### Receiving "connection failed" errors via email from Mobile Commons
We frequently receive error emails from MC telling us that the "connection failed". Our systems don't register an equivalent error log at that time, and we haven't been able to determine what causes this error. 

### Problems caused by lingering database documents
What are some examples of these problems? 
In the past, we've had issues with sms game documents remaining open, even after players have lost interest and stopped playing. This has caused some unwanted side-effects--for instance, if a user is invited into game B (but was previously in game A, two weeks ago, which was never closed), the other players of Game A will all receive the message. 
Clearing the the Compose.io database usually helps to resolve errors caused by lingering database documents. 

We've since solved for this problem by only querying for game docs created after a certain time interval. But this problem may show up in the future in other cases which also use game docs. 