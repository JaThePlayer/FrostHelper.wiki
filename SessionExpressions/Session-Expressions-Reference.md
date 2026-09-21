# Reading Session State
- `flagName` - Providing a flag name on its own checks if that flag is set, returning `1` if it is, `0` otherwise.
- `!flagName` - Inverts the logic for checking flags, returning `0` if the flag is set, `1` otherwise.
- `#counterName` - Reads the value of a Session Counter (integer) instead of a flag.
- `@sliderName` - Reads a Session Slider (floating-point number).                                 

# Types
Session Expressions can operate on many types of values:

## `any`
Represents that any type is allowed.

Functions:
- `.str(string format)` -> `string` - Converts the value to a string.

## `bool`
True/False value, represented as `1` or `0`.

## `Color`
Represents an RGBA color. Strings and ints can be implicitly converted to colors if needed.

Fields:
- `.r` -> `int` - The Red channel of this color, between 0 and 255 inclusive.
- `.g` -> `int` - The Green channel of this color, between 0 and 255 inclusive.
- `.b` -> `int` - The Blue channel of this color, between 0 and 255 inclusive.
- `.a` -> `int` - The Alpha channel of this color, between 0 and 255 inclusive.

Operators:
- `Color` * `float` -> `Color`
- `Color` * `int` -> `Color`

## `Entity`
A Celeste Entity, e.g. `$player`

Fields:
- `.x` -> `float` - The position of the entity on the x-axis.
- `.y` -> `float` - The position of the entity on the y-axis.
- `.pos` -> `Vector2` - The position of the entity.
- `.sid` -> `string` - The SID (String ID, used in map editors) of the entity, e.g. FrostHelper/IceSpinner for Custom Spinners. Can be ? if the SID cannot be obtained for the given entity.

## `EntityID`
An EntityID object, used by the game to uniquely identify an entity.

Fields:
- `.roomName` -> `string` - The name of the room the ID belongs to.
- `.id` -> `int` - The numerical ID, unique per-room.

## `float`
32-bit floating-point value, e.g. `1.312`.

Operators:
- `float` + `int` -> `float`
- `float` + `float` -> `float`
- `float` + `Vector2` -> `Vector2`
- `float` - `int` -> `float`
- `float` - `float` -> `float`
- `float` - `Vector2` -> `Vector2`
- `float` / `int` -> `float`
- `float` / `float` -> `float`
- `float` / `Vector2` -> `Vector2`
- `float` // `int` -> `float`
- `float` // `float` -> `float`
- `float` // `Vector2` -> `Vector2`
- `float` * `int` -> `float`
- `float` * `float` -> `float`
- `float` * `Vector2` -> `Vector2`
- `float` * `Color` -> `Color`
- `float` % `int` -> `float`
- `float` % `float` -> `float`
- `float` % `Vector2` -> `Vector2`

## `IEnumerable`
Represents a collection of elements, e.g. `$strawberries`

Fields:
- `.count` -> `int` - Returns the amount of elements in this `IEnumerable`.

Functions:
- `.sum(lambda callback)` -> `float` - Calculates the sum of the results of applying the callback to every element in the collection.
The lambda receives one argument, set to the element to evaluate.
- `.all(lambda predicate)` -> `int` - Checks whether all elements in the collection match the given predicate.
The lambda receives one argument, set to the element to check.
- `.any(lambda predicate)` -> `int` - Checks whether any element in the collection match the given predicate.
The lambda receives one argument, set to the element to check.

## `int`
32-bit integer value, can be negative.

Operators:
- `int` + `int` -> `int`
- `int` + `float` -> `float`
- `int` + `Vector2` -> `Vector2`
- `int` - `int` -> `int`
- `int` - `float` -> `float`
- `int` - `Vector2` -> `Vector2`
- `int` / `int` -> `int`
- `int` / `float` -> `float`
- `int` / `Vector2` -> `Vector2`
- `int` // `int` -> `float`
- `int` // `float` -> `float`
- `int` // `Vector2` -> `Vector2`
- `int` * `int` -> `int`
- `int` * `float` -> `float`
- `int` * `Vector2` -> `Vector2`
- `int` * `Color` -> `Color`
- `int` % `int` -> `int`
- `int` % `float` -> `float`
- `int` % `Vector2` -> `Vector2`

## `lambda`
A sub-expression that can be evaluated by a Session Expression function.
A lambda can accept arguments, their meaning depends on the function they are passed to.
For example in an expression:
`$strawberries.sum($s => $s.roomName == "coolRoom")`,
`$s =>` means that the lambda accepts one argument, named `$s`.
Everything after the `=>` arrow is the contents of the lambda expression and can use `$s` to access the argument.
Arguments can be named anything.

