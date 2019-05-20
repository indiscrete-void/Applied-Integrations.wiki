**ME Multi-Controller** is a mutli-block with size from 3x3x3 to 5x5x5. It used to share various content of it's main network connected trough
ME multi-controller rib to adjacent network(s) connected trough ME multi-controller ports. 

Right clicking any rib of formed ME multi-controller will open it's GUI. All slots with network card in background is used to store
[network cards](https://github.com/AzazeII/Applied-Integrations/wiki/ME-Network-Card). There is 30 slots for network cards. If placed network card(s) has any written data, 
then ME multi-controller will apply this to network written in network card.

ME multi-controller can share these types of network content:
* Network storage 
* Crafting patterns
* Crafting CPU(s)

Currently this multi-block can only be constructed with 5x5x5 size, but in next major update it will get ability to work in size in
range of 3x3x3 and 5x5x5 or 3x3x3 and 7x7x7(not decided yet)

**Construction**  
Construction of this multi-block is pretty easy, it's central block should be *[ME multi-controller core](
https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Core)*  
![](https://i.imgur.com/WVa2Tps.png)

Shape of this multi-block is rectangular. ME multi-controller rib should be placed in place of all geometrical ribs and corners of 
this multi-block. Each edge of this multiblock can be filled with both [ME multi-controller port](
https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Port) 
and [ME multi-controller housing](https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Housing). Maximum amount of ports per edge is five, you can still place more than five ports on
each edge, but you'll not be able to link more than 30 filters(network cards) to corresponding port.

**Configuration**  
To configure me multi-controller you should reproduce these steps:
1. Create network card and click with it on any port of ME multi-controller, it will configure this card to work with this port.
2. Put configured card into [ME multi-controller terminal](https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Terminal)
3. Configure matter-filters for port in card with UI of [ME M.C. Terminal](https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Terminal)
4. Remove network card from [ME M.C. Terminal](https://github.com/AzazeII/Applied-Integrations/wiki/ME-Multi-Controller-Terminal) and put it into UI of ME multi-controller (to open it's UI just click on any rib of formed multi-controller)
5. Try to inject/extract/craft some matter from configuration in network card in network from configured card, if all configured matter types are accessed properly, then your
configuration is done.
 
**Gui**  
![](https://i.imgur.com/CrVANOU.png)
