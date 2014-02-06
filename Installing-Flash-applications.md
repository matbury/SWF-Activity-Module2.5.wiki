The Flash applications directory is normally located in:

* **/moodledata/repository/swf/apps/**

To install new applications, upload them to this directory via FTP. They will be automatically listed on the SWF Activity Module instance form.

### Included Flash apps

By default, the following Flash applications are included with the SWF Activity Module:

* **/moodledata/repository/swf/apps/concept_map.swf** (Not yet working in Moodle 2.5+)
* **/moodle/mod/swf/apps/player.swf** ([JW Media Player](http://www.longtailvideo.com/jw-player/))
* **/moodle/mod/swf/apps/preloader.swf** (Loads and displays self-contained Flash learning content. Can also send grades to Moodle's grade book)
* **/moodle/mod/swf/apps/StrobeMediaPlayback.swf** ([Strobe Media Playback](http://sourceforge.net/projects/smp.adobe/) is a free and open source, extensible video and multimedia player with lots of functions and features)

### Do not install Flash content here

The **/moodle/mod/swf/apps/** and **/moodledata/repository/swf/apps/** directories for dynamic data driven applications only. If you want to deploy Flash animations, self-contained (i.e. a single SWF file) presentations or activities, etc., use the preloader.swf app and upload (via FTP) the content to the appropriate content files directories in **/moodledata/repository/swf/content/**