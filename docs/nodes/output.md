# Output nodes

Hearing and seeing the result.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Image Output](#image-output) · [Speakers](#speakers) · [Number](#number) · [Oscilloscope](#oscilloscope)

## Image Output

<img src="../images/nodes/image-output.png" width="292" alt="The Image Output node">

Shows an image.

**Show as background** fills the window with the picture, behind the nodes. Only one can be the background at a time. Make the node bigger to see the picture more clearly.

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#808080` | The picture to show. It also takes numbers, shown as grey. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Talking Piano](../examples.md#talking-piano), [Generative Music](../examples.md#generative-music), [Julia Morph](../examples.md#julia-morph), [Spectrogram](../examples.md#spectrogram), [Marble](../examples.md#marble), [Wobbly Piano](../examples.md#wobbly-piano), [Reaction Diffusion](../examples.md#reaction-diffusion), [Swarm](../examples.md#swarm), [Lissajous Curve](../examples.md#lissajous-curve), [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth), [Eel](../examples.md#eel), [Motion Paint](../examples.md#motion-paint)

## Speakers

<img src="../images/nodes/speakers.png" width="252" alt="The Speakers node">

Plays a signal through your speakers.

Several Speakers play together. A limiter keeps the total from getting too loud.

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to play. Several values in one wire are mixed. |
| Volume | Number, wireable | 0% to 100% | 50% | How loud it is. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Talking Piano](../examples.md#talking-piano), [Generative Music](../examples.md#generative-music), [Spectrogram](../examples.md#spectrogram), [Wobbly Piano](../examples.md#wobbly-piano), [Motion Paint](../examples.md#motion-paint)

## Number

<img src="../images/nodes/number.png" width="232" alt="The Number node">

Shows the live value wired into it, with a short history, and passes it on.

Handy for finding out what a wire carries.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The same number, passed on. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0 | The number to show. A picture shows the value in its middle. |
| Decimals | Whole number | 0 to 6 | 3 | Digits after the decimal point. |

**Used in:** [Swarm](../examples.md#swarm)

## Oscilloscope

<img src="../images/nodes/oscilloscope.png" width="252" alt="The Oscilloscope node">

Shows a signal as a waveform.

**Outputs**

| Name | Carries | |
|---|---|---|
| Through | Sound | The same sound, passed on. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Sound input | | | The sound to show. |
| View | Menu |  | Waveform | **Waveform** shows the shape of the sound and **Spectrum** shows how loud each pitch is. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth)

---

Previous: [Transform](transform.md)
