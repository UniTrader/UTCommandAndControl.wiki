## Language File and Page
currently all text is Hardcoded, this will change once i consider the Dialogue Tree stable enough

## Default Settings, Balancing Stuff
All Default Settings and Stuff for balancing this Script are as far as possible defined in the libraries/parameters.xml
Some Values cannt be added there though (like Sectors for example) - you can find them here:
* Default Initial Range: md/ut_cac_manager.xml => Cue "Main"

## Global Variables
* global.$gate_queue ( .{$gate}.{$number )
This is a waiting List for Gate Passage - $gate_queue is a Table with the Gates to which they apply as Index, and each contains a List with the Order of Gate Passage

## Local Variables on Actors
Actor is refered to as this, althogh in the Scripts $actor is used instead
* this.$debug
If the Debug output should be Printed to Log or not (seperately for each entity)
* this.$orderlist
Contains the Orders the Actor should execute, in order (see $orderlist )
* this.$ut_cac_settings
a Table which contains all my Settings/Persistent Variables (see $ut_cac_settings )
* this.$idle_subordinates
a Group of Subordinates (Entities) who dont have a Job to do currently (they will receive one ASAP)
* Some Local Vars used in Vanilla are also refered here, for compatibility

## Local Variables on Actors (legacy)
These Local Vars are not used anymore:
* this.$legality
* this.$pesterlevel
* this.$loglevel

## this.$orderlist
 breakdown of contents to be added

## this.$ut_cac_settings
 breakdown of contents to be added