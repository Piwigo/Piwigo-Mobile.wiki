## Version 3.2.5 — February 16, 2025
### Improvements
* Brings a much smoother album scrolling
* Displays the progress when fetching data of an album of more than 200 photos
* Improves the download of thumbnails in an album
* Constrains album/image footers so that they do not exceed the width of the view
* Displays album/image placeholders until images are loaded and scaled
* Does not display "No album in your Piwigo…" in Search mode
* Displays "Clearing the cache" instead of "Loading…" when clearing a cache

### Bug fixes
* Corrects the number of Best rated/Most visited photos that is sometimes wrong
* Fixes crashs occurring from time to time when updating the content of an album
* Fixes a crash happening when the app fails to retrieve image data
* Fixes a crash occurring sometimes when updating the history log of the server
* Fixes situations where an album is emptied after fetching data from the server
* Fixes a crash occurring right before displaying an album
* Fixes absence of space between album and image collections
* Fixes situations where the list of Most visited photos is incomplete
* Fixes rare situations where the thumbnail of a photo is not displayed
* Fixes small album updates issues
* Fixes rotation issues mostly due to server latency

## Version 3.2.4 — January 30, 2025
### Improvements
* Only upload missing chunks when re-uploading a photo/video
* Reduces issues encountered with server having limited resources
* Auto-starts playing a video and repeats playing in a loop

### Bug fixes
* Fixes the animation of the upload queue during uploads
* Fixes the unexpected halt of the upload manager after a long series of uploads
* Fixes an issue sometimes preventing the display of album thumbnails
* Fixes a situation where the number of recent albums displayed could exceed the limit set by the user
* Reduces memory footprint when playing several videos

## Version 3.2.3 — October 17, 2024
* Fixes thumbnails and photos appearing blurred in some circumstances.
* Fixes creation dates offset by the time zone and daylight saving time (iOS 18)
* Fixes memory leaks

## Version 3.2.2 — September 12, 2024
* Introduces dark and tinted iOS 18 icons.

### Album viewing new features:
* Re-enables Manual Order sort option (regression)
* Displays the number of selected photos in navigation bar
* Adds Add Photos action to the context menu presented below an album that was long pressed
* Adds Share, Favorite/Unfavorite, Select, Deselect and Delete actions to the context menu presented below a photo that was long pressed

### Management of device photos before upload:
* Adds an option to delete selections of photos/videos stored in the device
* Adds an upload action to the context menu presented below a photo already uploaded that was long pressed if re-uploading is allowed
* The upload action of the context menu presented below a photo that was long pressed now presents upload options
* Thumbnails of photos stored in the clipboard can now also be long-pressed to get a larger preview with a context menu
* Speeds up the preparation of the image collection by caching some elements

### Bug fixes
* Fixes app trying to produce thumbnails of size greater than that of the image
* Fixes a crash occurring on iPad when trying to share a photo from a context menu
* Fixes a crash occurring when trying to share too many photos/videos
* Fixes a crash occurring when adding a tag to a photo stored in the clipboard before upload
* Fixes selection management during a share/favorite/unfavorite action called from a contextual menu
* Fixes the number of photos appearing twice at the bottom of the root album
* Fixes the Select button not hidden when there is no image to upload
* Fixes the wrong date range of image groups when the number of images is greater than 20.
* Fixes photo selections becoming incorrect when switching from date descending to ascending order
* Fixes the non-download of high-resolution shared iCloud photos after a long press on the thumbnail
* Fixes wrong placeholder shown when images are not loaded yet

## Version 3.2.1 — July 29, 2024
* Adds an option for displaying albums without descriptions
* Long-press an album w/o description to rename, move or delete it

### Bug fixes
* fixes a crash occurring when cancelling a search
* fixes a crash occurring when updating an album/image collection view
* fixes date range of image groups when the number of images is greater than 20
* fixes header of image group presented empty after loading data for the first time
* fixes upload manager not starting new activities in some circumstances
* fixes a bug where the day/week/month/none segmentedController is hidden when the none option is chosen on iOS 12-13.
* fixes search album content not updated when images are not grouped on iOS 12 -13

## Version 3.2 — July 14, 2024
* Timeline view by day, week or month with [select] buttons
* Photo default sorting option of the web UI
* On-the-fly photo sorting options
* Rotation of uploaded photos
* 'Most visited' and 'Best rated' albums limited to 100 photos (was unlimited)
* Troubleshooting section in the Settings page

### Bug fixes
* Fixes date management issue encountered when the user adopts AM/PM instead of 24-hour time setting.
* Fixes second image deletion followed by a return to the album view.
* Fixes a crash occurring sometimes when updating album data.