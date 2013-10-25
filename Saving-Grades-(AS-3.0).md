**Important**: Please note that the AmfPHP gateway interface currently only works with PHP 5.3 (2013-10-25). I'm currently working on upgrading the AmfPHP gateway to the latest version, which works with PHP 5.4+ but there are unresolved issues with Moodle not instantiating the $USER object.
### Introduction ###
This page describes how Actionscript 3.0 developers can include code in learning applications that sends grades to Moodle's grade book via the SWF Activity Module API.
### Requirements ###
* The SWF Activity Module com.matbury.sam.data package installed in your Actionscript 3.0 class path

The following SWF Activity Module instance parameters, on the "Editing SWF" page, should be left at their default values:
* Allow Script Access = all
* Allow Networking = sameDomain

**Please note**: The AMFPHP service scripts are designed for production servers. They follow Moodle's capabilities and permissions and therefore only work with users that are logged in and Flash apps that are deployed with all the correct parameters and paths suppled either by the SWF Activity Module or some other means. In other words, you can't successfully call the AMFPHP service scripts from the Flash IDE.
### Example code ###v

	import com.matbury.sam.data.FlashVars;
	import com.matbury.sam.data.Amf;

		private var _amf:Amf;

		private function sendGrade():void {
			_amf = new Amf(); // create Flash Remoting API object
			_amf.addEventListener(Amf.GOT_DATA, gotDataHandler); // listen for server response
			_amf.addEventListener(Amf.FAULT, faultHandler); // listen for server fault
			var completed:int = updateScore();
			var obj:Object = new Object(); // create an object to hold data sent to the server
			obj.feedback = Lang.COMPLETED + " " + completed + " images in " + _tries + " tries."; // (String) optional
			obj.feedbackformat = _clock.seconds; // (int) elapsed time in seconds
			obj.gateway = FlashVars.gateway; // (String) AMFPHP gateway URL
			obj.instance = FlashVars.instance; // (int) Moodle instance ID
			obj.rawgrade = Math.floor(_length / _tries * 100); // (Number) grade, normally 0 - 100 but depends on grade book settings
			obj.servicefunction = "Grades.amf_grade_update"; // (String) ClassName.method_name
			obj.swfid = FlashVars.swfid; // (int) activity ID
			_amf.getObject(obj); // send the data to the server
		}
		
		// Connection to AMFPHP succeeded
		// Manage returned data and inform user
		private function gotDataHandler(event:Event):void {
			// Clean up listeners
			_amf.removeEventListener(Amf.GOT_DATA, gotDataHandler);
			_amf.removeEventListener(Amf.FAULT, faultHandler);
			// Check if grade was sent successfully
			try {
				switch(_amf.obj.result) {
					//
					case "SUCCESS":
					_um.addMessage(Lang.GRADE_SENT);
					break;
					//
					case "NO_PERMISSION":
					_um.addMessage(_amf.obj.message);
					break;
					//
					default:
					_um.addMessage("Unknown error.");
				}
			} catch(e:Error) {
				_um.addMessage(Lang.GRADE_UNKNOWN + "\n" + Lang.PHP_VERSION_ERROR);
			}
			addChild(_um);
		}
		
		// Display server errors
		private function faultHandler(event:Event):void {
			// clean up listeners
			_amf.removeEventListener(Amf.GOT_DATA, gotDataHandler);
			_amf.removeEventListener(Amf.FAULT, faultHandler);
			var msg:String = Lang.ERROR;
			for(var s:String in _amf.obj.info) { // trace out returned data
				msg += "\n" + s + "=" + _amf.obj.info[s];
			}
			_um.addMessage(msg);
		}
