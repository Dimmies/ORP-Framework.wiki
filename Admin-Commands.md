#### Whitelisting
```
/whitelistadd <steamid> [Add a SteamID to the Whitelist]
/whitelistremove <steamid> [Remove a SteamID from the Whitelist]
```

***

#### Teleporting
```
/tpcoords <x> <y> <z> [Teleports you to the specified coords (Ex: /tpcoords 42692.94140625 -1982.5711669922 9840.708984375)]
/tpto <player> [Teleports you to the specified player]
/tptome <player> [Teleports the specified player to you]
```

***

#### Player Data
```
/setadmin <player> <level> [Sets the Admin Level for the specified player]
/setjob <player> <job> <~jobrank> [Sets the Job and Rank(Optional) of the specified player]
/addcash <player> <amount>
/removecash <player> <amount>
/addbank <player> <amount>
/removebank <player> <amount>
/adddirty <player> <amount> [Adds Dirty Money to the specified player]
/removedirty <player> <amount> [Removes Dirty Money from the specified player]
```

***

#### Spawning
```
/spawnveh <vehicleID> [Vehicle IDs: https://dev.playonset.com/wiki/Vehicles]
/delveh [Deletes a vehicle you're near or in]
/giveweapon <weaponID> <slot> [Weapons IDs: https://dev.playonset.com/wiki/Weapons | Slot: 1-3]
```

***

#### Chat
```
/ooc <msg> [Sends an OOC message to all players]
/me <msg> [Spawns a 3D Text on the player]
/do <msg> [Spawns a 3D Text on the player]
```

***

#### Admin
```
/kick <player> <reason>
/ban <steamid> <reason> <type> <~duration> [Bans the specified SteamID | Type = perm/p or temp/p | Duration = <number>h/d/m | Ex: /ban steamid Hacking t 1d]
```

#### Misc
```
/help [Displays the Help Website - Admins are sent to this wiki page - Users are sent to the specified website in config]
```