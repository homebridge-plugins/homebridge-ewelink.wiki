Logs are fundamental to reduce the time to understand what is happening, and without them it might be impossible to help.
In some cases thorough logging is required, this guide explains how to enable <code>debug</code> and <code>debugReqRes</code> in the package settings.

> **Please note that some logs might contain confidential information, so BEFORE sharing a log it is recommended that you read it and remove all sensitive data like: usernames, passwords, etc.**

> **Extended logging should only be used for troubleshooting, please disable both options changing them to false after your are done.**

### The easy way
1. Load the plugin configuration page and turn on the following options:<br>
![](https://user-images.githubusercontent.com/19376392/90904918-cad09e00-e3a5-11ea-8e3f-b8873d43766c.png)

### Step by step: update the configuration file directly
1. Load http://homebridge.local/config (the url might be different depending on how it was installed)
2. BACKUP your config by clicking on the backup button <br>
![](https://user-images.githubusercontent.com/19376392/90903135-e470e600-e3a3-11ea-9af2-05717a932c58.png)
3. Find the <code>"name": "eWeLink"</code> in the config file
4. Add the following lines just below it:<br>
<code>"debug": false,</code><br>
<code>"debugReqRes": false,</code>
5. It should look like this:<br>
![](https://user-images.githubusercontent.com/19376392/90903486-5fd29780-e3a4-11ea-94e2-bc82362a4f7e.png)

