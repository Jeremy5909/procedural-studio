# Procedural Studio

**A node editor in your browser where sound and pictures are made of the same stuff.**

Wire nodes together and hear or see the result live. Instruments, textures and creatures are generated from scratch: no stock samples, no stock images, no AI models. You can bring in your own pictures and sounds. It takes its cues from TouchDesigner, Houdini and Blender, and the whole app is one HTML file with no build step and no libraries.

### [▶ Open it in your browser](https://jeremy5909.github.io/procedural-studio/)

![Marble: stripes warped by noise, running behind the nodes that make it](docs/marble.jpg)

## What makes it different

### Edit sound as if it were a picture

Wire a piano into **Blur** and its notes smear together. Wire it into **Transform** and slide it up to raise the pitch. Turn up **Mirror** Y and the low notes get an upside-down copy up high.

The app draws the sound as a picture of its pitches, lets any image node change that picture, then plays it back. The two nodes that do the converting are added for you when you connect the wire, and they stay visible, so you can see how it works.

![A piano drawn as a spectrogram, blurred, and turned back into sound](docs/spectrogram.jpg)

### Nodes that learn, remember and get scared

There are no trained models here, just small nodes that learn while you use them:

| Node | What it does |
|---|---|
| **Fear** | Jumps when something startles it, remembers what was going on, and fears anything like it until it forgets |
| **Reward** | Keeps trying new settings until you reward it, then goes back to what worked |
| **Expectation** | Learns what usually follows what, and tells you how surprised it was |
| **Improvise** | Listens to you play, then carries on in your style when you stop |
| **Memory** | Takes something in, then slowly forgets it |

Try the **Piano Duet**, **Teach the Pet** and **Scary Spot** examples.

### Particles you program with nodes

Everything inside a **Particles Zone** runs for every single dot. Sixteen thousand of them can spell out words, scatter when you touch them, and find their way back.

![Words made of 16,000 dots, scattering around the mouse](docs/words.jpg)

Tie the dots together with **Springs** and they turn into cloth, rope or a swimming eel.

| | |
|---|---|
| ![Cloth hanging in the wind](docs/cloth.jpg) | ![An eel that swims by bending its body](docs/eel.jpg) |
| **Cloth** you can grab and fling around | **An eel** that swims by bending its own body |

### Zones: loops you can see

- **Feedback Zone** feeds each step into the next. Blur and Sharpen in a loop grow maze-like patterns out of your camera picture.
- **Repeat Zone** runs its nodes many times over. The Julia fractal example is built from plain Math nodes this way. It works on sound too: build something for one note, and the zone makes 31 of them.
- **Wires can carry many values.** Wire a Keyboard into an Oscillator, hold a chord, and it plays every note. Each node does its job once per value. These sockets are drawn as diamonds. Click one to make it a circle that carries only the newest value, and click again to bring them all back. On a loop, the circle is the last repeat and the diamond is every repeat.
- **Curve Zone** draws a line from equations made of nodes.

| | |
|---|---|
| ![A Lissajous curve](docs/curve.jpg) | ![Glowing dots swarming after the mouse](docs/swarm.jpg) |
| **Lissajous Curve**, from a sine and a cosine | **Swarm**, chasing the mouse |

### Instruments built from physics

The **Piano** and **Acoustic Guitar** are simulated strings, struck by a hammer or plucked. Hit the piano harder and it gets brighter, as a real one does. Hold the pedal and the notes ring on.

### A piano that talks

The **Talking Piano** example speaks a line from a 1961 speech with nothing but piano notes. There is no speech node in it. Open the **Sound to Notes** group to see how it works: a Repeat Zone goes through the piano's keys, finds the pitches that stand out in the voice, and strikes a key again only when its loudness changes. The notes run through a Keyboard named Visualize, which is only there so you can watch the keys being played. It is all ordinary nodes, so you can build it yourself. Read the words on the screen as you listen, since that makes them much easier to hear.

### Look inside almost anything

Many nodes are really groups of simpler nodes. Double-click LFO, Transform or Mandelbrot to see how it's made, change it, or save your own version to the menu.

## Try it

Open **[the live page](https://jeremy5909.github.io/procedural-studio/)**, then open the menu at the top right and pick an **Example**. There is nothing to install.

A few examples use your camera, and the browser asks before turning it on.

To run your own copy, download or clone this repository, start a small web server in its folder, and open <http://localhost:8765>:

```bash
python3 -m http.server 8765
```

## Shortcuts

It works much like Blender. On Windows, use Ctrl for ⌘ and Alt for Option.

| Do this | With |
|---|---|
| Add a node | Shift A, or right-click |
| Put a node into a wire | Drop it on the wire |
| Cut wires | Ctrl-drag across them |
| Add reroutes | Option-drag across wires |
| Mute | M |
| See or hear what a node puts out | ⌘ Shift click |
| Group | ⌘ G |
| Tidy the layout | L |
| Play the piano keys | A to K, after clicking the Keyboard node |
| Save | ⌘ S |

Press **?** in the app for the rest.

## What's inside

- 85 nodes and node groups, for sound, images, math, particles and learning
- 19 examples to take apart
- Sound runs on Web Audio, and images run on your graphics card through WebGL
- Your work saves itself in the browser, or to a project file you can keep

[`index.html`](index.html) is the entire app. [`SPEC.md`](SPEC.md) describes how all of it works, in enough detail to rebuild it from scratch.

## Credits

The node workflow is inspired by [Blender](https://www.blender.org), [Houdini](https://www.sidefx.com) and [TouchDesigner](https://derivative.ca). The learning nodes started from ideas in Neuro by THIX.

The voice in Talking Piano is John F. Kennedy's inaugural address, 20 January 1961, in the public domain, from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:JFK_inaugural_address.ogg).
