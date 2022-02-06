To create a lobby on the server do:
```lua
LOBBY = require("LÖBBY")

lobby_name = LOBBY:createLobby(gamestate,clientList,configs) --Configs is a table
```
Configs include:
>*  lobbyID[string] (autosets to os.clock() if ommited)

At the moment LÖBBY doesn't have it's own request connect feature for the client right now. Instead you can use sock
```lua
server:on("requestConnect",function(data,client)
   lobby_name:addClient(client) --Needs updating
end)


