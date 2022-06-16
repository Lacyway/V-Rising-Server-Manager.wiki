Start by downloading the latest [release](https://github.com/Lacyway/V-Rising-Server-Manager/releases).
Once the download is finished extract the contents of the .zip file to any directory. I would recommend a solid structure of your folders so that it will become easier to manage the server.

In the below example I will extract the files to `C:\GameServers\VSM`, it should then look like as follows:
![Folder](https://raw.githubusercontent.com/Lacyway/V-Rising-Server-Manager/master/Resources/wiki/wiki6.png)

Start the application with `VRisingServerManager.exe`. You will be in the main menu of the application. Start by clicking `Manager Settings` on the right.
![MainApp](https://raw.githubusercontent.com/Lacyway/V-Rising-Server-Manager/master/Resources/mainwindow.png)


***


Set up the `Server Folder`, `Save Folder` and `Log Folder`. The standard values are just a suggestion and is not required. If you have an already existing installation of the V Rising Dedicated Server you can point the `Server Folder` to that directory. Once you run the first update it will detect the `VRisingServer.exe` and just run an update instead of install.

**Extra Note**: The `Save Folder` needs to be the root folder of your saves. If you have used the dedicated server before without setting a data path yourself it will most likely be `C:\Users\YOURUSERNAME\AppData\LocalLow\Stunlock Studios\VRisingServer`. The game then looks for the subfolders `\Saves\v1` for the world you defined, or creates those folders and the world.

* Verify Updates runs a validation of the game files after every update. This also overwrites the adminlist.txt and banlist.txt, but the application makes sure to create a backup before and then putting them back in.
* Auto-Update scans for updates at a set interval by running SteamCMD and parsing the information it can get from the steam database as accurately as it can. Send Message sends a message through RCON to all users warning them that an update is about to happen and then waits 5 minutes before running the update. This requires RCON enabled and configured under the RCON Console in the main menu.

![AppSettings](https://raw.githubusercontent.com/Lacyway/V-Rising-Server-Manager/master/Resources/wiki/wiki1.png)


***


Click `Save` when you are done and then click `Update Game Server` and let it run once. Once SteamCMD is done you can set up a `Server Name` and `Save Name` under `Server Launch Settings`. If you have an existing save and have pointed the `Save Folder` to the correct location you can use the same save (or 'world') name.

When you are ready, proceed to [Settings Editor](https://github.com/Lacyway/V-Rising-Server-Manager/wiki/Settings-Editor).