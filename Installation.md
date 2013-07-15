There are 3 main stages to installing the SWF Activity Module:

1. Create a File system repository
1. Install the AMFPHP interface and services
1. Install the SWF Activity Module

### 1. Create a File system repository

1. Via FTP, create or upload a directory at /moodledata/repository/swfcontent/
1. Login to Moodle as an admin
1. Go to Site administration > Plugins > Repositories > Manage repositories
1. Check that File system is "enabled and visible"
1. In File system, go to "Settings" and "Create a repository instance"
1. Select "swfcontent" from the list, give it a name, and save it
1. That's it!

A creative commons licensed multimedia learning content cartridge is supplied for testing and as an example to get you started. To install it:

* Via FTP, upload the /commonobjects/ directory and all its contents to /moodledata/repository/swfcontent/mmlcc/ so that the path is /moodledata/repository/swfcontent/mmlcc/commonobjects/

For further details about file system repositories see: [File system repository - MoodleDocs](http://docs.moodle.org/25/en/File_system_repository)

### 2. Install the AMFPHP interface and services

1. Via FTP, upload the /amfphp/ directory and all its contents to /moodle/lib/ so that the path is /moodle/lib/amfphp/
1. That's it!

### 3. Install the SWF Activity Module

1. Via FTP, upload the /swf/ directory and all its contents to /moodle/mod/ so that the path is /moodle/mod/swf/
1. Login as an administrator
1. Go to Site administration > Notifications and the module will install
1. You be taken to Site administration > Plugins > Activity modules > SWF
1. Click save
1. That's it!

For further information about installing activity modules in Moodle see: [Installing add-ons - MoodleDocs](http://docs.moodle.org/25/en/Installing_add-ons)