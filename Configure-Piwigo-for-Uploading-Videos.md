For uploading videos to your Piwigo server with Piwigo Mobile, it is advised to install the [VideoJS](https://piwigo.org/ext/extension_view.php?eid=610) extension as explained [here](https://github.com/xbgmsharp/piwigo-videojs/wiki/How-to-add-videos).

Then, configure your server with the [LocalFiles Editor](https://piwigo.org/ext/extension_view.php?eid=144) extension so that it accepts video files. [It is highly recommended to not add the MOV format which is supported by a very few web browsers](https://caniuse.com/?search=video%20format). To check that the Piwigo Mobile app accepts the new formats, look at the list of accepted formats shown in the Preferences page below the Logout button (please logout to reload accepted formats after changing settings on the server):

    /* File extensions — to allow video and other file types */
    $conf['file_ext'] = array_merge(
    $conf['picture_ext'],
        array('heic','tif','tiff','mp4','m4v','mpg','ogg','ogv','webm','webmv')
    );
    $conf['graphics_library'] = 'ext_imagick';
    $conf['upload_form_all_types'] = true;

    /* File names — to allow special characters */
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
    // Install ffprobe or Exiftool or MediaInfo to extract metadata and produce thumbnails.
    // Provide the full path of the executables if this is necessary.
    // Replace the paths shown in the below example for your configuration:
    $conf['vjs_mediainfo_dir'] = '/srv/data/home/';
    $conf['vjs_exiftool_dir'] = '/srv/data/home/Image-ExifTool-11.11/';
    $conf['vjs_ffprobe_dir'] = '/srv/data/home/ffmpeg-4.0.2-64bit-static/';
    $conf['ffmpeg_dir'] = '/srv/data/home/ffmpeg-4.0.2-64bit-static/';

Playing video with Piwigo Mobile:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/791754f4a1cd177a24938e76cc4840a6b54ea992/Assets/Images%20-%20Wiki/Video-Playing.PNG|alt=Video Playing]]

iOS devices record [HEVC](https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding) or [H.264](https://en.wikipedia.org/wiki/H.264/MPEG-4_AVC) movies. The iOS app converts and uploads these movies to Piwigo servers in MP4 format for compatibility with VideoJS and web servers. You can then watch the movies stored on your server with the iOS app (streaming). You can also download and share MP4 movies with your iOS device.
***
Video presented with toolbar:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/791754f4a1cd177a24938e76cc4840a6b54ea992/Assets/Images%20-%20Wiki/Video-PlayingToolbar.PNG|alt=Video with toolbar]]
***
Video thumbnail with play button:
[[https://github.com/Piwigo/Piwigo-Mobile/blob/791754f4a1cd177a24938e76cc4840a6b54ea992/Assets/Images%20-%20Wiki/Video-Thumbnail.PNG|alt=Video thumbnail with play button]]