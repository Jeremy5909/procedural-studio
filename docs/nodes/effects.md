# Effects nodes

Changing a sound. To mix sounds or change their loudness, use [Math](math.md#math).

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Filter](#filter) · [Delay](#delay) · [Echo](#echo) · [Reverb](#reverb) · [Distortion](#distortion) · [Panner](#panner)

## Filter

<img src="../images/nodes/filter.png" width="232" alt="The Filter node">

Shapes a sound: lowpass, highpass, bandpass, notch and more.

| Type | What it does |
|---|---|
| Lowpass | Keeps what is below Cutoff |
| Highpass | Keeps what is above Cutoff |
| Bandpass | Keeps a band around Cutoff |
| Notch | Removes a band around Cutoff |
| Peaking | Makes a band around Cutoff louder or quieter by Gain |
| Lowshelf | Makes everything below Cutoff louder or quieter by Gain |
| Highshelf | Makes everything above Cutoff louder or quieter by Gain |
| Allpass | Leaves the loudness alone and shifts the timing of the waves around Cutoff |

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The filtered sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Sound input | | | The sound to filter. |
| Type | Menu |  | Lowpass | See the table above. |
| Cutoff | Number, wireable | 20 Hz to 20,000 Hz | 1,000 Hz | The pitch the filter works around. |
| Resonance | Number, wireable | 0.1 to 30 | 0.707 | How sharp it is. High values ring at Cutoff. Hidden for the shelves. |
| Gain | Number, wireable | -24 dB to 24 dB | 0 dB | How much louder or quieter. Shown for Peaking, Lowshelf and Highshelf. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Talking Piano](../examples.md#talking-piano)

## Delay

<img src="../images/nodes/delay.png" width="232" alt="The Delay node">

Plays its input back after a set time.

It plays the sound once, late, with nothing else mixed in. For repeats that fade, use [Echo](#echo).

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The delayed sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Sound input | | | The sound to delay. |
| Time | Number, wireable | 0 s to 5 s | 0.3 s | How late it plays. |

## Echo

<img src="../images/nodes/echo.png" width="232" alt="The Echo node">

Repeats its input with fading echoes.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound with its echoes. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to echo. |
| Time | Number, wireable | 0.003 s to 2 s | 0.3 s | Time between echoes. |
| Feedback | Number, wireable | 0 to 0.95 | 0.4 | How loud each echo is compared to the one before. Higher rings longer. |
| Mix | Number, wireable | 0 to 1 | 0.35 | 0 is only the original and 1 is only the echoes. |

**Inside the group:** a Delay in a Feedback Zone.

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Generative Music](../examples.md#generative-music)

## Reverb

<img src="../images/nodes/reverb.png" width="232" alt="The Reverb node">

Room and hall ambience.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound with its reverb. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Sound input | | | The sound to put in a space. |
| Type | Menu |  | Room | **Room** is a normal space. **Soundboard** is the wooden board of a piano and **Guitar** is the body of a guitar. Both make strings sound like instruments. |
| Size | Number | 0.1 s to 8 s | 2.5 s | How long it rings. |
| Mix | Number, wireable | 0% to 100% | 30% | 0% is only the original and 100% is only the reverb. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Generative Music](../examples.md#generative-music), [Motion Paint](../examples.md#motion-paint)

## Distortion

<img src="../images/nodes/distortion.png" width="232" alt="The Distortion node">

Soft clip, hard clip, wavefold or tube saturation.

| Type | Sound |
|---|---|
| Soft clip | Rounds off the peaks. Warm |
| Hard clip | Cuts the peaks flat. Harsh |
| Wavefold | Folds the peaks back down. Metallic, and it changes a lot with Drive |
| Tube | Bends one side more than the other, like a tube amplifier |

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The distorted sound. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to distort. |
| Type | Menu |  | Soft clip | See the table above. |
| Drive | Number, wireable | 1× to 40× | 4× | How hard the sound is pushed. |
| Mix | Number, wireable | 0 to 1 | 1 | 0 is only the original and 1 is only the distorted sound. |
| Level | Number, wireable | 0 to 1.5 | 0.8 | Loudness at the end. |

**Inside the group:** a chain of Math nodes for each type, with a Menu Switch.

## Panner

<img src="../images/nodes/panner.png" width="232" alt="The Panner node">

Places a sound left or right.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound in stereo. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Sound input | | | The sound to place. |
| Pan | Number, wireable | -1 to 1 | 0 | -1 is left, 0 is the middle and 1 is right. |

---

Previous: [Utilities](utilities.md) · Next: [Instruments](instruments.md)
