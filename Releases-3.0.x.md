## Versions 3.0.2 — July 15, 2023
* Fixes #546 image date creation/availability not presented in the right time zone
* Fixes appearance of unexpected albums after having moving an album
* Fixes a crash occurring when moving an album
* Fixes upload requests not always handled immediately
* Replaces the MGSwipeTableCell library with iOS 11+ UISwipeActionsConfiguration

## Versions 3.0.1 — July 2, 2023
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

## Versions 3.0 — June 27, 2023
* Fixes #297 by rewriting the cache management to improve the user experience and bring offline browsing,
* Fixes #511 by presenting photos and videos on an external display,
* Fixes #527 causing photos discarded from uploading to upload again when auto-upload is on,
* Fixes #538 causing auto-upload to restart from scratch after reinstalling the app,
