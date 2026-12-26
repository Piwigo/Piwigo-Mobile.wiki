## Version 4.5.1 - 2026
- Info button of the image viewer: the panel now gathers the map, the metadata of the file and the properties stored by Piwigo. Select "File" or "Piwigo" to switch between them, and tap "Sync" to compare both and update the properties of the photo.
- On iPad, drag the grabber of this panel to change its height. The panel was also improved on foldable iPhones.
- Emojis are now supported in titles, descriptions, tags and file names when the server runs Piwigo 17 or later.

### Bug fixes

#### Albums and photos
- Fixes albums presented with missing photos when some of them were already in cache
- Fixes albums losing photos when the server returns fewer photos per page than requested
- Fixes photos remaining in albums when several accounts are used on the same server
- Keeps the tags and descriptions of photos when albums are refreshed

#### Editing
- Fixes error 403 returned by the server after replacing the file of a photo, e.g. when adding or adjusting its location

#### Login
- Fixes login with passwords containing emojis
- Stops saving incomplete server addresses, e.g. "https://https"

#### Community users
- Offers the same commands as the web interface
- Disables the editing and deletion of photos uploaded by other users
- Fixes the user ID being forgotten at login

#### Interface
- Keeps the buttons visible when the metadata panel is presented on unfolded iPhones
- Removes the "%@" displayed in some messages in Arabic and eleven other languages

## Version 4.5 - December 20, 2026
- Presents the photos on a map, grouped by place 
- Loads images metadata in the background when the device is charging and connected (to complete the map)
- Presents the metadata of photos, videos and PDF files, also from other apps with the new Metadata action
- Adds or adjusts the location of photos, one by one or several at once
- Syncs the title, author, date, description and tags of photos with the metadata of their files
- Requires Piwigo 13 or later
- Fixes bugs and improves the interface

## Version 4.4.3 - November 24, 2026
- Adapts the layout to resizable windows and foldable iPhones
- Adjusts tables and headers to screens with rounded corners
- Corrects the width of albums and the size of photo thumbnails
- Presents the Piwigo logo when sharing a link to an album
- Corrects the tags of photos and speeds up their import
- Fixes bugs and improves the interface

## Version 4.4.2 - September 27, 2026
- Adds Czech, Portuguese and Ukrainian translations
- Retries the transfers interrupted by a server error or an invalid response
- Fixes the migration of data stored by version 3.2 and earlier
- Corrects the number of photos presented in album footers
- Invites to update Piwigo servers older than version 16
- Hides the trash button when there are no JSON files to delete in logs
- Explains that logs cover the last 24 hours and localizes None
- Fixes crashes and improves the interface

## Version 4.4.1 - September 20, 2026
- Corrects the layout in Arabic and other right-to-left languages
- Applies the plural rules of each language to photo, album and tag counts
- Completes the Indonesian translation
- Fixes bugs and improves the interface

## Version 4.4 - September 7, 2026
###  New
- Adds commands for sharing private albums with people who do not have an account (requires the Share Album plugin)
- Adds commands for sharing the URLs of photos, videos and public albums
- Adds options to select what to upload from a Live Photo
- Presents share options, except for PDF, EPS and GIF files
- Adds access to the new on-line Piwigo documentation

### Improvements
- Scales the Piwigo URL of the login page with the Larger Text accessibility setting
- Prepares videos in awaited jobs so that background tasks never end mid-export
- Displays only the album option in the root album
- Speeds up the opening of the app and the display of albums
- Moves video controls to the video timeline
- Displays the number of pages contained by a PDF file
- Displays the upload-queue button in the children of the root album
- Suggests the "Rotate…" menu only when the rotateImage plugin is installed
- Invites admin users to install the rotateImage and shareAlbum plugins in Settings
- Better manages Community user's rights (better but not perfect due to a missing API)
- Corrects the count of albums stored in cache (was considering all users of the server)
- Improves translations

### Bug fixes
- Tone-maps HDR videos to SDR so that they are uploaded with correct colours
- Fixes slow-motion videos uploaded with unknown creation date
- Fixes app crashing when the original filename of a video is unknown
- Fixes app copying a video file while exporting it, which may lead to a corrupted uploaded file
- Fixes duplicate checkmarks, rebuilds the menu each time it is presented
- Fixes app not checking if the auto-upload destination album is a child of a deleted album
- Fixes the non-deletion of upload requests of photos uploaded to an album deleted from the web UI
- Fixes the position of the buttons in landscape mode when showing the first photo
- Fixes bugs leading to HUD not dismissed when swiping the share sheet away
- Fixes the progress ring of share sheet not progressing smoothly

