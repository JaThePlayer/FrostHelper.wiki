There are a few complex property types that appear frequently in Frost Helper. This page explains all of them.

# Entity Types 
  A comma-seperated list of types/entity SID's

  To get an entity's SID, select the entity which you want to move inside of a map editor, open the property window. The SID will be visible in the window title.

![](https://camo.githubusercontent.com/68212553ae7bbdaa06cb0b7ad7edf9df92d725e9122b3f87c206c8bb4eb60230/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3634313335373837323732363237383135342f3836303132323734393832353538313035362f756e6b6e6f776e2e706e67)
  
  
  Using the C# Full Type name is also supported.

  Example: jumpThru,spikesUp,FrostHelper/SpringFloor -> Jumpthroughs, spikes and Frost Helper Custom Springs will be affected.
  
  Used by: Entity Mover, Entity Rainbowifier.

# Color
  
  There are many formats accepted:
  * XNA Color names. [Full list here](http://www.foszor.com/blog/xna-color-chart/)
  * Hex Colors in these formats:
    * rrggbb
    * rrggbbaa