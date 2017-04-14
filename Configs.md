## Configs  
Configs are files that define game settings for a server, such as respawn time, capture limits and maximum players.  
These files can be loaded by the server host or by clients on the server at any time to easily change settings for whatever mode the server is being used for.  
  
Settings:  
* Name
* Ready-Up Enabled
* Time Limit
* Respawn Time
* Capture Limit
* Arena Win Limit
* Deathmatch Kill Limit
* ADCP Stopwatch Mode Enabled
* Minimum Players Per Team
* Maximum Players Per Team
* Med Cabinets Enabled
* Spawn Doors Enabled
* Classlimits
  
### How To Create Configs  
By default, the mod comes with a selection of configs stored in the [/Configs/](https://github.com/Derpduck/Gang-Garrison-2/tree/ES-Mod/Configs) folder.  
  
You can create new configs though the wizard in-game by going to:  
`Main Menu > Mod Options > Configs tab > New Config`  
  
This cannot be done while in a server to avoid freezing the game for long periods of time while making a config.  
Configs can be manually created, simply by copying and editing an existing config. Just ensure the file name matches the name of the config, or you may not be able to load it.  
  
### How To Load Configs  
* In-Game or on the Main Menu `Mod Options > Configs tab > Load Config`, then type the name of the config you wish to load.
* `load` console command (host and RCON).
* `!forceload` chat command (host and RCON). This will instantly load a config.
* `!load` chat command. This will create a vote in which any player on the server can decide if that config is loaded or not.

**Config Voting**  
Once a valid config is selected with the `!load` command, a vote is opened in which any player on the server can cast a vote for the config to be loaded or not. A majority is required for the vote to pass. The vote will last for 30 seconds by default, however the host can change this from the _Host Options Menu_.  
   
`!y` Casts a vote for yes, load the config.  
`!n` Casts a vote for no, do not load the config.  
`!cancel` / `!c` Allows the host or RCON to cancel an open vote at any time.  
  
Config voting can be disabled entirely by the host from the _Host Options Menu_.