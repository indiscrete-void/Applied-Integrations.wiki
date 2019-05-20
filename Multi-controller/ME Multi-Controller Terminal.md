**ME Multi-controller Terminal** is element of multi-block called [ME multi-controller](
https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller)

![](https://i.imgur.com/8KcRmq9.png)  
**Mechanics**  
Unlike all other ME M.C. Elements, this one can work even if it isn't connected to multi-controller. 
Also, this element isn't used in ME M.C. Structure itself, but without it M.C. multi-block will not work at all.

In UI this terminal has one slot for network card. Once network card is placed in slots, if 
card has recognized network, then three buttons
appear: 
1. Security permissions button, switching it will toggle current filter area. Each permissions state
in this button represents permissions for network in card

2. Storage channel button, switching it will toggle current filter area type. Each storage channel button state
represents current storage channel(e.g. Item channel, Fluid channel etc.)

3. Filter mode button, switching it will toggle current mode of filter area. Button only has two states:
    * Blacklist
    * Whitelist  
   
     If mode is whitelist, then network in card will get inversed security permissions for current filtered 
     matter in filter area 
    
    If mode is whitelist, then network in card will get security permissions for current filtered matter in
    filter area
    
Filter area, is area with 27 filter slots for matter linked with current storage channel from button 2

**UI quick overview**
![](https://i.imgur.com/bgcYJL4.png)  
A. Security permissions button  
B. Storage channel button  
C. List type button  
E. Slot for network card  
D. Sample filter in filtering area for:  
* Storage Channel: Items
* Security Permissions: Inject (Deposit)
* List Type: Whitelist
