# Math nodes

Arithmetic on numbers, sound and colors.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Math](#math) · [Map Range](#map-range) · [Quantize](#quantize)

## Math

<img src="../images/nodes/math.png" width="232" alt="The Math node">

Adds, mixes, blends and compares numbers, sounds and colors.

One node for all arithmetic. It works on numbers, on sound and on colors, and Type changes to Color by itself when you wire a color in. Two sounds go together with **Add**, a sound gets quieter with **Multiply**, and **Mix** crossfades two of anything.

| Operation | Result |
|---|---|
| Add, Subtract, Multiply, Divide | Arithmetic on A and B |
| Mix | A at Factor 0, B at Factor 1 |
| Power | A to the power of B |
| Minimum, Maximum | The smaller or larger of the two |
| Modulo | What is left after dividing A by B |
| Less than, Greater than | 1 if true, 0 if not |
| Absolute | A without its minus sign |
| Square root, Exponent, Logarithm | √A, *e* to the power of A, natural log of A |
| Floor, Ceiling, Round | A rounded down, up, or to the nearest whole number |
| Fraction | The part of A after the decimal point |
| Sine, Cosine, Tangent | Trigonometry, in radians |
| Arctan2 | The angle of the point with height A and width B, in radians |
| Hyperbolic tangent | Bends A smoothly into the range -1 to 1. On sound this is soft clipping |
| Sign | -1, 0 or 1 |
| Clamp 0 to 1 | A, kept between 0 and 1 |
| Smoothstep | Like Clamp, with a soft start and end |
| Ping-pong | Goes up to B, back down to 0, and up again |
| Difference | How far apart A and B are |
| Screen, Overlay, Soft light, Color dodge, Color burn | Blend modes, for colors only |

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The result. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Type | Menu |  | Value | **Value** or **Color**. Hidden until a color is involved. |
| Operation | Menu |  | Add | What to do. See the table above. |
| A | Number, wireable | -10 to 10 | 0.5 | The first value. |
| B | Number, wireable | -10 to 10 | 0.5 | The second value. Hidden for operations that only use A. |
| Factor | Number, wireable | 0% to 100% | 100% | How much of the result to use. Shown for Mix, the blend modes and most color operations. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Generative Music](../examples.md#generative-music), [Julia Morph](../examples.md#julia-morph), [Marble](../examples.md#marble), [Wobbly Piano](../examples.md#wobbly-piano), [Reaction Diffusion](../examples.md#reaction-diffusion), [Lissajous Curve](../examples.md#lissajous-curve), [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth), [Eel](../examples.md#eel), [Motion Paint](../examples.md#motion-paint)

## Map Range

<img src="../images/nodes/map-range.png" width="232" alt="The Map Range node">

Remaps its input from one range to another.

Use it to fit one thing to another, such as turning a mouse position from 0 to 1 into a frequency from 200 to 2000. Values outside the first range carry on past the second. It works on colors too.

**Outputs**

| Name | Carries | |
|---|---|---|
| Result | Number | The remapped value. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0.5 | What to remap. |
| From Min | Number, wireable | -10 to 10 | 0 | The low end of the range it comes in. |
| From Max | Number, wireable | -10 to 10 | 1 | The high end of the range it comes in. |
| To Min | Number, wireable | -10 to 10 | 0 | What From Min becomes. |
| To Max | Number, wireable | -10 to 10 | 1 | What From Max becomes. |

**Inside the group:** six Math nodes.

**Used in:** [Swarm](../examples.md#swarm), [Eel](../examples.md#eel)

## Quantize

<img src="../images/nodes/quantize.png" width="232" alt="The Quantize node">

Snaps a 0–1 value to the notes of a scale, as a frequency and a note number.

**Outputs**

| Name | Carries | |
|---|---|---|
| Frequency | Number | The chosen note in Hz, ready for an Oscillator. |
| Note | Number | The same note as a MIDI number. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | 0 to 1 | 0.5 | Picks the note. 0 is the lowest in the range and 1 the highest. |
| Scale | Menu |  | Pentatonic | Major, Minor, Pentatonic, Minor pentatonic, Blues, Dorian or Chromatic. |
| Root | Menu |  | A | The note the scale starts on. |
| Octave | Whole number, wireable | 0 to 7 | 3 | The octave of the lowest note. |
| Octaves | Whole number, wireable | 1 to 5 | 2 | How many octaves the range covers. |

**Used in:** [Generative Music](../examples.md#generative-music)

---

Previous: [Color](color.md) · Next: [Convert](convert.md)
