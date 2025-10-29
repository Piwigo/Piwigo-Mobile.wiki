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