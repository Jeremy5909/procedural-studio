# Transform nodes

Moving, folding, blurring and warping pictures. They work on spectrograms too.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Transform](#transform) · [Warp](#warp) · [Sample](#sample) · [Tile](#tile) · [Mirror](#mirror) · [Kaleidoscope](#kaleidoscope) · [Blur](#blur) · [Sharpen](#sharpen)

## Transform

<img src="../images/nodes/transform.png" width="468" alt="The Transform node">

Moves, rotates and stretches an image.

On a spectrogram, Offset Y changes the pitch and Offset X moves the sound in time.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The moved picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#ffffff` | The picture to move. |
| Offset X | Number, wireable | -2 to 2 | 0 | Moves it right. |
| Offset Y | Number, wireable | -2 to 2 | 0 | Moves it up. |
| Rotate | Number, wireable | -360° to 360° | 0° | Turns it, in degrees. |
| Scale X | Number, wireable | 0.05 to 20 | 1 | Stretches it sideways. 2 is twice as wide. |
| Scale Y | Number, wireable | 0.05 to 20 | 1 | Stretches it up and down. |
| Center X | Number, wireable | 0 to 1 | 0.5 | The point it turns and scales around, left to right. |
| Center Y | Number, wireable | 0 to 1 | 0.5 | The same point, bottom to top. |

**Inside the group:** Coordinates changed with Math, then a Sample that reads the picture there.

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth)

## Warp

<img src="../images/nodes/warp.png" width="468" alt="The Warp node">

Moves parts of its input by a second input: sideways in a picture, in time in a sound.

In a picture, the red of Warp by moves pixels sideways and the green moves them up and down. Middle grey moves nothing. In a sound, Warp by moves the sound in time. Slow waves bend the pitch like a worn tape and fast waves add new tones.

**Outputs**

| Name | Carries | |
|---|---|---|
| Output | Color | The warped picture or sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Color, wireable |  | `#ffffff` | What to warp. |
| Warp by | Color, wireable |  | `#808080` | What moves it. A Noise Texture or an Oscillator works well. |
| Amount | Number, wireable | 0 to 1 | 0.2 | How far it moves. 0 changes nothing. |

**Inside the group:** for a picture, Coordinates pushed by Separate Color and read with a Sample. For a sound, the inside changes to a Delay whose time keeps moving.

**Used in:** [Marble](../examples.md#marble), [Wobbly Piano](../examples.md#wobbly-piano)

## Sample

<img src="../images/nodes/sample.png" width="232" alt="The Sample node">

Its Color input at one point (X, Y), or averaged over the whole image.

X and Y can be different for every pixel, which is how Transform, Tile, Mirror and Warp move a picture around.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The color that was read. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Mode | Menu |  | Point | **Point** reads one place and **Average** gives the average of the whole picture. |
| X | Number, wireable | -2 to 2 | 0.5 | Where to read, left to right. Shown for Point. |
| Y | Number, wireable | -2 to 2 | 0.5 | Where to read, bottom to top. Shown for Point. |
| Color | Color, wireable |  | `#ffffff` | The picture to read from. |

## Tile

<img src="../images/nodes/tile.png" width="468" alt="The Tile node">

Repeats an image in a grid.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The tiled picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#ffffff` | The picture to repeat. |
| Count X | Number, wireable | 1 to 32 | 3 | Copies across. |
| Count Y | Number, wireable | 1 to 32 | 3 | Copies up and down. |

**Inside the group:** Coordinates multiplied, with only the fraction kept, and a Sample.

## Mirror

<img src="../images/nodes/mirror.png" width="468" alt="The Mirror node">

Mirrors an image left-right and/or top-bottom.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The mirrored picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#ffffff` | The picture to mirror. |
| Mirror X | Number, wireable | 0 to 1 | 1 | 1 replaces the right half with a mirror image of the left half. 0 leaves it alone. |
| Mirror Y | Number, wireable | 0 to 1 | 0 | 1 replaces the top half with a mirror image of the bottom half. 0 leaves it alone. |

**Inside the group:** Coordinates folded in the middle, and a Sample.

## Kaleidoscope

<img src="../images/nodes/kaleidoscope.png" width="468" alt="The Kaleidoscope node">

Folds an image into mirrored slices around the center.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The folded picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#ffffff` | The picture to fold. |
| Segments | Whole number, wireable | 1 to 32 | 6 | How many slices there are. |
| Rotate | Number, wireable | -360 to 360 | 0 | Turns the slices, in degrees. |

**Inside the group:** Coordinates turned into an angle and a distance, folded, and turned back.

## Blur

<img src="../images/nodes/blur.png" width="468" alt="The Blur node">

Softens a color by averaging it with its surroundings, with Gaussian or even (Box) weighting.

On a spectrogram, Size X makes notes run together and Size Y blurs their pitch.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The blurred picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Type | Menu |  | Gaussian | **Gaussian** is smooth and **Box** averages evenly, with a harder look. |
| Size X | Number, wireable | 0 to 0.2 | 0.02 | How far it blurs sideways. 1 would be the whole width. |
| Size Y | Number, wireable | 0 to 0.2 | 0.02 | How far it blurs up and down. |
| Color | Color, wireable |  | `#ffffff` | The picture to blur. |

**Used in:** [Spectrogram](../examples.md#spectrogram), [Reaction Diffusion](../examples.md#reaction-diffusion)

## Sharpen

<img src="../images/nodes/sharpen.png" width="468" alt="The Sharpen node">

Brings out edges and fine detail in a color by pushing it away from its blurred surroundings.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The sharpened picture. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Amount | Number, wireable | 0 to 5 | 1 | How strong it is. |
| Size | Number, wireable | 0 to 0.05 | 0.004 | How wide an area around each edge it works on. |
| Color | Color, wireable |  | `#ffffff` | The picture to sharpen. |

**Used in:** [Reaction Diffusion](../examples.md#reaction-diffusion)

---

Previous: [Particles](particles.md) · Next: [Output](output.md)
