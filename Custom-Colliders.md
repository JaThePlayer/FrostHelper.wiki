Some Frost Helper entities support creating custom colliders.

The syntax for colliders is simple - Each Entry is separated by `;`.

An Entry represents a single shape - either a circle or rectangle. An entry is a a letter indicating the shape, then a list of numbers separated by ','.
Valid Entry formats:
- `C,radius,xOffset,yOffset` - Creates a circle.
- `R,width,height,xOffset,yOffset` - Creates a rectangle.

## Examples
The default Spinner collider is `C,6,0,0;R,16,4,-8,-3`
