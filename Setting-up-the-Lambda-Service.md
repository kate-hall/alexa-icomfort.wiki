# AWS

For this step, you'll need an AWS ([Amazon Web Services](https://aws.amazon.com/)) account. This service is free for low usage (which, if this is all you use AWS for, you're good).

## AWS Setup

I'm copying these steps from the [Amazon Developer instructions](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/steps-to-create-a-smart-home-skill#create-a-lambda-function). If you get stuck, I suggest you check them to see if I fudged something up. I'm only noting settings that need modifications from the defaults. If you don't see it here, don't change it.

1. Log into your [AWS](https://aws.amazon.com) account.
2. [Create a new Lambda function](https://console.aws.amazon.com/lambda/home?region=us-east-1#/create) in the `us-east-1 (N. Virginia)` region (link does this automagically). Not in North America? See the above developer instructions!
3. Select the **Blueprints** option.
4. Paste `alexa-smart-home-skill-adapter` into the Search box. Select the blueprint with this name.
5. **Basic Information** settings:
   1. **Name**: `iComfortLennoxAdapter` (can be whatever you like)
   2. **Role**: `Choose an existing role`
   3. **Existing Role**: `lambda_basic_execution` (note: I've been making skills for a bit so this may not exist on your first run-through. Create this yourself if it's not there!)
6. **alexa-smart-home** settings:
   1. Paste the **Application ID** from your Developer Portal Alexa Smart Home Skill. This should look something like `amzn1.ask.skill.[bunch-o-letters-and-numbers]`. ([See here for where to get the App ID](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Smart-Home-Skill-(Part-1))).
   2. Check the box for **Enable trigger**.
7. Click **Create Function**
8. Under the **Function Code** section of the page you're on now, do the following:
   1. **Code entry type**: `Upload a .ZIP file`
   2. **Runtime**: `Node.js 4.3`
   3. **Handler**: `index.handler`
   4. **Function package**: Upload [the zip archive file you created in this step](https://github.com/kate-hall/alexa-icomfort/wiki/Code-Preparation).
9. Leave everything else as-is, scroll to the top and and click **Save**. This step can take a while, be patient!

In the upper-right corner of the page there will be a long **ARN** that looks something like `arn:aws:lambda:us-east-1:[numbers]:function:[yourFunctionName]`. 

## Next
**Step 4:** Copy the ARN to the clipboard and go back to your Developer Skill to [complete the Smart Home Skill setup](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Smart-Home-Skill-(Part-2)).

