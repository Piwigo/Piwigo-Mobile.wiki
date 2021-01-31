For uploading videos to your Piwigo server with Piwigo Mobile, it is advised to install the [VideoJS](https://piwigo.org/ext/extension_view.php?eid=610) extension as explained [here](https://github.com/xbgmsharp/piwigo-videojs/wiki/How-to-add-videos).

Then, configure your server with the [LocalFiles Editor](https://piwigo.org/ext/extension_view.php?eid=144) extension so that it accepts video files (the list of accepted formats is shown in the Preferences page of Piwigo Mobile below the Logout button. You must logout to reload accepted formats.):

    /* VideoJS — to allow video files (remove formats not accepted by the server) */
    $conf['file_ext'] = array_merge($conf['picture_ext'],
                                    array('mp4', 'm4v', 'mkv', 'mpeg', 'avi', 'ogg', 'webm'));

Add this line to allow special characters in file names:

    /* VideoJS — to allow special characters in your video filename */
    $conf['sync_chars_regex'] = '/^[a-zA-Z0-9-_. ]+$/';

Add these lines to add metadata support:

    /* VideoJS — to add video metadata support */
    $conf['show_exif'] = true;
    $conf['show_exif_fields'] = array(
      'Make',
      'Model',
      'ExifVersion',
      'Software',
      'DateTimeOriginal',
      'FNumber',
      'ExposureBiasValue',
      'FILE;FileSize',
      'ExposureTime',
      'Flash',
      'ISOSpeedRatings',
      'FocalLength',
      'FocalLengthIn35mmFilm',
      'WhiteBalance',
      'ExposureMode',
      'MeteringMode',
      'ExposureProgram',
      'LightSource',
      'Contrast',
      'Saturation',
      'Sharpness',
      'bitrate',
      'channel',
      'date_creation',
      'display_aspect_ratio',
      'duration',
      'filesize',
      'format',
      'formatprofile',
      'codecid',
      'frame_rate',
      'latitude',
      'longitude',
      'make',
      'model',
      'playtime_seconds',
      'sampling_rate',
      'type',
      'resolution',
      'rotation',
      );    

If you can install `exiftool`, `ffmpeg`, `ffprobe` and/or `mediainfo`, provide the paths of the binaries as follows (if you cannot VideoJS will use a generic thumbnail):

    /* VideoJS — to gather metadata and produce thumbnails */
    // If we try to gather metadata for a video we use ffprobe or Exiftool or MediaInfo.
    // If "mediainfo" is not visible by the web user, you can define the full path of
    // the directory where "mediainfo" executable is.
    $conf['vjs_mediainfo_dir'] = '/srv/data/home/';
    $conf['vjs_exiftool_dir'] = '/srv/data/home/Image-ExifTool-11.11/';
    $conf['vjs_ffprobe_dir'] = '/srv/data/home/ffmpeg-4.0.2-64bit-static/';
    $conf['ffmpeg_dir'] = '/srv/data/home/ffmpeg-4.0.2-64bit-static/';

Playing video with Piwigo Mobile:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/master/Assets/Screenshots/Wiki/Video-Playing.PNG|alt=Video Playing]]

iOS devices record [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) or [H.264](https://en.wikipedia.org/wiki/H.264/MPEG-4_AVC) movies. The iOS app uploads these movies to Piwigo servers in MP4 format for compatibility with VideoJS (with the MP4 extension). You can then watch the movies stored on your server with the iOS app (streaming). You can also download and share MP4 movies with your iOS device.
***
Video presented with toolbar:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/master/Assets/Screenshots/Wiki/Video-PlayingToolbar.PNG|alt=Video with toolbar]]
***
Video thumbnail with play button:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/master/Assets/Screenshots/Wiki/Video-Thumbnail.PNG|alt=Video thumbnail with play button]]