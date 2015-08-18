### Choosing video to play
1. Create or edit an instance of the SWF Activity Module in the desired course page.
1. In the SWF Activity Module instance editing page, scroll down to the section **Video, Flash Content, and Playlists**
1. Either select the desired video or playlist from the **Repository File** list, or copy and paste the full video URL, e.g. `https://www.youtube.com/watch?v=mkkNjyOrpmo`, into the **Full URL** text box.
1. Click Save.
1. That's it!

### Uploading videos to moodledata
To make videos and playlists available in the **Repository File** dropdown list, they must be uploaded to the correct directories. Video files and playlists can be uploaded to the SWF Activity Module moodledata directory with an FTP client. You must have FTP access on the server in order to do this. The default directory is:

`/moodledata/repository/swf/content/video/` + [namespace]/ + [videofilename.ext]

Examples:

`/moodledata/repository/swf/content/video/matbury/xml_tutorial.mp4`

`/moodledata/repository/swf/content/video/johnsmith/myVideo.flv`

`/moodledata/repository/swf/content/video/moodleschoolorg/my_video_playlist.m3u`

The SWF Activity Module instance form will automatically scan the directories in `/moodledata/repository/swf/content/video/*/*.*` and add them to the video file dropdown list so that you can select them for playback easily (* is a wildcard which can be any directory, file name, or file extension).