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
