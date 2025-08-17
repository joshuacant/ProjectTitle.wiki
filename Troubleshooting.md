# Troubleshooting
Read the suggestions below, but if the plugin still is not even showing up on your device (and you are sure you're not running a nightly version of KOReader) then please open an issue and share as much as you can, including a crash.log if available on your device. 

## Existing install suddenly stops working
* Did you just update KOReader? The new version is probably not compatible with the version of this plugin you installed. Look at the releases section of this github repo to see if we have released a new version of the plugin that matches the version of KOReader you're now running.
* Did you recently move or remove files from your device? Run through the install steps again and make sure the icons and fonts are still present, and in the right locations.

## New install not working
If you eject your device after following the install steps and the plugin doesn't show up, try the following:
* Please make sure you disabled "Cover browser" in the first step. This plugin will disable itself automatically if Cover Browser is ever enabled. 
* Check to make sure the fonts and icons are in the right location. This plugin will disable itself automatically if these necessary files aren't found in the expected location.

If the above steps did not help: 
* On your device look in the KOReader folder for a file named `crash.log` and open it in any text editor. Near the bottom, look for `therefore refusing to load Project: Title` and look at the lines above for the reason why.
* If the reason is `Version not safe` then make sure you're using the matching KOReader version for the release you downloaded. If you are running KOReader nightly versions view this page for additional steps: [[Use With Nightly KOReader Builds]]
