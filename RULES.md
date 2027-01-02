# Design rules

What Procedural Studio should be, as decided by its author. Check every change against this list.

## The app

- It is a general procedural engine, in the spirit of Blender, Houdini and TouchDesigner. Sound came first, and pictures count just as much.
- If something can be coded, it should be possible to make it here. When it isn't, give the app a general ability. Don't add a node that does that one thing.
- Agree on a new node, a new kind of wire or a change to how the app works before building it.
- One HTML file with no libraries. The one exception is the runtime for AI models, which is only downloaded when a model is used.

## Nodes

- One entry in the add menu per node. Variants are settings on the node.
- A node must be useful in many patches. If you can tell which example it was made for, it's too specific.
- Before adding a node, check whether an existing node or setting can do the job.
- One node for every kind of data. Don't make a sound version and a picture version of the same thing.
- Merge nodes only when they do the same job. A shared name isn't enough: Noise and Noise Texture stay separate.
- One node does one job. Don't hide several jobs behind a menu.
- Name a setting after what it does everywhere, never after the one effect it was made for. Collide has With: Picture, Dots or Both, and sand is one of the things that come out of it.
- Every setting can be wired, unless changing it live makes no sense.
- Show only the settings that matter in the current mode.
- Every node can be muted. A muted node passes its input through.
- A node that is replaced or removed is deleted completely.
- Don't keep code for old projects while the app is unfinished. Changes may break earlier saves.
- Not everything needs its own zone.

## Wires

- A wire that carries sound is green, whatever node it comes from.
- The shape of a socket says how many values it carries, the same on inputs and outputs of every node: a circle is one, a diamond is several.
- An input that joins everything into one result is a tall bar. Settings are circles until several values arrive. Inputs made for joining, like Speakers and Image Output, always show the bar.
- A click switches an input between diamond and bar only where both make sense, like A of Math. An output can be clicked only on the nodes that make the values (Keyboard, Random, Repeat End). Everywhere else it just shows what it carries.
- A diamond output holds a fixed number of values, or it is endless and gives every new wire a value of its own, like Random. No setting for how many.
- Only the node that makes the values has an endless diamond. It does not pass through: a node after it has one value, the same in all its wires.
- Number puts values together with its extra inputs, and takes them apart with a click on a value. Neither needs a node of its own.
- The same goes for pictures: a diamond in a setting of a picture node makes one picture per value, and Image Output shows them side by side.
- Several wires in one input count as several values. An input that can only use one value takes one wire.
- A setting that no longer counts disappears, like B of Math when A takes everything together.
- No loops and no two-way wires. Feedback goes through the Feedback Zone.
- A control means the same thing everywhere.

## Groups

- In the long run, anything that can be coded can be made here with nodes. When something can't be, add the general ability that is missing.
- Build bigger things as groups that can be opened and changed. A plain node is fine when a group gains nothing.
- The inside should be easy to follow: left to right, about five named steps, on one screen. Put a frame around a part that has a name.
- A part used once is a frame, so there are few layers to open. Use a group inside a group only when the part is used several times or is in the Add menu. Big examples are an exception: Black Hole, Falling Pendulum, Ink and Talking Piano keep a few groups that are used once, because they make a large patch readable.
- Inside a group, use an existing node when there is one for the job.
- Instruments copy how the real one works. They are judged by ear, one at a time.
- Randomness comes from noise. Don't use the trick of scrambling numbers with a sine.

## Names and text

- Names are short and standard, as in Blender where Blender has one.
- The same thing has the same name on every node, and shows its number the same way: ° for turning, % for Mix, Hz for a rate. Sound is called Audio on every input and output.
- The numbers a node starts with work for sound and pictures alike, usually 0 to 1. A slider doesn't reach values that make no sense.
- A description says what the node does. It doesn't explain how to use it.
- Categories say what their nodes do. No category for a single node.
- Give a node its own name in an example only when that helps, such as telling two of the same type apart.

## Editor

- Work like Blender where possible.
- A double click on a graph zooms into it smoothly, and the next one goes back.
- The first time someone opens the app, the canvas is blank. Later it opens what they made last.
- The canvas fills the screen. No top bar, and shortcuts stay behind the **?** button.
- Picture quality comes before speed. Make drawing smarter, and don't lower the quality.

## Examples

- Few, easy to follow, and spread across what the app does. No two show the same thing.
- Show what the app can do with ordinary nodes.
- Add an example only when the author asks for one. A new node, model or setting does not need one.

## Left out on purpose

Don't add these unless the author asks:

- cells and cellular automata
- steps in Timeline, or a separate step sequencer or drum pad node (Piano Roll does those jobs: how it is wired decides if its rows are pitches or instruments)
- Notes Zone and Growth Zone
- AI models built into the app, or a separate node for each model (AI Model opens any model from a file or a link, and Computer Vision is a group that picks between a few). Stable Diffusion is a link in AI Model too. A short list of tested models opens from the small button beside the link, with Select file on top. Models that find things in a picture go in Computer Vision
- 3D shapes and a recorder
- a text-to-speech node, a Grains node
- Skew on Transform
- picture previews on every node
- Improvise

Memory, Fear, Reward and Expectation are on hold. See [TODO.md](TODO.md).
