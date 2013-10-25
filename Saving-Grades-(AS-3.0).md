**Important**: Please note that the AmfPHP gateway interface currently only works with PHP 5.3 (2013-10-25). I'm currently working on upgrading the AmfPHP gateway to the latest version, which works with PHP 5.4+ but there are unresolved issues with Moodle not instantiating the $USER object.
### Introduction ###
This page describes how Actionscript 3.0 developers can include code in learning applications that sends grades to Moodle's grade book via the SWF Activity Module API.
### Requirements ###
* The SWF Activity Module com.matbury.sam.data package installed in your Actionscript 3.0 class path 
The following SWF Activity Module instance parameters, on the "Editing SWF" page, should be left at their default values:
* Allow Script Access = all
* Allow Networking = sameDomain

**Please note**: The AMFPHP service scripts are designed for production servers. They follow Moodle's capabilities and permissions and therefore only work with users that are logged in and Flash apps that are deployed with all the correct parameters and paths suppled either by the SWF Activity Module or some other means. In other words, you can't successfully call the AMFPHP service scripts from the Flash IDE. 