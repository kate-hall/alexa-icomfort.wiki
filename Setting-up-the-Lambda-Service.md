# AWS

For this step, you'll need an AWS ([Amazon Web Services](https://aws.amazon.com/)) account. This service is free for low usage (which, if this is all you use AWS for, you're good).

## File Prep

1. [Download a Zip](https://github.com/kate-hall/alexa-icomfort/archive/master.zip) of this code repository to your computer.
2. Unzip the folder, and open the file `iComfort.js` inside the `src` folder with a text editor.
3. Edit the [first line](https://github.com/kate-hall/alexa-icomfort/blob/master/src/iComfort.js#L1), putting your username and password inside the quotes:
  1. For example, `global.auth = {username: "kate-hall", password: "myP@ssw0rd"};`
4. Save your changes.
5. Zip the contents of the `src` folder. Do NOT include the `src` folder itself! Just create a zip archive of the contents (two files and two folders full of lots more stuff) as one package.

## AWS Setup

I'm copying these steps from the [Amazon Developer instructions found here](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/steps-to-create-a-smart-home-skill#create-a-lambda-function). If you get stuck, I suggest you check them to see if I fudged something up.

1. Log into your [AWS](https://aws.amazon.com) account.
2. [Create a new Lambda function](https://console.aws.amazon.com/lambda/home?region=us-east-1#/create) in the `us-east-1` region. Not in the US? See the above developer instructions!
3. Paste `alexa-smart-home-skill-adapter` into the Search box. Select the blueprint with this name.
4. 

