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


