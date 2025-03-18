This module scans through all the teams in the game and returns the three teams based on their "Type" attribute: the Prime team, the Raid team, and the Spec team.

## Usage Example

```lua
local Directory = require(ServerStorage.Directory.MainModule)
local GetTeams = Directory("_replicated", "GetFortTeams")

local PrimeTeam, RaidTeam, SpecTeam = GetTeams()
print("Prime Team:", PrimeTeam)
print("Raid Team:", RaidTeam)
print("Spec Team:", SpecTeam)
```
