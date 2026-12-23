# Design rules

What Procedural Studio should be, as decided by its author. Check every change against this list.

## The app

- It is a general procedural engine, in the spirit of Blender, Houdini and TouchDesigner. Sound came first, and pictures count just as much.
- If something can be coded, it should be possible to make it here. When it isn't, give the app a general ability. Don't add a node that does that one thing.
- Agree on a new node or a change to how the app works before building it.

## Nodes

- One entry in the add menu per node. Variants are settings on the node.
- A node must be useful in many patches. If you can tell which example it was made for, it's too specific.
- Before adding a node, check whether an existing node or setting can do the job.
- One node for every kind of data. Don't make a sound version and a picture version of the same thing.
- Merge nodes only when they do the same job. A shared name isn't enough: Noise and Noise Texture stay separate.
- One node does one job. Don't hide several jobs behind a menu.
- Every setting can be wired, unless changing it live makes no sense.
- Show only the settings that matter in the current mode.
- Every node can be muted. A muted node passes its input through.
- A node that is replaced or removed is deleted completely.
- Don't keep code for old projects while the app is unfinished. Changes may break earlier saves.
- Not everything needs its own zone.

## Wires

- An input takes one wire.
- No loops and no two-way wires. Feedback goes through the Feedback Zone.
- A node that gets several values does its job once for each of them. Speakers and nodes that need the whole sound mix them.
- A diamond carries all the values. A circle carries only the newest. This is the same on every node.
- A control means the same thing everywhere.

## Groups

- Build bigger things as groups that can be opened and changed. A plain node is fine when a group gains nothing.
- The inside should be easy to follow: left to right, about five named steps, on one screen. Put a frame around a part that has a name.
- A part used once is a frame, so there are few layers to open. Use a group inside a group only when the part is used several times or is in the Add menu.
- Inside a group, use an existing node when there is one for the job.
- Instruments copy how the real one works. They are judged by ear, one at a time.
- Randomness comes from noise. Don't use the trick of scrambling numbers with a sine.

## Names and text

- Names are short and standard, as in Blender where Blender has one.
- The same thing has the same name on every node.
- A description says what the node does. It doesn't explain how to use it.
- Categories say what their nodes do. No category for a single node.
- Give a node its own name in an example only when that helps, such as telling two of the same type apart.

## Editor

- Work like Blender where possible.
- The canvas fills the screen. No top bar, and shortcuts stay behind the **?** button.
- Picture quality comes before speed. Make drawing smarter, and don't lower the quality.

## Examples

- Few, easy to follow, and spread across what the app does.
- Show what the app can do with ordinary nodes.
- A new kind of node comes with an example.

## Left out on purpose

Don't add these unless the author asks:

- cells and cellular automata
- a step sequencer
- Notes Zone and Growth Zone
- built-in AI models and hand, face or pose tracking
- 3D shapes and a recorder
- a text-to-speech node, a Grains node
- Skew on Transform
- picture previews on every node
- Improvise

Memory, Fear, Reward and Expectation are on hold. See [TODO.md](TODO.md).
