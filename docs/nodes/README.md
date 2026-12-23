# All nodes

All 80 entries of the add menu, in the same order. Each link has a picture and explains every socket and setting.

[Documentation](../README.md) · [Guide](../guide.md) · [Examples](../examples.md)

## How to read the pages

- **Type** says what a setting is. A *wireable* one has a socket, so another node can control it.
- **Range** is how far the slider goes. A typed value can go past it.
- **Inside the group** appears on nodes that are built from other nodes. Double-click one in the app to open it.
- Positions in a picture go from 0 to 1. X starts at the left and Y at the bottom.
- A gate is a number that is on above 0.5 and off below.
- A mask is a picture used for its brightness, and Fac is the usual name for one.

## [Input](input.md)

| Node | What it does |
|---|---|
| [Value](input.md#value) | A constant number. |
| [Color](input.md#color) | A constant color from a picker. |
| [Time](input.md#time) | Seconds since start. |
| [Mouse](input.md#mouse) | Where the pointer is on screen, from 0 to 1, and whether a button is held. |
| [Keyboard](input.md#keyboard) | An on-screen piano you play with the mouse or your computer keyboard. Notes wired in light up their keys and are passed on. It can play several notes at once. |
| [Coordinates](input.md#coordinates) | Where each pixel is: X, Y, distance to the center and angle around it. |
| [Camera](input.md#camera) | The live camera picture. |
| [Microphone](input.md#microphone) | The live sound from the microphone. |
| [Motion](input.md#motion) | How the device is tilted, and how hard it is shaken. |
| [Sound File](input.md#sound-file) | A sound loaded from a file. It plays while Gate is on, or with Once, one time through whenever Gate turns on. |

## [Signal](signal.md)

| Node | What it does |
|---|---|
| [Oscillator](signal.md#oscillator) | A repeating wave at audio rate: sine, square, saw or triangle. |
| [Noise](signal.md#noise) | A random signal: white, pink or brown. |
| [LFO](signal.md#lfo) | A slow repeating wave. |
| [Envelope](signal.md#envelope) | Rises when Gate turns on, settles to Sustain, and falls when Gate turns off. |
| [Clock](signal.md#clock) | Pulses at a tempo: a gate on every step, the phase through the step and a running step count. |
| [Count](signal.md#count) | How many times its gate has turned on. Reset sets it back to 0. |
| [Smooth](signal.md#smooth) | Follows its input gradually over a set time. |
| [Change](signal.md#change) | How fast its input is changing, per second. |
| [Hold](signal.md#hold) | Keeps its input as it was, either while Gate is on or until Gate turns on again. |
| [Random](signal.md#random) | A new random number Rate times a second, between Min and Max. |

## [Texture](texture.md)

| Node | What it does |
|---|---|
| [Image Texture](texture.md#image-texture) | A picture loaded from a file. |
| [Text](texture.md#text) | Words drawn as an image. |
| [Shape](texture.md#shape) | A circle, ring, polygon or star. |
| [Curve Zone](texture.md#curve-zone) | Draws a curve. The nodes between Start and End run for every point along it and give its X and Y. |
| [Gradient Texture](texture.md#gradient-texture) | A smooth gradient across the image. |
| [Noise Texture](texture.md#noise-texture) | Cloudy fractal noise. |
| [Voronoi Texture](texture.md#voronoi-texture) | Cell pattern with a random color per cell. |
| [Checker Texture](texture.md#checker-texture) | Alternating squares of two colors. |
| [Mandelbrot Fractal](texture.md#mandelbrot-fractal) | A Mandelbrot set texture. |

## [Color](color.md)

| Node | What it does |
|---|---|
| [Hue / Saturation / Value](color.md#hue--saturation--value) | Shifts hue and changes saturation and brightness. |
| [Invert Color](color.md#invert-color) | Flips colors to their opposite. |
| [Color Ramp](color.md#color-ramp) | Maps a number from 0 to 1 onto a gradient of any number of colors. |
| [Separate Color](color.md#separate-color) | Splits a color into Red, Green and Blue, or Hue, Saturation and Value. |
| [Combine Color](color.md#combine-color) | Builds a color from Red, Green and Blue, or Hue, Saturation and Value. |

## [Math](math.md)

| Node | What it does |
|---|---|
| [Math](math.md#math) | Adds, mixes, blends and compares numbers, sounds and colors. |
| [Map Range](math.md#map-range) | Remaps its input from one range to another. |
| [Quantize](math.md#quantize) | Snaps a 0–1 value to the notes of a scale, as a frequency and a note number. |

## [Convert](convert.md)

| Node | What it does |
|---|---|
| [Sound to Spectrogram](convert.md#sound-to-spectrogram) | Draws the last few seconds of a sound: time goes right, pitch goes up, and louder is brighter. |
| [Spectrogram to Sound](convert.md#spectrogram-to-sound) | Plays a picture as sound, one column at a time: height is pitch and brightness is loudness. |

## [Analyze](analyze.md)

| Node | What it does |
|---|---|
| [Level](analyze.md#level) | How loud a sound is right now, as a number. |
| [Movement](analyze.md#movement) | White where a picture is changing, black where it is still. |
| [Color Match](analyze.md#color-match) | White where a picture is close to a color, fading to black as it gets further from it. |
| [Find Position](analyze.md#find-position) | Where the bright part of a picture is, and how much of the picture it fills. |
| [Audio Analyzer](analyze.md#audio-analyzer) | Splits a sound into Bass, Mid, High and Loudness numbers. |

## [Utilities](utilities.md)

| Node | What it does |
|---|---|
| [Group](utilities.md#group) | An empty group. |
| [Feedback Zone](utilities.md#feedback-zone) | Carries values from one step to the next: one frame for images, a few milliseconds for sound. |
| [Repeat Zone](utilities.md#repeat-zone) | Runs the nodes between Repeat Start and Repeat End many times, carrying values around the loop. |
| [Menu Switch](utilities.md#menu-switch) | Passes through the input picked in its dropdown. |
| [Index Switch](utilities.md#index-switch) | Passes through the input numbered Index. |
| [Reroute](utilities.md#reroute) | A dot for bending and splitting wires. |
| [Frame](utilities.md#frame) | A labeled box. Moving it moves the nodes inside. |

## [Effects](effects.md)

| Node | What it does |
|---|---|
| [Filter](effects.md#filter) | Shapes a sound: lowpass, highpass, bandpass, notch and more. |
| [Delay](effects.md#delay) | Plays its input back after a set time. |
| [Echo](effects.md#echo) | Repeats its input with fading echoes. |
| [Reverb](effects.md#reverb) | Room and hall ambience. |
| [Distortion](effects.md#distortion) | Soft clip, hard clip, wavefold or tube saturation. |
| [Panner](effects.md#panner) | Places a sound left or right. |

## [Instruments](instruments.md)

| Node | What it does |
|---|---|
| [String](instruments.md#string) | A string struck by a felt hammer or plucked. It fades like a real one, and hitting it harder makes it brighter. |
| [Piano](instruments.md#piano) | A piano: struck strings that ring while the gate is on and are damped when it turns off. |
| [Acoustic Guitar](instruments.md#acoustic-guitar) | An acoustic guitar with steel or nylon strings, plucked when the gate turns on. |

## [Particles](particles.md)

| Node | What it does |
|---|---|
| [Particles Zone](particles.md#particles-zone) | Thousands of dots. The nodes between Start and End run for every dot and decide how it moves and looks. |
| [Swarm](particles.md#swarm) | Makes dots move as a swarm: they follow a point, avoid each other, copy their neighbors and wander. |
| [Follow](particles.md#follow) | Steers dots toward a point, around it, or with a negative speed away from it. |
| [Crowd](particles.md#crowd) | Makes dots keep apart and move like the ones around them. |
| [Springs](particles.md#springs) | Ties dots that spawn in a grid to their neighbors, like cloth, rope or jelly, and squeezes, stretches or bends them. |
| [Wander](particles.md#wander) | Makes dots drift in slowly changing directions. |
| [Push](particles.md#push) | Pushes dots by an amount across and an amount up. |
| [Climb](particles.md#climb) | Steers dots toward the brighter parts of a picture. |

## [Transform](transform.md)

| Node | What it does |
|---|---|
| [Transform](transform.md#transform) | Moves, rotates and stretches an image. |
| [Warp](transform.md#warp) | Moves parts of its input by a second input: sideways in a picture, in time in a sound. |
| [Sample](transform.md#sample) | Its Color input at one point (X, Y), or averaged over the whole image. |
| [Tile](transform.md#tile) | Repeats an image in a grid. |
| [Mirror](transform.md#mirror) | Mirrors an image left-right and/or top-bottom. |
| [Kaleidoscope](transform.md#kaleidoscope) | Folds an image into mirrored slices around the center. |
| [Blur](transform.md#blur) | Softens a color by averaging it with its surroundings, with Gaussian or even (Box) weighting. |
| [Sharpen](transform.md#sharpen) | Brings out edges and fine detail in a color by pushing it away from its blurred surroundings. |

## [Output](output.md)

| Node | What it does |
|---|---|
| [Image Output](output.md#image-output) | Shows an image. |
| [Speakers](output.md#speakers) | Plays a signal through your speakers. |
| [Number](output.md#number) | Shows the live value wired into it, with a short history, and passes it on. |
| [Oscilloscope](output.md#oscilloscope) | Shows a signal as a waveform. |

## Custom

Your own saved groups. The entry **Save selected group** adds the selected group to this list. See [Groups](../guide.md#groups).
