The Manager is the Central Entity controlling a Station.

# Jobs of the Manager
The Manager basically does 3 Things, and he can do them all simultaneously:
## Zone Trading
Like in Vanilla the Manager looks through the local Trade Offers if there are any Trads he could execute and uses Cargo Drones on the Zones Masstraffic Network (this part is taken from Vanilla and except a few modifications basically unchanged)
## Zone Gas Mining
If the Manager has Gas Collector Drones and needs Gasses locally available he will send out these Gas Collector Drones to collect the Gasses. This basically keeps the Stock of the Wanted Wares permanently full.
## Find Trading/Mining Jobs for Subordinate Ships
When a Subordinate asks the Manager for a new Job (for example because he just finished the last one or just got assinged to the Station) the Manager will look for a suitable Job. This happens in the following Stages:

=> Create List of all Wares related to the Station the Ship could Carry, sorted by Priority (basically the percentage of target Amount filled(for products)/not filled(for ressources)

=> if there is a Mineable Ressource with prio 1.0 (Cargo empty) and the Ship is a Miner capable of Mining this Ware -> send it to Mining immediately -> exit

=> Cycle through this List and

==> first check if the Ware is Mineable and if the Ship is a Miner capable of Mining this Ware -> send it Mining -> exit

==> then check all Ranges in Order if there are suitable Trade Offers (offer amount minimum 10% of Ship Cargo; Price better than current Station Offers -> send Ship Trading when found one -> exit

=> continue with next Ware if available

If no Suitable Offer can be found the Manager will leave the Ship waiting until it requests orders again because it didnt receive any (about 10 Minutes), then does the Search for Trades again.

# Dialogue Tree of Manager
Dialogue Trees are rewritten from Scratch, without any resemlance to the Vanilla ones. here are only the Manager-Specific Parts listed, for a full breakdown see [[Dialogue Tree]] (for the common Tree of all Entities)
## 2 - Operating Instructions
### 1 - Range Managment
This Menu contains the Range Managment. How big the Range of the Manager can be depends on the Navigation Skill of the Manager. a Range is basically either a Cluster/System, Sector or a Zone (aka Spaces) - These Settings are currently Independent of Radar Extension of Station for now - subject to change!
* 0 Stars - Locked to current Sector (no Range Settings available)
* 1 Star - 2 Slots for Range, 1 Sector and/or 2 Zones possible, maximum 1 Gate/blue Tube passage allowed
* 2 Stars - 3 Slots, 1 Sector and/or 3 Zones possible, maximum 2 Gate passages possible
* 3 Stars - 4 Slots, 1 Cluster, 1 Sector and/or 4 Zones possible, maximum of 4 Gate Passages
* 4 Stars - 5 Slots, 2 Clusters, 2 Sectors and/or 5 Zones possible, maximum of 7 Gate Passages
* 5 Stars - 6 Slots, 2 Clusters, 3 Sectors and/or 6 Zones possible, maximum of 11 Gate Passages (Galaxy Range also technically allowed, but no way to input it - this is intentional)

There are also 3(4) Types of Ranges:
* (just) Whitelisted Range (white) - any Space in the List is this, no direct interaction except Passage
* Highway Range (Yellow) - Small Ships will use the Highways to do their Activities (Trading or Mining) in these Spaces
* Jump Range (Blue) - Big Ships will use their Jumpdrive/Boosters to their Activities (Trading or Mining) in these Spaces
* Jump and Highway Range (Green) - both Big and Small Ships travel to this Space

Highway and Jump Range are verified when Range Settings change and Spaces where the respective Path from/to the station does not lie complete in the whitelist will not be accepted as Jump or Highway Range (but you can whitelist non-continonous Spaces, there is just not much sense to it ;) :D )//
Also the Position/Slot Number defines the Priority of the Range - lower Slots Numbers are preffered over higher Ones, so if you set Spaces very far away high in this List they will be preffered even if the nearby Offers or Ressource Fields are better/closer - this is by Design.