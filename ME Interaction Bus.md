**ME Interaction Bus** is a bus that can simulate a real player. Unlike other machines like this,
ME interaction bus allows user to fully customize inventory of fake player in machine.  
This allows you to use such items with interaction bus as:
* Rods from botania(e.g. Rod of the lands). You can put mana tablet in inventory of 
interaction bus and put rod of the lands into filter slot and it will work
* Tools from embers(e.g. Cinder staff, etc..)  
And much more things that cannot be used with other player-machines

**Mechanics** To work interaction bus requires access to ME system. Interaction bus will try
to use all items from it's filters. Before using item it will try to extract it from ME system,
after using item it will be injected back into ME system, if item changed after using(e.g. 
interaction bus uses empty bottle on cauldron with water), then changed item will be injected
back to ME system.

**GUI**