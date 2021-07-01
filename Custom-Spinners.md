A spinner with customizability options, and better performance

# Properties
* Attach To Solid -> same as vanilla spinners, makes them attach to moving solid blocks (such as switch gates, zip movers, etc.)
* Directory -> The directory path, relative `Graphics/Atlases/Gameplay/`, to take sprites from.
  
  By default, this directory is expected to have sprites named this way: `bg.png`, `fg00.png`, `fg01.png`, `fg02.png`, `fg03.png`

  Note that this structure is different from vanilla spinners!

  If you want to use vanilla spinner sprites with custom spinners:
  * Set the `Directory` property to `danger/crystal`
  * Set the `Sprite Path Suffix` property to any of the following: `_blue`, `_red`, `_purple`, `_white`
* Sprite Path Suffix -> The suffix to add to the path of all sprite images.

  For example, if `Sprite Path Suffix` is `_white`, and `Directory` is `danger/crystal`, then the sprites used will be named: `danger/crystal/bg_white.png`, instead of the default `danger/crystal/bg.png` (This would make the spinner use the vanilla white spinner sprites, which have higher contrast than Frost Helper default ones)

  This can be used to use vanilla sprites, or to stay compatible with Viv Helper's custom spinners
* Destroy Color -> Hex or XNA color to use for particles that get created when the spinner is destroyed (by the Badeline Boss for example)
* Tint -> Hex or XNA color to use to tint the sprites used by this spinner. The default (`ffffff`) doesn't change the sprites' color at all.
* Border Color -> Color to use to tint the borders.
* Dash Through -> Whether it's possible to go through the spinner without dying when dashing
* Bloom Alpha -> The Alpha value used for the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Bloom Radius -> The radius of the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Move With Wind -> Whether the spinner moves if the room is windy... never used before as far as I know