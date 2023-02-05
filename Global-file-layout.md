Here is where the basic file layout that applies to all types of scripts is created.

1- First thing in the script should be a require to a framework. A framework will act as a wrapper for the ServiceProvider aspect of the DataModel/game, and provides easy access to other commonly required modules.

```lua
local framework = require(game:GetService('ReplicatedStorage'):WaitForChild('Framework'))
```
The reason we do **not** assign ReplicatedStorage to a variable yet is because in some cases it's possible the framework will return a wrapped version of the ReplicatedStorage.

Services (including both native Roblox services and custom services, but excluding the workspace) are obtained through framework:GetService(). This is to ensure little to no discrepancy between Roblox services and services created and then required by the developer.

Workspace is always obtained through the workspace variable with no exceptions. The following examples of obtaining the workspace make me want to regurgitate:
```lua
local workspace = game.Workspace -- the worst thing I've ever seen how do people actually do this in present times?
local workspace = game:GetService('Workspace') -- still bad but not as bad as previous line I guess
```

We never, ever, in any case, no matter how easy it could be, or how reliable it seems, do we get a service through game.Service or game['Service'].
```lua
local players = game.Players -- no no no no no no no no no
local runService = game['Run Service'] -- what are you thinking stop
```