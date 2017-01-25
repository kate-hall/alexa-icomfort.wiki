## Finish up the Smart Home Skill setup in the Developer Portal

Go back to https://developer.amazon.com. You'll find your partially-created Skill under the **Alexa** tab, then click on **Alexa Skills Kit > Get Started" and select the **edit** link for `Lennox iComfort`.

## Finishing Setup

1. Click the **Configuration** tab:
  1. Check the box for **North America** (assuming you're in North America).
  2. In the **North America** field, paste your **ARN** from the last step of [the Lambda setup instructions](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Lambda-Service).
  3. For the next portion, we'll be "faking" oAuth since it's not necessary for this personal use skill (especially since you're hard-coding your login information in the Zip file you uploaded). [I'm using this method](https://forums.developer.amazon.com/questions/10053/solving-the-oauth-issue-for-testing.html).
    1. **Authorization URL**: `https://ve0kyj5tp5.execute-api.us-east-1.amazonaws.com/test/HomeSkillAuthorization`
    2. **Client Id**: `alexa` (any value is fine, since it's ignored)
    3. **Scope**: `alexa` (any value is fine, since it's ignored)
    4. **Access Token URI**: `https://ve0kyj5tp5.execute-api.us-east-1.amazonaws.com/test/OAuthAccessToken`
    5. **Client Secret**: `alexa` (any value is fine, since it's ignored)
    6: **Privacy Policy**: `https://ve0kyj5tp5.execute-api.us-east-1.amazonaws.com/test/PrivacyPolicy` (any value is fine)
    7: _No need to worry about security when enabling this Skill in your ALexa app, since it does not ask for any sensitive information, nor should you enter any. It also does not collect any information from your computer._

## Next

Head over to the Alexa App setup steps.