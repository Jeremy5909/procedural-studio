# Instruments nodes

Simulated strings, and two instruments built from them.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[String](#string) · [Piano](#piano) · [Acoustic Guitar](#acoustic-guitar)

## String

<img src="../images/nodes/string.png" width="232" alt="The String node">

A string struck by a felt hammer or plucked. It fades like a real one, and hitting it harder makes it brighter.

A simulation of a real string. The hammer mode is based on measurements of grand pianos, and the guitar strings on real string thickness and tension. A hammer presses against the string for a few milliseconds and leaves, and a pluck pulls it aside and lets go. The Piano and Acoustic Guitar are both built around it.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The sound of the string on its own, without a body. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Played by | Menu |  | Hammer | **Hammer** or **Pluck**. |
| Strings | Menu |  | Piano | **Piano wire**, **Steel** or **Nylon** guitar strings. |
| Frequency | Number, wireable | 16 Hz to 8,000 Hz | 261.63 Hz | The pitch. |
| Gate | Number, wireable | 0 to 1 | 0 | The note starts when this goes above 0.5 and is damped when it drops. |
| Velocity | Number, wireable | 0 to 1 | 0.7 | How hard the string is played. Harder is louder and brighter. |
| Hardness | Number, wireable | 0 to 1 | 0.5 | How hard the hammer is, or how narrow the pick. Higher is brighter. |
| Position | Number, wireable | 0.01 to 0.5 | 0.12 | Where the string is hit. 0.5 is the middle and low values are near the end, which is thinner and brighter. |
| Decay | Number, wireable | 0.05× to 5× | 1× | How long the note rings. 2 is twice as long. |
| Stiffness | Number, wireable | 0× to 10× | 1× | How stiff the string is. High values stretch the overtones, more like a bell. |
| Unison detune | Number, wireable | 0 ct to 20 ct | 1 ct | How far apart the strings of one note are tuned. A little makes the note fade in two stages, as on a real piano. |
| Release | Number, wireable | 0.01 s to 5 s | 0.2 s | How long the note takes to stop after Gate turns off. |
| Pedal | Number, wireable | 0 to 1 | 0 | Above 0.5, notes keep ringing after Gate turns off. |

## Piano

<img src="../images/nodes/piano.png" width="232" alt="The Piano node">

A piano: struck strings that ring while the gate is on and are damped when it turns off.

Wire the Frequency and Gate of a Keyboard into it to play chords.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The piano, in stereo. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Frequency | Number, wireable | 16 Hz to 8,000 Hz | 261.63 Hz | The pitch. |
| Gate | Number, wireable | 0 to 1 | 0 | The note starts when this goes above 0.5 and is damped when it drops. |
| Velocity | Number, wireable | 0 to 1 | 0.7 | How hard the string is played. Harder is louder and brighter. |
| Hardness | Number, wireable | 0 to 1 | 0.5 | How hard the hammer felt is. Higher is brighter. |
| Decay | Number, wireable | 0.05× to 5× | 1× | How long the note rings. 2 is twice as long. |
| Release | Number, wireable | 0.01 s to 5 s | 3 s | How long the note takes to stop after Gate turns off. |
| Pedal | Number, wireable | 0 to 1 | 0 | Above 0.5, notes keep ringing after Gate turns off. |
| Knock | Number, wireable | 0 to 1 | 0.3 | Loudness of the thump of the key. |
| Soundboard | Number, wireable | 0 to 1 | 0.75 | How much of the wooden soundboard you hear. |
| Room | Number, wireable | 0 to 1 | 0.12 | How much of the room you hear. |

**Inside the group:** a [String](#string) hit by a hammer, a knock made from Noise, and two Reverbs for the soundboard and the room.

**Used in:** [Talking Piano](../examples.md#talking-piano), [Spectrogram](../examples.md#spectrogram), [Wobbly Piano](../examples.md#wobbly-piano)

## Acoustic Guitar

<img src="../images/nodes/acoustic-guitar.png" width="232" alt="The Acoustic Guitar node">

An acoustic guitar with steel or nylon strings, plucked when the gate turns on.

Each note is played on the string it would be on in standard tuning, E A D G B E.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The guitar, in stereo. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Strings | Menu |  | Steel | **Steel** or **Nylon**. Piano wire is on the list as well. |
| Frequency | Number, wireable | 16 Hz to 8,000 Hz | 196 Hz | The pitch. |
| Gate | Number, wireable | 0 to 1 | 0 | The note starts when this goes above 0.5 and is damped when it drops. |
| Velocity | Number, wireable | 0 to 1 | 0.7 | How hard the string is played. Harder is louder and brighter. |
| Hardness | Number, wireable | 0 to 1 | 0.75 | How narrow the pick is. Higher is brighter. |
| Position | Number, wireable | 0.01 to 0.5 | 0.18 | Where the string is plucked. Low values are near the bridge, which is thinner and brighter. |
| Decay | Number, wireable | 0.05× to 5× | 1× | How long the note rings. 2 is twice as long. |
| Release | Number, wireable | 0.01 s to 5 s | 0.12 s | How long the note takes to stop after Gate turns off. |
| Let ring | Number, wireable | 0 to 1 | 0 | Above 0.5, notes keep ringing after Gate turns off. |
| Pick click | Number, wireable | 0 to 1 | 0.15 | Loudness of the click of the pick. |

**Inside the group:** a [String](#string) that is plucked, a short click, and two Reverbs for the body and the room.

---

Previous: [Effects](effects.md) · Next: [Particles](particles.md)
