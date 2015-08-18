### Uploading videos to moodledata
Video files and playlists can be uploaded to the SWF Activity Module moodledata directory with an FTP client. You must have FTP access on the server in order to do this. The default directory is:

`/moodledata/repository/swf/content/video/` + [namespace]/ + [videofilename.ext]

Examples:

`/moodledata/repository/swf/content/video/matbury/xml_tutorial.mp4`

`/moodledata/repository/swf/content/video/johnsmith/myVideo.flv`

`/moodledata/repository/swf/content/video/moodleschoolorg/my_video_playlist.m3u`

The SWF Activity Module instance form will automatically scan the directories in `/moodledata/repository/swf/content/video/*/*.*` and add them to the video file dropdown list so that you can select them for playback easily (* is a wildcard which can be any directory, file name, or file extension).