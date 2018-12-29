## Finish up the Smart Home Skill setup in the Developer Portal

Go back to https://developer.amazon.com. You'll find your partially-created Skill under the **Alexa** tab, then click on **Alexa Skills Kit > Get Started** and select the **edit** link for `Lennox iComfort`. Having trouble finding your skill? Me too, usually. [Here's a direct link to your created skills](https://developer.amazon.com/edw/home.html#/skills).

## Finishing Setup

1. Under the **Smart Home > Smart Home service endpoint" section:
   1. **Default endpoint**: paste your **ARN** from the last step of [the Lambda setup instructions](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Lambda-Service).
   2. **Pick a geographical region**: Check **North America**, and paste your **ARN** (see step 1 above) into the **North America** field as well.
   3. Scroll to the top and click "Save" in the upper right corner.
   4. Click "Set up account linking."

2. Under **Account Linking**:
   1. For the next portion, we'll be "faking" oAuth authorization since it's not necessary for this personal use skill (your login is hardcoded, but Amazon's not expecting that, so they require authorization...this is a quick way around that requirement). [I'm using the method posted here](https://forums.developer.amazon.com/questions/10053/solving-the-oauth-issue-for-testing.html).
      1. **Authorization URI**: `https://ve0kyj5tp5.execute-api.us-east-1.amazonaws.com/test/HomeSkillAuthorization`
      2. **Access Token URI**: `https://ve0kyj5tp5.execute-api.us-east-1.amazonaws.com/test/OAuthAccessToken`
      3. **Client ID**: `alexa-skill`
      4. **Client Secret**: `alexa` (any value is fine, since it's ignored)
      5. **Client Authentication Scheme**: `HTTP Basic (recommended)`
      6. **Scope**: `alexa` (any value is fine, since it's ignored)
      7. Leave the other values blank. Scroll to the top, click "Save."

_No need to worry about security when enabling this Skill in your Alexa app; it does not ask for any sensitive information, nor should you enter any. It also does not collect any information from your computer._

## Optional Stuff

For aesthetic reasons, you might have fun filling in some of the stuff on the **Publishing Information** tab. Make up your own short and long descriptions. If you're tired of all of this setup, skip right to the next step!

Here are two very hastily resized icons for use in the Images section. They definitely could stand to be redone, but if you're lazy, this'll do (right-click and save before uploading):

* Small Image:  
<img src="https://cloud.githubusercontent.com/assets/8494775/22278333/7c464038-e277-11e6-8bfa-d4871727111f.jpg" width="48">
* Large Image:  
<img src="https://cloud.githubusercontent.com/assets/8494775/22278341/8a3ce714-e277-11e6-80fa-1e2a2cd54737.jpg" width="62">

## Next

**Step 5:** Head over to the [Alexa App setup steps](https://github.com/kate-hall/alexa-icomfort/wiki/Enabling-the-Skill-on-Your-Alexa).