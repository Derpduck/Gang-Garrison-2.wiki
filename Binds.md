## Binds  
Binds allow you to assign a console command to a keyboard key, much like binds in the source engine.  
**Syntax:** `bind KEY COMMAND`  
Previously only typeable keys could be bound, however since v3 all non-character keyboard keys supported by Game Maker can be bound with a different syntax found here:
### [Special Key Binds](https://github.com/Derpduck/Gang-Garrison-2/wiki/Special-Key-Binds)  
  
Unbind commands with the "unbind" command.  
**Syntax:** `unbind KEY`  
  
List all binds with the "binds" command.  
**Syntax:** `binds`  
To bring up the special key binds wiki page in-game, append `list` to the end of this command.  
  
### Useful bindable commands:  
Teleport self (host)  
* `execute with(Character){global.myself.object.x=mouse_x;global.myself.object.y=mouse_y}`  
  
Teleport all players (host)  
* `execute with(Character){x=mouse_x;y=mouse_y}`