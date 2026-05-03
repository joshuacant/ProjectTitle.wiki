Here is a list of user patches that modify the appearance or behavior of Project: Title. You can visit the [KOReader wiki article](https://github.com/koreader/koreader/wiki/User-patches#installation) for user patches to learn all about how they are created and used.

## Instructions
  * Create a `patches` folder inside your `koreader` folder. (Unless you already have one!)
  * Copy the user patch lua file into the `patches` folder. (Note: Do not rename them, the filename is important.)
  * Restart KOReader.

## Bundled user patches
These user patches are located in the `resources` folder that comes with the plugin.
  * `2-font-override.lua` This user patch sets the KOReader UI fonts to the sans-serif font that comes with the plugin, for a more consistent look. Make sure you have installed the fonts!
  * `2-nontouch-toolbar-fix.lua` This user patch is for older Kindle devices without a touchscreen. It enables using the arrow keys to access the icons in the toolbar (home, favorites, history, etc...). If you can't press "up" from the first book and enter the toolbar, try adding this patch to your device.

## No longer bundled user patches
  * `2-reader-footer-font-override.lua` This user patch is no longer included as KOReader now supports picking a custom footer font. You should remove it from your device.

## User Patches that work with Project: Title
Below is a link to a LOT of user patches that are compatible with Project: Title. Some require it, some work even if you're not using PT. Some of the patches are the links below are not compatible, so make sure you read the descriptions before downloading.
* Patches by me:
   * https://github.com/joshuacant/KOReader.patches
* Patches by @loeffner
   * https://github.com/loeffner/KOReader.patches
* Patches by @timoleistner
   * https://github.com/timoleistner/KOReader.patches
* Patches by @SeriousHornet
   * https://github.com/SeriousHornet/KOReader.patches
* Patches by @angelsangita
   * https://github.com/angelsangita/Koreader-Patches
* Patches by @whatsnewsisyphus
   * https://github.com/whatsnewsisyphus/koreader-patches
* Patches by @mallomar
   * [2-project-title-jpeg-filter.lua](https://gist.github.com/mallomar/22176237a7c72b585b802db83d67b38f) This user patch will hide jpg and jpeg files from the Library mode. You could also modify it to remove different file types as well!
   * [2-progress-bar-colors.lua](https://gist.github.com/mallomar/147bc13f90fee36df16c6896d0c79e67) This user patch changes the color of progress bars on full-color devices.
* Patches by @nahuelpucciarelli
   * https://github.com/nahuelpucciarelli/KOReader.patches 
* Patches by @rkram5424
   * https://github.com/rkram5424/KOReader.patches
* Patches by AnthonyGress
   * https://github.com/AnthonyGress/KOReader.patches
* Patches by @sebdelsol (Note: Some are compatible with Project: Title, but some aren't.)
  * https://github.com/sebdelsol/KOReader.patches
* Patches by @zenixlabs
  * https://github.com/zenixlabs/koreader-frankenpatches-public
* Patches by @jandamm
  * https://github.com/jandamm/KOReader.patches/
* Patches by @omer-faruq
  * https://github.com/omer-faruq/koreader-user-patches
* Patch by @hius07 and several other contributors
  * [2-BrowseByMetadata.lua](https://github.com/koreader/koreader/issues/8472) This user patch adds browsing by metatdata options; like author, title, series, keywords, etc.
* Patches by @Euphoriyy
  * https://github.com/Euphoriyy/KOReader.patches
* Patches by igarizio
   * https://github.com/igarizio/KOReader.patches
* Patches by de3sw2aq1
   * https://github.com/de3sw2aq1/koreader-patches

## Making your own user patch
A template is available here: [2-userpatch-template](https://github.com/joshuacant/ProjectTitle/blob/master/resources/2-userpatch-template.lua) to use as a starting point.

## Updating user patches to work with PT 3.8 and above
At or near the very bottom of the user patch file should be this line (or VERY similar):
```
userpatch.registerPatchPluginFunc("coverbrowser", patchCoverBrowser)
```
Change it to:
```
userpatch.registerPatchPluginFunc("projecttitle", patchCoverBrowser)
```
Only change the `"coverbrowser"` to `"projecttitle"` and leave everything else the same. Save the file and that's all.