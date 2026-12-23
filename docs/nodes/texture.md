# Texture nodes

Pictures made from nothing, from words or from a file.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Image Texture](#image-texture) · [Text](#text) · [Shape](#shape) · [Curve Zone](#curve-zone) · [Gradient Texture](#gradient-texture) · [Noise Texture](#noise-texture) · [Voronoi Texture](#voronoi-texture) · [Checker Texture](#checker-texture) · [Mandelbrot Fractal](#mandelbrot-fractal)

## Image Texture

<img src="../images/nodes/image-texture.png" width="488" alt="The Image Texture node">

A picture loaded from a file.

Press **Open image**, or drop a picture on the canvas. The picture is cropped to a square of 768 pixels and saved inside the project. Until you open one, the node shows a colorful checker pattern.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The picture. |
| Alpha | Number | How solid the picture is at each pixel. 1 is solid and 0 is see-through. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Extension | Menu |  | Repeat | What to show outside the edges of the picture, for example after shrinking it with Transform. **Repeat** tiles it, **Extend** stretches the edge pixels and **Clip** shows black. |

## Text

<img src="../images/nodes/text.png" width="488" alt="The Text node">

Words drawn as an image.

Type in the box on the node. It takes more than one line.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The words in their color, on black. |
| Fac | Number | 1 on the letters, 0 around them. Useful as a mask. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Font | Menu |  | Sans | Sans, Serif, Mono or Impact. |
| Weight | Menu |  | Bold | Regular or Bold. |
| Align | Menu |  | Center | Left, Center or Right. |
| Size | Number, wireable | 0.01 to 1 | 0.2 | Height of the letters. 1 is the whole picture. |
| Center X | Number, wireable | -1 to 2 | 0.5 | Where the middle of the text sits, left to right. |
| Center Y | Number, wireable | -1 to 2 | 0.5 | Where the middle of the text sits, bottom to top. |
| Color | Color, wireable |  | `#ffffff` | The color of the words. |

**Used in:** [Talking Piano](../examples.md#talking-piano), [Touch the Words](../examples.md#touch-the-words)

## Shape

<img src="../images/nodes/shape.png" width="468" alt="The Shape node">

A circle, ring, polygon or star.

**Outputs**

| Name | Carries | |
|---|---|---|
| Fac | Number | 1 inside the shape, 0 outside. |
| Distance | Number | How far each pixel is from the edge. Negative inside. Use it for glows and outlines. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Shape | Menu |  | Circle | Circle, Ring, Polygon or Star. |
| Center X | Number, wireable | -1 to 2 | 0.5 | Position, left to right. |
| Center Y | Number, wireable | -1 to 2 | 0.5 | Position, bottom to top. |
| Size | Number, wireable | 0 to 1 | 0.25 | The radius. 0.5 reaches the edges of the picture. |
| Sides | Whole number, wireable | 3 to 16 | 5 | Corners of the polygon or points of the star. |
| Rotation | Number, wireable | -360 to 360 | 0 | Turns the shape, in degrees. |
| Thickness | Number, wireable | 0 to 0.5 | 0.03 | How thick the ring is. |
| Softness | Number, wireable | 0 to 0.2 | 0.004 | How blurry the edge is. |

**Inside the group:** the distance to each kind of shape worked out with Math, a Menu Switch to pick one, and a soft edge.

**Used in:** [Generative Music](../examples.md#generative-music), [Swarm](../examples.md#swarm), [Motion Paint](../examples.md#motion-paint)

## Curve Zone

<img src="../images/nodes/curve-zone.png" width="484" alt="The Curve Zone nodes">

Draws a curve. The nodes between Start and End run for every point along it and give its X and Y.

Adding it gives you two nodes. The nodes you wire between them run once for every point on the curve. T counts along the curve, and you turn it into an X and a Y.

For a circle, set X to `cos(T) × 0.3 + 0.5` and Y to `sin(T) × 0.3 + 0.5`. Until you wire in X or Y, nothing is drawn.

### Curve Start

**Outputs**

| Name | Carries | |
|---|---|---|
| T | Number | Goes from From to To along the curve. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| From | Number, wireable | -100 to 100 | 0 | The first value of T. |
| To | Number, wireable | -100 to 100 | 2π | The last value of T. The default is 2π, one full turn. |
| Points | Whole number, wireable | 2 to 512 | 200 | How many points the curve is made of. Use more for tight bends. |

### Curve End

**Outputs**

| Name | Carries | |
|---|---|---|
| Fac | Number | 1 on the curve, 0 elsewhere. |
| Distance | Number | How far each pixel is from the curve. Negative on the line or inside the filled shape. |
| T | Number | The value of T at the nearest place on the curve, for coloring along it. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Draw | Menu |  | Line | **Line** leaves the ends open, **Closed line** joins them and **Filled** fills the inside. |
| X | Number, wireable | -1 to 2 | 0.5 | Where each point is, left to right. |
| Y | Number, wireable | -1 to 2 | 0.5 | Where each point is, bottom to top. |
| Thickness | Number, wireable | 0 to 0.5 | 0.01 | Width of the line. It can depend on T, so a line can get thinner along the way. |
| Softness | Number, wireable | 0 to 0.2 | 0.004 | How blurry the edge is. |

**Used in:** [Lissajous Curve](../examples.md#lissajous-curve)

## Gradient Texture

<img src="../images/nodes/gradient-texture.png" width="468" alt="The Gradient Texture node">

A smooth gradient across the image.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The gradient as a grey picture. |
| Fac | Number | The same gradient as a number from 0 to 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Type | Menu |  | Linear | **Linear** goes left to right, **Diagonal** corner to corner, **Radial** fades out from the center in a cone and **Spherical** fades like a lit ball. |

**Inside the group:** Coordinates and Math for each type, with a Menu Switch.

## Noise Texture

<img src="../images/nodes/noise-texture.png" width="468" alt="The Noise Texture node">

Cloudy fractal noise.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | Colored noise, different in red, green and blue. |
| Fac | Number | Grey noise from 0 to 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Scale | Number, wireable | 0.1 to 100 | 5 | Higher makes the clouds smaller. |
| Detail | Whole number, wireable | 1 to 8 | 4 | How many finer layers are added on top. |
| Roughness | Number, wireable | 0% to 100% | 50% | How strong the finer layers are. |
| W | Number, wireable | -100 to 100 | 0 | Moves through the noise without sliding it. Wire Time in to make it flow and change. |

**Used in:** [Marble](../examples.md#marble)

## Voronoi Texture

<img src="../images/nodes/voronoi-texture.png" width="468" alt="The Voronoi Texture node">

Cell pattern with a random color per cell.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | A random color for each cell. |
| Distance | Number | Distance to the middle of the nearest cell. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Scale | Number, wireable | 0.1 to 100 | 6 | Higher makes the cells smaller. |
| W | Number, wireable | -100 to 100 | 0 | Moves through the pattern. Wire Time in to make the cells move. |

## Checker Texture

<img src="../images/nodes/checker-texture.png" width="468" alt="The Checker Texture node">

Alternating squares of two colors.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The two-color pattern. |
| Fac | Number | 0 on Color 1 and 1 on Color 2. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Scale | Number, wireable | -10 to 10 | 8 | How many squares fit across. |
| Color 1 | Color, wireable |  | `#e6e6e6` | The first color. |
| Color 2 | Color, wireable |  | `#2b2b2b` | The second color. |

**Inside the group:** Coordinates multiplied, rounded down and added, then every second square picked with Modulo.

**Used in:** [Cloth](../examples.md#cloth)

## Mandelbrot Fractal

<img src="../images/nodes/mandelbrot-fractal.png" width="468" alt="The Mandelbrot Fractal node">

A Mandelbrot set texture.

The colors move slowly by themselves. Open the group to change the Color Ramp or stop the movement.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The colored fractal. |
| Fac | Number | How long each point took to escape, from 0 to 1. Points inside the set never do and give 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Center X | Number, wireable | -10 to 10 | -0.6 | Where to look, left to right. |
| Center Y | Number, wireable | -10 to 10 | 0 | Where to look, bottom to top. |
| Size | Number, wireable | -10 to 10 | 3 | How much of the fractal is shown. Lower it to zoom in. |
| Iterations | Whole number, wireable | 1 to 256 | 80 | How many times the formula runs. More shows finer detail near the edge. |

**Inside the group:** a Repeat Zone that runs the formula with plain Math nodes, then a Color Ramp.

---

Previous: [Signal](signal.md) · Next: [Color](color.md)
