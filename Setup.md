To load the library do:
```lua

LOBBY = require "LÖBBY"
```
To finish setting up, setup your sock.lua server/client
```lua
sock = require "sock" --Not included in LÖBBY library

--if script is client
client = sock.newClient("localhost",port) 
--else if script is server
server = sock.newServer

LOBBY(client) 
--or
LOBBY(server)
```
# F