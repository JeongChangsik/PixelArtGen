# PixelArtGen
I am trying to create a 2D pixel art generator using AI (Codex). During that process, we will review whether the pixel art quality has improved.

## First character: Bright Pathfinder

The first deliverable is an original, lighthearted dungeon RPG protagonist. The design is awaiting review. Eight transparent 64×64 PNG base views are in [`Assets/Characters/BrightPathfinder/base`](Assets/Characters/BrightPathfinder/base); [`Previews/bright-pathfinder-4x.png`](Previews/bright-pathfinder-4x.png) shows them together at 4×. The preview is for review; import the individual base PNGs into the game. No animation has been created yet.

Direction order in the preview: south, south-east, east, north-east, north, north-west, west, south-west. The common foot line is source row 61 (zero-based from the top) in every PNG. The west view was moved down one pixel to align that line.

### Unity import

For each base PNG, set **Texture Type** to Sprite (2D and UI), **Sprite Mode** to Single, **Pixels Per Unit** to 32, **Filter Mode** to Point (no filter), **Compression** to None, **Generate Mip Maps** to Off, **Mesh Type** to Full Rect, and **Pivot** to Bottom Center. Keep the original 64×64 canvas; do not trim transparent margins independently by direction. At 32 PPU the canvas is 2×2 Unity units. Choose integer display scales where possible.

Animation frame rates and clips will be documented only after each animation is made and reviewed. See [`STYLE_GUIDE.md`](STYLE_GUIDE.md) for the palette and art rules.
