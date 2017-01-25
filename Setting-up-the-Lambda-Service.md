# AWS

For this step, you'll need an AWS ([Amazon Web Services](https://aws.amazon.com/)) account. This service is free for low usage (which, if this is all you use AWS for, you're good).

## File Prep

1. [Download a Zip](https://github.com/kate-hall/alexa-icomfort/archive/master.zip) of this code repository to your computer.
2. Unzip the folder, and open the file `iComfort.js` inside the `src` folder with a text editor.
3. Edit the [first line](https://github.com/kate-hall/alexa-icomfort/blob/master/src/iComfort.js#L1), putting your username and password for http://www.myicomfort.com inside the quotes. Example:
  * `global.auth = {username: "kate-hall", password: "myP@ssw0rd"};`
4. Save your changes and zip the contents of the `src` folder. Do NOT include the `src` folder itself, just the contents!

## AWS Setup

I'm copying these steps from the [Amazon Developer instructions](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/steps-to-create-a-smart-home-skill#create-a-lambda-function). If you get stuck, I suggest you check them to see if I fudged something up. I'm only noting settings that need modifications from the defaults. If you don't see it here, don't change it.

1. Log into your [AWS](https://aws.amazon.com) account.
2. [Create a new Lambda function](https://console.aws.amazon.com/lambda/home?region=us-east-1#/create) in the `us-east-1` region. Not in the US? See the above developer instructions!
3. Paste `alexa-smart-home-skill-adapter` into the Search box. Select the blueprint with this name.
4. **Configure Triggers** screen settings:
  1. Paste the **Application ID** from your Developer Portal Alexa Smart Home Skill. This should look something like `amzn1.ask.skill.[bunch-o-letters-and-numbers]`. ([See these instructions](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Smart-Home-Skill-(Part-1))).
  2. Check the box for **Enable trigger**.
5. **Configure Function** screen settings:
  1. **Name**: `iComfortLennoxAdapter` (can be whatever you like)
  2. **Runtime**: `Node.js 4.3`
  3. **Code entry type**: `Upload a .ZIP file`
  4. **Function package**: Upload the zip archive file you created in this step.
  5. **Handler**: `index.handler`
  6. **Role**: `Choose an existing role`
  7. **Existing Role**: `lambda_basic_execution`
  8. Leave everything else as-is, scroll to bottom and click **Next*.
6. On the Review screen, click **Create function**.

In the upper-right corner of the resulting screen, there will be a long *ARN* that looks something like `arn:aws:lambda:us-east-1:[numbers]:function:[yourFunctionName]`. Copy this to the clipboard and go back to your Developer Skill setup and follow these next steps.

