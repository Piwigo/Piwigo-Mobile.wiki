For uploading and downloading videos with Piwigo Mobile, you must first install the "VideoJS" extension as explained [here](https://github.com/xbgmsharp/piwigo-videojs/wiki/How-to-add-videos).

iOS devices record H.264 movies (files with .MOV extension). The iOS app uploads these movies to Piwigo Servers in MP4 format for compatibility with VideoJS. You can then watch the movies stored on your server with the iOS app (streaming). You can also download MP4 movies with your iOS device. They are stored in the Photos app.

If you encounter an issue at the end of uploads, please try to apply the fix we have proposed in this [pull request](https://github.com/Piwigo/Piwigo/pull/756) and report an issue if that does not solve your problem.