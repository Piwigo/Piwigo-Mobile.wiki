## Version 4.2 - May 1, 2026
### New
- improved translations
- faster uploads and advanced upload options
- continues uploads in the background after switching to another app
- speeds up the presentation of albums stored on the device before upload
- shares JSON data and logs in a file via AirDrop and groups logs by millisecond

### Bug fixes
- fixes incomplete tag lists
- fixes wrong thumbnail corners sometimes shown in the upload queue
- fixes the flickering of the progress ring during exchanges with the server 
- fixes the HUD appearance in the absence of button
- fixes situations where failed uploads could not be resumed
- fixes upload button not presented to 'generic' Community users
- fixes app not dismissing HUD before displaying error when deleting an album
- fixed an issue that prevented the download queue button icon from reappearing after power-saving mode was disabled
- fixes a crash occurring when a Community user edits parameters
- fixes a crash occurring when a Community user tries to select the Piwigo album for auto-uploads for the first time
- fixes rare instances where server data did not appear in Settings
- fixes rare instances where the number of upload requests was not up to date
- fixes a crash occurring rarely when retrieving or sharing photos
- does not suggest to delete device assets when there is none to delete

## Version 4.1.4 - March 25, 2026
Fixes a crash occurring when:
- finalising the edition of parameters
- trying to edit an image description as Community user
- trying to select the Piwigo album for auto-uploads for the first time

## Version 4.1.3 - December 20, 2025
- Piwigo 16 compatibility:
    - Adds 3xLarge and 4xLarge derivatives
    - Manages multi-language album and image descriptions
- Changes icon shown in upload queue button when an issue is encountered
- Fixes undefined preview image size in rare occasions
- Fixes a crash occurring when fetching image data from the server
- Fixes a few translations (regression)

## Version 4.1.2 - December 12, 2025
- Adds support for API keys (requires Piwigo 16.1)
- Improves rendering on iOS 26 and support for Larger Text.
- Improves and adds translations
- Improves error management

## Version 4.1.1 - November 11, 2025
- Fixes video player issues on iOS 26
- Fixes some views not presented correctly on iPadOS 26
- Fixes the colour of some titles and button contents on iOS 26
- Fixes the return to a wrong album thumbnail in some situations
- Fixes the progress bar that is not hidden on the external screen when the PDF download is complete
- Fixes a regression where the tag list is not updated when editing image properties
- Fixes situations where non-uploaded images are presented as already uploaded
- Fixes upload queue button not always hidden at the end of a series of uploads

## Version 4.1 — October 29, 2025
- Brings support for Larger Text
- Adds help menu in album views

### Improvements
- Improves app icon in dark mode
- Improves contrast in headers of image collections and settings
- Displays What's New in Piwigo

### Bug fixes
- Fixes a crash occurring when resuming uploads
- Fixes long-press on back button not showing titles of parent albums
- Fixes the impossibility to select the root album as default album
- Fixes the colour of symbols presented upon an album swipe on iOS 18

## Version 4.0 — September 15, 2025
- Compatibility with iOS 26
- JPEG XL format support (requires iOS 18.2)

### Improvements
- Stops animating a refresh after a force refresh when the app is already being fetching data
- Replaces deprecated code
- Prepares the migration to Swift 6