Here are some of the common errors you may experience with the plugin and how to resolve.

## Web Socket Error 406

Entries in the log may be displayed as:

* `WS login failed as Unknown WS parameters received { "error": 406... }`
* `WS unknown command received { "error": 406... }`

This is an authentication issue which can happen in a number of circumstances, for example:

* Running multiple instances of Homebridge with the same eWeLink credentials
* Logging into the eWeLink app on another phone with your credentials

To resolve:

* Make sure you only have one instance of Homebridge running with the eWeLink plugin configured
* Try logging out of the eWeLink app on all mobile devices, then logging into the app on your main phone and restarting Homebridge

