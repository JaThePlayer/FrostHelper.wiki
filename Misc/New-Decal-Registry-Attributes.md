Frost Helper adds new Decal Registry attributes:

# `frosthelper.rainbow`
Makes the decal rainbow, respecting any controller entity that changes rainbow spinner color.

Options:
- `alpha` (number, default: 1) - Transparency of the rainbow tint.
- `decalColorBlending` (enum, default: "IgnoreSource") - Determines how to blend the per-decal tining option added to Everest recently.
   * Valid values:
     * IgnoreSource - default - The per-decal tint is ignored, the rainbow color is applied without change.
     * CopySourceAlpha - The rainbow color is multiplied by the per-decal tint's alpha value.
     * AlphaBlend - Blends the per-decal tint and rainbow color.
     * Additive - The rainbow color is added to the per-decal tint.

Example:
```xml
<frosthelper.rainbow decalColorBlending="Additive" alpha="0.3" />
```