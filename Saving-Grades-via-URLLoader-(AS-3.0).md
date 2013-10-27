### Introduction ###
This page describes how Actionscript 3.0 developers can include code in learning applications that sends grades to Moodle's grade book via the SWF Activity Module scripts/gradeupdate.php script.
### Requirements ###
* The SWF Activity Module com.matbury.sam.data package installed in your Actionscript 3.0 class path

The following SWF Activity Module instance parameters, on the "Editing SWF" page, should be left at their default values:
* Allow Script Access = all
* Allow Networking = sameDomain
### Example code ###

		import flash.events.Event;
		import flash.events.IEventDispatcher;
		import flash.events.IOErrorEvent;
		import flash.events.MouseEvent;
		import flash.events.SecurityErrorEvent;
		import flash.net.URLLoader;
		import flash.net.URLRequest;
		import flash.net.URLRequestMethod;
		import flash.net.URLVariables;
		import com.matbury.sam.data.FlashVars;
		
		public class GradeupdateExample extends Sprite {
		
		private var _loader:URLLoader;
		
		public function GradeupdateExample() {
			FlashVars.vars = this.root.loaderInfo.parameters; // Get FlashVars
			sendURLVars();
		}
		
		/**
		 * Workaround for servers with PHP 5.4+ installed (Where AmfPHP 1.9 doesn't work)
		 */
		private function sendURLVars():void {
			_loader = new URLLoader();
			configureListeners(_loader);
			var url:String = FlashVars.gradeupdate;
			//var url:String = "scripts/grade.php";
			var request:URLRequest = new URLRequest(url);
			var vars:URLVariables = new URLVariables();
			vars.instance = FlashVars.instance;
			vars.swfid = FlashVars.swfid;
			vars.rawgrade = 100; // Grade %
			vars.feedbackformat = 360; // Elapsed time in seconds
			vars.feedback = "This is some example feedback text.";
			request.data = vars;
			request.method = URLRequestMethod.POST;
			try {
				_loader.load(request);
			} catch (e:Error) {
				// Inform user, e.g. "\n" + e.name + ", " + e.message;
			}
		}
		
		private function configureListeners(dispatcher:IEventDispatcher):void {
			dispatcher.addEventListener(Event.COMPLETE, complete);
			dispatcher.addEventListener(SecurityErrorEvent.SECURITY_ERROR, securityError);
			dispatcher.addEventListener(IOErrorEvent.IO_ERROR, ioError);
		}
		
		private function removeListeners(dispatcher:IEventDispatcher):void {
			dispatcher.removeEventListener(Event.COMPLETE, complete);
			dispatcher.removeEventListener(SecurityErrorEvent.SECURITY_ERROR, securityError);
			dispatcher.removeEventListener(IOErrorEvent.IO_ERROR, ioError);
		}
		
		private function complete(event:Event):void {
			var loader:URLLoader = URLLoader(event.target);
			removeListeners(loader);
			// Inform user, e.g. "\n loader.data: " + loader.data;
		}
		
		private function ioError(event:IOErrorEvent):void {
			var loader:URLLoader = URLLoader(event.target);
			removeListeners(loader);
			// Inform user, e.g. "\n IOError: " + event.text);
		}
		
		private function securityError(event:SecurityErrorEvent):void {
			var loader:URLLoader = URLLoader(event.target);
			removeListeners(loader);
			// Inform user, e.g. "\n SecurityError: " + event.text);
		}
		}
		}