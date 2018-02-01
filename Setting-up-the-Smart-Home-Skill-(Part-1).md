## Create a Developer Account

Register your Amazon login (the one tied to your Alexa device) as a Developer with Amazon at https://developer.amazon.com/. If your account isn't tied to the Alexa device, the account that _is_ will need to register as a Developer, too, and give your account permissions here: https://developer.amazon.com/userpermissions/detail.html.

## Setting up the Skill

1. From the Developer Console, select **Alexa**, then **Alexa Skills Kit > Get Started**, then **Add a New Skill** (or simply [click here](https://developer.amazon.com/edw/home.html#/skill/create/)).
2. **Skill Information** tab selections:
   1. **Skill Type**: `Smart Home Skill API`
   2. **Name**: `Lennox iComfort` (your choice, this will show in the Alexa app)
   3. **Payload Version**: `v3 (preferred)`
   4. Press Save and **note the Application ID**. _You will need this in the Lambda setup steps._

## Next

**Step 3:** Copy the Application Id to your clipboard and head over to [the Lambda function setup on AWS](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Lambda-Service). 