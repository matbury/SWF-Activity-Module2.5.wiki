### Compatibility with Moodle 1.9

The SWF Activity Module for Moodle 2.5+ is not backwardly compatible with the SWF Activity Module for Moodle 1.9. They should be regarded as entirely different and separate projects. Additionally, the SWF Activity Module for Moodle 2.5+ incorporates some of the functions of the Media Player module for Moodle 1.9. Therefore, we can regard the SWF Activity Module for Moodle 2.5+ as:

SWF Activity Module + Media Player (for Moodle 1.9) = SWF Activity Module (for Moodle 2.5+)

If you upgrade a Moodle 1.9 installation to Moodle 2.x, you should first uninstall the SWF Activity Module. All instances will be lost anyway and the data might cause problems or leave unwanted database entries during the upgrade.

### Compatibility with Flash applications

Flash applications that were developed for the SWF Activity Module for Moodle 1.9, with a few exceptions, should work correctly in the SWF Activity Module for Moodle 2.5+. The main exceptions are if the Flash applications save files, e.g. webcam images and microphone recordings, to the course files directories, which no longer exist in Moodle 2.5+. It is possible to make these work again but they may need some modifications.