## Create a Developer Account

Register your Amazon login (the one tied to your Alexa device) as a Developer with Amazon at https://developer.amazon.com/. If your account isn't tied to the Alexa device, the account that _is_ will need to register as a Developer, too, and give your account permissions here: https://developer.amazon.com/userpermissions/detail.html.

## Setting up the Skill

1. From the Developer Console, select **Alexa**, then **Alexa Skills Kit > Create Skill** (or simply [click here](https://developer.amazon.com/alexa/console/ask/create-new-skill)).
2. Fill in with the following:
   1. **Skill name**: `Lennox iComfort` (your choice, this will show in the Alexa app)
   2. **Skill model**: Select the `Smart Home` card.
   3. Click "Create Skill" in the upper right corner.
3. **Smart Home** tab:
   1. **Payload version**: `v3 (preferred)`
   2. Copy the **Your Skill ID** to clipboard. 
   3. Leave this tab open, you'll need to come back to it. Head over to [the Lambda function setup on AWS](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Lambda-Service).