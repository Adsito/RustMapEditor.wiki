## Table of Contents
* [Server Settings](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Hosting-Custom-Maps#server-settings)
* [Map File](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Hosting-Custom-Maps#map-files)
* [Common Issues](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Hosting-Custom-Maps#common-issues)

### Server Settings
Custom maps need certain settings set on the server before it will be able to load.

Dedicated servers will have there own settings menus. Only server.levelurl should be set when hosting a custom map.
A common server settings batch file for a custom map server might look like this. Dedicated servers will have slightly different configs. The mandatory fields for a batch file are below.


      RustDedicated.exe -batchmode 
      server.port 28016 
      server.hostname "Your Server Name Here" ^
      rcon.port 28017 ^
      rcon.password 12345` ^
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

If a player already has a mapfile with the same name downloaded, no attempt will be made to download the servers version of the map. Try and keep this in mind when hosting a map. Conflicting names are the main cause of the checksum error when joining a custom map.

### Common Issues