## Version 4.3.1 - August 22, 2026
- Fixes memory leaks
- Fixes a crash occurring rarely when preparing uploads
- Fixes the rename file option of the Upload section in Settings which was not updated after a change

## Version 4.3 - August 1, 2026
### Improvements
- Shows menu with Select option instead of disabling the whole menu
- Refresh album data once a day in the background
- Suggests the "Delete after upload" option when photos/videos are shared from the Photos app
- Improves scroll performance
- Adds ability to upload PDF files stored in the clipboard
- Speeds up the appearance of the logs
- Adds data to logs and feedback mails
- Shows Pigolabs instead of author names

### Bug fixes
- Fixes created album not showing up
- Fixes image thumbnails not immediately displayed after upload
- Fixes upload manager not suggesting to delete uploaded photos when returning to the app
- Fixes freshly uploaded images presented with placeholder instead of correct image
- Fixes colour and starting value of upload progress bars
- Fixes the non-disappearance of the Clipboard row in some situations
- Fixes the non-application of the expiration date of the clipboard in some cases
- Fixes Upload Queue button not deleting failed upload requests immediately
- Fixes uploads not always resumed with the most appropriate foreground or background task
- Fixes a situation where the video preparation did end without reporting an error
- Fixes a bug preventing the conversion of some videos (e.g. slow-motion video)
- Fixes crashes occurring when trying to upload a photo stored in the clipboard

## Version 4.2.4 - July 1, 2026
- Fixes a bug allowing the presence of duplicate albums in cache
- Fixes the position of the cache selection view when the user does not have administrator rights
- Prevents albums from being selected when automatic download mode is enabled
- Removes automatic download requests from the queue when the option is disabled
- Replaces the maximum number of simultaneous transfers with the maximum number of simultaneous connections
- Dynamically changes the maximum number of simultaneous connections
- Corrects the error returned when attempting to download with an unknown password
- Logs the app out when API keys are not provided
- Fixes the issue where album properties were not updated during the download
- Fixes failures in background downloads in certain situations
- Returns logs in local time (instead of UTC)

## Version 4.2.3 - May 29, 2026
- Fixes an uploads issue encountered when 2FA is enabled
- Pauses downloads when the device needs to cool down
- Reduces the default number of simultaneous downloads to 2
- Prevents flickering in albums displayed with a description
- Improves the downloading of thumbnails in albums containing a large number of photos
- Limits the number of simultaneous thumbnail downloads to prevent server overload
- Fixes a crash that sometimes occurred when downloading thumbnails 

## Version 4.2.2 - May 24, 2026
- Fixed a bug related with the auto-upload option
- Improved translations

## Version 4.2.1 - May 9, 2026
Adds help pages explaining how to:
- show photos and videos on a TV or Mac
- format descriptions using HTML tags

## Version 4.2 - May 1, 2026
### New
- Improved translations
- Faster uploads and advanced upload options
- Continues uploads in the background after switching to another app
- Speeds up the presentation of albums stored on the device before upload
- Shares JSON data and logs in a file via AirDrop and groups logs by millisecond

### Bug fixes
- Fixes incomplete tag lists
- Fixes wrong thumbnail corners sometimes shown in the upload queue
- Fixes the flickering of the progress ring during exchanges with the server 
- Fixes the HUD appearance in the absence of button
- Fixes situations where failed uploads could not be resumed
- Fixes upload button not presented to 'generic' Community users
- Fixes app not dismissing HUD before displaying error when deleting an album
- Fixed an issue that prevented the download queue button icon from reappearing after power-saving mode was disabled
- Fixes a crash occurring when a Community user edits parameters
- Fixes a crash occurring when a Community user tries to select the Piwigo album for auto-uploads for the first time
- Fixes rare instances where server data did not appear in Settings
- Fixes rare instances where the number of upload requests was not up to date
- Fixes a crash occurring rarely when retrieving or sharing photos
- Does not suggest to delete device assets when there is none to delete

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