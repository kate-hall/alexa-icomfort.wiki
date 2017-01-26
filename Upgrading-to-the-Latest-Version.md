If you've already set up this Skill in our own Amazon Developer / AWS accounts, you can upgrade to the latest version by following these steps.

If you haven't set up this Smart Home Skill yet, start by visiting [the main page of this wiki](https://github.com/kate-hall/alexa-icomfort/wiki).

## Upgrading your Skill

New versions will be tracked on the [Releases](https://github.com/kate-hall/alexa-icomfort/releases) page. You can download the Zip directly from there (and see if a new version was released lately!), or you can download it from the main repository page, both will have the latest.

## Preparing the Code

1. Check the [Releases](https://github.com/kate-hall/alexa-icomfort/releases) tab for a new version!
2. [Download a Zip](https://github.com/kate-hall/alexa-icomfort/archive/master.zip) of this code repository to your computer.
2. Unzip the folder and use a text editor to open the file `iComfort.js` inside the `src` folder.
3. Edit the [first line](https://github.com/kate-hall/alexa-icomfort/blob/master/src/iComfort.js#L1), putting your username and password for http://www.myicomfort.com inside the quotes. Example:
  * `global.auth = {username: "kate-hall", password: "myP@ssw0rd"};`
4. Save your changes and zip the contents of the `src` folder. Do NOT include the `src` folder itself, just the contents!

## Deploying the Code

1. Log into your [AWS](https://aws.amazon.com/) console.
2. Navigate to the [Lambda section](https://console.aws.amazon.com/lambda/) by searching for the service by name.
3. Click on your `iComfortLennoxAdapter` function.
4. On the **Code** tab:
  1. Click the **Code entry type** dropdown and select `Upload a .ZIP file`.
  2. Upload the Zip you created earlier as the **Function package**.
  3. Click **Save**.

## Enjoy!

That's it! Your Skill is now up-to-date.