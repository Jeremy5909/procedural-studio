# Signal nodes

Waves, noise, timing and nodes that remember or follow a value over time.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Oscillator](#oscillator) · [Noise](#noise) · [LFO](#lfo) · [Envelope](#envelope) · [Clock](#clock) · [Count](#count) · [Smooth](#smooth) · [Change](#change) · [Hold](#hold) · [Random](#random)

## Oscillator

<img src="../images/nodes/oscillator.png" width="232" alt="The Oscillator node">

A repeating wave at audio rate: sine, square, saw or triangle.

It also works in pictures and as a slow control. At low frequencies its output is a number that swings between -1 and 1. Give it several frequencies in one wire and it plays them all.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The wave, between -1 and 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| FM in | Sound input | | | A sound that pushes the frequency up and down very fast, which adds new overtones (frequency modulation). |
| Wave | Menu |  | Sine | **Sine** is a pure tone, **Triangle** is soft, **Square** is hollow and **Sawtooth** is bright and buzzy. |
| Frequency | Number, wireable | 0.01 Hz to 20,000 Hz | 220 Hz | The pitch, or how many times a second the wave repeats. |
| Detune | Number, wireable | -1,200 ct to 1,200 ct | 0 ct | A small pitch change in cents. 100 cents is one semitone. |
| FM amount | Number, wireable | 0 Hz to 5,000 Hz | 200 Hz | How far FM in moves the frequency. Shown only while something is wired into FM in. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Generative Music](../examples.md#generative-music), [Wobbly Piano](../examples.md#wobbly-piano), [Motion Paint](../examples.md#motion-paint)

## Noise

<img src="../images/nodes/noise.png" width="232" alt="The Noise node">

A random signal: white, pink or brown.

**Outputs**

| Name | Carries | |
|---|---|---|
| Signal | Sound | The noise. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Menu |  | White | **White** is equally strong at all pitches and hisses. **Pink** is softer at the top. **Brown** rumbles. |
| Level | Number, wireable | 0% to 100% | 70% | How loud it is. |

## LFO

<img src="../images/nodes/lfo.png" width="232" alt="The LFO node">

A slow repeating wave.

LFO stands for low frequency oscillator. Use it to move any setting back and forth.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | A number that swings from Center minus Depth to Center plus Depth. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Wave | Menu |  | Sine | The shape of the movement: Sine, Square, Sawtooth or Triangle. |
| Rate | Number, wireable | 0.01 to 50 | 2 | How many times a second it repeats. |
| Depth | Number, wireable | 0 to 5,000 | 400 | How far it swings to each side. |
| Center | Number, wireable | -20,000 to 20,000 | 800 | The middle of the swing. |

**Inside the group:** an Oscillator, multiplied by Depth, with Center added.

## Envelope

<img src="../images/nodes/envelope.png" width="232" alt="The Envelope node">

Rises when Gate turns on, settles to Sustain, and falls when Gate turns off.

Multiply a sound by an Envelope to give it a start and an end. It shapes anything else that should happen once per note, too, such as a filter opening or a shape growing.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | A number from 0 to 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Gate | Number, wireable | 0 to 1 | 0 | The note starts when this goes above 0.5 and ends when it drops below. |
| Attack | Number, wireable | 0.001 s to 10 s | 0.01 s | Time to rise from 0 to 1. |
| Decay | Number, wireable | 0.001 s to 10 s | 0.2 s | Time to fall from 1 to Sustain. |
| Sustain | Number, wireable | 0% to 100% | 60% | The level it stays at while Gate is on. |
| Release | Number, wireable | 0.001 s to 10 s | 0.4 s | Time to fade to 0 after Gate turns off. |

**Used in:** [Keyboard Synth](../examples.md#keyboard-synth), [Generative Music](../examples.md#generative-music), [Swarm](../examples.md#swarm)

## Clock

<img src="../images/nodes/clock.png" width="232" alt="The Clock node">

Pulses at a tempo: a gate on every step, the phase through the step and a running step count.

**Outputs**

| Name | Carries | |
|---|---|---|
| Gate | Number | 1 at the start of every step, then 0. |
| Phase | Number | Goes from 0 to 1 during each step. |
| Count | Number | How many steps have passed. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| BPM | Number, wireable | 20 to 300 | 120 | Tempo in beats per minute. |
| Steps per beat | Whole number, wireable | 1 to 8 | 2 | How many steps each beat is split into. |
| Gate length | Number, wireable | 0 to 1 | 0.5 | The part of each step that Gate stays on. 0.5 is half. |

**Inside the group:** Time multiplied up to steps, then split into its whole part (Count) and its fraction (Phase).

**Used in:** [Generative Music](../examples.md#generative-music)

## Count

<img src="../images/nodes/count.png" width="232" alt="The Count node">

How many times its gate has turned on. Reset sets it back to 0.

**Outputs**

| Name | Carries | |
|---|---|---|
| Count | Number | The count so far. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Gate | Number, wireable | 0 to 1 | 0 | Adds 1 each time it goes above 0.5. |
| Reset | Number, wireable | 0 to 1 | 0 | Sets the count to 0 while above 0.5. |

**Inside the group:** a Feedback Zone that remembers the count and whether Gate was already on.

## Smooth

<img src="../images/nodes/smooth.png" width="232" alt="The Smooth node">

Follows its input gradually over a set time.

It works on numbers and on colors or whole pictures. A picture run through Smooth leaves soft trails.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The smoothed value. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0 | What to follow. |
| Time | Number, wireable | 0 s to 5 s | 0.2 s | How long it takes to get about two thirds of the way to a new value. 0 follows at once. |

**Inside the group:** a Feedback Zone that moves part of the way toward its input on every step.

**Used in:** [Swarm](../examples.md#swarm), [Eel](../examples.md#eel), [Motion Paint](../examples.md#motion-paint)

## Change

<img src="../images/nodes/change.png" width="232" alt="The Change node">

How fast its input is changing, per second.

It works on numbers and colors. A value that is standing still gives 0.

**Outputs**

| Name | Carries | |
|---|---|---|
| Rate | Number | The change per second. Negative when the value is falling. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0 | What to measure. |

**Inside the group:** a Feedback Zone that remembers the last value, and a division by the time since then.

## Hold

<img src="../images/nodes/hold.png" width="232" alt="The Hold node">

Keeps its input as it was, either while Gate is on or until Gate turns on again.

It works on numbers, colors, pictures and sound. A held sound keeps ringing with the same pitches and loudness, like a frozen moment. A held picture stays still.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The live or held value. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0 | What to hold. |
| Gate | Number, wireable | 0 to 1 | 0 | Counts as on above 0.5. |
| Hold | Menu |  | While on | **While on** freezes the value for as long as Gate is on and lets it through otherwise. **Until next** grabs a new value each time Gate turns on and keeps it until the next time. |

**Inside the group:** a Feedback Zone with two switches. With a sound wired in, the inside changes to a node that sustains sound.

**Used in:** [Spectrogram](../examples.md#spectrogram)

## Random

<img src="../images/nodes/random.png" width="232" alt="The Random node">

A new random number Rate times a second, between Min and Max.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The random number. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Rate | Number, wireable | 0.1 to 200 | 4 | New numbers per second. |
| Min | Number, wireable | -1,000 to 1,000 | 0 | The lowest number it can give. |
| Max | Number, wireable | -1,000 to 1,000 | 1 | The highest number it can give. |
| Glide | Number, wireable | 0 to 2 | 0 | Time to slide to each new number, in seconds. 0 jumps. |

**Inside the group:** Noise, read Rate times a second and scaled to Min and Max.

---

Previous: [Input](input.md) · Next: [Texture](texture.md)
