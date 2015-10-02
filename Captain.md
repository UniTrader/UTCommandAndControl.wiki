The Captain is responsible for commanding one Ship. The Script is currently only Designed to work under a Manager, but will be extended/changed for diffrent circumstates (eg player Command) at a later Date.

# Jobs of the Captain
The Captain does these things when he has currently no direct Orders (listed in order of priority):
### Execute outstanding Trades from the Shoppinglist (if there are any)
This Order executes a single Trade from the Shoppinglist and continues with the next one. its as simple as that,
### Empty Cargobay (if its more than half full and there are no outstanding Trades)
This Order tries to Sell all Wares in the Cargobay to make Room for Trading. It tries to sell all Wares in the Cargobay in the current Sector on an efficient Path (visiting each Zone one time maximum)
It basically adds Trades to the Shoppinglist and for each of them also a Trade Order and then Exits to let the Trade Command do its Job.
### Request new Orders from Superior
When the Captain has no more Ideas what to do he will ask his Superior for a new Job. it usually boils down to Trade runs ore Mining Runs currently.
# Jobs of the Captain (2)
Additionally the Captain can execute the following Tasks when ordered to do so by his Superior:
### Mine Minerals in Zone
Exactly what it says on the Tin - fly to a Zone and Mine a certain Mineral (and possibly others if you encounter them) - this Command will run until the Cargobay is filled and is automatically follower by a few Trade Orders to unload the Mined Minerals to the Homebase
### Fly to specified Zone (Player Command)
also what it says on the Tin - fly to the specified Zone (this Command was/is primarily intended to test the movement Scripts but left in for now)
### Refuel
The Captain checks if he needs a refuel and if yes tries to Refuel at the following Places:

1. Currendly Docked/Parked Station
2. Commander Object
3. Current Sector
4. Current Cluster

Ranges are not accounted for yet, but usually he should always refill at the Homebase which stores enough Fuel for its Subordinates.
### Signalling
Wait for Signals to Player Object or send them there


# Dialogue Tree of Captain
Dialogue Trees are rewritten from Scratch, without any resemlance to the Vanilla ones. here are only the Captain-Specific Parts listed, for a full breakdown see [[Dialogue Tree]] (for the common Tree of all Entities)
## 1 - Orders
### 1 - Combat
Combat Orders have a reserved Slot Position, but are not implemented yet
### 3 - Signalling
With these Orders you can instruct a Ship to send a Signal to an Object or to wait until a Signal has been sent to an Object before continuing
### 4 - Fly to..
As it says on the Tin: Fly to a certain Zone

## 2 - Operating Instructions
### Jump Type Setting
This Setting switches between the 3 Operation Modes of the Jumpdrive:

1. Beacon - Always jumps to Jump Beacons (if possible)
2. Random - Always jumps to a random Object in the Jump Destination Sector (also fallback behavior if no JB was found)
3. Auto - Prefers Jump Beacons, but also considers Random Jumps if the Beacons are not clear of enemies

There is also an Option to Enable/Disable InSector-Jumps (Not implemented yet i think - doesnt affect behavior yet)