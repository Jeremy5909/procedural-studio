# Particles nodes

Thousands of dots, and the behaviors that move them. Behaviors go on the purple wire inside a Particles Zone.

[All nodes](README.md) · [Guide](../guide.md) · [Examples](../examples.md)

[Particles Zone](#particles-zone) · [Swarm](#swarm) · [Follow](#follow) · [Crowd](#crowd) · [Springs](#springs) · [Wander](#wander) · [Push](#push) · [Climb](#climb)

## Particles Zone

<img src="../images/nodes/particles-zone.png" width="740" alt="The Particles Zone nodes">

Thousands of dots. The nodes between Start and End run for every dot and decide how it moves and looks.

Adding it gives you two nodes with a purple Motion wire between them. Put behaviors such as [Follow](#follow) or [Wander](#wander) on that wire, in any order. The nodes in the zone run for every dot, so a texture, Math or the Mouse can give each dot something different.

A [Feedback Zone](utilities.md#feedback-zone), [Smooth](signal.md#smooth), [Hold](signal.md#hold) or [Count](signal.md#count) that uses anything from Particles Start remembers a value for each dot. **R** starts the dots again. See [the guide](../guide.md#particles-zone).

### Particles Start

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | Starts the purple wire. |
| X | Number | Where the dot is, left to right. |
| Y | Number | Where the dot is, bottom to top. |
| Speed X | Number | How fast it moves right. |
| Speed Y | Number | How fast it moves up. |
| Spawn X | Number | Where it was born, left to right. |
| Spawn Y | Number | Where it was born, bottom to top. |
| Age | Number | Seconds since it was born. |
| Life so far | Number | How much of its life has passed, from 0 to 1. |
| Random | Number | A random number from 0 to 1 that stays with the dot. |
| Column | Number | Its place across the grid, from 0 to 1. |
| Row | Number | Its place down the grid, from 0 to 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Count | Whole number, wireable | 1 to 50,000 | 4,000 | How many dots there are. |
| Layout | Menu |  | Scatter | **Scatter** puts dots at random places and **Grid** in rows and columns. |
| Columns | Whole number, wireable | 1 to 250 | 40 | Dots in each row. Shown for Grid. |
| Spawn X | Number, wireable | -1 to 2 | 0.5 | Middle of the area where dots are born, left to right. |
| Spawn Y | Number, wireable | -1 to 2 | 0.5 | Middle of that area, bottom to top. |
| Spread | Number, wireable | 0 to 3 | 1 | How big the area is. 1 is the whole picture. |
| Spawn mask | Color, wireable |  | `#ffffff` | A picture that decides where dots appear. They are born on its bright parts. |
| Starting speed | Number, wireable | 0 to 3 | 0 | How fast dots fly off in a random direction when they are born. |
| Life | Number, wireable | 0 s to 60 s | 0 s | How long each dot lives before it is born again. 0 is forever. |

### Particles End

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The finished picture. |
| Fac | Number | Its brightness. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The purple wire, after all behaviors. |
| Look | Menu |  | Glow | **Glow** adds dots up like light, **Solid** covers and **Picture** stamps an image on each dot. In a grid, **Lines** draws the ties between dots and **Surface** stretches a picture over all of them. |
| Picture | Color, wireable |  | `#ffffff` | The image for Picture and Surface. Black is see-through on dots. |
| Facing | Menu |  | Upright | For Picture. **Upright** keeps it straight and **Forward** turns it the way the dot moves. |
| Color | Color, wireable |  | `#ffffff` | The color of each dot. |
| Size | Number, wireable | 0 to 0.5 | 0.012 | The size of each dot, or the thickness of lines. |
| Hold | Number, wireable | 0 to 1 | 0 | Above 0.5, the dot stays at its spawn place. |
| Slow down | Number, wireable | 0 to 60 | 0 | How strongly movement fades. 0 lets dots drift forever. |
| Sideways only | Number, wireable | 0 to 1 | 0 | At 1, Slow down leaves movement along the body free, which lets a long body swim. Shown for Grid. |
| Top speed | Number, wireable | 0 to 5 | 1 | The fastest a dot can go. |
| Edges | Menu |  | Open | What happens at the edge of the picture. **Open** lets dots leave, **Bounce** turns them back and **Wrap** brings them in on the other side. |
| Die | Number, wireable | 0 to 1 | 0 | Above 0.5, the dot is born again. |

**Used in:** [Swarm](../examples.md#swarm), [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth), [Eel](../examples.md#eel)

## Swarm

<img src="../images/nodes/swarm.png" width="232" alt="The Swarm node">

Makes dots move as a swarm: they follow a point, avoid each other, copy their neighbors and wander.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| X | Number, wireable | -1 to 2 | 0.5 | The point to follow, left to right. |
| Y | Number, wireable | -1 to 2 | 0.5 | The point to follow, bottom to top. |
| Follow | Number, wireable | 0 to 3 | 0.6 | How strongly dots steer to the point. |
| Speed | Number, wireable | 0 to 3 | 0.35 | How fast they go. |
| Swirl | Number, wireable | -2 to 2 | 0.4 | How much they circle the point. |
| Avoid | Number, wireable | 0 to 3 | 0.5 | How strongly they keep apart. |
| Copy neighbors | Number, wireable | 0 to 3 | 0.3 | How much they move like the dots around them. |
| Wander | Number, wireable | 0 to 3 | 0.4 | How much they drift on their own. |

**Inside the group:** [Follow](#follow), [Crowd](#crowd) and [Wander](#wander), one after the other.

**Used in:** [Swarm](../examples.md#swarm)

## Follow

<img src="../images/nodes/follow.png" width="232" alt="The Follow node">

Steers dots toward a point, around it, or with a negative speed away from it.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| X | Number, wireable | -1 to 2 | 0.5 | The point, left to right. |
| Y | Number, wireable | -1 to 2 | 0.5 | The point, bottom to top. |
| Strength | Number, wireable | 0 to 3 | 1 | How firmly dots are steered. |
| Speed | Number, wireable | -3 to 3 | 0.5 | How fast they go to the point. A negative speed sends them away. |
| Swirl | Number, wireable | -2 to 2 | 0 | How much they circle the point. Negative circles the other way. |
| Reach | Number, wireable | 0 to 2 | 0 | Only steers dots this close to the point. 0 steers all of them. |
| Ease in | Number, wireable | 0.002 to 1 | 0.15 | How close to the point they start slowing down. |

**Used in:** [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth), [Eel](../examples.md#eel)

## Crowd

<img src="../images/nodes/crowd.png" width="232" alt="The Crowd node">

Makes dots keep apart and move like the ones around them.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |
| Crowding | Number | How many other dots are near this one, from 0 to 1. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| Avoid | Number, wireable | -3 to 3 | 0.6 | How strongly dots keep apart. Negative pulls them together. |
| Copy neighbors | Number, wireable | 0 to 3 | 0.3 | How much a dot moves like the ones around it. |

## Springs

<img src="../images/nodes/springs.png" width="232" alt="The Springs node">

Ties dots that spawn in a grid to their neighbors, like cloth, rope or jelly, and squeezes, stretches or bends them.

Set Layout on Particles Start to Grid first. The ties go up, down, sideways and diagonally, and also two dots away, which keeps the body from folding.

Stiffness, Length, Width and Bend can differ from dot to dot. Wire a moving wave into Bend and the body flexes, which is how the Eel example swims.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| Tie | Menu |  | Sheet | **Sheet** ties dots in every direction, like cloth. **Threads** ties them only up and down, like hair or rope. |
| Stiffness | Number, wireable | 0 to 1 | 0.7 | How strongly ties pull back to their length. |
| Keep shape | Number, wireable | 0 to 1 | 0.3 | How much the diagonal and long ties count. Higher acts like jelly and lower like cloth. |
| Damping | Number, wireable | 0 to 1 | 0.3 | How quickly wobbling dies out. |
| Length | Number, wireable | 0.1 to 4 | 1 | How long the ties up and down want to be. 0.5 is half. |
| Width | Number, wireable | 0.1 to 4 | 1 | How long the ties sideways want to be. Shown for Sheet. |
| Bend | Number, wireable | -1 to 1 | 0 | Curves the body to the left. Negative curves it to the right. |

**Used in:** [Cloth](../examples.md#cloth), [Eel](../examples.md#eel)

## Wander

<img src="../images/nodes/wander.png" width="232" alt="The Wander node">

Makes dots drift in slowly changing directions.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| Strength | Number, wireable | 0 to 5 | 0.5 | How hard dots are pushed. |
| Scale | Number, wireable | 0.2 to 40 | 5 | Higher makes the swirls smaller. |
| Change | Number, wireable | 0 to 5 | 0.35 | How quickly the directions change. |

**Used in:** [Touch the Words](../examples.md#touch-the-words), [Cloth](../examples.md#cloth)

## Push

<img src="../images/nodes/push.png" width="232" alt="The Push node">

Pushes dots by an amount across and an amount up.

A small negative Y works as gravity, and an X that changes over time works as wind.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| X | Number, wireable | -5 to 5 | 0 | Push to the right. Negative pushes left. |
| Y | Number, wireable | -5 to 5 | -0.5 | Push up. Negative pushes down. |

**Used in:** [Cloth](../examples.md#cloth)

## Climb

<img src="../images/nodes/climb.png" width="232" alt="The Climb node">

Steers dots toward the brighter parts of a picture.

**Outputs**

| Name | Carries | |
|---|---|---|
| Motion | Motion | The incoming push with this one added. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Motion | Motion input | | | The push from the nodes before this one. |
| Picture | Color, wireable |  | `#000000` | The picture to climb. |
| Strength | Number, wireable | -5 to 5 | 1 | How hard dots are pushed. Negative sends them to the dark parts. |
| Look around | Number, wireable | 0.002 to 0.3 | 0.02 | How far each dot looks to find a brighter place. |

---

Previous: [Instruments](instruments.md) · Next: [Transform](transform.md)
