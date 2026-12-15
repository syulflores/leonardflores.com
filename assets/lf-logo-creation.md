# LF Logo Creation Instructions

Create a geometric logo consisting of an upright L and a
backwards F that together form a rounded square.

Use exact pixel coordinates and vector geometry instead of
AI image generation.

## Step 1: Create the Canvas
- Canvas width: 512 px
- Canvas height: 512 px
- Origin (0, 0): top-left corner
- Background: fully transparent
- Default logo color: black (#000000)

## Step 2: Create the Outer Square
- Width: 448 px
- Height: 448 px
- X: 32 px
- Y: 32 px
- Corner radius: 64 px
- Fill: black
- Center the square on the canvas
- Maintain 32 px of padding on all four sides

## Step 3: Cut Out the Inner Square
- Duplicate the outer square
- Scale it down proportionally to 256 x 256 px
- Scale the corner radius proportionally as well
- Inner corner radius: 64 * (256 / 448)
  = 36.5714285714 px
- X: 128 px
- Y: 128 px
- Subtract this square from the outer square
- The resulting straight-edge thickness is 96 px
- The inner cutout must be transparent

## Step 4: Create the Top Cut
- Width: 32 px
- Height: 144 px
- X: 128 px
- Y: 32 px
- Subtract this rectangle from the logo
- Align its left edge with the inner square's left edge
- Extend the cut vertically into the inner square
- Ensure the cut completely separates the two letters

## Step 5: Create the Bottom Cut
- Width: 32 px
- Height: 144 px
- X: 352 px
- Y: 336 px
- Subtract this rectangle from the logo
- Align its right edge with the inner square's right edge
- Extend the cut vertically into the inner square
- Ensure the cut completely separates the two letters

The logo should now consist of an upright L on the left
and an upside-down L on the right.

## Step 6: Create the Middle Bar
- Add a solid horizontal rectangle
- Width: 256 px
- Height: 96 px
- X: 224 px
- Y: 208 px
- Right edge: 480 px
- Bottom edge: 304 px
- Corner radius: 0 px by default
- Center the bar vertically on the canvas
- Connect the bar to the right side of the logo
- Merge the bar into the right-side letter geometry

This converts the upside-down L into a backwards F.

## Step 7: Convert to Independent Vector Paths
- Perform actual Boolean subtraction and union operations
  using the geometry defined in the previous steps
- Convert the resulting logo into two independent,
  closed, filled vector paths
- One path represents the upright L
- One path represents the backwards F
- Preserve the original rounded-square geometry
- Preserve the exact positions of the cuts
- Preserve the exact position and thickness of the
  middle bar
- Do not use SVG masks
- Do not use clipping paths
- Do not use white shapes to simulate transparency
- Do not use strokes to construct the letters
- Do not leave overlapping or duplicate edges
- Do not leave thin lines across the top or bottom gaps
- Ensure all empty areas are genuinely transparent

This step prevents anti-aliasing artifacts caused by
overlapping mask boundaries at the top and bottom gaps.

## Step 8: Optional Additional Corner Rounding
- Provide an interactive slider for additional rounding
- Minimum: 0 px
- Maximum: 32 px
- Increment: 1 px
- Default: 0 px
- Display the currently selected radius in pixels
- Update the visual preview immediately as the slider
  changes

Apply additional rounding to sharp corners, including:
- The exposed ends of the upright L
- The exposed ends of the backwards F
- The corners created by the top and bottom cuts
- The exposed corners of the middle bar
- The sharp interior corners where the middle bar
  connects to the backwards F

Corner rounding requirements:
- Preserve the original 64 px outer corner radius
- Preserve the original 36.5714285714 px inner radius
- Preserve the original overall dimensions
- Preserve the original letter positions
- Preserve the original straight-edge thickness
- Preserve the original middle bar position
- Use smooth, tangent circular fillets where possible
- Apply rounding directly to the vector paths
- Do not use masks, strokes, or raster effects
- Do not allow the two letters to merge
- Do not introduce thin lines or unwanted artifacts
- Limit individual fillets where necessary to prevent
  overlapping curves or invalid geometry
- Disclose any locally limited corner radii

When additional rounding is set to 0 px, the logo must
exactly match the original unrounded design.

Do not permanently apply additional rounding until
a value has been selected and confirmed.

## Step 9: Logo Color Options
Support two standard color variants:

Black:
- Fill: #000000
- Background: transparent
- Filename: LF-logo.svg

White:
- Fill: #FFFFFF
- Background: transparent
- Filename: LF-logo-white.svg

Both versions must use identical vector geometry.
The fill color must be the only difference.

Use a contrasting background for visual previews,
but never include that background in the exported SVG.

## Step 10: Export to SVG
- SVG width: 512 px
- SVG height: 512 px
- ViewBox: 0 0 512 512
- Background: fully transparent
- Preserve all exact dimensions and coordinates
- Use two independent, closed vector paths
- Use solid fills
- Do not include masks
- Do not include clipping paths
- Do not include strokes
- Do not include background rectangles
- Do not embed raster images
- Do not introduce unnecessary SVG elements
- Maintain mathematical precision
- Ensure the SVG scales without losing quality

Verify the exported SVG:
- No thin lines across the top gap
- No thin lines across the bottom gap
- No unwanted connections between the letters
- No white or black background rectangle
- No unintended visible pixels in transparent areas
- No changes to the original geometry
- Correct rendering on light and dark backgrounds
- Correct rendering at small icon sizes

## Default Logo Measurements

| Property                 | Value           |
|--------------------------|-----------------|
| Canvas                   | 512 x 512 px    |
| Outer square             | 448 x 448 px    |
| Inner square             | 256 x 256 px    |
| Outer square X           | 32 px           |
| Outer square Y           | 32 px           |
| Inner square X           | 128 px          |
| Inner square Y           | 128 px          |
| Outer corner radius      | 64 px           |
| Inner corner radius      | 36.5714285714 px|
| Outer padding            | 32 px           |
| Straight-edge thickness  | 96 px           |
| Top cut width            | 32 px           |
| Top cut height           | 144 px          |
| Top cut X                | 128 px          |
| Top cut Y                | 32 px           |
| Bottom cut width         | 32 px           |
| Bottom cut height        | 144 px          |
| Bottom cut X             | 352 px          |
| Bottom cut Y             | 336 px          |
| Middle bar width         | 256 px          |
| Middle bar height        | 96 px           |
| Middle bar X             | 224 px          |
| Middle bar Y             | 208 px          |
| Additional rounding      | 0 px            |
| Additional rounding range| 0-32 px         |
| Black variant            | #000000         |
| White variant            | #FFFFFF         |
| Background               | Transparent     |
| Number of vector paths   | 2               |

## Rules for Future Adjustments
- Maintain all existing dimensions unless explicitly
  instructed to change them
- Show a visual preview after each adjustment
- Provide exact pixel measurements
- Provide interactive sliders when exploring dimensions
- Allow adjustments to individual edges and positions
- Preserve mathematical precision for corner radii
- Do not introduce additional styling or design changes
- Do not use AI image generation
- Construct the logo using mathematical vector geometry
- Keep the black and white variants geometrically identical
- Maintain fully transparent backgrounds
- Prevent rendering artifacts and unwanted thin lines
- Show previews at 16, 32, 64, 128, and 512 px when
  evaluating icon readability
- Export updated SVG files when requested
- Treat confirmed measurements as the current design
- Do not permanently apply experimental adjustments
  until they are confirmed