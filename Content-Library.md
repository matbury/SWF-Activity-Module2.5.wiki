The SWF Activity Module content library is located in /moodledata/repository/swf/content/ by default.

The Content Library is where learning content cartridges (LCCs) are stored and loaded by Flash apps deployed using the SWF Activity module. The SWF Activity Module provides a base URL to a proxy script, e.g.

* http://example.com/moodle/mod/swf/content.php/

to which the Flash app can append the relative paths to files in the LCCs, e.g.

* http://example.com/moodle/mod/swf/content.php/ + matbury/commonobjects/xml/common_objects.smil
* http://example.com/moodle/mod/swf/content.php/ + matbury/commonobjects/audio/book_its_a.mp3
* http://example.com/moodle/mod/swf/content.php/ + matbury/commonobjects/img/book.jpg

This means that LCCs can be zipped/backed up and restored or transferred from one Moodle installation to another and be quickly and easily deployed. A typical LCC library can contain many thousands of files or more and this approach makes managing content in and across Moodle installations faster and more efficient.

LCCs are web standards compliant and open format directory structures and multimedia files. As an example and for testing purposes, a Creative Commons licensed LCC, named Common objects, is provided with the module download.

Files stored in the content library are not imported into Moodle's main file repositories. This means that if you edit a file in /moodledata/repository/swf/content/, the changes will be reflected throughout the site in all instances of the SWF Activity Module that use it. Users' browser caches can be selectively overridden simply by adding a suffix query string to the file URL in the SMIL or XML file, e.g. (please omit the underscores):

* <_img src="commonobjects/mp3/my_sound.mp3" /_>

changes to

* <_img src="commonobjects/mp3/my_sound.mp3?nocache=1" /_>

and subsequent edits can be changed incrementally

* <_img src="commonobjects/mp3/my_edited_sound.mp3?nocache=2" /_>
* <_img src="commonobjects/mp3/my_edited_sound.mp3?nocache=3" /_>
* <_img src="commonobjects/mp3/my_edited_sound.mp3?nocache=4" /_>
* etc.

### Common Objects

The Common Objects LCC, follows the standard directory structure and contains a correctly formatted SMIL XML file that references the included multimedia files. The directory structure is as follows:

* /commonobjects/mp3/... (audio files)
* /commonobjects/pix/... (images)
* /commonobjects/xml/... (SMIL XML files)
* /commonobjects/licence.txt

When correctly placed in the Content Library, the SWF Activity Module instance form will automatically detect all the SMIL and other XML files and list them in a select list on the form. Here is an example of the correct positioning (replace [yournamespace] with a unique identifier string for you):

* /moodledata/repository/swf/content/[yournamespace]/commonobjects/

The SWF Activity Module instance form searches the directories like this, where * is a wild card, i.e. any directory or file name:

* /moodledata/repository/swf/content/*/*/xml/*.smil
* and
* /moodledata/repository/swf/content/*/*/xml/*.xml

Directories immediately under /moodledata/repository/swf/content/ should be unique namespaces [yournamespace] so that users can easily see who/where the LLCs are from. If you create your own LLCs, it's a good idea to use your website domain name as your unique namespace, e.g. /mysite/, /matbury/, or /moodle/. My domain name is matbury.com, therefore, if I create an LCC called "Giant Cats", I should put it in:

* /moodledata/repository/swf/content/matbury/giantcats/

And the SMIL files should be located in:

* /moodledata/repository/swf/content/matbury/giantcats/xml/giantcats.smil

If your domain name is example.com and you create an LCC called "Giant Cats", you should put it in:

* /moodledata/repository/swf/content/example/giantcats/

And the SMIL files should be located in:

* /moodledata/repository/swf/content/example/giantcats/xml/giantcats.smil

This way, you can see that you can avoid namespace conflicts and overwriting files by accident.