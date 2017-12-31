## RCON
RCON, or Remote Console, allows authenticated players to send certain console commands to be executed on the server, allowing server hosts to have effective admins on their server and control over server functions when the host is unavailable.  
  
### How to use RCON
There are two main ways to use RCON:  
* Players use a known password to login as an RCON
* Server host manually adds a player as an RCON  
  
RCON can be enabled/disabled in `Mod Options > Host Tab > RCON Enabled`. It can also be enabled/disabled by entering `rcon toggle` in console.  
All commands sent by RCON will be printed to the host's console, along with the name of the player that sent it.
  
**Password**  
First, a password must be set by the host. This can be done in:  
`Mod Options > Host Tab > RCON Password`  
Or by entering into console:  
`rcon password PASSWORD`  
Using the console command does not save the password permanently.  
  
A player that knows this password can "login" to RCON by entering in console:  
`rcon login PASSWORD`  
  
**Adding/Removing RCON Manually**  
`rcon add PLAYER`  
`rcon remove PLAYER`  

Once registered as an RCON, simply use commands in the console as normal as if you were the host and valid commands will be sent to the server.  

### RCON Commands
* classlimit
* end
* forcestart
* hurt
* kick
* kill
* lock
* map
* message
* mute
* password
* reset
* scramble
* slots
* tban
* team
* time
* unmute