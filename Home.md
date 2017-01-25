# Welcome!

Please take the time to **report any bugs** you encounter on the [Issues](https://github.com/kate-hall/alexa-icomfort/issues) section of this repository. If possible, include your Lennox device(s) information and the invocation phrase (i.e., what you said to Alexa when the problem occurred), plus any other relevant details in your report.

### Notes:
* This skill assumes your thermostat uses Fahrenheit measurements. If your thermostat uses Celcius, contact me for instructions on modifying the code. A future version of this code will check for this automatically and work in both capacities!
* Asking Alexa to change your temperature will adjust your Heat To and Cool To settings (always 3 degrees apart from each other). Your normal schedule and settings will resume after a few hours.

## Steps:

1. [Preparing the Code](https://github.com/kate-hall/alexa-icomfort/wiki/Code-Preparation)

2. [Setting up the Smart Home Skill in your Amazon Developer account (Part 1)](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Smart-Home-Skill-(Part-1))

3. [Setting up the Lambda service in AWS](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Lambda-Service)

4. [Finishing up the Smart Home Skill in your Amazon Developer account (Part 2)](https://github.com/kate-hall/alexa-icomfort/wiki/Setting-up-the-Smart-Home-Skill-(Part-2))

5. [Enabling the Skill on your Alexa](https://github.com/kate-hall/alexa-icomfort/wiki/Enabling-the-Skill-on-Your-Alexa)

## What Yer Doin':

Are you the type who likes to know what all of the above does in plainer terms?

1. **Preparing the code** - This is a NodeJS (JavaScript) program that takes your http://www.myicomfort.com login and grabs your current temperature and calculates what the new temperature should be (based on whatever you asked Alexa to do) before sending that back to Lennox as Heat-To and Cool-To settings.

2. **Setting up the Smart Home Skill in your Amazon Developer account (Part 1)** - This is where we begin configuring how Alexa "knows" about the NodeJS code in Step 1 (the code will be stored as a Lambda function). The Skill and the Lambda need to know about each other, which is where the Application ID comes in.

3. **Setting up the Lambda service in AWS** - Over in Amazon Web Services, we set up a Lambda function that uses the code we zipped in step 1 to tie to the Application ID from Step 2. A Lambda is basically a way to execute a program in response to certain events (like a request coming from an Echo). Your Alexa generates a request when you speak to it, which the Skill then sends to the Lambda. The Lambda makes sure it's coming from the correct Application ID before it takes that request, interprets it, runs the program that changes your temperature over on http://www.myicomfort.com, then sends a bit of info with the new temperature settings back to your Alexa as confirmation.

4. **Finishing up the Smart Home Skill in your Amazon Developer account (Part 2)** - Now your Skill needs to know what Lambda to send info to (the ARN). We also fake authorization in this step...normally, authorization would be used to associate an Alexa with an account on http://www.myicomfort.com, but since the protocols are incompatible (thanks, Lennox), we fake the authorization and just use the hard-coded login info from Step 1. We can also set up the description and icon stuff in this step!

5. **Enabling the Skill on your Alexa** - This is your run-of-the-mill skill enabling/device detection in the Alexa app, except since your Skill isn't "live" in the Skill store, you have to load it from your personal in-progress development area. Works the same, though!