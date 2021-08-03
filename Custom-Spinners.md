A spinner with customizability options, and better performance

# Properties
* Attach To Solid -> same as vanilla spinners, makes them attach to moving solid blocks (such as switch gates, zip movers, etc.)
* Directory -> The directory path, relative to `Graphics/Atlases/Gameplay`, to take sprites from.
  
  **Note that the path should use `/` instead of `\`, and shouldn't end or begin with `/`**

  By default, this directory is expected to have sprites named this way: `bg.png`, `fg00.png`, `fg01.png`, `fg02.png`, `fg03.png`

  Note that this structure is different from vanilla spinners!
  
  Example: If `directory` is `danger/coolCustomSpinner`, then sprites will be taken from `danger/coolCustomSpinner/bg.png`, `danger/coolCustomSpinner/fg00.png` and so on.

  If you want to use vanilla spinner sprites with custom spinners:
  * Set the `Directory` property to `danger/crystal`
  * Set the `Sprite Path Suffix` property to any of the following: `_blue`, `_red`, `_purple`, `_white`
* Sprite Path Suffix -> The suffix to add to the path of all sprite images.
  
  The suffix is added after `fg` or `bg`, but before numbers indicating the frame number - `00`, `01`, `02`, `03`

  Example: if `Sprite Path Suffix` is `_`, the spinner will expect sprites in the format: `bg_.png`, `fg_00.png`, `fg_01.png`, `fg_02.png`, `fg_03.png`

  Example: if `Sprite Path Suffix` is `_white`, and `Directory` is `danger/crystal`, then the sprites used will be named: `danger/crystal/bg_white.png`, instead of the default `danger/crystal/bg.png` (This would make the spinner use the vanilla white spinner sprites, which have higher contrast than Frost Helper default ones)

  This can be used to use vanilla sprites, or to stay compatible with Viv Helper's custom spinners
* Destroy Color -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use for particles that get created when the spinner is destroyed (by the Badeline Boss for example)
* Tint -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use to tint the sprites used by this spinner. The default (`ffffff`) doesn't change the sprites' color at all.
* Border Color -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use to tint the borders.
* Dash Through -> Whether it's possible to go through the spinner without dying when dashing
* Bloom Alpha -> The Alpha value used for the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Bloom Radius -> The radius of the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Move With Wind -> Whether the spinner moves if the room is windy... never used before as far as I know
* Rainbow -> Whether this spinner is rainbow. Supports Max's Helping Hand's rainbow spinner color controller
* Draw Outline -> Whether this spinner should render its outlines