[Science Sleuth](https://www.dosomething.org/campaigns/science-sleuth) is a DoSomething.org SMS game promoting STEM careers for young women. The user is asked to use basic STEM knowledge to solve a mystery at her high school, after which she's given:
*  the opportunity to give $10 (donated by the corporate sponsor of the campaign, 3M) to a DonorsChoose.org project in her zipcode, and then
* entered in a sequence of text messages to learn about the lives of female scientists and engineers at 3M.

The `donations` code in this repo queries the DonorsChoose API to integrate into our Mobile Commons messaging.

***
## Setup
See [ServerConfig DonorsChoose](https://github.com/DoSomething/ServerConfig/wiki/4.2-DonorsChoose) for MoCo links.

Starting in 2016 run, the Donation Flow MoCo Campaign ID to use is set as a config variable `DONORSCHOOSE_CONFIG_ID`. (introduced in [pull#556](https://github.com/DoSomething/ds-mdata-responder/pull/556/files)).

Previous runs had a config id coded into the query string of each mData. Added it as a config variable to cut down on places for configuration error (refs [issue#552](https://github.com/DoSomething/ds-mdata-responder/issues/552))

## Notes
* If a DonorsChoose project.costToComplete value is less than the donation amount, the API call will fail

### 2014

- [pull#191](https://github.com/DoSomething/ds-mdata-responder/pull/191) -- Adds donation transactions API

Notes
- donations live the whole time
- we pull closest project to being funded within your zipcode
- you funded x's class, 2nd graders now have iPads
- ask for email, post to donorschoose where you get email
- 2 rounds of funding, 50K , everyone unlocks $10. when money is done, turned off feature, got $50K

### 2015
- [Spec / Copy](https://docs.google.com/document/d/1CglUNrQ-T93ubuAZ0kt7Sm3otwTPnZ3TLGZF_PoEu70)
- just unlock projects in minnesota, where 3m is based
- highest priority projects, go and fund all of these projects up to this point
- got rid of zipcode finder, we used predetermined projects via csv
- user gets 3 messages back upon successful donation:

![messages](https://cloud.githubusercontent.com/assets/1236811/17380281/4a79ef62-597b-11e6-8fce-ff96601a733a.jpg)

### 2016
Prompt member for zip code and return first project with lowest cost to complete.

