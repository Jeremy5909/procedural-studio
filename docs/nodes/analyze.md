# Analyze nodes

Turning a sound or a picture into numbers you can use elsewhere.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Level](#level) · [Movement](#movement) · [Color Match](#color-match) · [Find Position](#find-position) · [Audio Analyzer](#audio-analyzer)

## Level

<img src="../images/nodes/level.png" width="232" alt="The Level node">

How loud a sound is right now, as a number.

**Outputs**

| Name | Carries | |
|---|---|---|
| Level | Number | The loudness. A full-scale sine gives about 0.7. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to measure. |
| Smoothing | Number, wireable | 0.005 s to 2 s | 0.08 s | How slowly the number follows the sound. Low values are quick and jumpy. |

**Inside the group:** the sound squared, averaged with a lowpass Filter, then a square root.

## Movement

<img src="../images/nodes/movement.png" width="232" alt="The Movement node">

White where a picture is changing, black where it is still.

Made for the Camera, and it works on any moving picture.

**Outputs**

| Name | Carries | |
|---|---|---|
| Fac | Number | 1 where the picture is changing, 0 where it is still. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#000000` | The picture to watch. |
| Threshold | Number, wireable | 0 to 1 | 0.08 | How big a change has to be before it counts. |
| Time | Number, wireable | 0 s to 5 s | 0.1 s | How long a change stays visible. |

**Inside the group:** a Feedback Zone holding a slowly updated copy of the picture, compared with the live one.

**Used in:** [Reaction Diffusion](../examples.md#reaction-diffusion), [Motion Paint](../examples.md#motion-paint)

## Color Match

<img src="../images/nodes/color-match.png" width="232" alt="The Color Match node">

White where a picture is close to a color, fading to black as it gets further from it.

**Outputs**

| Name | Carries | |
|---|---|---|
| Fac | Number | 1 where the picture has the target color, fading to 0. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#000000` | The picture to search. |
| Target | Color, wireable |  | `#ff3030` | The color to look for. |
| Tolerance | Number, wireable | 0 to 1 | 0.3 | How different a color can be before it gives 0. |

**Inside the group:** the distance between the two colors, worked out with Math.

## Find Position

<img src="../images/nodes/find-position.png" width="232" alt="The Find Position node">

Where the bright part of a picture is, and how much of the picture it fills.

Put Movement or Color Match in front of it to follow something in the camera picture.

**Outputs**

| Name | Carries | |
|---|---|---|
| X | Number | Middle of the bright part, left to right. |
| Y | Number | Middle of the bright part, bottom to top. |
| Amount | Number | How much of the picture is bright, from 0 to 1. |
| Found | Number | 1 when there is enough brightness to follow, otherwise 0. X and Y stay where they were while it is 0. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Fac | Number, wireable | 0 to 1 | 0 | The picture to search. Bright counts and black does not. |
| Smallest | Number, wireable | 0 to 0.5 | 0.002 | How much has to be bright before it counts as found. |

**Inside the group:** a Sample set to Average, some Math, and a Feedback Zone that remembers the last position.

**Used in:** [Motion Paint](../examples.md#motion-paint)

## Audio Analyzer

<img src="../images/nodes/audio-analyzer.png" width="232" alt="The Audio Analyzer node">

Splits a sound into Bass, Mid, High and Loudness numbers.

**Outputs**

| Name | Carries | |
|---|---|---|
| Bass | Number | Loudness below about 150 Hz. |
| Mid | Number | Loudness around 1 kHz. |
| High | Number | Loudness above about 4 kHz. |
| Loudness | Number | Loudness of the whole sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to measure. |
| Gain | Number, wireable | -10 to 10 | 4 | Multiplies all four numbers. |

**Inside the group:** three Filters and four Level nodes.

---

Previous: [Convert](convert.md) · Next: [Utilities](utilities.md)