## `Player`
A Player object, obtained via `$player`. Also acts as an `Entity`.

Fields:
- `.followers` -> `IEnumerable<Entity>` - Gets all followers of this player, like berries or keys.

## `string`
UTF-16 text, e.g. `"hello"`.

Fields:
- `.len` -> `int` - The length (in characters) of the string, e.g. "hello".len -> 5

Functions:
- `.isMatch(string regex)` -> `int` - Checks whether the string matches the given regex.

## `Vector2`
A pair of 2 floats, available via `.x` and `.y` fields, e.g. `$vec(3, 4)`.

Fields:
- `.x` -> `float` - The position of the vector on the x-axis, e.g. $vec(3, 4).x -> 3
- `.y` -> `float` - The position of the vector on the y-axis, e.g. $vec(3, 4).y -> 4
- `.len` -> `float` - The length of the vector, calculated as $sqrt(x*x + y*y)
- `.lenSq` -> `float` - The squared length of the vector, calculated as x*x + y*y. Faster to calculate than .len.
- `.angle` -> `float` - The angle of this vector, in radians.

Operators:
- `Vector2` + `float` -> `Vector2`
- `Vector2` + `int` -> `Vector2`
- `Vector2` + `Vector2` -> `Vector2`
- `Vector2` - `float` -> `Vector2`
- `Vector2` - `int` -> `Vector2`
- `Vector2` - `Vector2` -> `Vector2`
- `Vector2` / `float` -> `Vector2`
- `Vector2` / `int` -> `Vector2`
- `Vector2` / `Vector2` -> `Vector2`
- `Vector2` // `float` -> `Vector2`
- `Vector2` // `int` -> `Vector2`
- `Vector2` // `Vector2` -> `Vector2`
- `Vector2` * `float` -> `Vector2`
- `Vector2` * `int` -> `Vector2`
- `Vector2` * `Vector2` -> `Vector2`
- `Vector2` % `float` -> `Vector2`
- `Vector2` % `int` -> `Vector2`
- `Vector2` % `Vector2` -> `Vector2`


# Commands
All commands start with `$`, and allow you to get access to various values, not just those coming from the session. Mods can add their own commands.

- `$allowDistort` -> `bool` - Checks the corresponding Everest-extended Photosensitive Mode settings.
- `$allowGlitch` -> `bool` - Checks the corresponding Everest-extended Photosensitive Mode settings.
- `$allowLightning` -> `bool` - Checks the corresponding Everest-extended Photosensitive Mode setting.
- `$allowScreenFlash` -> `bool` - Checks the corresponding Everest-extended Photosensitive Mode settings.
- `$allowTextHighlight` -> `bool` - Checks the corresponding Everest-extended Photosensitive Mode settings.
- `$coreMode` -> `int` - Returns the current core mode: 0 if not set, 1 if hot, 2 if cold.
- `$dashes` -> `int` - Current player dash count.
- `$deaths` -> `int` - Returns how many times the player has died this session.
- `$deathsHere` -> `int` - Returns how many times the player has died in this room, resets after a screen transition.
- `$dtime` -> `float` - The delta time between frames, taking into account Assist Mode options.
- `$e` -> `float` - The value of Euler's Number.
- `$flags` -> `IEnumerable<string>` - Gets the names of all currently enabled flags.
- `$hasGolden` -> `bool` - Returns whether the player is carrying a golden berry. 1 if they are, 0 otherwise.
- `$maxDashes` -> `int` - Maximum allowed player dash count.
- `$photosensitive` -> `bool` - Returns whether Photosensitive Mode is enabled. 1 if it is, 0 otherwise.
- `$pi` -> `float` - The value of Pi.
- `$player` -> `Player` - Current player Entity instance.
- `$restartedFromGolden` -> `bool` - Returns 1 if the current session started due to a golden death.
- `$roomName` -> `string` - Gets the current room's name.
- `$speed` -> `Vector2` - Player's speed.
- `$stamina` -> `float` - Current player stamina.
- `$strawberries` -> `IEnumerable<EntityID>` - Gets the IDs of all strawberries collected this session.
- `$time` -> `float` - Equivalent to Scene.TimeActive in C#.

# Functions
Functions can be called like `$func(arg1, arg2, ...)`:

