## Version 3.5.1 — August 23, 2025
- Adds a "Go To Page" button to the toolbar when viewing a PDF file

### Bug fixes
- Fixes the display of a photo collection not sorted by date on iOS 12
- Fixes a bug leading to an incomplete toolbar after device rotation while playing a video
- Fixes a crash occurring after enabling/disabling the Low Power mode when the Upload queue or Photo Library albums are displayed.

## Version 3.5 — August 18, 2025
- Adds PDF file management
- Adds "Go To Album…" command
- Makes URLs clickable in album and image descriptions

### Improvements
- Stops showing unknown creation date when editing image parameters
- Adopts posted date when creation date is unknown before sharing files
- Improves translation

### Bug fixes
- Fixes image orientation lost before upload
- Fixes a bug leading to non up-to-date menus
- Fixes crash occurring when displaying the description
- Fixes scale and position of PDF content after device rotation
- Fixes PDF reader not updating the description after edition of properties

## Version 3.4.1 — July 26, 2025
- Adds Home screen quick actions to immediately see favorites or recent photos
- Improves translations

### Improvements
- Migrate strings to string catalogs
- Improves compatibility with Swift 6

### Bug fixes
- Resets the list of albums being fetched so that the next session can refetch album data
- Fixes previewed image position and size on iPad in non-fullscreen mode
- Fixes scenes not all closed during a logout on iPad
- Fixes crashes introduced by the migrations to string catalogs and Swift 6

## Version 3.4 — June 29, 2025
- Dark and tinted app icons
- Options for modifying file names before upload
- "Wi-Fi Only" option hidden on devices without cellular
- Say "Siri, upload my photos to Piwigo" to add recent photos to the upload queue (requires Auto-Upload)

### Improvements
- Selects automatically an available album thumbnail size
- Adopts the Piwigo orange tint colour in the Mail compose view of [Contact Us]
- Improves the size and position of the What's New view
- Updates help views with actual views and modern iPhone
- Improves the presentation of the Help views in landscape mode
- Persistent storage prepared for managing user groups in a near future

### Bug fixes
- Fixes unset image date management
- Fixes albums not updated after enabling/disabling the display of album descriptions
- Fixes a bug leading to a situation where an upload request is deleted after refusing to delete the uploaded image

## Version 3.3.2 — April 16, 2025
- Fixes a crash occurring when trying to delete an image from a contextual menu
- Fixes a crash occurring when executing the Auto-Upload shortcut when the database requires migration
- Fixes album title and back button not always displayed correctly
- Fixes a bug preventing from fetching album data after a logout/login
- Adds UploadManager logs (to be shared with us when encountering issues)
- Improves some translations

## Version 3.3.1 — March 27, 2025
### Improvements
- Adds video auto-play and loop options to the Settings page
- Synchronises the "recent period" parameter for admin users

### Bug fixes
- Fixes a crash occurring after a migration when trying to pursue uploads
- Fixes a login failure encountered when the password contains a ampersand.

## Version 3.3 — March 21, 2025
### Improvements
- Copies and moves a selection of photos much more quickly
- Corrects photo and video sharing rights management
- Detects when a photo has been modified by another app (when displayed full screen)
- Improved display and management of database migrations
- Provides data migration error logs in Settings / Logs to help reporting issues (if any)
- Displays HUD during logout so that the user knows what's happening
- Updates the database for future releases

### Bug fixes
- Fixes photo rotation in full screen mode on iPad
- Fixes a bug in the management of recently used albums
- Fixes cells not properly re-configured after image rotation on iPad
- Fixes calls on a background thread that should be made on the main thread
- Fixes favorite icon not shown/hidden after changing favorite status
- Fixes favorite icon of thumbnails not updated in all opened albums
- Fixes a crash occurring during database migration while a bckg task is scheduled
- Fixes a crash occurring on iPad when sharing logs
- Fixes a crash occurring when killing the app during a data migration
- Updates all views during a migration, restores them or presents the login view after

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

## Version 3.1.4 — February 27, 2024
* Fixes a crash occurring on iOS 12

## Version 3.1.3 — February 11, 2024
* Bug fixes

## Version 3.1.2 — February 1, 2024
* Requests Piwigo server update if necessary
* Bug fixes

## Version 3.1.1 — December 1, 2023
* Fixes #257 i.e. updates server statistics (requires Piwigo 14)
* Fixes #560 a crash occurring when accessing a Piwigo for the first time with "IP:port"
* Fixes a rare crash occurring when checking the user session
* Improved translations

## Version 3.1 — November 20, 2023
* Fixes #544 by allowing swiping down or pinching a photo or video to return to the album
* Pinch to look closer to videos (as for photos)
* Watch a video stored on your Piwigo while you use other apps
* Play/pause and mute/unmute video playback (PiP mode)
* Play automatically videos stored in cache (requires to be watched fully once)
* Displays current time in video controls
* Adds option for deleting the upload data cache and chunks manually
* Displays a warning in the upload queue button when the upload manager is on hold
* Moves "Share private metadata" settings to the "Privacy" section
* Swipe through photos/videos of an album when watching them on an external screen
* Fixes #552 by displaying privacy levels in the same order as on the web UI
* Fixes #556 by improving photo preview resolution
* Hides status bar in landscape mode on iPhone on iOS 12-13
* Fixes albums presented with favorite icon for guest
* Fixes app not returning to album after deleting last image
* Fixes video description not hidden with navigation bar
* Fixes #534 i.e. failed video uploads growing disk usage outside of Piwigo cache
* Fixes issues raised by Xcode 15
* Fixes messages displayed before deleting videos
* Fixes a crash sometimes occurring when launching the app
* Fixes a rare crash occurring when starting uploading photos
* Fixes a crash occurring when the user closes the app during a database migration
* Fixes a crash occurring when upload rights have been removed by the admin
* Fixes a crash occurring at launch when a photo has been deleted with the web UI

## Version 3.0.2 — July 15, 2023
* Fixes #546 image date creation/availability not presented in the right time zone
* Fixes appearance of unexpected albums after having moving an album
* Fixes a crash occurring when moving an album
* Fixes upload requests not always handled immediately
* Replaces the MGSwipeTableCell library with iOS 11+ UISwipeActionsConfiguration

## Version 3.0.1 — July 2, 2023
* Fixes #542 inability to present correctly more than 256 tags
* Fixes #540 non-dismissing of search bar when returning to photo properties view
* Fixes #541 author name presented as "NSNotFound"
* Fixes deletion of smart albums after fetching albums in root
* Fixes non-update of photo selection after album content refresh
* Fixes management of association of tags to images
* Fixes refresh wheel not removed once first album data are received
* Fixes sending corrupted video files when sharing
* Fixes potential crash occurring when copying/moving photos to another album
* Fixes crash sometimes occurring when setting an album thumbnail

## Version 3.0 — June 27, 2023
* Fixes #297 by rewriting the cache management to improve the user experience and bring offline browsing,
* Fixes #511 by presenting photos and videos on an external display,
* Fixes #527 causing photos discarded from uploading to upload again when auto-upload is on,
* Fixes #538 causing auto-upload to restart from scratch after reinstalling the app,
