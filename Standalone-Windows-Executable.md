Some notes

1. Download the latest `GTFS-Manager-Windows-vxxx.zip` from [Releases section](https://github.com/WRI-Cities/static-GTFS-manager/releases/) and unzip it on your system. Get into the folder created.

1. Double-click on the shortcut "GTFS-Manager".

1. That's it, that should start the program! A dos box should open up giving status messages, and in a few seconds a new tab should open in your system's default web browser with the program loaded.

1. There will probably be a Windows Firewall popup. Just click cancel.. this program doesn't intend to do anything over the internet apart from loading the web map background tiles.

1. In case the browser that opened is Internet Explorer, please copy-paste the URL to Chrome or similar modern browser. There may be some compatibility issues with IE.

1. **Closing** : Simply closing the dos-box and the browser tab should be enough. You can also press Ctrl+C in the dos box, but it acts on it only when there is a change in page at the browser end (will process the command only when an API call is activated). Please help with this if you know.

1. We need **feedback** of how the program runs on different Windows systems. If you experience problems, please file an issue with details of your OS (windows version, 64bit or 32bit etc) and if possible give the output that came on the dos-box. (unlikely as it'll probably close itself when an error happens.. try opening command-prompt in the folder and run `dist\GTFSManager\GTFSManager.exe` )

1. This works on **64-bit** Windows systems, Win7 and above. Support for older 32-bit versions isn't provided yet; we could give it a shot if there are enough requests, or we encourage a developer working on python3 from a 32-bit windows OS to try compiling it (as a binary for that version needs to be created from that OS). See [issue #63](https://github.com/WRI-Cities/static-GTFS-manager/issues/) for details.