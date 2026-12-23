# Guide

This page covers every feature of Procedural Studio. For a single node, see [All nodes](nodes/README.md).

Shortcuts are written for a Mac. On Windows and Linux, use Ctrl for ⌘ and Alt for Option.

**Contents**

- [Your first patch](#your-first-patch)
- [The canvas](#the-canvas)
- [Adding nodes](#adding-nodes)
- [Working with nodes](#working-with-nodes)
- [Settings](#settings)
- [Wires](#wires)
- [Several values in one wire](#several-values-in-one-wire)
- [Sound as a picture](#sound-as-a-picture)
- [Loops and zones](#loops-and-zones)
- [Groups](#groups)
- [Seeing and hearing the result](#seeing-and-hearing-the-result)
- [Playing, pausing and resetting](#playing-pausing-and-resetting)
- [Camera, microphone and files](#camera-microphone-and-files)
- [Undo, copy and paste](#undo-copy-and-paste)
- [Saving](#saving)
- [All shortcuts](#all-shortcuts)
- [Limits](#limits)

## Your first patch

A set of connected nodes is called a patch. A new one starts with a Speakers node.

**Make a sound**

1. Press **Shift A**, type "osc" and press Enter to add an Oscillator.
2. Drag from its **Signal** socket to **Audio** on Speakers. You hear a tone.
3. Drag the **Frequency** slider to change the pitch.
4. Press **Shift A** again and add a Filter. Drop it on the wire and it connects itself.

**Make a picture**

1. Add a Noise Texture and an Image Output.
2. Connect **Color** to **Color**.
3. Press **Show as background** on Image Output to fill the window.
4. Add a Time node and connect **Seconds** to **W** on the Noise Texture. The clouds start to move.

**Connect the two**

1. Add an LFO and set Rate to 0.5, Depth to 400 and Center to 500. Connect its **Value** to **Cutoff** on the Filter. The tone now swells and fades.
2. Add a Level node. Connect **Signal** on the Filter to **Audio** on Level, then **Level** to **Roughness** on the Noise Texture. The clouds get rougher when the sound is louder.

To see more, open the [examples](examples.md) from the menu at the top right.

## The canvas

| To do this | Do this |
|---|---|
| Move around | Drag empty space, or drag with the middle mouse button |
| Zoom | Scroll. On a trackpad or phone, pinch |
| Move sideways | Shift-scroll |
| Fit everything in view | Home |

The buttons at the bottom right show the shortcuts, undo, redo, and add a node. The button at the top right opens the main menu:

| Item | What it does |
|---|---|
| New patch | Starts over with a single Speakers node |
| Open… | Opens a project file |
| Save, Save as… | Saves a project file |
| Projects folder… | Picks where project files go |
| Save group to Custom | Adds the selected group to the add menu |
| Tidy | Lays the nodes out neatly |
| Reset time | Starts time, loops and particles again |
| Examples | Opens one of the built-in patches in place of yours |

## Adding nodes

<img src="images/add-menu.png" width="484" alt="The add menu, with a search box, categories on the left and nodes on the right">

Open the add menu with **Shift A**, a right-click or the **+** button. Type to search, or pick a category. The line at the bottom describes the highlighted node. The arrow keys, Enter and Escape work too.

There are quicker ways for some cases:

- Drag a wire onto empty canvas and let go. The menu opens with only the nodes that fit, and the one you pick is connected for you.
- Drag an unconnected node onto a wire to insert it. The nodes after it move over to make room.
- Drop a picture, a sound file or a project file on the canvas.

## Working with nodes

![An Oscillator and Filter shown four ways: normal, with unused sockets hidden, muted and collapsed](images/node-looks.jpg)

*Top left: normal. Top right: unused sockets hidden, and collapsed below that. Bottom left: the Filter is muted.*

**Select** a node by clicking it. Shift-click adds more, and dragging empty space with Shift or ⌘ held draws a box around them. **⌘ A** selects everything.

**Move** nodes by dragging them. A [Frame](nodes/utilities.md#frame) moves everything inside it.

**Rename** with **F2** or a double-click on the title. The original name stays next to the new one in grey. Clear the name to get the original back.

**Resize** by dragging the left or right edge or the bottom right corner. On nodes with a graph, a text box or piano keys, the corner also changes the height. Double-click an edge to go back to the normal size.

**Collapse** with **H** or the arrow in the title. The node shrinks to its title and keeps all of its sockets.

**Hide unused sockets** with **Shift H**. Only the connected ones stay.

**Mute** with **M**. A muted node passes its input straight through, so you can compare with and without it. If nothing fits its output, it sends 0. Muting one end of a zone mutes both. A muted Speakers is silent and a muted Image Output is black.

**Delete** with **X**. **Shift X** deletes a node and joins the wires on either side of it.

**Duplicate** with **Shift D**. The copy sticks to the mouse until you click. Escape cancels.

**Tidy** with **L**. It lays out the selected nodes, or all of them if none are selected, so that nothing overlaps and wires run left to right.

## Settings

Drag a slider sideways to change it. Hold Shift to move ten times slower. Click it to type a value, which can also go past the ends of the slider.

You can type more than plain numbers:

| Type | Meaning |
|---|---|
| `pi`, `tau`, `e`, `phi` | 3.1416, 6.2832, 2.7183 and 1.6180 |
| `3pi/4`, `2(1+3)`, `sqrt2/2`, `2^8` | Math |
| `2k`, `2kHz` | 2000 |
| `50ms` | 0.05 seconds |
| `30%` | 0.3, on settings shown as a percentage |

Most settings have a socket on the left. Wire something in and it takes over from the slider, and the slider comes back when you remove the wire. The few without a socket, such as Size on Reverb, can only be set by hand.

Some settings only show when they do something. Gain on a Filter, for example, appears for the filter types that use it.

## Wires

Drag from one socket to another to connect them. You can also let go anywhere on a node, and the wire picks the first socket that fits. An output can feed many inputs, but an input takes one wire. To move a wire, drag it off the input.

The color of a socket shows what it carries:

| Socket | Carries |
|---|---|
| Green | Sound |
| Grey | A number, or a grey picture |
| Yellow | A color or a picture |
| Purple | The push on particles. It connects only to other purple sockets |
| Small square | The choice of a menu. It appears when it can be used |

**Sound, numbers and colors connect to each other.** A color going into a number input becomes its brightness. A number going into a color becomes grey. The same wire can hold one value for the whole picture or a different one for each pixel, depending on what feeds it.

**Nodes adapt to the wire.** Math, Hold, Smooth, Change, Map Range, Warp and the switches change to handle sound, numbers or colors, so there is only one of each.

| To do this | Do this |
|---|---|
| Cut wires | Ctrl-drag across them |
| Add a bend | Option-drag across wires to place [Reroute](nodes/utilities.md#reroute) dots |
| Delete one wire | Click it and press X |

A wire cannot run in a circle. The app stops you with the message "Loops need a Feedback Zone", and [that zone](#feedback-zone) is how you make one.

## Several values in one wire

![A Keyboard, Oscillator, Envelope, Math and Filter, joined by diamond-shaped sockets that carry every note of a chord](chords.jpg)

One wire can carry several values at once, such as the notes of a chord. A node that receives them does its job once for each value. In the picture, the Oscillator plays every held key, the Envelope shapes each one separately, and Speakers mixes them.

A socket that carries several values is a **diamond**. One that carries a single value is a **circle**.

**Click a diamond** to turn it into a circle, which passes on only the newest value. Click it again to get them all back. If a circle can become a diamond, a faint one shows when you point at it.

Several values start in two places:

- **Keyboard**, with up to 10 held keys, or up to 31 notes wired in.
- **Repeat End**, once you click one of its outputs. You then get the result of every pass, up to 31.

Some nodes mix the values before they start, because they should hear a chord as one sound: Speakers, Reverb, Echo, Distortion, Level, Oscilloscope and Sound to Spectrogram.

## Sound as a picture

![A piano drawn as a spectrogram, blurred, and turned back into sound](spectrogram.jpg)

[Sound to Spectrogram](nodes/convert.md#sound-to-spectrogram) draws a sound. Time runs left to right, low notes are at the bottom, and brighter means louder. [Spectrogram to Sound](nodes/convert.md#spectrogram-to-sound) plays a picture back. Between them you can use any image node:

| Node | What you hear |
|---|---|
| Transform, Offset Y | Higher or lower pitch |
| Blur, Size X | Notes that run together |
| Blur, Size Y | Fuzzy pitch |
| Mirror, Mirror Y | The low half, with an upside-down copy of it on top |
| Hold | A frozen moment that keeps ringing |
| Math, Multiply with a Gradient or Shape | Some pitches quieter than others |

When you wire a sound into an image node, or a picture into a sound node, the app adds the converters itself. They are normal nodes that you can move, change or delete.

## Loops and zones

A zone is a Start node and an End node. A dashed outline shows which nodes are between them. To carry a value through a Repeat or Feedback Zone, drop its wire on the dashed socket of either end.

| Zone | Runs its nodes |
|---|---|
| [Repeat Zone](#repeat-zone) | A set number of times, all at once |
| [Feedback Zone](#feedback-zone) | Once per step, using the result of the step before |
| [Curve Zone](#curve-zone) | For every point on a line |
| [Particles Zone](#particles-zone) | For every dot |

### Repeat Zone

![A Repeat Zone with an Oscillator inside, adding four waves together](images/repeat-zone.jpg)

This patch adds up four waves. Iteration counts 0, 1, 2 and 3. Math turns that into 220, 440, 660 and 880 Hz, and each pass adds its wave to the sound carried from the pass before. Raise Iterations for a brighter tone.

A Repeat Zone runs up to 256 times. [All settings](nodes/utilities.md#repeat-zone)

### Feedback Zone

![A Feedback Zone that leaves a fading trail behind a circle following the mouse](images/feedback-zone.jpg)

This patch leaves a trail behind the mouse. Feedback Start gives the last picture, the first Math makes it a little darker, and the second one draws a new circle on top. The result goes back around for the next frame.

A step is one frame for pictures and 128 samples, about 3 milliseconds, for sound. That is short enough for echoes and filters, and it is how [Echo](nodes/effects.md#echo) is made. [All settings](nodes/utilities.md#feedback-zone)

### Curve Zone

![A rainbow-colored curve drawn behind its nodes](images/examples/lissajous-curve.jpg)

T counts along the curve, and the nodes in the zone turn it into an X and a Y. Thickness can use T as well, for lines that get thinner. The T output of Curve End gives the value at the nearest point, which is how this curve gets its colors. [All settings](nodes/texture.md#curve-zone)

### Particles Zone

![Words made of dots, scattering around the mouse](images/examples/touch-the-words.jpg)

A purple wire runs from Particles Start to Particles End. Every behavior you put on it adds a push to the dots:

| Behavior | What it does |
|---|---|
| [Follow](nodes/particles.md#follow) | Steers to a point, around it or away from it |
| [Crowd](nodes/particles.md#crowd) | Keeps dots apart and makes them move alike |
| [Wander](nodes/particles.md#wander) | Drifts in changing directions |
| [Push](nodes/particles.md#push) | Pushes one way, like gravity or wind |
| [Climb](nodes/particles.md#climb) | Moves to the bright parts of a picture |
| [Springs](nodes/particles.md#springs) | Ties dots together into cloth, rope or jelly |
| [Swarm](nodes/particles.md#swarm) | Follow, Crowd and Wander in one group |

The nodes in the zone run for each dot, with that dot's own position, speed, age and random number. A Color Ramp fed by Random gives every dot its own color. A Noise Texture wired into Size gives a different size in each place.

There can be up to 50,000 dots. [All settings](nodes/particles.md#particles-zone)

### Zones inside zones

Zones can go inside each other. A Feedback Zone inside a sound Repeat Zone has a separate memory for each pass. One that uses a value from Particles Start has a separate memory for each dot, and so do Smooth, Hold and Count, which are built from it.

## Groups

![The inside of the Echo group, with a Feedback Zone and a Delay](images/inside-echo.jpg)

*The inside of Echo.*

A group is a node with other nodes inside. Many nodes in the add menu are groups, and you can open them to see how they work or change them. Your change affects only that copy. The ones that are groups say **Inside the group** on [their page](nodes/README.md).

| To do this | Do this |
|---|---|
| Group the selected nodes | ⌘ G |
| Go inside | Tab, or double-click the group |
| Go back out | Tab with nothing selected, or click a name at the top left |
| Add a socket | Drop a wire on the dashed socket of Group Input or Group Output |
| Rename a socket | Double-click its name |
| Remove a socket | Press × next to it |

A menu can be a socket as well. Drag from Group Input to a menu inside, and the menu appears on the outside of the group.

**Keep a group for later** by selecting it and choosing **Save group to Custom** in the main menu. It appears under Custom in the add menu, in every project in that browser. Saving again under the same name replaces it. Press **×** in the list to remove it. Copies already in a patch are not affected.

## Seeing and hearing the result

**⌘ Shift click** a node to see or hear its output. The app adds an Image Output for a picture, Speakers for a sound and a Number for a number. Click again for the next output, or click an output socket to pick that one.

- [Speakers](nodes/output.md#speakers) plays sound.
- [Image Output](nodes/output.md#image-output) shows a picture, in the node or behind the whole patch.
- [Number](nodes/output.md#number) shows a value and its recent history.
- [Oscilloscope](nodes/output.md#oscilloscope) shows the shape or the pitches of a sound.

## Playing, pausing and resetting

A patch is always running. **Space** pauses sound and pictures, and Space again carries on. **R** sets time back to 0, clears Feedback Zones and starts particles again.

Browsers block sound until you click or press a key on the page. If a patch is silent after loading, click the canvas.

To play the [Keyboard](nodes/input.md#keyboard) node with your computer keys, click it first. While it is active, **A** to **K** play notes, and **Z** and **X** change the octave.

## Camera, microphone and files

[Camera](nodes/input.md#camera), [Microphone](nodes/input.md#microphone) and [Motion](nodes/input.md#motion) each have a start button, and the browser asks for permission. They are used only inside the page. Nothing is uploaded or recorded.

Pictures and sound files can be opened from [Image Texture](nodes/texture.md#image-texture) and [Sound File](nodes/input.md#sound-file), or dropped on the canvas. They are stored inside the project, so you can move or delete the original.

## Undo, copy and paste

**⌘ Z** undoes up to 150 steps and **⌘ Shift Z** redoes them.

**⌘ C**, **⌘ X** and **⌘ V** copy, cut and paste nodes, with the wires between them. They go on the normal clipboard as text, so you can paste nodes into another tab, or send them to someone in a message.

## Saving

Your patch is saved in the browser after every change and is there when you come back. It stays on that browser on that device.

To keep it somewhere else, press **⌘ S** to save a project file, which ends in `.pstudio`. In Chrome and Edge, the first save asks where to put a folder called "Procedural Studio Projects", and later saves write to the same file. In other browsers, the file is downloaded. **⌘ Shift S** saves under a new name.

Open a project with **⌘ O**, or drop the file on the canvas. A dot in the tab title means there are changes that are not in the file yet.

## All shortcuts

Press **?** at the bottom right to see these in the app.

### Nodes

| Action | Shortcut |
|---|---|
| Add | Shift A, or right-click |
| Delete | X, Delete or Backspace |
| Delete and keep wires | Shift X |
| Mute | M |
| Duplicate | ⌘ D or Shift D |
| Copy, cut, paste | ⌘ C, ⌘ X, ⌘ V |
| Rename | F2, or double-click the title |
| Group | ⌘ G |
| Open or close a group | Tab, or double-click |
| Show a node's output | ⌘ Shift click |

### Layout

| Action | Shortcut |
|---|---|
| Tidy | L |
| Collapse | H |
| Hide unused sockets | Shift H or Ctrl H |
| Fit view | Home |
| Select all | ⌘ A |
| Box select | Shift-drag or ⌘-drag |
| Cut wires | Ctrl-drag |
| Add reroutes | Option-drag |
| Clear the selection | Escape |

### Play

| Action | Shortcut |
|---|---|
| Pause or play | Space |
| Reset time | R |
| Piano keys, once the Keyboard node is clicked | A to K and the row above. L, P, ; and ' go higher |
| Piano octave down, up | Z, X |

### Project

| Action | Shortcut |
|---|---|
| Undo, redo | ⌘ Z, ⌘ Shift Z |
| Save, save as | ⌘ S, ⌘ Shift S |
| Open | ⌘ O |

## Limits

| | |
|---|---|
| Particles | 50,000 dots |
| Repeat Zone | 256 passes, or 31 with a diamond output |
| Notes in one wire | 31 |
| Curve Zone | 512 points |
| Steps per frame in a Feedback Zone | 32 |
| Pictures from a file | Cropped to 768 × 768 |
| Spectrogram | 40 Hz to 16 kHz, mono, about 0.1 seconds late |

Large pictures with several Blurs, many Repeat passes or a lot of particles need a good graphics card. If the app slows down, turn off **Show as background** first, since that is the biggest picture it draws.
