Here is a list of user patches that modify the appearance or behavior of Project: Title. You can visit the [KOReader wiki article](https://github.com/koreader/koreader/wiki/User-patches#installation) for user patches to learn all about how they are created and used.

## Instructions
  * Create a `patches` folder inside your `koreader` folder. (Unless you already have one!)
  * Copy the user patch lua file into the `patches` folder. (Note: Do not rename them, the filename is important.)
  * Restart KOReader.

## Bundled user patches
These user patches are located in the `resources` folder that comes with the plugin.
  * `2-font-override.lua` This user patch sets the KOReader UI fonts to the sans-serif font that comes with the plugin, for a more consistent look. Make sure you have installed the fonts!
  * `2-reader-footer-font-override.lua` This user patch sets the KOReader "Status Bar" (Footer) font to the serif font that comes with the plugin. Make sure you have installed the fonts!

## User Patches for Project: Title only
These user patches don't come with the plugin, but you can download them at the links below.
* [2-disable-unread-progressbars](https://github.com/joshuacant/KOReader.patches/blob/main/2-disable-unread-progressbars.lua) This user patch hides progress bars in Cover Grid when the book has not been opened yet.
* [2-menutext-overrides.lua](https://github.com/joshuacant/KOReader.patches/blob/main/2-menutext-overrides.lua) This user patch modifies filenames, primarily folders (but also regular files). It replaces underscores with spaces and moves the common English articles (the, a, an) from the end of the filename back to the start. e.g. A folder named `Frog_Bucket,_The` would appear as `The Frog Bucket`.
* [2-project-title-jpeg-filter.lua](https://gist.github.com/mallomar/22176237a7c72b585b802db83d67b38f) This user patch will hide jpg and jpeg files from the Library mode. You could also modify it to remove different file types as well! (This user patch was contributed by @mallomar)
* [2-progress-bar-colors.lua](https://gist.github.com/mallomar/147bc13f90fee36df16c6896d0c79e67) This user patch changes the color of progress bars on full-color devices. (This user patch was contributed by @mallomar)

## General User Patches that work with Project: Title
These user patches are not written with this plugin in mind, but I put in extra effort to make sure they are compatible.
* [2-BrowseByMetadata.lua](https://github.com/koreader/koreader/issues/8472) This user patch adds browsing by metatdata options, like author, title, series, keywords, etc.
* [2-browser-folder-cover.lua](https://github.com/sebdelsol/KOReader.patches/blob/main/2-browser-folder-cover.lua) This user patch has a LOT more options for customizing the icons that appear for folders.

## Making your own user patch
A template is available here: [2-userpatch-template](https://github.com/joshuacant/ProjectTitle/blob/master/resources/2-userpatch-template.lua) to use as a starting point.