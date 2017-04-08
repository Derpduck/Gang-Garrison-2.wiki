## Binds  
Binds allow you to assign a console command to a keyboard key, much like binds in the source engine.  
**Syntax:** _bind <KEY> <COMMAND>_  
Previously only typeable keys could be bound, however since v3 all non-character keyboard keys supported by Game Maker can be bound with a different syntax found here:  
### [link]  
  
Unbind commands with the "unbind" command.  
**Syntax:** _unbind <KEY>_  
  
List all binds with the "binds" command.  
**Syntax:** _binds_  
  
### Useful bindable commands:  
Teleport self (host)  
* execute with(Character){global.myself.object.x=mouse_x;global.myself.object.y=mouse_y}  
Teleport all players (host)  
* execute with(Character){x=mouse_x;y=mouse_y}