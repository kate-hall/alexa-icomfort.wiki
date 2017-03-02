If you've already set up this Skill in our own Amazon Developer / AWS accounts, you can upgrade to the latest version by following these steps.

New versions will be tracked on the [Releases](https://github.com/kate-hall/alexa-icomfort/releases) page. You can download the Zip directly from there, or you can download it from the main repository page, both will have the latest.

## Preparing the Code

1. Check the [Releases](https://github.com/kate-hall/alexa-icomfort/releases) tab for a new version!
2. [Download a Zip](https://github.com/kate-hall/alexa-icomfort/archive/master.zip) of this code repository to your computer.
2. Unzip the folder and use a text editor to open the file `index.js` inside the `src` folder.
3. Edit the [first line](https://github.com/kate-hall/alexa-icomfort/blob/master/src/iComfort.js#L1), putting your username and password for http://www.myicomfort.com inside the quotes. Example:
  * `global.auth = {username: "kate-hall", password: "myP@ssw0rd"};`
4. Save your changes and zip the contents of the `src` folder. Do NOT include the `src` folder itself, **just the contents**!

## Deploying the Code

1. Log into your [AWS](https://aws.amazon.com/) console.
2. Navigate to the [Lambda section](https://console.aws.amazon.com/lambda/) by searching for the service by name.
3. Click on your `iComfortLennoxAdapter` function.
4. On the **Code** tab:
  1. Click the **Code entry type** dropdown and select `Upload a .ZIP file`.
  2. Upload the Zip you created earlier as the **Function package**.
  3. Click **Save**.

## Reset your Alexa App Skill

For major releases with new functionality, you will need to remove and re-add your Alexa skill. [Releases](https://github.com/kate-hall/alexa-icomfort/releases) will be marked as `MAJOR.MINOR.PATCH` (so, moving from `v1.2` to `v1.3.1` will not require the App reset steps, but moving from `v1.3` to `v2.1` will).

1. Open your Alexa companion app, or visit http://alexa.amazon.com/.
2. Click the **Smart Home** tab (or, if in the app, click the hamburger menu icon (<img src="https://css-tricks.com/wp-content/uploads/2012/10/threelines.png" width="24">) and select **Smart Home**).
3. Scroll down to **Your Devices** and click the "Forget" link next to your thermostat.
4. Scroll up to **Your Smart Home Skills** and select "Disable" next to your `Lennox iComfort` skill.
5. Follow the instructions on [Enabling the Skill on Your Alexa](https://github.com/kate-hall/alexa-icomfort/wiki/Enabling-the-Skill-on-Your-Alexa) to re-enable your custom skill and re-discover your thermostat, new functionality included!

## Enjoy!

That's it! Your Skill is now up-to-date.