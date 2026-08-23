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