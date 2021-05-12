⚠️ You will need to uninstall any previous `homebridge-ewelink-*` plugins before installation. I would also recommend clearing the accessory cache if you had a previous `homebridge-ewelink-*` plugin installed.

## 1. Install

### Homebridge UI & HOOBS

Simply go to the 'Plugins' page, search `homebridge-ewelink` and click 'Install'.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i homebridge-ewelink -g
```

## 2. Configure

If you use the Homebridge UI or HOOBS then a configuration screen will appear after installing the plugin where you can enter your eWeLink credentials.

**Please use your main eWeLink credentials**, this is different from other plugins where it was advised to use a 'shared' eWeLink account.

Please see the [[Configuration]] page for JSON configuration templates and other optional settings.

## 3. Restart

And voila your eWeLink devices *should* be added to your Homebridge/HOOBS instance.