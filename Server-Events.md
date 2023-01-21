**All Code examples are for client-side scripts!**

***

### sh59_KeySystem:GiveKey
- *Gives a Key to a Player.*
- **args:** playerID + plate

**Code Example:**
```lua
local plate = "ABC 123"

TriggerServerEvent("sh59_KeySystem:GiveKey", GetPlayerServerId(PlayerId()), plate) -- Gives a key to yourself

local closestPlayer, closestPlayerDistance = ESX.Game.GetClosestPlayer()
TriggerServerEvent("sh59_KeySystem:GiveKey", GetPlayerServerId(closestPlayer), plate) -- Gives a key to the nearest player
```

***

### sh59_KeySystem:RemoveKey
- *Removes a Key from a Player.*
- **args:** playerID + plate

**Code Example:**
```lua
local plate = "ABC 123"
TriggerServerEvent("sh59_KeySystem:RemoveKey", GetPlayerServerId(PlayerId()), plate) -- Removes you a key
```

***


### sh59_KeySystem:RemoveMoney
- *Removes money from a Player.*
- **args:** playerID + amount


**Code Example:**
```lua
local price = 50 -- Sets the amount of money that has do be removed (in this case 50$)
TriggerServerEvent("sh59_KeySystem:RemoveMoney", GetPlayerServerId(PlayerId()), price) -- Removes the amount of money from you
```

***

### sh59_KeySystem:RemoveAllKeys
- *Removes/invalidates all keys of a Vehicle (does not affect the master key).*
- **args:** plate

**Code Example:**
```lua
local plate = "ABC 123"
TriggerServerEvent("sh59_KeySystem:RemoveAllKeys", plate)
```


***


### sh59_KeySystem:giveawayVehicle
- *Transfers Vehicle ownership to an other player (target).*
- **args:** targetID + plate

**Code Example:**
```lua
local plate = "ABC 123"
local closestPlayer, closestPlayerDistance = ESX.Game.GetClosestPlayer()

TriggerServerEvent('sh59_KeySystem:giveawayVehicle', GetPlayerServerId(closestPlayer), plate) -- Transfers Vehicle Ownership to next player
```


***
