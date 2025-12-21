A spinner with customizability options, and better performance

# Properties
* Attach To Solid -> same as vanilla spinners, makes them attach to moving solid blocks (such as switch gates, zip movers, etc.)
* Directory -> The directory path, relative to `Graphics/Atlases/Gameplay`, to take sprites from.
  
  **Note that its recommended that the path starts with `danger/`, as then it will be added to the dropdown!**

  **Note that the path should use `/` instead of `\`, and shouldn't end or begin with `/`**

  By default, this directory is expected to have sprites named this way: `bg.png`, `fg00.png`, `fg01.png`, `fg02.png`, `fg03.png`

  Note that this structure is different from vanilla spinners!

  If you want multiple sets of spinners in a single directory, you can provide a suffix by adding it after a '>' at the end of the path.


  Example: If `directory` is `danger/coolCustomSpinner`, then sprites will be taken from `danger/coolCustomSpinner/bg.png`, `danger/coolCustomSpinner/fg00.png` and so on.

  Example: If `directory` is `danger/coolCustomSpinner>_red`, then sprites will be taken from `danger/coolCustomSpinner/bg_red.png`, `danger/coolCustomSpinner/fg_red00.png` and so on.

  If you want to use vanilla spinner sprites with custom spinners, set this property to any of the following `danger/crystal>_blue`, `danger/crystal>_red`, `danger/crystal>_purple`, `danger/crystal>_white`

* [OBSOLETE] Sprite Path Suffix -> The suffix to add to the path of all sprite images - same as providing a suffix in Directory via '>', explained above.
* Destroy Color -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use for particles that get created when the spinner is destroyed (by the Badeline Boss for example)
* Tint -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use to tint the sprites used by this spinner. The default (`ffffff`) doesn't change the sprites' color at all.
* Border Color -> [Color](https://github.com/JaThePlayer/FrostHelper/wiki/Complex-Property-Types#color) to use to tint the borders.
* Dash Through -> Whether it's possible to go through the spinner without dying when dashing
* Bloom Alpha -> The Alpha value used for the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Bloom Radius -> The radius of the bloom for this spinner. If set to `0`, then the spinner doesn't have any bloom (default)
* Move With Wind -> Whether the spinner moves if the room is windy... never used before as far as I know
* Rainbow -> Whether this spinner is rainbow. Supports Maddie's Helping Hand's rainbow spinner color controller
* Draw Outline -> Whether this spinner should render its outlines

# Animated Spinners

As of Frost Helper 1.65.0, animated spinners are possible!<br>
First of all, you'll need a different file structure than usual.

Say you want to place your sprites at `danger/mymod/animatedSpinner`.
1. Create that directory in your `Graphics/Atlases/Gameplay` directory.
2. In that directory, create a `00` directory. You can also create further `01`, `02`,... folders, which will represent additional *sets* of animations, which will be randomly picked when your spinner gets created.
3. Put your sprites in that directory, using the usual naming pattern. These sprites will be treated as an animation, instead of being randomly chosen.

So, our file structure in this example could be (relative to `Graphics/Atlases/Gameplay`):
```
danger/
  mymod/
    animatedSpinner/
      00/
        fg00.png
        fg01.png
        bg00.png
      01/    (optional, each spinner will either take sprites from this or the '00' folder)
        fg00.png
        bg00.png
        bg01.png
```

Finally, in a map editor, set the `Directory` field of your spinners to `danger/mymod/animatedSpinner>!`.<br>
The `!` at the end of the path tells Frost Helper that you want to use an animated spinner.<br>
The dropdown in a map editor can automatically detect animations and will add the `!` for you.<br>

> [!IMPORTANT]
> Make sure to restart the game and Lonn after adding your custom sprites, or else they will not know about the new sprites and will show missing png's even if the path is correct!


## fhAnimation.yaml
Animated spinners render at 12 frames/second by default, and pick a random frame to start the animation from.
If you want to change these defaults, you can add an `fhAnimation.yaml` file next to your .png files, with these contents:
```yaml
# How many animation frames/second, higher values speed up the animation, can be a decimal value
Speed: 12
# Can be true or false, determines whether a random animation frame should be chosen to start the animation from.
RandomizeStartFrame: true
# Optional (remove the # at the start of the line to enable), allows full control over the order in which animation frames are chosen, same format as Sprites.xml's `frames` option)
# This example makes the 0th frame repeat 3 times, then play frames 1, 2 and 3 once, then repeat.
#Frames: "0*3,1-3"
```

If you want a separate yaml for bg and fg sprites, then you can add `bg.fhAnimation.yaml` and `fg.fhAnimation.yaml` files instead.