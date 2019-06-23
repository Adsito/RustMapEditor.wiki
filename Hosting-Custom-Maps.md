# Table of Contents
* [Server Settings](#server-settings)
* [Map File](#map-files)
* [Common Issues](#common-issues)

[Video of the topic](https://youtu.be/5uVE9XPhLq4)

### Server Settings
Custom maps need certain settings set on the server before it will be able to load.

Dedicated servers will have there own settings menus. Only server.levelurl should be set when hosting a custom map.
All other level related settings should be removed.

A common server settings batch file for a custom map server might look like this. Dedicated servers will have slightly different configs. The mandatory fields for a batch file are below.


      RustDedicated.exe -batchmode 
      server.port 28016 
      server.hostname "Your Server Name Here" ^
      rcon.port 28017 ^
      rcon.password 12345 ^
      rcon.web 1 ^
      server.description "Server description here" ^
      server.maxplayers 100 ^
      server.levelurl www.examplewebsite.com/yourmap9.map ^
      autoupdate ^
      backup

### Map Files
Map Files are saved with the .map file extension.

Map Files need to be hosted on a public server with direct download and a public url. It is important that this file be accessible the entire time the server is active, as any new player joining that does not already have the map downloaded will not be able to join. 

Custom map files are always distributed by the server that the map is uploaded on and never by the rust server.

If a player already has a mapfile with the same name downloaded, no attempt will be made to download the servers version of the map. Try and keep this in mind when hosting a map. Conflicting names are the main cause of the File Mismatch error when joining a custom map.

## Common Issues
* ### World File Mismatch

If you get a FileMismatch error that means you already have the file but it doesn't match the one on the server. 
To delete the copy of the map on your PC just open console in game by hitting F1 and look for the map file name it was trying to download. Then find it in this directory "C:\Program Files (x86)\Steam\steamapps\common\Rust\maps" and delete it. If you're still getting this error that means the server already has the map but it doesn't match the one being downloaded from the website.

* ### Server Doesn't Download Map

A server can only download a map from a url that has direct download enabled. To check this isn't the case, try pasting the url into your browser, if a map does not automatically download or needs the user to press a button on the webpage to download, this is not considered a direct download link and the server will be unable to download the map.

For locally hosted servers make sure that you have the direct path directory correct.

* ### Server Gets Stuck On Loading Map

If a server hangs when trying to load a map for the first time, it usually indicates that either the ocean patrol path being generated for the CargoShip is running into issues, or the map file itself has been corrupted.
It's recommended to try and load the map without the ocean patrol path being generated to see if it is causing the issues.

The commands to disable OceanPatrolPaths are:

     baseboat.generate_paths false
     cargoship.event_enabled false    
