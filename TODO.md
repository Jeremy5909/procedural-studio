# To do

## Nodes that learn

Memory, Fear, Reward and Expectation were taken out because they overlapped and were hard to understand. The old versions are in commit `3959958`.

The plan is to bring them back as groups of ordinary nodes that open up and can be edited, with Memory as the only one that stores anything. Nothing needs new code in the app. Memory, Fear and Reward were tried this way in a test patch and worked.

### Memory

- Takes in its data while Strength is up, and forgets it over time.
- The remembered picture should stay the same while it forgets. Only Confidence should drop. The old one faded to black, which spoils comparisons.
- Dividing the stored picture by Confidence gives the right picture, because both fade at the same rate.

### Fear

Original idea: a strong signal is stored in a memory at once. Anything similar later sets off fear, even when the signal is weak.

- Threat above Threshold turns on Memory's Strength, so it stores what it sees at that moment.
- Compare the current data with the memory, multiply by Confidence, and take whichever is higher, that or the threat. Then let it fade out.
- Needs no feedback loop. In the test it closely matched the old Fear in all six steps.

### Reward

Original idea: when reward is low, it changes its outputs to look for more. When reward is high, it holds them and memorizes them. When reward drops, it goes back to what it memorized.

- Noise wanders, Memory stores the outputs while rewarded, and Mix pulls back to them by Confidence.
- Needs a Feedback Zone inside the group, because it remembers its own outputs.
- Settings: Remember, Forget, and how fast it explores. No Personality menu.
- To tune: it was slower than the old one at finding a new answer after the target moved (15 seconds against 6 in the worst of three rounds).

### Expectation

Learns which value usually follows which. It's big, nothing used it, and it doesn't use Memory. Decide whether it's worth having at all.

### Examples to bring back

- **Worm** and **Scary Spot** use Fear.
- **Teach the Pet** uses Reward.
- **Learn by Example** uses Memory twice.

These nodes started from ideas in Neuro by THIX. Credit it in the README again when they return.

## Vectors

One wire that holds X and Y, for positions, speeds and directions, so things don't have to be built once for X and once for Y. The Black Hole example uses a color wire for this (red X, green Y, blue Z) and it works well, so that may be the way. On hold: it would need Combine XY and Separate XY, which are too simple to be nodes. Find a nicer way first.

## Table nodes

Make the data from a Web Request easier to work with: pick a row, sort, filter, or take the average of a list. A list from Web Request has 31 values at most, because that is what one wire can hold, so a table node could also choose which 31.
