# Using Project: Title with Nightly KOReader builds

_"Why doesn't your plugin work with nightly KOReader builds?"_

This question comes up somewhat frequently, so I'm going to put the answer here.

The reason is simple. Project: Title is fairly unusual for a KOReader plugin and as more changes are added into the nightly version of KOReader eventually the plugin will break and cause a crash loop. It could work fine one day and the next you couldn't even open KOReader anymore. I think it would be very poor form on our part to just let that happen when we can prevent it. It is better to have the plugin not load than to lock someone out of using KOReader at all until they can get to a PC and either remove the plugin or downgrade KOReader.

_"But I don't care, I want to."_

If you know what you're doing and accept the possible consequences: After copying the plugin folder to your device, open `main.lua` in a text editor and find the following code near the top:

```
local version_unsafe = true
if (cv_int == safe_version) then
    version_unsafe = false
else
```

Change that first line to:

`local version_unsafe = false`

and don't change anything else. Now Project: Title will load no matter what version of KOReader you have installed. Please do not open issues if you run into problems after doing this. We only support this plugin on the specific versions of KOReader we've tested against.

***
***
***

# Future Method
This method is coming in the next release of Project: Title. Use the steps above for now.

On your device, inside the KOReader folder (the same folder where you found the `plugins`, `fonts`, and `icons` folders) there is another folder named `settings`. Inside that `settings` folder create a file with this exact name (all lowercase):

`pt-skipversioncheck.txt`

The contents of the file do not matter and you can leave it completely empty.

As long as that file is on your device, Project: Title will try loading into any version of KOReader.

Removing the file will restore the version check and the the plugin will only load into the single approved version for that release.