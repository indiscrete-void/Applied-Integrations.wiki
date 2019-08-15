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
![](https://imgur.com/ZFvN9lV.png)  
A. **Click mode control button**. Determines whether bus will use the shift when clicks  
B. **Filter area**. Used for specifying list of items that bus will try to use  
C. **Upgrade slots**. Allows player to upgrade bus by placing cards in these slots.  
Capacity card - increases size of filter area.  
Redstone card - allows user to specify redstone control mode for the bus.
Crafting card - makes bus auto-craft missing filtered items  
Fuzzy card - allows user to specify fuzzy mode for comparing items with filtered items  
D. **Filter tab**. Tab with filter area and other content from this section 

![](https://imgur.com/0nJ4l95.png)  
E. **Inventory tab**. Tab with inventory with items that the interaction bus will use when
clicking with items from filter area  
F. **Inventory of inner player in interaction bus**. Used by the interaction bus when it
uses items from the filter area

**Notes**
Internally interaction bus has four rounds of modulation click. When it ticks it modulates clicks in this order:  
Calls onItemRightClick of filtered item(s) -> Interact entities -> Click on facing block with filtered item -> Calls onItemUse of filtered item(s).  
Normally this feature doesn't changes anything, but if interaction bus has installed crafting and redstone cards and redstone mode is "activate on pulse",
then interaction bus will only modulate one round of clicks per pulse in order described above 