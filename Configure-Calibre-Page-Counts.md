# Install Plugin
These steps require the following: You have Calibre installed and a library already set up for your books. Please seek another guide to the basics of using Calibre if you need assistance.

* Click Preferences, then "Plugins" and "Get New Plugins"
* In the "Filter by name" box type "count"
* Click on "Count Pages" by Grant Drake and click "Install" and agree to any prompts that follow, including restarting Calibre. Details about this plugin can be [found here](https://github.com/kiwidude68/calibre_plugins/tree/main/count_pages).

# Configure Plugin
* Configure column for page count data exactly as follows (CaSe MaTTerS!)
* Click Preferences, then "Interface" and "Add your own columns". Click on `+` button, enter the following, leaving the other boxes empty.
> > > | Field | Value | Comments |
> > > | ----- | ----- | -------- |
> > > | Lookup name: | pages | Mandatory
> > > | Column heading: | Pages | Mandatory
> > > | Column type: | `Integers` | Mandatory
> > > | Formatting: | `{0:,d}` | Mandatory
* Restart Calibre when prompted.
* Click Preferences, then "Plugins", "User interface action", "Count Pages", "Customize plugin"
* Set "#pages (Pages)" as the Page count Custom column. For Algorithm you may read [more details here](https://github.com/kiwidude68/calibre_plugins/wiki/Count-Pages#page-count-options). I like using "Custom (Chars Per Page)" with a number between 2300 and 2900, which matches the range of various hardcover books I own.

# Scan Books for Page Counts
* Scan a book or two for page count by right clicking and going to the "Count Pages" sub-menu. Update the counts, and verify numbers are appearing in the new column, and that the numbers make sense. Books aren't normally 7 or 83,000 pages long, so if you see strange numbers here, check your Count Pages plugin settings.
* Send books to your device and verify that the progress bars appear as expected. Progress bars show different lengths for books up to 750 pages, and then show an indicator that the book is so large the progress bar was shortened to fit the space available.

# Optional (for Faster Book Loading in KOReader)
The default method for obtaining these Calibre plugin page counts on your device is by looking inside the EPUB file for the OPF metadata file that Calibre modifies to include custom columns. This could be slow on some devices. A faster method is to include the page count at the end of the filename when syncing or sending the file to your device.

* After following the steps above, locate the "Save Template" for your device. It is probably in one of the two locations below. There are others but they are less common, such as the per-device config for user-defined USB devices.
* Go to Preferences, "Saving Books To Disk" OR Preferences, "Sending Books to Device"
* In the "Save template" text box you should see some text already. Leave that in place and add ` P({#pages})` exactly to the end. There must be a space between the end of the existing string and the P.
* Now when you copy/sync books to your device the filename will have text like ` P(263)` added to the end, where the number is the page count from the plugin. 

# Troubleshooting