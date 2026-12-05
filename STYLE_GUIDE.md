# Bright Pathfinder — provisional style guide

**Status:** first design candidate; not yet approved for animation.

- **Character:** cheerful novice pathfinder for a light dungeon RPG. Tousled chestnut hair, turquoise tunic, coral scarf, leather satchel and boots, short steel sword. The scarf and sword define the silhouette. This is an original design; references informed technique, not costume or shape.
- **View and canvas:** high top-down, eight directions, 64×64 source pixels. One image pixel is one art pixel. All directions retain the full canvas and stand on row 61 (top-origin); the west image received a one-pixel downward alignment correction.
- **Light:** upper-left key light, stepped shades without gradients. Keep warm skin and scarf against cooler cloth and dungeon backgrounds. No glow or painted ground shadow in source PNGs.
- **Outline:** primarily one-pixel dark navy `#18243A`; use internal dark edges only where neighboring parts would merge. No semi-transparent antialiasing.
- **Palette:** the generated eight-view set uses 14 opaque colors, grouped by role:

| Role | Colors |
| --- | --- |
| Outline and cool shadow | `#18243A`, `#2D4058`, `#4F6377` |
| Hair and leather | `#73513F`, `#A6754F`, `#D6A36A` |
| Skin | `#F2C89A`, `#FFE3BC` |
| Tunic | `#235E68`, `#2C8993` |
| Scarf | `#A33F50`, `#DB6570` |
| Undershirt | `#F3E6CB` |
| Blade | `#AABCC4` |

The navy outline is the darkest value; the shirt and skin highlights are the lightest. Turquoise covers the largest clothing area, while coral occupies a small accent area around the face. Review at native size and against both dark stone and light floor backgrounds before locking these choices. The actual game background has not been provided, so final in-game contrast remains unverified.

## Base-image checks

- Eight individual RGBA PNGs: all 64×64, with alpha values only 0 or 255. No blurred or partially transparent edge pixels.
- Each view uses 13–14 colors from the same 14-color set. The shared palette limits color drift across directions.
- All occupied pixels end on row 61 after the west alignment correction. The 4× preview uses exact pixel replication and a checker background; it is not a game source file.
- Silhouette, scarf, satchel and sword were reviewed in all eight directions. The north view hides most of the sword behind the body; that overlap should be checked again when animation poses are made.

## Technique references

- [Lospec: Pixel Art Outlines Tutorial](https://lospec.com/articles/pixel-art-outlines/) — selective outlines and edge treatment.
- [Wayline: Making a game-ready sprite](https://www.wayline.io/learn/pixel-art/4) — silhouette and native-scale readability.
- [Unity: Sprite import settings](https://docs.unity3d.com/cn/2022.3/Manual/texture-type-sprite.html) — import controls and Point filtering.
