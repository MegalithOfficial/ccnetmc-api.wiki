## Providers
Modules is based on Providers. These are:
* Nations
* Players
* Server
* Sieges
* Towns

## Nations Provider:
### api.nations.getNation(name, { server: "Nations" });
Get's speficic Nation data in server.
* Option server: String
* Option name: String
> Returns Object

### api.nations.getAllNations({ server: "Nations" });
Get's all of Nations in server.
* Option server: String
> Returns Array

### api.nations.getJoinableNations({ server: "Nations" });
Gets all Joinable Nations.
* Option server: String
> Returns Array

## Player Provider:

### api.player.getPlayer(name, { server: "Nations" });
Get's player data.
* Option server: String
* Option name: String
> Returns Object

### api.player.getOnlinePlayers(includeResidentInfo = true, { server: "Nations" });
Get's all of Online players
* Option server: String
* Option includeResidentInfo: Boolean Default -> true
> Returns Object

### api.player.getResidents({ server: "Nations" });
Get all of Towns Residents.
* Option server: String
> Returns Object

### api.player.getAllPlayers({ server: "Nations" });
Get's all of players.
* Option server: String
> Returns Object

### api.player.getPlayer(name, { server: "Nations" });
Get's player.
* Option server: String
* Option name: String
> Returns Object

### api.player.getOnlinePlayerData({ server: "Nations" });
Get's Online Player data.
* Option server: String
> Returns Object





