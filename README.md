# Procedural Studio

Procedural Studio is a node editor for sound and images that runs in the browser. You connect nodes with wires, and you hear and see the result while you work. The whole app is one HTML file with no build step.

**[Open Procedural Studio](https://jeremy5909.github.io/procedural-studio/)** (nothing to install)

**Documentation:** [Wiki](https://github.com/Jeremy5909/procedural-studio/wiki) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [All nodes](https://github.com/Jeremy5909/procedural-studio/wiki/All-nodes) · [Examples](https://github.com/Jeremy5909/procedural-studio/wiki/Examples)

![An endless spiral in the Mandelbrot set, drawn behind the nodes that zoom into it](docs/mandelbrot.jpg)

## Features

### Wires that carry several values

One wire can hold a whole chord. Connect a Keyboard to an Oscillator, press three keys, and the Oscillator plays all three. A node that receives several values does its job once for each, so an Envelope or Filter further down still treats every note separately. Speakers mixes them at the end.

A circle carries one value and a diamond carries several, on inputs and outputs alike. A tall bar is an input that joins everything into one result, like the one on Speakers. On a Keyboard you can click it to pass on only the newest key, and click again to get the whole chord back.

You can make a diamond by typing several numbers into one Number node, or by plugging several wires into one input. Click a value in a Number to give it its own output.

![A Keyboard, Oscillator, Envelope, Math and Filter, joined by diamond-shaped sockets that carry every note of a chord](docs/chords.jpg)

It works for pictures too. Three numbers in a Noise Texture make three pictures, Blur blurs each of them, and Image Output shows them side by side. Math can add them into one, and Index Switch picks one.

![Three numbers in one wire turned into three noise pictures, each one blurred](docs/pictures.jpg)

**Random** has a diamond that never fills up. Every wire you pull from it carries its own number, so three wires into an Oscillator play three random notes.

### Data from the web

**Image Texture** and **Sound File** take a file or a link. **Data** does the same for JSON and CSV: you click the values you want and each one becomes an output. A list comes out as a diamond.

### AI models

**Computer Vision** finds hands, heads, the points of a body, a whole person or how near things are in a picture. Pick which one from its menu. Hands, heads and points come out as positions in a diamond, so two hands can play two notes. Person gives a picture that is white where you are, which you can use to swap your background. Depth gives a picture that is white where things are near and black where they are far. Only the model you pick is downloaded.

To use your own model, paste its link into **AI Model** or open the file with the folder button beside it, and the node gets the model's own inputs and a list of its results to pick from. An object detector gives you a score and a position for everything it finds. A style or depth model gives you a picture. Double-click the node to look inside the model: its layers, how they are wired, and the pictures each one makes from what you feed it.

AI Model starts with [Stable Diffusion](https://huggingface.co/skillsafeai/sdxs-512-dreamshaper-onnx-webgpu). It takes words and a rough picture, such as a drawing or the camera, and makes a new picture that follows its shapes and colors. On an Apple M1 that takes about half a second. A smaller Size is faster. The folder button also lists a few more that work: Line Drawing, Rain Princess, Mosaic and Candy. Stable Diffusion is 882 MB, downloads after a click, and stays in your browser. It needs a browser that can use the graphics card for this, such as Chrome.

AI Model takes models in the ONNX format, which many models on [Hugging Face](https://huggingface.co/models?library=onnx) come in. All of them run on your computer, so your camera picture never leaves it.

### Sound you can edit as a picture

**Sound to Spectrogram** draws a sound with time running left to right and pitch running bottom to top. **Spectrogram to Sound** plays a picture back. Any image node can go between them. Blur smears notes together, Transform moves them to a higher or lower pitch, and Mirror adds an upside-down copy.

If you plug a sound straight into an image node, the app adds the two converters for you. They're normal nodes, so you can change or delete them.

![A piano drawn as a spectrogram, blurred, and turned back into sound](docs/spectrogram.jpg)

### Pieces that change over time

**Timeline** draws how values change from start to end. Each line you draw is an output, so one Timeline can open a filter, raise the volume and move a picture together. Double-click its graph to zoom in for detail.

**Piano Roll** is a grid of notes. Send its Row through Quantize into a Piano and the rows are the notes of a scale, or split its Gate with a Number and each row plays its own **Drum**. Each row shows the note or drum it plays. Click to add a note, drag its end to make it longer, and right-click to delete it.

### Loops

Loops are drawn as a Start node and an End node with whatever you want repeated in between.

| Zone | What it does |
|---|---|
| **Repeat Zone** | Runs its nodes up to 256 times and hands values from one pass to the next. Works on numbers, colors and sound. Pixels can look at each other between passes. |
| **Feedback Zone** | Feeds each step into the next one, for trails, echoes and patterns that grow. A step is one frame for images and a few milliseconds for sound. |
| **Particles Zone** | Runs its nodes for every dot, up to 50,000 of them. |
| **Curve Zone** | Runs its nodes for every point along a line, so you can draw a curve from its equations. |

A Repeat Zone can send out its last pass or all of them, using the same circle and diamond. With a diamond it can make up to 31 voices from the nodes for one.

### Particles and soft bodies

Dots can follow a point, avoid each other, drift, get pushed around, or climb toward the bright parts of a picture. A picture can also decide where they appear.

**Collide** makes dots bounce off the bright parts of any picture, such as letters, shapes or the person in front of the camera, and off each other. They heap up, pour and roll, and can all have different sizes.

**Springs** ties the dots together into cloth, rope or jelly. Its stretch and bend settings accept wires, which lets a body move by flexing itself.

### Simulated instruments

The Piano and Acoustic Guitar are built around a simulated string that's hit with a hammer or plucked. Playing harder makes the sound brighter. You can set how hard the hammer is, how stiff the string is, where it gets hit and how long it rings.

### One set of nodes for sound and images

Math adds two numbers, mixes two sounds or blends two colors. Feedback Zone, Hold, Warp, Delay and the switches also work on both. With Delay, every pixel can show a different moment, so a wave at the camera bends your arm. A sound's loudness can drive a color, and movement on camera can play a note.

Live inputs include a camera, microphone, mouse, on-screen piano and phone tilt. You can also load your own pictures and sound files.

### Groups you can open

Piano, LFO, Transform, Echo and many others are groups made from simpler nodes. Double-click one to see how it works or change it. Labeled frames inside show what each part does. You can save your own groups to the add menu.

### Variations

Press V to see nine versions of your patch at once, each with some of its numbers and colors changed. Click the one you like and you get eight new ones based on it. For sounds, you hear the one under your mouse. Keep one, or go back to what you had.

Click a wire first and V tries nodes on it instead: nine versions of your patch, each with another node on that wire, such as Blur, Warp or Sort. Click one to add it. On a sound wire you hear the one under your mouse.

### Editing

- Drop a node on a wire to insert it. The other nodes move over to make room.
- Mute a node to hear or see the patch without it.
- ⌘ Shift click any node to send its output to a viewer.
- Press L to lay out the whole patch neatly.
- Most settings have a socket, so other nodes can control them.

Your work is saved in the browser as you go. You can also save it as a project file.

## Examples

Open the menu at the top right to load any of these. The [examples page](https://github.com/Jeremy5909/procedural-studio/wiki/Examples) has a picture of each one and explains how it works.

**Sound**

| Example | What happens |
|---|---|
| Keyboard Synth | Two detuned saws and a sub play through a filter. Every note sends out a colored ripple. |
| Talking Piano | A piano speaks a line from a 1961 speech using only its own notes. Read the words on screen as you listen. |
| Vocoder | A voice shapes a synth, so its chords seem to talk. Use the recording or your own microphone. |
| Generative Music | Three random notes at a time play as a chord over a low drone, each with a glow in its own color. |
| Drum Loop | Four drums in a Piano Roll, a Timeline that brings them in and out, and a buzzing bass that ducks under the kick. |
| Spectrogram | A piano is turned into a picture, blurred sideways, and turned back into sound. |
| Hand Theremin | An AI model finds your hands on camera. Each hand plays a note and glows. |

**Images**

| Example | What happens |
|---|---|
| Julia Morph | A Julia fractal, worked out with Math nodes in a Repeat Zone, slowly changes shape. |
| Mandelbrot Zoom | Dives from the whole Mandelbrot set into a spiral that never ends. |
| Living Painting | An AI model repaints the camera picture in brush strokes. Slow chords play, and the louder they get, the more of the painting shows. |
| Neon Drawing | Draw glowing strokes, and an AI model turns them into a flower while you draw. Change its words to get something else. It downloads 882 MB the first time, after a click. |
| Melting Clouds | Glowing clouds melt into long streaks as Pixel Sort lines up their pixels from dark to bright. |
| Reaction Diffusion | Blur and Sharpen in a loop grow the camera picture into maze-like patterns. |
| Black Hole | Light bends around a black hole with a ring of glowing gas. |
| Falling Pendulum | Four stacked arms tip over and swing, and the tip traces a glowing line. |
| Ink | Ink drifts and curls like a real liquid. Drag to pull it around. |

| | |
|---|---|
| ![Light bending around a black hole](docs/black-hole.jpg) | ![A glowing line traced by a four-armed pendulum](docs/pendulum.jpg) |
| Black Hole | Falling Pendulum |
| ![Colorful ink curling like a liquid](docs/ink.jpg) | ![A Julia fractal](docs/julia.jpg) |
| Ink | Julia Morph |

**Particles**

| Example | What happens |
|---|---|
| Touch the Words | Words made of 16,000 dots scatter around the mouse and find their way back. |
| Swarm | Glowing dots chase the mouse. |
| Cloth | A sheet hangs in the wind. Grab it and fling it around. |

| | | |
|---|---|---|
| ![Words made of dots, scattering around the mouse](docs/words.jpg) | ![Cloth hanging in the wind](docs/cloth.jpg) | ![Glowing dots swarming after the mouse](docs/swarm.jpg) |
| Touch the Words | Cloth | Swarm |

## Shortcuts

On Windows, use Ctrl for ⌘ and Alt for Option. Press **?** in the app or see the [guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide#all-shortcuts) for the full list.

| Action | Shortcut |
|---|---|
| Add a node | Shift A, or right-click |
| Cut wires | Ctrl-drag across them |
| Add reroutes | Option-drag across wires |
| Mute | M |
| Show a node's output | ⌘ Shift click |
| Group | ⌘ G |
| Variations | V |
| Try nodes on a wire | Click the wire, then V |
| Tidy the layout | L |
| Play the piano keys | A to K, after clicking the Keyboard node |
| Save | ⌘ S |

## Run your own copy

Clone this repository, start a web server in its folder, and open <http://localhost:8765>:

```bash
python3 -m http.server 8765
```

Everything is in [`index.html`](index.html). Sound uses Web Audio and images use WebGL. [`SPEC.md`](SPEC.md) describes how each part works in enough detail to rebuild the app.

## Credits

Procedural Studio is inspired by three programs:

- [Blender](https://www.blender.org), for how the nodes look and work, and many of the shortcuts
- [Houdini](https://www.sidefx.com/products/houdini/), for building everything from small general nodes, and for loops drawn as a start and an end
- [TouchDesigner](https://derivative.ca), for live sound and images in one patch

AI models run on [ONNX Runtime Web](https://onnxruntime.ai) (MIT license), which is downloaded when a model is used. Computer Vision uses the palm, face and person models from Google's [MediaPipe](https://github.com/google-ai-edge/mediapipe) and Google's MoveNet (all Apache 2.0). The converted face model comes from [garavv](https://huggingface.co/garavv/blazeface-onnx), MoveNet from [Xenova](https://huggingface.co/Xenova/movenet-singlepose-lightning), the person model from [onnx-community](https://huggingface.co/onnx-community/mediapipe_selfie_segmentation), and the palm model from [PINTO0309](https://github.com/PINTO0309/hand-gesture-recognition-using-onnx) (Apache 2.0 license). The depth model is [Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small) (Apache 2.0). Rain Princess, Mosaic and Candy come from the [ONNX Model Zoo](https://github.com/onnx/models) (Apache 2.0). Line Drawing is [Informative Drawings](https://github.com/carolineec/informative-drawings) by Caroline Chan, Frédo Durand and Phillip Isola (MIT), [converted by rocca](https://huggingface.co/rocca/informative-drawings-line-art-onnx). Neon Drawing uses [SDXS-512-DreamShaper](https://huggingface.co/IDKiro/sdxs-512-dreamshaper) by IDKiro, based on DreamShaper by Lykon, with a decoder by madebyollin (MIT), [converted by skillsafeai](https://huggingface.co/skillsafeai/sdxs-512-dreamshaper-onnx-webgpu). Its license (CreativeML Open RAIL++-M) has rules about what you may use it for.

The voice in Talking Piano is John F. Kennedy's inaugural address from 20 January 1961. It's in the public domain and comes from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:JFK_inaugural_address.ogg).