- `$abs(float x)` -> `float` - Returns the absolute value of x.
- `$cbrt(float x)` -> `float` - Square root of x.
- `$ceiling(float x)` -> `float` - Gets the ceiling of the value.
- `$clamp(float x, float minVal, float maxVal)` -> `float` - Clamps the value of x so that its between min and max.
- `$cos(float x)` -> `float` - Calculates trigonometrical functions, x is assumed to be in radians. (Tip: $pi)
- `$dialog(string dialogId)` -> `string` - Gets the dialog text in the current language for the given dialogId.
- `$exp(float x)` -> `float` - Cube root of x.
- `$exp2(float x)` -> `float` - $e raised to the power of x
- `$flags(string regex)` -> `IEnumerable<string>` - Creates a `IEnumerable<string>` containing all currently set flags matching the given regex.
- `$floor(float x)` -> `float` - Gets the floor of the value.
- `$hsv(float h, float s, float v)` -> `Color` - Creates a `Color` using h, s, v values, assumed to be in range 0-1.
- `$hsva(float h, float s, float v, int alpha)` -> `Color` - Creates a `Color` using h, s, v values, assumed to be in range 0-1. Alpha is in range 0-255.
- `$if(bool condition, any ifTrue, any ifFalse)` -> `any` - Returns the value of the 2nd argument if the 1st argument is true, otherwise returns the 3rd argument.
- `$lerp(float x, float y, float amount)` -> `float` - Performs a linear interpolation between two values based on the given weight. Params: x — The first value, which is intended to be the lower bound. y — The second value, which is intended to be the upper bound. amount — A value between 0 and 1, that indicates the weight of the interpolation.
- `$lerpc(Color source, Color destination, float amount)` -> `Color` - Performs a linear interpolation between two colors based on the given weight. Params: x — The first value, which is intended to be the lower bound. y — The second value, which is intended to be the upper bound. amount — A value between 0 and 1, that indicates the weight of the interpolation.
- `$log(float x, float y)` -> `float` - The base-y logarithm of x.
- `$log10(float x)` -> `float` - The base-10 logarithm of x.
- `$log2(float x)` -> `float` - The base-2 logarithm of x.
- `$logn(float x)` -> `float` - The natural logarithm of x.
- `$max(float ...)` -> `float` - Returns the largest value from all provided arguments.
- `$min(float ...)` -> `float` - Returns the smallest value from all provided arguments.
- `$pow(float x, float y)` -> `float` - x raised to the power of y.
- `$pow2(float x)` -> `float` - x raised to the power of 2.
- `$range(int min, int max)` -> `IEnumerable<int>` - Creates a `IEnumerable<int>` containing numbers between min (inclusive) and max (exclusive).
- `$rgb(int r, int g, int b)` -> `Color` - Creates a `Color` using r, g, b values, assumed to be in range 0-255.
- `$rgba(int r, int g, int b, int a)` -> `Color` - Creates a `Color` using r, g, b, a values, assumed to be in range 0-255.
- `$round(float x)` -> `float` - Rounds the value.
- `$sin(float x)` -> `float` - Calculates trigonometrical functions, x is assumed to be in radians. (Tip: $pi)
- `$sqrt(float x)` -> `float` - x raised to the power of 2.
- `$tan(float x)` -> `float` - Calculates trigonometrical functions, x is assumed to be in radians. (Tip: $pi)
- `$truncate(float x)` -> `float` - Truncates the value.
- `$vec(float x, float y)` -> `Vector2` - Creates a `Vector2` with the given x, y values.
- `$yoyo(float x)` -> `float` - x <= 0.5 ? x * 2 : 1.0 - (value - 0.5) * 2.0).

# Input Commands

## Buttons
To read vanilla buttons, you may use any of these Commands:
- `$input.esc`, `$input.pause`
- `$input.menuLeft`, `$input.menuRight`, `$input.menuUp`, `$input.menuDown`
- `$input.menuConfirm`, `$input.menucancel`, `$input.menujournal`
- `$input.quickrestart`
- `$input.jump`
- `$input.dash`
- `$input.grab`
- `$input.talk`
- `$input.crouchDash` - Demodash

Modded buttons can be read via `$input.mod.modName.buttonName`, for example `$input.mod.MaxHelpingHand.ShowHints`.

By default, these commands return 1 if the button is held, 0 if it isn't. If you wish to check for something else, you can add a suffix to the command:
- `.check` - default behavior.
- `.pressed` - Whether the button just got pressed.
- `.released` - Whether the button is not held.

For example, `$input.grab.pressed` checks if the player has just pressed the Grab button.

## Directional Inputs
To read directional inputs, you can use these commands:
- `$input.aim` - `Vector2` - used for dashing.
- `$input.feather` - `Vector2` - used for flying in feathers.
- `$input.mountainaim` - `Vector2` - used in the overworld.

These values are Vector2's containing floats in the range [-1, 1]. When playing on a controller, these might be non-integer values, but on keyboard, they will always be -1, 0 or 1. Make sure to keep this in mind, and check the *sign* of the values (using `< 0` or `> 0`) in most cases.

For example `$input.aim.y < 0` checks if the player is aiming downwards.

