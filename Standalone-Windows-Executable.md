Some notes

1. (Updated, Oct 2018) Download the repo and unzip, and double-click GTFSManager.exe in the main program folder. It'll have an icon.

1. That's it, that should start the program! A dos box should open up giving console messages, and in a few seconds a new tab should open in your system's default web browser with the program loaded.

1. There will probably be a Windows Firewall popup. Click OK or cancel.. this program doesn't do any to-and-fro communication over internet, that's just a default question that comes up when a server is activated. (In our case we're creating a portable web server for the front-end and back-end partd of the program to communicate). It does need internet for loading the background tiles on web maps, but other than that the program can run without internet connection.

1. In case the browser that opened is Internet Explorer, please copy-paste the URL to Chrome or similar modern browser. There may be some compatibility issues with IE.

1. **Closing** : Simply closing the dos-box and the browser tab should be enough. You can also press Ctrl+C in the dos box, but it acts on it only when there is a change in page at the browser end (will process the command only when an API call is activated). Please help with this if you know.

1. We need **feedback** of how the program runs on different Windows systems. If you experience problems, please file an issue with details of your OS (windows version, 64bit or 32bit etc) and if possible give the output that came on the dos-box. (unlikely as it'll probably close itself when an error happens.. try opening command-prompt in the folder and run `GTFSManager.exe` )

1. Compatibility: This windows binary has been tested to work on a 32-bit Win7 Virtual OS ([from here](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)), and 64-bit Win10 laptops as of Oct 2018. See [this issue](https://github.com/WRI-Cities/static-GTFS-manager/issues/63) for details and latest updates.