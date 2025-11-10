## Version 2.12.7 — December 19, 2022
* Fixes #528 by only setting the required parameters
* Fixes crash occurring when retrieving the email contained in a certificate
* Improves translations

## Version 2.12.6 — November 21, 2022
* Fixes crash due to wrong index determination
* Fixes crash occurring when self is nil
* Fixes rare crash occurring when calling reloginAnRetry() and didProgress is false

## Version 2.12.5 — August 26, 2022
* Fixes the impossibility to return to Settings after having killed and restarted the app when the default album is not the root album
* Fixes back button undefined or non-properly set after scene restoration or when album data was changed on the server
* Fixes a rare crash occurring when re-logging in in the background.

## Version 2.12.4 — August 16, 2022
* Removes superfluous line feed at the end of (HTML encoded) photo descriptions
* Fixes colour of image description after rotation of device
* Fixes album descriptions not displayed in album list
* Fixes a crash occurring when logging out
* Fixes a crash occurring when an email address cannot be retrieved from a certificate
* Improves the management of the video player

## Version 2.12.3 — August 7, 2022
* Fixes a crash occurring in some circumstances when resuming upload operations.

## Version 2.12.2 — August 2, 2022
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

## Version 2.12 — July 3, 2022
* Adds a search bar for selecting tags faster
* Fixes rare crash occurring when uploading photos/videos
* Fixes potential existence of duplicates after upload
* Improves the management of tags in the persistent database
* Routines related with the display of albums and photos/videos, including favorites, best rated, most visited, tagged and recent ones translated into Swift.

## Version 2.11.2 — June 21, 2022
* Fixes a compatibility issue with the Community plugin

## Version 2.11.1 — June 12, 2022
* Fixes album thumbnail URLs not retrieved correctly when they contain spaces, etc.

## Version 2.11 — June 11, 2022
* Adds an option for re-uploading photos and videos
* Adds an option for re-uploading photos and videos
* Fixes rare crashes occurring when changing tags, selecting photos to upload, playing a video, displaying the upload queue
* Code modernization
* Bug fixes

## Version 2.10 — May 20, 2022
* Adds App Lock, a feature for hiding your albums behind Face ID, Touch ID and a passcode
* Ability to clear the clipboard after a delay for protecting your privacy
* Returns to the last viewed album when the app was terminated (e.g. by iOS)
* Better manage the multitasking mode on iPadOS
* Fixes error returned when the Piwigo server is configured with 'original_url_protection' of images
* Fixes crash occurring when the passcode is not yet defined
* Fixes [+] button not shown after restoring the root album view
* Fixes Face ID requesting device password after failure instead of passcode
* Fixes app requiring passcode after disabling app-lock and killing the app

## Version 2.9.5 — March 7, 2022
* Bug fixes
* Code modernization

## Version 2.9.4 — February 23, 2022
* Bug fixes
* Code modernization

## Version 2.9.3 — February 11, 2022
* Double tap to zoom in and out photos
* Minor bug fixes and improvements of the interface
* Code modernization

## Version 2.9.2 — January 24, 2022
* Bug fixes
* Code modernization

## Version 2.9.1 — January 20, 2022
* Highlights albums updated recently
* Minor bug fixes and improvements of the interface

## Version 2.9 — January 9, 2022
* Displays photo/video descriptions in preview mode
* Minor bug fixes and improvements of the interface

## Version 2.8.2 — November 26, 2021
* Enables Community users to upload in the background and auto-upload photos and videos
* Fixes a compatibility issue with Piwigo 12
* Minor bug fixes and improvements of the interface

## Version 2.8.1 — November 9, 2021
* Bug fixes

## Version 2.8 — October 23, 2021
* Add and remove photos and videos from your favorites
* Minor bug fixes and improvements of the interface

## Version 2.7.2 — September 20, 2021
* iOS 15 compatibility
* Minor bug fixes and improvements of the interface
* Code modernization

## Version 2.7.1 — September 1, 2021
* Minor bug fixes and improvements of the interface
* Improved translations

## Version 2.7 — August 12, 2021
* Auto upload photos and videos
* Improved photo and video downsizing options
* Minor bug fixes and improvements of the interface
* Code modernization

## Version 2.6.4 - May 18, 2021
* Minor bug fixes and improvements of the interface

## Version 2.6.3 — May 11, 2021
* Bug fixes

## Version 2.6.2 — May 3, 2021
* Allows some Community users to create tags
* Fixes a compatibility issue with Piwigo 11
* Minor bug fixes and improvements of the interface
* Code modernization

## Version 2.6.1 — March 19, 2021
* Fixes the attribution of tags to a selection of photos
* Redesigned Appearance settings
* Improves background uploading reliability
* Minor bug fixes and improvements of the interface

## Version 2.6 — March 3, 2021
* Paste/upload photos and videos from clipboard
* Fixes a compatibility issue with Piwigo 11
* Minor bug fixes and improvements of the interface
