# Convert nodes

Turning sound into a picture and back. See [sound as a picture](../guide.md#sound-as-a-picture).

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Sound to Spectrogram](#sound-to-spectrogram) · [Spectrogram to Sound](#spectrogram-to-sound)

## Sound to Spectrogram

<img src="../images/nodes/sound-to-spectrogram.png" width="232" alt="The Sound to Spectrogram node">

Draws the last few seconds of a sound: time goes right, pitch goes up, and louder is brighter.

The picture covers 40 Hz to 16 kHz, with every octave taking the same height. The right edge is now. The node previews what it sends out. It is added for you when you wire a sound into an image node.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The spectrogram. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Signal | Sound input | | | The sound to draw. |
| Length | Number, wireable | 0.5 s to 10 s | 4 s | How many seconds the picture covers. |

**Used in:** [Spectrogram](../examples.md#spectrogram)

## Spectrogram to Sound

<img src="../images/nodes/spectrogram-to-sound.png" width="232" alt="The Spectrogram to Sound node">

Plays a picture as sound, one column at a time: height is pitch and brightness is loudness.

It reads one column of the picture and plays it, treating the picture as a spectrogram. Any picture works, including a photo or text. The sound is mono and arrives about 0.1 seconds late. Low notes less than about 25 Hz apart blur together. It is added for you when you wire a picture into a sound node.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#000000` | The picture to play. |
| Position | Number, wireable | 0 to 1 | 1 | Which column to play. 1 is the right edge, which is now. Move it left to play the past. |

**Used in:** [Spectrogram](../examples.md#spectrogram)

---

Previous: [Math](math.md) · Next: [Analyze](analyze.md)
