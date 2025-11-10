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
