The server manager includes 2 settings editors. One for ServerGameSettings.json and one for ServerHostSettings.json. Most (if not all) values should have a description on the text next to the value. Just hover over it to see the information. If it's your first time running a server, the game won't use any of these and will use the default ones in `VRisingServer_Data\StreamingAssets\Settings\`.

**Do not change these files!** Create your own from scratch using the editors and put them in your worlds save folder. That way they won't be overwritten by an update. If you have any from before you can load them in the editor by clicking `File > Load`.

The Game Settings Editor includes presets from the game that you can load by clicking Presets at the top. If you want to load another preset after loading one you have to restart the editor.


***


You can also set up auto load on files so that they are automatically loaded when you open the editors. These settings can be found in the `Manager Settings` under `Editors`. Below is an example of a properly set up auto load. This is for a save named 'world1' using the standard `Save Folder` `C:\Users\YOURUSERNAME\AppData\LocalLow\Stunlock Studios\VRisingServer`.

![EditorSettingsExample](https://raw.githubusercontent.com/Lacyway/V-Rising-Server-Manager/master/Resources/wiki/wiki2.png)


***


When you are done editing the files, save them to your world save folder. The manager will automatically detect these folders for you if you have everything set up according to the first guide. This folder will not exist if you have not started the server at least once, so make sure that you do.