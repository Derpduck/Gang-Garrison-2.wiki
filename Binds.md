## Binds  
Binds allow you to assign a console command to a keyboard key, much like binds in the source engine.  
_Syntax: bind <KEY> <COMMAND>_  
Previously only typeable keys could be bound, however since v3 all non-character keyboard keys supported by Game Maker can be bound with a different syntax found here:  
### [link]  
  
Unbind commands with the "unbind" command.  
_Syntax: unbind <KEY>_  
  
List all binds with the "binds" command.  
_Syntax: binds_  
  
### Useful bindable commands:  
Teleport self (host)  
* execute with(Character){global.myself.object.x=mouse_x;global.myself.object.y=mouse_y}  
Teleport all players (host)  
* execute with(Character){x=mouse_x;y=mouse_y}