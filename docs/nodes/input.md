# Input nodes

Things that come from you or from outside: numbers you set, time, the mouse, keys, camera and files.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Value](#value) · [Color](#color) · [Time](#time) · [Mouse](#mouse) · [Keyboard](#keyboard) · [Coordinates](#coordinates) · [Camera](#camera) · [Microphone](#microphone) · [Motion](#motion) · [Sound File](#sound-file)

## Value

<img src="../images/nodes/value.png" width="232" alt="The Value node">

A constant number.

Wire one Value into several nodes to change them all at once. You can also type math into it, such as `pi/2`, `2(1+3)` or `sqrt2`.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The number. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number | -10 to 10 | 0.5 | The number to send out. |

**Used in:** [Swarm](../examples.md#swarm)

## Color

<img src="../images/nodes/color.png" width="232" alt="The Color node">

A constant color from a picker.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The color. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color |  | `#e8643c` | Opens a color picker. |

## Time

<img src="../images/nodes/time.png" width="232" alt="The Time node">

Seconds since start.

It never jumps when Speed changes, so you can turn Speed while something is moving. **R** sets it back to 0.

**Outputs**

| Name | Carries | |
|---|---|---|
| Seconds | Number | Seconds counted so far, multiplied by Speed. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Speed | Number, wireable | 0 to 10 | 1 | How fast it counts. 1 is real time and 0 stops it. |

**Used in:** [Julia Morph](../examples.md#julia-morph), [Marble](../examples.md#marble), [Wobbly Piano](../examples.md#wobbly-piano), [Lissajous Curve](../examples.md#lissajous-curve)

## Mouse

<img src="../images/nodes/mouse.png" width="232" alt="The Mouse node">

Where the pointer is on screen, from 0 to 1, and whether a button is held.

The position is measured on a square in the middle of the editor, the same square a background picture fills. 0, 0 is the bottom left.

**Outputs**

| Name | Carries | |
|---|---|---|
| X | Number | 0 at the left, 1 at the right. |
| Y | Number | 0 at the bottom, 1 at the top. |
| Button | Number | 1 while a mouse button is held, otherwise 0. |

**Used in:** [Wobbly Piano](../examples.md#wobbly-piano), [Swarm](../examples.md#swarm), [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth), [Eel](../examples.md#eel)

## Keyboard

<img src="../images/nodes/keyboard.png" width="292" alt="The Keyboard node">

An on-screen piano you play with the mouse or your computer keyboard. Notes wired in light up their keys and are passed on. It can play several notes at once.

Click the node once, then play with your computer keyboard. **A S D F G H J K L ;** and **'** are white keys, and **W E T Y U O P** are the black ones between them. **Z** and **X** move down and up an octave.

You can hold up to 10 keys. Frequency and Gate are diamonds, so every held key travels in the same wire (see [several values in one wire](../guide.md#several-values-in-one-wire)).

Notes can also be wired in. Their keys light up, brighter for louder notes, and they pass through to the outputs, so a Keyboard can sit between anything that makes notes and an instrument to show what is being played. That works with up to 31 notes at once, and you can play along.

**Outputs**

| Name | Carries | |
|---|---|---|
| Frequency | Number | The pitch of each held key, in Hz. |
| Gate | Number | 1 while a key is held, 0 when it is let go. |
| Velocity | Number | How hard each note is played, from 0 to 1. |
| Note | Number | The newest key as a MIDI note number. Middle C is 60. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Frequency | Number input | | | Notes to show and pass on, in Hz. |
| Gate | Number input | | | Which of those notes are on. |
| Velocity | Number, wireable | 0 to 1 | 0.7 | How hard your own keys are played. With notes wired in, it can carry a value for each note. |
| Octave | Whole number | 0 to 8 | 4 | The octave of the lowest key shown. |
| Octaves | Whole number | 1 to 8 | 2 | How many octaves are shown. |
| Glide | Number, wireable | 0 s to 1 s | 0 s | How long the pitch takes to slide from one note to the next. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Talking Piano](../examples.md#talking-piano), [Spectrogram](../examples.md#spectrogram), [Wobbly Piano](../examples.md#wobbly-piano)

## Coordinates

<img src="../images/nodes/coordinates.png" width="468" alt="The Coordinates node">

Where each pixel is: X, Y, distance to the center and angle around it.

Most patterns start here. Each pixel gets its own values, so any math you do on them is done for every pixel. X and Y run from 0 to 1, with 0, 0 at the bottom left.

**Outputs**

| Name | Carries | |
|---|---|---|
| X | Number | 0 at the left edge, 1 at the right. |
| Y | Number | 0 at the bottom, 1 at the top. |
| Distance to center | Number | 0 in the middle, 0.5 at the middle of each edge. |
| Angle | Number | The direction from the center, going from 0 to 1 counterclockwise. 0 points right. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Marble](../examples.md#marble), [Wobbly Piano](../examples.md#wobbly-piano)

## Camera

<img src="../images/nodes/camera.png" width="252" alt="The Camera node">

The live camera picture.

Press **Start camera** and allow access. The picture is mirrored and cropped to a square. It is black until the camera starts, and the camera turns off when you delete the node.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The live picture. |

**Used in:** [Reaction Diffusion](../examples.md#reaction-diffusion), [Motion Paint](../examples.md#motion-paint)

## Microphone

<img src="../images/nodes/microphone.png" width="252" alt="The Microphone node">

The live sound from the microphone.

Press **Start microphone** and allow access. Echo cancellation, noise reduction and automatic volume are turned off so the sound stays untouched. Use headphones if you send it to Speakers, or it will howl.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The live sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Gain | Number, wireable | 0 to 4 | 1 | How much louder or quieter to make it. 1 leaves it alone. |

## Motion

<img src="../images/nodes/motion.png" width="252" alt="The Motion node">

How the device is tilted, and how hard it is shaken.

This needs a phone or tablet. Press **Start motion** and allow access.

**Outputs**

| Name | Carries | |
|---|---|---|
| Tilt X | Number | Left to right tilt, from -1 to 1. It reaches the ends at 45°. |
| Tilt Y | Number | Front to back tilt, from -1 to 1. It reaches the ends at 90°. |
| Shake | Number | How hard the device is being shaken, from 0 to 1. |

## Sound File

<img src="../images/nodes/sound-file.png" width="272" alt="The Sound File node">

A sound loaded from a file. It plays while Gate is on, or with Once, one time through whenever Gate turns on.

Press **Open sound**, or drop a sound file on the canvas. Any format your browser can play works. The node shows the outline of the sound, filled in up to where it is playing. The file is saved inside the project.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound, in stereo if the file is. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Gate | Number, wireable | 0 to 1 | 1 | Plays while above 0.5. In Once mode it starts the sound each time it turns on. |
| Speed | Number, wireable | 0.1× to 4× | 1× | Playback speed. Pitch changes with it, like a tape. |
| Play | Menu |  | Repeat | **Repeat** loops while Gate is on. **Once** plays from the start to the end each time Gate turns on. |

**Used in:** [Talking Piano](../examples.md#talking-piano)

---

Next: [Signal](signal.md)
