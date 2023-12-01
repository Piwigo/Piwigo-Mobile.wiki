## Versions 2.12.7 — December 19, 2022
* Fixes #528 by only setting the required parameters
* Fixes crash occurring when retrieving the email contained in a certificate
* Improves translations

## Versions 2.12.6 — November 21, 2022
* Fixes crash due to wrong index determination
* Fixes crash occurring when self is nil
* Fixes rare crash occurring when calling reloginAnRetry() and didProgress is false

## Versions 2.12.5 — August 26, 2022
* Fixes the impossibility to return to Settings after having killed and restarted the app when the default album is not the root album
* Fixes back button undefined or non-properly set after scene restoration or when album data was changed on the server
* Fixes a rare crash occurring when re-logging in in the background.

## Versions 2.12.4 — August 16, 2022
* Removes superfluous line feed at the end of (HTML encoded) photo descriptions
* Fixes colour of image description after rotation of device
* Fixes album descriptions not displayed in album list
* Fixes a crash occurring when logging out
* Fixes a crash occurring when an email address cannot be retrieved from a certificate
* Improves the management of the video player

## Versions 2.12.3 — August 7, 2022
* Fixes a crash occurring in some circumstances when resuming upload operations.

## Versions 2.12.2 — August 2, 2022
* Decodes HTML encoded descriptions of albums and photos
* Adds help view showing how to jump back to a parent album
* Changes icon used to display help views
* Improves session management
* Improves multitasking use on iPad
* Fixes a crash occurring on iOS 9-12 when displaying the upload request queue
* Fixes upload manager not skip photos deleted from the Photo Library
* Fixes album description text view not very accessible before uploading

## Version 2.12.1 — July 10, 2022
* Fixes a crash occurring on iOS 9-13 when changing tags allocated to photos
* Fixes a rare crash occurring when album data are unknown
* Fixes correction of photo URLs

## Version 2.12.0 — July 3, 2022
* Adds a search bar for selecting tags faster
* Fixes rare crash occurring when uploading photos/videos
* Fixes potential existence of duplicates after upload
* Improves the management of tags in the persistent database
* Routines related with the display of albums and photos/videos, including favorites, best rated, most visited, tagged and recent ones translated into Swift.
