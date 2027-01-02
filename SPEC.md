# Procedural Studio — Build Specification

This document describes **Procedural Studio** precisely enough to rebuild it with the same mechanics. It has two parts:

- **Part 1 (sections 1–17):** how the app works — architecture, data model, engines, editor behavior, shortcuts, file format, and the design rules to keep.
- **Part 2 (appendices A–F):** reference data generated directly from the running app — every menu entry, every node type with its sockets, parameters and the original implementation code, every group template with its inside wiring, the examples, the shared lookup tables, and the core engine source.

Where Part 1 and the code in Part 2 disagree, the code in Part 2 is the truth. Code excerpts are JavaScript from the original single-file implementation. Helper names used in them (`R.cs`, `R.gain`, `fl`, `co`, `c.in`, `c.v`, `inst`, `now`, `smooth` …) are explained in Part 1, and their source is in Appendix F.

---

## 1. What the app is

A browser node editor for **procedural sound and images**, in the spirit of TouchDesigner, Houdini and Blender's node editors. The user places nodes on an infinite canvas and wires sockets together. Wired graphs play sound live (Web Audio) and draw images live (WebGL fragment shaders). The same general nodes (Math, Value, Map Range, Feedback Zone …) work for both sound and images, and values can cross between them (an LFO can move a shader, a picture's brightness can drive a filter).

Everything is one self-contained `index.html` (HTML + CSS + JS, about 640 KB). No build step and no libraries inside. The app itself only requests the Inter font from Google Fonts (without it the system font is used), and nodes with a link download from it. When there is an AI model, the app also loads ONNX Runtime Web 1.31.1 from cdn.jsdelivr.net to run it. It runs from `file://`, a local web server, or embedded in a host page (it was hosted as a claude.ai artifact).

**Look:** dark UI.
- Canvas background `#1c1e21` with a dot grid (`radial-gradient` dots `#2c2f34`, 24px spacing, scaling and panning with the view).
- Nodes `#2a2d32`, radius 9px, a 30px header in the category color, white 13px semibold title, a collapse arrow ▼ on the left and × on the right.
- Font: Inter / system-ui, 14px.
- Accent `#ff7a45`.
- Icon (`icon/icon.svg`): a white wire on a rounded near-black square (`#1b1b1b`), bent into one sine wave, with a circle at its left end and a diamond at its right end. The tab icon is written into `index.html` as a data URL. The `icon` folder holds the home screen icon (`phone.png`) and `app.webmanifest`, with which the site can be installed as an app. The app also works without that folder.

## 2. Technology and structure

- **Audio:** one `AudioContext`. Everything goes `master gain → DynamicsCompressor limiter (threshold −4 dB, knee 0, ratio 20, attack 2 ms, release 120 ms) → destination`.
- **AudioWorklets** are loaded from an inline source string (`MATHSRC`, Appendix E) via a Blob URL, with a data-URL fallback and a 3 s timeout:
  - `ps-maths`: the Math of every repeat of a Repeat Zone at once (7.3).
  - `ps-sample`: plays a Sound File.
  - `ps-keys`: a Keyboard with notes wired in.
  - `ps-roll`: Piano Roll.
  - `ps-fold`: works all values of a diamond into one (7.3c).
  - `ps-math`: per-sample binary math on params `a` and `b`; the op is chosen by `port.postMessage(opName)`.
  - `ps-env`: an ADSR driven by a `gate` param.
  - `ps-quant`: a scale quantizer that outputs frequency and MIDI note.
  - `ps-string`: the String node's physical model.
  - `MATHOK` records whether they loaded. Nodes fall back to ScriptProcessor or WaveShaper versions if not.
- **Images:** one hidden WebGL1 canvas (`preserveDrawingBuffer:true`, no antialias), square, 512 px, or larger for the background or a widened Image Output. Each Image Output node gets its own compiled fragment shader. The result is copied with `drawImage` into that node's 2D preview canvas, and optionally into a full-screen background canvas behind the editor.
  - Float render targets for Feedback Zones: `OES_texture_float`, else half float, else 8-bit with a warning toast. Blur copies use half float where available.
  - Shaders are cached by their source text, so an edit only compiles the ones that changed. A program unused for 12 rebuilds is deleted.
  - After `webglcontextlost` / `webglcontextrestored` every texture and program is dropped and rebuilt (`freshGl`). If the browser has not given the context back after 1.5 s, or there was none at the start, `reviveGl` asks for one on a new canvas every 3 s, and after three tries a message says to restart the browser.
  - One failing shader or node never stops the draw loop: each compile and each frame is guarded.
- **DOM:** `#ed` (editor, pointer events) → `#world` (CSS-transformed layer holding the node elements) + `svg#wires` (wires and zone rectangles).
  - Floating UI: `#menu` (add menu), `#mainMenu` (hamburger), `#fab` (bottom-right quick buttons: shortcuts ?, undo, redo, add +), `#crumbs` (group breadcrumbs), `#toast`, `#hint` (shortcut help), `#empty` ("Press Shift A or right-click to add your first node"), and `#bd` (background canvas).
- **Main loops:**
  - `requestAnimationFrame`: each node instance's `draw()` (scopes, meters), then `renderImages()`.
  - `setInterval` every 25 ms: each instance's `tick(until=now()+0.12)`, used to schedule ahead. Nodes with a link use it to notice Every and Fetch.

## 3. Data model

```js
G = { nodes:[Node], links:[Link], nid, lid, view:{x,y,z}, bg }   // bg = id of the Image Output shown as background, or null
Node = {
  id, type,              // type is a key of DEFS
  x, y,                  // world position of the top-left corner
  p: {paramId: value},   // all param values; fillDefaults() adds missing ones from the def
  g?,                    // id of the group node this node is inside (absent = top level)
  label?,                // custom title (rename)
  base?,                 // group nodes: the name it came with; clearing the title goes back to it
  all?,                  // rend only: ids of the items that send every repeat (7.3)
  one?,                  // diamond outputs switched to one value: 'o' + socket id (7.3c)
  alt?,                  // inputs switched to their other shape, by socket id (7.3c)
  picks?,                // Number: places of the values that have an output of their own, from 1 (7.3c)
  /* timeline: items = its lines, [{id, name, lo, hi, m: linear|ease|constant, pts: [[place 0..1, height 0..1], …] in order}], 1 to 16 lines of 1 to 32 points. */
  /* roll: items = its rows from the top, [{name (only when renamed), on: [[start, length], …] in steps, in order}], 1 to 24 rows */
  each?,                 // Random: its output is an endless diamond (7.3c)
  mute?:1, col?:1, hid?:1, // muted, collapsed, unused sockets hidden (col and hid exclude each other)
  pair?,                 // zone partner: rstart<->rend, fstart<->fend, pstart<->pend
  items?,                // dynamic list: rstart/fstart values, menusw/idxsw items, Number's extra inputs
  io?,                   // group nodes only: {ins:[IO], outs:[IO]}
  vw?,                   // group nodes only: remembered view inside the group
  stops?,                // ramp only: [{p: 0..1, c:'#rrggbb'}], 1 to 32 of them, always in order of p
  snd?,                  // sfile only: the name of its sound file. The file itself is kept once, outside the nodes (see Sound files)
  txt?,                  // text only: the words, lines separated by \n
  url?,                  // imgtex, sfile, data, ai, aipic, aisd: the link. It takes the place of a file
  fk?, file?, txt?,      // data, ai, aipic opened from a file: its name by content ('file:…'), what it was called, and for data the file itself (2 MB at most)
  feed?, flat?,          // ai and aipic: the inputs of the model [{name,type, c,h,w,lay for a picture | s for numbers}]; flat is 1 when an answer is one long row
                         // items: on data [{id,name,path}], the picked values; on ai [{id,name,path:[answer, column|'all'|'max'|'at'],w}], w = how many values it carries
  img?,                  // imgtex only: 768x768 JPEG data URL (0.86 quality, cover-cropped)
  fw?, fh?,              // frame only: size
  nw?, nh?,              // set once a node has been resized: its width, and the height of its graph, text box or keys
  d?                     // def.data() state if a def has one
}
IO   = { id, name, k:'sig'|'flt'|'col'|'menu', v?, min?, max?, log?, sym?, curve?, int?, u?, when?, num? }
        // socket ids: 'i'+id on the group's inputs and on gin's outputs; 'o'+id on the group's outputs and on gout's inputs.
        // Ids are unique across ins and outs of the same group.
Link = { id, from:{n:nodeId, s:socketId}, to:{n:nodeId, s:socketId} }
        // An input socket takes at most one link (adding a new link removes the old one). Outputs fan out freely.
```

**Persisted form:** `JSON.stringify({nodes,links,nid,lid,bg})`, plus `view`. Loading drops nodes whose type no longer exists or that have no valid id or position, and links that point to missing nodes. A stored value that is not valid for its param (unknown menu option, non-number, bad color) becomes the default. Loading a different patch also clears all Feedback Zone pictures and node memories; undo and redo keep them.

**Item socket ids:**
- `rstart`/`fstart`: inputs `i<id>`, outputs `v<id>`.
- `rend`/`fend`: inputs `n<id>` (the next value), outputs `v<id>`.
- `menusw`/`idxsw`: inputs `i<id>`.

## 4. Socket kinds, colors and link rules

| kind | meaning | color / shape | wire |
|---|---|---|---|
| `sig` | audio-rate signal | `#6fd3a8` circle | solid |
| `flt` | number (works at audio rate in sound, per pixel in images) | `#a3a3a3` circle | solid |
| `ctl` | wireable param on an audio node (treated as `flt`) | `#a3a3a3` circle | solid |
| `col` | color (vec3 in shaders) | `#e5c33a` circle | solid |
| `trig` | event (note on/off); supported by the engine but no current node uses it | `#f2b04c` diamond (rotated square) | dashed 7 5 |
| `vec` | motion: a push across and up, only between particle nodes | `#a58bff` circle | solid |
| `menu` | menu choice (string) | `#9aa3ad` small square | dotted 3 4 |
| `any` | reroute / virtual "add" socket | `#9aa1ab`; virtual is a dashed ring | — |

Sockets are 13 px circles centered on the node edge (outputs on the right of their row, inputs on the left).

**`canLink(out, in)`:**
- If either side is `any`, allow it unless the other is `trig`.
- Otherwise `trig` connects only to `trig`, `menu` only to `menu`, `vec` only to `vec`, and all other kinds connect freely (`sig`, `flt`, `ctl` and `col` all inter-connect; images convert col↔flt automatically, see 7.2).
- No self-links. No duplicate links.
- **No loops:** a wire dragged by the user is refused, with the toast "Loops need a Feedback Zone", if the source already depends on that input (`makesLoop`). The check goes backwards socket by socket: through a group only along the output in question, through zone ends to both zone nodes. It stops at nodes that answer a moment later (Particles End, Sample in average mode, Time with a wired speed). A refused wire that was detached from this input goes back where it was.

**Reroute** (`dot` node, drawn as one 14 px circle in its wire's color, with its input and output both at the center, like Blender's; its box for layout is 22×16. Dragging the circle moves it. The ring just outside it pulls wires: the left half takes off the incoming wire, the right half starts a new one. A wire dropped anywhere on it connects) takes on the kind of whatever feeds it (`rrKind`, following chains of reroutes). Menu wires can pass through reroutes too (`srcOf`).

**Types follow the wire.** Nodes aren't split by type where the job is the same:
- **Groups with `any` sockets** (Hold, Smooth, Change, Map Range): `retype()` runs at the start of every `refresh`. If a color feeds an `any` input, all `any` sockets of that group become `col`, and so do the nodes and zone items inside marked `any`; otherwise they are `flt`. It repeats until nothing changes, so chains and nested groups settle. An `any` input keeps its number field when unwired, and a plain number counts for red, green and blue alike.
- **Menu Switch** carries as many values as its picked input (`pickedIn`). A node with a link or a model that only leads to inputs that are not picked rests (`restWebs`, `RESTS`, worked out in `refresh`): it downloads nothing and its model does not run until it is picked. One with nothing wired to it, or that also leads somewhere else, keeps working.
- **Index Switch and Menu Switch** work on colors while a color is wired into one of their items, also through a reroute, and on numbers otherwise (`switchType`, at the start of every `refresh`). There is no menu for it. On an Index Switch the items without a wire become color pickers and back.
- **Math** has a Type menu (Value / Color). Wiring a color in by hand sets it to Color (`autoType`), except for Less than and Greater than, which keep comparing brightness. Color math works on each channel separately, without clamping. Math is also the mixer: **Mix** with Factor crossfades numbers, sounds or colors, and colors get the blend modes too. A color wired into Factor doesn't change the type.
- **Zones:** Feedback and Repeat items take the kind of the wire that made them.
- **Sound in Hold:** when what feeds Hold is a sound (`isSound`), `retype` swaps the inside of the group for `holdsnd` (`swapIn`), and back when it isn't, unless the inside was edited. The number version reads one value per 128 samples, which would turn a sound into a staircase.
- **Warp** swaps its inside the same way (`SWAP`: `warp` / `warpsnd`). Pictures: each pixel reads the input at X + (red × 2 − 1) × Amount and Y + (green × 2 − 1) × Amount, so middle grey moves nothing. Sound: a delay of Amount × 10 ms × (1 + Warp by), so slow waves bend the pitch and fast ones add new tones. Checks: 440 Hz with a 3 Hz sine at Amount 0.2 swings between about 424 and 456 Hz, and Amount 0 leaves both a picture and a tone as they were.
- **`ps-sustain`:** the sound passes through untouched until it is held. Then its last 12,288 samples are read as three 8192-point Hann windows 2048 apart. Each peak carries on with its measured phase step, shared by the bins around it, so tones keep pitch, level and phase. A peak counts as a tone if its phase step stays the same across the windows (within 0.35 rad) and it stands 2.2 times above its surroundings. Everything else gets random phase, ×1.95 to match the level of real noise. The work is spread over 7 blocks, and live and held sound crossfade in 15 ms. *Until next* listens for 120 ms after Gate turns on before it grabs, so it catches the new sound, not the one before.
- **Checks:** a held 440 Hz tone stays at 440 Hz and the same level, two tones 25 Hz apart come back within 2%, and white noise within 0.5 dB.

**Wires** are cubic Béziers from (x1,y1) to (x2,y2) with control points (x1+c, y1) and (x2−c, y2), where `c = max(40, |x2−x1|·0.5)`. Stroke color follows the source kind. A number output that really carries a sound (`tone`), like the Value of a Math that adds up drums, gets the class `snd`: its socket and wires are green like an audio output's, and so are the inputs of nodes that pass on what they get (`PASSON`) while a sound is wired in. It is only a color; what a socket accepts stays the same. The outputs are found once per `refresh` (`soundOuts`), and crossing 20 Hz in an Oscillator, a Filter's Cutoff or a Number starts one. The selected or hovered wire is drawn white, 4 px. An invisible fat `path.hit` on top makes wires clickable.

## 5. Parameters

**Param makers:**

| maker | creates |
|---|---|
| `P(id,label,min,max,v,o)` | a number field |
| `S(id,label,opts,v)` | a menu; `sel:true` |
| `F(...)` | `P` with `{mod:1, k:'flt'}`: wireable, gets an input socket |
| `C(id,label,v)` | a color, `{col:true, mod:1, k:'col'}` |

Option flags on `P`:
- `log` (logarithmic slider), `sym` (symmetric around 0: −max…max, shaped by `curve`), `curve` (power curve), `int` (round).
- `u`: unit, one of `Hz s dB % note ct st bpm x int bit`.
- `mod` (wireable), `k` (socket kind when wireable, default `ctl`).
- `map` (transform before writing to an AudioParam).

**Slider mapping** (t is 0…1 across the field):

```js
toV(p,t): log → min*(max/min)^t ; sym → sign(u)*|u|^curve*max where u=2t-1 ; else min+(max-min)*t^curve ; int → round
toT(p,v): the exact inverse, clamped to 0..1
```

**Display (`fmt`):**
- Hz: `kHz` at 1000 and above, 2 decimals below 10.
- s: `ms` below 1 s.
- `%`: ×100.
- note: a note name such as `A4` (MIDI 69 = A4; `nname = NN[m%12] + (floor(m/12)-1)`).
- ct, st (+/−), bpm, ×, int, bit.
- Plain numbers: 2 significant digits below 0.1 (so 0.003 does not show as 0.00), 2 decimals below 100, 1 decimal below 1000, 0 decimals from 1000.

**Field UI:**
- A 24px dark bar (`#1d1f23`). A fill `<b>` (`#465060`) shows `toT` as a width %. The label sits on the left, the value on the right.
- Dragging horizontally changes t by `dx / fieldWidth` (×0.1 with Shift), after a 3 px threshold. The first move pushes an undo step.
- **Several at once, as in Blender:** dragging up or down first picks every value field from the one that was pressed to the pointer, in the same node, and shows them in blue. Going back lets them go again. Then dragging sideways (8 px threshold) changes all of them by the same part of their range, and letting go without that opens one text input whose value goes to all of them. Enter uses it even when nothing was typed. It is one undo step. A drag that starts sideways stays on one value. Menus, colors, hidden and wired rows are skipped, and so are the fields of Timeline and Color Ramp.
- A click without dragging opens a text input. `parseVal` accepts:
  - note names (`c#4` → 61),
  - constants: `pi`/`π`, `tau`/`τ` (2π), `e`, `phi`/`φ` (1.618…), upper or lower case,
  - math (`calc`): `+ - * / ^`, brackets, `sqrt`, and multiplying by writing side by side (`2pi`, `3pi/4`, `sqrt2/2`, `2(1+3)`). `-2^2` is −4. The result is stored as a plain number at full precision,
  - units after a value: `k` and `kHz` (×1000), `ms` (÷1000), `%` (÷100 for % params); `Hz`, `s`, `ct`, `dB`, `x` and `°` are ignored.
  - Anything else (`foo`, `1/0`, a missing bracket) leaves the setting as it was. So does closing the input without changing its text.
  - Log params are clamped to at least 1e-4 and int params are rounded.
- Enter or blur commits; Escape cancels.
- Menus are `<select>`. Colors are `<input type=color>`.

**Params that only matter in some modes:** a param may have `when(value, wired)`. While it returns false, the row is hidden (`shown`), left out of the layout and of automatic wiring, unless something is wired into it. Used for: Math's B (one-input operations), Filter's Gain (peaking and shelves only) and Resonance (not shelves), Sample's X and Y (point mode only), and Oscillator's FM amount (only with FM in wired). A group input can carry `when:[menuInputId, [choices]]`; Shape uses it for Sides, Rotation and Thickness.

**Menus have no visible connector.** It appears only while wired, or while a menu wire or a wire from an empty group socket is being dragged, so a menu can still be exposed on a group.

**Wireable params:**
- A wireable param shows an input socket on its row.
- While wired, the row shows only the label (`.row.drv`: the field is hidden).
- For audio, the param's AudioParam is set to 0 and the wired signal adds to it. So a wired param equals the incoming signal exactly; the slider value is ignored.
- Unwiring restores the slider value.
- On the sound side a color setting or color wire is a number: its brightness (`lum`). This holds in zones, switches and groups as well.
- Settings that are deliberately not wireable: Reverb Size, Keyboard Octave, Number Decimals, Steps per frame, and the Value and Color nodes' own value.
- Changing a param on an AudioParam uses `setTargetAtTime(v, now, 0.012)` smoothing. Initial values are set directly.

## 6. Node definition contract (`DEFS[type]`)

```js
{
  name, cat,                 // display name; category (key of CATS)
  color?,                    // header color override (groups use #2f7d52)
  w?,                        // width in px (default 200)
  outs:[[id,label,kind]], ins:[[id,label,kind]], params:[Param],
  dyn?(items,n) → {ins?,outs?,params?},   // dynamic sockets from n.items / n.io
  build?(n,R) → Inst,        // audio implementation
  glsl?(c) → {outId:{e:glslExpr,k:'flt'|'col'}},   // image implementation
  ui?:{html(n), mount(el,n)},// custom DOM inside the node (keyboard, scope canvas, image preview, number display, camera button …)
  percept?(n,imgBuf,psize,st,put,R), pins?:{socketId:'img'|'val'|'c1'}, opt?:{…same, read only while wired}, psize?, every?(ms), pon?(n)   // perception (7.5)
  own?:1,                    // percept(n,E,tn) reads its pins itself, and pins may be a function of the node with keys like 'i2/3' for value 3 of a diamond (AI models)
  virt?: 1|'i'|'o',          // shows a dashed "add socket" socket (gin:'o', gout:'i', zones and switches)
  rr?: paramId,              // rebuild the node when this menu changes (its sockets depend on it)
  dot?, frame?,              // reroute circle; resizable frame
  sink?: bool|fn(n),         // forces the node into the audio set (7.1)
  data?()                    // initial n.d
}
```

**`Inst` (returned by `build`):**

```js
{ ins:{sockId:AudioNode}, ap:{paramId:AudioParam}, outs:{sockId:AudioNode or {L:Set} for trig},
  set?(paramId,value,init), tick?(until), draw?(), reset?(), kill?() }
```

**`R` helpers inside `build`:**
- `R.osc(type)`: started OscillatorNode.
- `R.gain(v)`: GainNode.
- `R.cs(v)`: started ConstantSourceNode.
- `R.add(node)`: registers any node for cleanup.

All registered nodes are stopped and disconnected by `killInst`.

**Trigger outputs** are `{L:Set}` listener sets. `fire(o,on,t)` calls every listener with `(on, time)`. Wiring a trig output to a trig input adds the input's `trig` function to the set.

## 7. Evaluation

### 7.1 Audio engine

- Every node gets an instance (`inst.set(n.id, makeInst(n))`) whether or not it makes sound. Then `makeInst` calls `setP(n,I,p,n.p[p.id],true)` for every param.
- **`wire(l,on)`** connects `A.outs[from.s]` to `B.ins[to.s] || B.ap[to.s]`. Trig outputs register listeners instead. When both exist (group inputs, String's Frequency and Gate) the signal goes to `ins`, which keeps its channels. When a wireable param gets wired, its AudioParam's value is set to 0; when unwired, the slider value is restored.
- **Audio set (`audioSet`)** is the set of nodes that something audible needs. It starts with every node that has no glsl/percept (pure audio nodes) or is a `sink`. Then it repeatedly adds the following, but does not look past nodes that only exist as pictures (they have `glsl` and no `build`), since those work out their inputs on the graphics card:
  - the sources of links into the set;
  - for a group in the set, its `gout`;
  - for a `gin`, its group;
  - for a zone start, its end.
- It is used for **Math** only: a Math node not in the set is built "silent" (ConstantSources of 0) so that pure-image math costs nothing. `refresh()` rebuilds Math nodes whose membership changed.
- **Sound in Math:** when `isSound` says the result is a sound, Math is built with two audio inputs and a stereo output, so left and right stay separate. For numbers it stays one channel. `refresh()` rebuilds it when that changes.
- **Nodes that have `glsl` but no `build`** get ConstantSource(0) outputs, so wiring never fails.
- **Audio clock `AT()`:** a smooth audio time for shaders. It is `ctx.currentTime` corrected by `getOutputTimestamp()`, ignoring backward jumps of less than 50 ms. While the context is suspended (and the app is not paused) it advances with `performance.now()`.
  - `uAT` = that time; `uTime` = visual time `VT`, which advances by the frame dt unless paused.
- **Space** toggles pause: suspend/resume the context, and stop VT and zones.
- **Oscillator and Time never jump when their speed changes.** Time keeps `b` (value) and `t0`, and `at(t) = b + (t − t0)·speed`; changing Speed first sets `b = at(now)`. With Speed wired, a perception pin reads it every frame and adds `speed·dt`. In images an Oscillator's phase is a uniform advanced once per frame by `freq·dt` when its frequency is the same over the whole picture (a setting or a sound); if the frequency varies per pixel, the phase is `(uAT − t0)·freq`.
- **R** resets: VT = 0; oscillators and Time nodes are rebuilt; Feedback Zones are cleared, all their values together before any of them runs again, also while paused. The toast says "Reset".
- Any pointerdown or keydown resumes a context that is not paused (autoplay policy).

### 7.2 Image engine (shader compiler)

`compileImg(out, val, st, cc)` walks the graph backwards from one target and emits a single fragment shader. There are five targets:

1. `out` = an Image Output node. The shader writes `clamp(color,0,1)`.
2. `val = {n,s}` = an image-only output that something audible needs (a "bridge"). The shader writes the value with `packF` into RGBA8 (an exact float encoding, see `LIB`). All bridges draw one pixel each into a shared 64×64 target that is read back with a single `readPixels` per frame and decoded; the ConstantSource output of that node follows it with `setTargetAtTime(v, now, 0.015)`.
3. `st = {E,id,col}` = Feedback Zone state: the next value of item `id` at zone end `E`.
4. `cc` = a cache pass for heavy nodes (below).
5. `cc.inp` = a perception pin.

**Context `c` passed to `glsl(c)`:**

```js
c.n, c.p            // the node and its params
c.in(pid, kind)     // expression for the input/param pid, converted to 'flt' or 'col'
c.from(node,pid,k)  // the same for another node (used by groups)
c.u(pid)            // uniform name for the param's slider value (float or vec3), updated every frame without recompiling
c.v(kind, expr)     // emit "TYPE vN = expr;" and return {e:'vN',k}: use it to avoid repeating big expressions
c.k(kind)           // a per-node uniform filled each frame: 't0' and 'time' (Time, Oscillator), 'txt' (Text sampler), 'txw'/'txh' (Text scale)
c.phase(expr)       // the Oscillator's running phase as a uniform, or null when expr varies per pixel
c.t(nid)            // sampler for an Image Texture node; c.cam(nid) a sampler for a camera; c.mdl(itemId) a sampler for a picture an AI model answered with; c.pv(k) a float uniform holding perception value k; c.stop(i) a vec4 uniform with a Color Ramp stop (rgb, position)
fl(e) = {e,k:'flt'}, co(e) = {e,k:'col'}
```

**Shader conventions:**
- `uv` is a `vec2` in 0…1 (y up).
- Globals: `uTime`, `uDt` (frame dt ÷ zone steps), `uAT`, `uMouse` (x, y, button), `uPx` (1 / render size).
- The `LIB` prelude (Appendix E) gives `vn` (value noise), `fbm`, `vor` (Voronoi distance plus cell color), `rgb2hsv`, `hsv2rgb`, `lum`, `th` (tanh), `packF`.

**Input resolution:**
- A wired input from a glsl node emits that node (memoized per compile; a node visited while it is still being emitted returns null, a last safeguard against cycles).
- A wired input from an audio-only node becomes a float uniform `s<id>_<sock>`. Each frame it gets the latest sample through an `AnalyserNode` (fftSize 32) tapped onto that output, connected to a silent sink.
- An unwired input uses the param's uniform; an input with no param gives `0.`.
- **Conversion:** col→flt is `lum(c)`; flt→col is `vec3(x)`.

**Heavy nodes and caches:**
- **Sample** (`sampleat`, point mode) re-evaluates its Color input at another uv. It saves `uv`, sets `uv = vec2(X,Y)`, clears the memo, emits the input, then restores both. **Average mode** reads perception values r, g, b instead.
- **Blur** and **Sharpen** need neighbor samples. Their Color input is rendered first into a cache texture (its own compiled program, `cc = {n,s}`), then a horizontal pass (`cc.bh`), then a vertical pass (`cc.bv`), each into a texture of its own:
  - The number of taps per side is `clamp(ceil(|size| / uPx), 1, h)`, sampled in pairs around the center with weight `exp(-2·o²)` (o = 0…1), or 1 for box.
  - Blur: h = 64, with a size for each direction (`size` across, `sizey` up and down). Sharpen: h = 12, Gaussian, then `clamp(o + (o − blur) * amount)`.
- **Sort** (`cc.ps`, `sortPic`) draws its Color input into a cache. Alpha holds the value to sort by, `(1 + 254·value) / 255` with the value held to 0–1, or 0 for a pixel whose Mask is below 0.5. With nothing wired into Sort by, the value is the brightness of Color. A stretch is a run of pixels with alpha above 0 in one row or column, and each stretch is sorted on its own. Alpha is read at the middle of one pixel, never between two:
  - Every pixel gets a 32-bit number, held in the four bytes of an RGBA8 texture: the start of its stretch (10 bits), its value (12) and its own place (10). Pixels outside the mask have all value bits set and never move.
  - The start comes from counting back in five passes that look 1, 4, 16, 64 and 256 pixels away.
  - A bitonic sort puts each row in order by that number, so stretches stay where they are. Every comparison leaves the smaller number on the left, so places past the end of the row can count as infinitely large and the size need not be a power of two. Three of its steps run in one pass: 55 steps for 1024 pixels take 19 passes.
  - A last pass fetches each color from its old place. Pictures over 1024 are sorted in blocks of pixels, and the blocks keep their detail.
- Cache textures are sized to the target being drawn. `prepC` renders the cache passes recursively before each draw. A size not used for 3 frames is freed, so resizing the window does not pile them up.
- Each cache is drawn once per pass (`PASS`), however many nodes read it. Without this, a Sharpen draws everything before it twice, and a chain of them doubles at every step.
- **Wide blurs run on a smaller picture** (`blurLevel`, `shrink`): when Size is one number for the whole picture and covers 12 pixels or more (for Blur, the smaller of its two sizes), the source is halved until it covers 6 to 12, and both passes run at that size. The result is within 5/255 of the full-size one away from the borders. A Size that varies over the picture stays at full size.
- **A picture that a Blur or Sharpen reads is read from their copy by other nodes too** (`copied`), so everything before it is drawn once. This holds only where each pixel looks at its own place (`inPlace`): not inside a loop, a Sample, particles or a curve. It needs float or half float copies.
- A cache of a Blur's output is the Blur's own texture, and a loop's picture is halved straight from the loop (`loopTex`), so neither is copied at full size first.

**Per frame (`renderImages`):**
1. If `imgDirty` (any graph change), rebuild all programs, bridges, caches, perception and zones (reusing cached shaders), then free every texture whose node, zone value or cache is gone.
2. Read camera frames (only when the video has a new one).
3. Update DT and VT.
4. Run Feedback Zones (unless paused).
5. Run perception (unless paused).
6. Run bridges.
7. Draw each visible, uncollapsed Image Output at 512² (larger if its node was widened, see Resize), and the background output at `min(2048, max(editorW, editorH)·dpr)` (at least 512), square, centered and cropped so it covers the editor.

### 7.3 Repeat Zone (`rstart` … `rend`)

- A pair of nodes created together, 520 px apart.
- `rstart` has an **Iterations** input (`iters`, up to 256) and a list of float **values** (items). Each item has an input `i<id>` (its initial value) and an output `v<id>` (its current value). It also outputs `i` (the iteration index).
- `rend` has inputs `n<id>` (the next value of each item) and outputs `v<id>` (the final value).
- **Math that comes out the same every time around** (nothing before it reaches a Repeat Start, a Curve Start or an endless Random) is worked out once, before the loop.
- **A steady loop is drawn once and kept** (`repeatSteady`): 12 or more iterations, set by a plain number, and nothing in it that depends on time, the mouse, sound, a texture or a Feedback Zone. Each value gets a full float texture (`rz<id>_v<item>`). A steady loop that feeds it is worked out inside it, not read from its texture. It is drawn again when one of its settings changes, at 512² at most while the setting is still moving, then at full size after 10 frames of rest.
- **Compiled as a real GLSL loop:**

  ```glsl
  float r0 = init0; …
  for (int i = 0; i < 256; i++) { if (float(i) >= iters) break;
    float t0 = <next0>; …  r0 = t0; … }
  ```

  The memo is cleared and restored around the body so that body nodes are emitted inside the loop.
- The **zone body** (drawn as a dashed rounded rectangle around the nodes between start and end, 18 px padding) is every node that depends on the start and feeds the end.
- Adding a value: drag a wire onto the dashed virtual socket of either node. Items can be renamed (double-click the socket label) and removed (×).

**When pixels look at each other, the zone is drawn in passes.** In a shader loop every pixel runs all repeats alone, so a Sample of a carried value could only give the pixel its own.

- **When** (`passes`): a Sample, Blur or Sharpen in the body gets its Color from a carried value, a Sort uses one in any input, or another zone inside this one is drawn in passes and depends on it. Everything else stays a shader loop. There is no setting for it. It needs float textures.
- **How** (`buildPass`, `runPass`): each value has two full float textures. One program draws the first values, one draws a repeat, and the textures trade places after every pass. Inside a pass, Repeat Start gives the texture from the pass before (`uR<id>_<item>`) and Iteration as a uniform (`uRi<id>`). The end is an ordinary cache texture, `rp<end>`.
- **Several repeats in one pass** (`cc.many`): when the body needs no copies of its own and is short, two or three repeats are written into one program. Reading a carried value then works out the repeat before it on the spot, at the place being looked at. Time goes mostly into writing full float pictures, so fewer passes are quicker: a sort of 55 repeats takes 23 ms instead of 49 at 1024 × 1024 on an M1.
- **Resolution** (`res`, 16 to 2048, default 2048, wireable) is the size of the pictures the passes work on, and never larger than the picture being drawn. Pixel Size inside the zone follows it. The row is shown only while the zone is drawn in passes, because it does nothing otherwise. A sort at 1024 takes 29 ms instead of 105 for a 2048 picture on an M1.
- **Iterations** and Resolution from a wire: the number is worked out by the graphics card and read back, and remembered until something in it changes. When Iterations differs from pixel to pixel, 256 passes run and each pixel stops at its own.
- **Copies inside the zone** (`passDeps`, `passTag`): a copy that depends on a carried value is drawn again on every pass, the others once. Copies made inside a zone have `R<start>` in their key.

**On sound.** A shader loop cannot run sound nodes, so the zone is unrolled: every node in the body gets one audio instance per repeat. The user still sees and edits one node.

- **When:** a zone is unrolled (`soundZones`) if something that can be heard, or that needs audio values, reads its end, and either a node in the body or a wire into it carries sound, or an output sends every repeat. Otherwise nothing is copied and the zone stays a shader loop, also when a picture and a sound both read plain numbers from it.
- **Instances:** the node's normal instance is repeat 0, and `CPS` maps the node id to the instances of repeats 1 and up. A setting changed on the node (`setP`) goes to all of them. Only what the end needs is built, starting from its inputs and working backward (`zoneBuild`). Something outside the body is shared. Zones inside zones multiply. A Feedback Zone inside a repeat keeps its own memory per repeat.
- **Carrying:** repeat k reads item values from what repeat k−1 sent to the end. Repeat 0 reads the start's own inputs. **Iteration** is the constant k.
- **Last or every repeat:** each output of Repeat End is a circle or a diamond (7.3c). A circle, the default, gives what the last repeat sent. A diamond gives every repeat's result at once, as several values in one wire (32 channels: 1–31 are one repeat each, 0 is the last). Clicking switches it; the item ids of the diamonds are kept in `n.all` on Repeat End. It can be clicked once something that can be heard, or that needs audio values, reads the zone (`ZSEE`). Color outputs are always circles. While any output is a diamond, Iterations stops at 31. Wired into the Frequency, Gate and Velocity of one Piano, that is up to 31 keys played independently. Sounds of a diamond are also mixed in stereo (`I.flat`) for whatever takes one sound, so panning inside a loop survives.
- **Math** would cost one worklet per node per repeat. Instead, constants are worked out while building (`numOf`), and the rest goes to `ps-maths`: one processor that runs a list of steps for all repeats, `{op, a, b, t, f, o}`, where an operand (A, B or the factor f) is a plain number `{n}`, an input `{i}` or an earlier step `{s}`. Steps are put into stages: a Math that has to wait for another node (Math → Filter → Math) goes into the next processor, or the wires would form a circle, which Web Audio delays or silences. Only a real loop is copied like any other node: Math whose value is worked out from itself in the repeat before (a running sum), and Math inside a Feedback Zone. Just looking at a value from the repeat before (the key below) is not a loop and stays in `ps-maths` (`uses`, `loops`). In the Talking Piano this is 92 % against 34 % of one core.
- **Rebuilding:** wiring, muting, undo and loading rebuild the unrolled zones once, on the next tick (`zoneSoon`, `zoneSync`, only if `zoneSig` changed). Turning a setting does not rebuild.

### 7.3c Several values in one wire

**The rule:** the shape of a socket says how many values go through it, the same on inputs and outputs (`shapeOf`).

| Shape | Meaning |
|---|---|
| Circle | one value |
| Diamond (class `many`) | several values in one wire. The node does its job once for each |
| Tall bar (class `bar`, inputs only) | joins everything that comes in into one result |

A thick wire that ends in a circle means that the input uses only the newest value.

With 3, 5 and 8 in A of a Math:

| A | Operation | B | Result |
|---|---|---|---|
| bar | Add | hidden | 16 |
| bar | Multiply | hidden | 120 |
| diamond | Add | 10 | 13, 15, 18 |
| diamond | Multiply | 10 | 30, 50, 80 |

An input is a circle until several values arrive, and then shows what happens to them:

- **Diamond:** the node works on each value, hands them on (Number, Keyboard, reroutes, zones) or picks one of them (Index Switch).
- **Bar:** the node joins them (`whole`): Panner's Pan, everything on a String except Release and Pedal, A of Math after a click, several sounds going where only one fits (`mixes`), and the groups below. Inputs made for joining show the bar with nothing wired in too: Image Output, lists of an AI model, and the sound inputs of Speakers, Reverb, Oscilloscope, Sustain and Sound to Spectrogram.
- **Circle:** the input can only use one value, such as Volume or Steps per frame, and takes the newest.

A group's input has the shape of what it feeds inside. When several values go in and one comes out, `inside` follows them to see if they are joined or only the newest is used. Where a group works on each value and then mixes the results into one sound, its input is marked `all` and is joined too: Echo's Time, Feedback and Mix, Distortion's Drive while its Audio is joined, and Piano and Acoustic Guitar. Two inputs can work either way, and are switched with a click: A of Math, for Add, Subtract, Multiply, Minimum and Maximum (`TOGETHER`, `canFold`), and the Audio input of Distortion and Level. The switched ones are saved as `n.alt`, a list of socket ids.

- **Math with A as a bar (`folds`):** all values of all wires in A are worked into one, in the order they came: Subtract is the first minus the rest. B and Factor are hidden. When B is wired it still shows and takes part, so A = 3, 5, 8 and B = 100 add up to 116. Unused places are left out: a keyboard with one key held multiplies to that key's frequency.
  - Several wires are worked into one right where they meet, in `join` (`foldsTo`), so each keeps what it is: sounds stay stereo, colors stay colors, and pictures are added pixel by pixel. A single wire with several values is worked into one in Math itself. In sound this is the worklet `ps-fold` (`foldInst`), in a picture `foldGl`, for plain numbers `fixedNum` and `numOf`.
  - Dropping a second wire on A makes it a bar, unless A already had a diamond that Math works on one by one. A single wire that carries a diamond starts as a diamond, so a chord stays a chord. With a single value left, A becomes a circle again and B comes back (`tidyAlt`). Colors and pictures in A are always taken together.
- **Distortion and Level:** as a bar (the default) they hear a chord as one sound. As a diamond they work on every note on its own: Distortion then does not make the notes growl against each other, and Level gives one level per note.

- **Where they start:** a Number with extra inputs, Keyboard (Frequency, Gate, and Velocity of wired-in notes), several wires in one input, a list from Data or AI Model, an endless diamond, and every output of Repeat End that was switched to a diamond.
- **Several wires in one input (`join`):** dropping a wire on an input that already has one adds it when the input can use several values, and replaces the old wire otherwise (`joins`, `uses`, `usesPic`: menus and settings that take one value are replaced). The values come in the order the wires were plugged in, and the wire plugged in last is the newest. A diamond among the wires puts in all of its values. Example: Numbers 220 and 330 in Frequency of an Oscillator play two notes. At Speakers the sounds are added up in stereo. At most 31 values fit; more gives the toast "A diamond holds up to 31 values".
  - In the graph data this is a hidden node of type `join` with one item per wire, so every other rule still sees one wire per input. `flat()` gives the wires as they are drawn, from each source straight to the real input. `tidyJoins()` runs at the start of `refresh`: it removes joins without a target, and turns one with a single wire left back into a plain wire. Copy, duplicate, group, tidy, insert, the knife and pulling a wire off all work on the drawn wires. Pulling at the input takes off the wire plugged in last.
- **Endless diamonds (`endless`, `n.each`):** a diamond that has no fixed number of values. Every wire pulled from it gets a value of its own. Random is the only one so far. A new Random starts this way (`addNode`), drawn as a hollow diamond (class `inf`). A click switches it to a circle, where all wires carry the same number.

| Wires from Random | Circle (after a click) | Endless diamond (from the start) |
|---|---|---|
| one to X, one to Y | the same number in both | a different number in each |
| four into Frequency of one Oscillator | one note | a chord of four random notes |
| one into B of Math, with a chord of 3 in A | the same number added to each note | a different number for each note |
| one into a Repeat Zone | the same number in every repeat | a different number in each repeat |
| one into a dot, two on from the dot | the same number | the same number, because it is one wire |

  - The same source may be wired to the same input several times (`tryLink`). Wires that share both ends are drawn apart, 28 px between their curves.
  - **How many numbers a wire carries (`ask` in `widths`):** as many as the node at its other end gets from elsewhere, so a chord of 3 gets 3. Dots, groups and Menu Switch look at what comes after them. A node that takes one value, or all values together, gets one number. The count is kept in `WD` under `<node>.value_<wire id>`, and `lw(l)` reads it.
  - **In sound (`ps-random`, `tapOf`):** each wire has a small worklet of its own, a tap, with the wire's id as its key. All taps of a node share one clock (`RC`), so they change at the same moment. The number is worked out from key and step alone, so adding or removing a wire leaves the other wires' numbers as they are.
  - **In a picture (`rnd`):** the number is read from the sound side as a value from 0 to 1, and Min and Max are worked out in the shader, so they can be pictures. In a Repeat Zone each repeat works out its own number from the step, its place in the loop and the wire.
- **Putting together in Number:** the + at the bottom of a Number adds an input (`n.items`), × takes it away. With one input the row is called Value; with more they are numbered from 0. Its Value output is then a diamond with one value per input, and a diamond wired into one of them puts in all of its values: a typed 1, a chord of 100 and 200, and a typed 7 give 1, 100, 200, 7. The rows show which numbers they stand for, like "1–2".
- **Showing and separating them:** a Number with a diamond wired in lists every value with its number and draws one line per value in the same color. A click on a value gives it an output of its own, labelled with its number, and another click takes it away with its wires (`numPick`, saved as `n.picks`, one undo step). A value that is not in use, like a key that is up, stays in the list and can be clicked for as long as its line is on the graph (120 readings, 6 to 8 seconds), faded and with its last number; the list also holds still while the mouse is down on it. A picked value is marked in the list and stays there when the diamond gets shorter; it then shows "–" and gives 0. The Value output still passes everything on. This works for numbers, sounds and pictures. Unused places are left out, so a keyboard shows only the held keys.
- **Format:** one signal with more than 2 channels. Channels 1 and up are one value each, channel 0 is the newest. 1 or 2 channels keep meaning mono or stereo sound.
- **Unused places:** a chord has room for more values than it holds. An unused place carries `NIL` (−1e-30): so close to zero that every node treats it as zero, and an Oscillator plays it as silence. Repeat End, a Keyboard and a note that is over all send it. Math and Quantize look for exactly this value and pass it on, so adding 50 to a chord does not turn the unused places into 50 Hz notes. A real 0 is still a value like any other.
- **How many (`widths`):** worked out on every `refresh` and on loading, before nodes are built. `WD` holds the count for each output, 0 for a single value. It follows wires through joins, dots, groups, switches, Number and Feedback Zones until nothing changes. An output of a node that works once per value carries as many as its widest input.
- **Once per value (`EACH`):** Oscillator, Noise, Filter, Delay, Envelope, Math, Quantize, Sound File, Index Switch, Random, Timeline. Math, Envelope, Sound File and Random have a `many` build, one worklet that handles all channels. Filter and Delay work on all channels natively unless one of their settings carries several values. Everything else goes through `eachInst`: one instance per channel, split from the inputs and merged at the output. Panner runs once per Pan value and mixes to stereo. String reads all of its settings but Release and Pedal per note.
- **Everything else on the sound side** gets one signal (`via`): a sound arrives as all channels but 0 mixed together (`mixOut`), a number as channel 0, the newest. Speakers, Reverb, Oscilloscope and Sound to Spectrogram take the mix. So do the groups Level, Distortion, Echo, Chorus and Compressor, whose Audio input has `mix`, because they should hear a chord as one sound. `mix:2` means a click can switch that off (Level, Distortion, Chorus and Compressor). A group input with `as` uses another input of the group while nothing is wired in. For sound, `asWires` joins the two gains.
- **One sound added to many:** when Math adds, subtracts or mixes a single sound with several, the several are mixed first, or the single one would be heard once for each of them.
- **Rebuilding:** each instance keeps `wsig` (`manySig`), a signature of what its wires carry. `refresh` rebuilds nodes whose signature changed, and reconnects wires whose `via` changed. Patches without several values are built exactly as before.
- **Nodes copied by a Repeat Zone** take one value per input; the repeats are what makes them many. Math with A as a bar works inside a zone too, also with a diamond from outside.
- **Picking one (`slotsOf`):** a diamond wired into an input of Index Switch is opened up, and each of its values gets its own number, in order, along with the other inputs. The labels show which numbers belong to a wire: a list of 5 and then one number read "0–4" and "5". The result is a single value. A Keyboard counts as 10 and a Repeat Zone diamond as its number of repeats (31 when that is wired), used or not, so what comes after keeps its number. The Index slider ends at the last number, and moves back when inputs are taken away. A wired Index past the end gives 0. Index itself uses the newest value then; with only single values wired in, a diamond in Index still picks one input per value. Works for numbers, sounds, pictures and inside Repeat Zones. In a picture each value is read on its own (`c.ch`), so every pixel can have its own Index.
- **Several pictures (`PD`, `picWidths`, `pw`):** a picture node with a diamond in any of its inputs does its job once for each value, and its output is a diamond of pictures.

| Patch | Result |
|---|---|
| W = 0, 1, 2 into Noise Texture | three noise pictures |
| those into Blur | three blurred pictures |
| those into A of Math as a bar, Add | one picture, all three added up |
| those into Index Switch, Index 1 | the second picture |
| two different pictures into Color of Image Output | both, side by side |

  - `PD` holds how many pictures each output of a node with a shader carries, next to `WD` for sound. It is worked out after `widths` and is empty in patches without several values. A single value counts for all pictures. When two diamonds meet, the longer one decides, and the shorter one gives 0 past its end.
  - **Shader:** `compileImg` has a `lane`, the place of the value it is working on: 1 and up for one value each, 0 for the newest. A wire with one value goes back to lane 0, so what all pictures share is worked out once. Results are remembered per node and lane. Copies for Blur, Sharpen, Curve Zones and steady repeats have the lane in their key (`<key>L<lane>`). At lane 0 the shader is the same text as without several values.
  - **Image Output** makes one program per picture and draws them into a grid: `ceil(sqrt(n))` columns, from the top left, centered from top to bottom, with a thin black gap. With one picture it is drawn as always. Pictures made from places that are not in use are left out (`readsOf`), so a Keyboard shows one per held key.
  - **Math with A as a bar** and **Index Switch** read every picture in one shader. A shader can read 16 textures at most, so with many copied pictures the work is split into groups of 6, each drawn into a copy first (`c.stage`).
  - **Only the newest:** Feedback Zones, Particles Zones, Spectrogram to Sound, and nodes that measure a picture. Inside a zone that runs in sound, nodes take one value per input.
  - Every picture costs as much as one would on its own, but at the size of its cell in the grid.
- **Look:** a diamond is turned 45°, a bar is 10 × 20 px (8 × 13 on a collapsed node). A reroute shows a circle or a diamond. A socket that a click can switch (class `can`) shows a faint version of its other shape while the mouse is over it: a bar on inputs, a diamond on outputs. The tooltip says "Several values", "Joins everything into one result", "Gives every wire its own value" or "Uses only the newest value". A wire that carries several values is thicker (class `many`: 5 px, 6 px while selected). Menu sockets are small squares.
- **Click to switch:** outputs react to a click only on the nodes that make the values: Keyboard, Piano Roll, Random (circle or endless diamond) and Repeat End (last or every repeat). On every other node the output just shows what it carries (`canOne`). Clicking a diamond output of a Keyboard or Piano Roll without dragging turns it into a circle that carries only the newest key (`oneOut`, channel 0), and clicking again brings all of them back. This is saved as `n.one`, a list like `["ofreq"]` (`o`, then the socket id), and can be undone. To take one value out of any other diamond, use Number or Index Switch. Dragging more than 5 px pulls a wire as usual. An input that can only use one value, such as Steps per frame of a Feedback Zone, takes the newest. `uses` follows the value through dots, groups and zones to see what is done with it.

### 7.3a Curve Zone (`cstart` … `cend`)

A curve given by X and Y as functions of T. The two nodes are created together, 520 px apart and not wired; until X or Y is wired, nothing is drawn (Factor 0, Distance 1).

- **Start:** From, To (default 0 to 2π) and Points (2–512). Output **T**, which goes from From to To along the curve. The nodes between Start and End run for every point.
- **End:** Draw (Line, Closed line, Filled), X, Y, Thickness (hidden for Filled) and Softness. Thickness may depend on T, so a line can taper. Outputs **Factor**, **Distance** (below 0 inside the line or the filled shape) and **T** (its value at the nearest place on the curve, for coloring along it).
- **Compiled as a GLSL loop** over the points. Each straight piece between two points gives the distance from this pixel; the smallest wins. Filled counts how many times the closed curve goes around the pixel (nonzero rule): anything but 0 is inside, so extra laps and overlapping parts stay filled. For the soft edge, the 8 nearest lines on each side are kept sorted; inside *n* laps, the distance is that of the *n*th line. The same count at 8 places around the pixel tells an edge from a line inside the shape. `Factor = clamp(0.5 − Distance / max(2·Softness, one pixel), 0, 1)`. Nodes that do not depend on T are worked out once, before the loop.
- **Speed:** distance and T are first drawn into a 512×512 half-float copy. A pixel whose copied distance is more than `Factor's soft edge / 2 + 0.8/512` uses the copy; only pixels near the curve, and seams where T jumps (when T is used), run the loop. The result is the same picture. The copy is drawn once per frame. It is not used when X, Y or another setting differs from pixel to pixel (`curveSteady`), inside a Repeat Zone or Particles Zone, or outside the picture. Neighbors reads only the copy.
- Muting either node mutes both. Wiring End's output back into the zone is refused as a loop.

### 7.3b Particles Zone (`pstart` … `pend`)

Up to 50,000 dots simulated and drawn on the graphics card (`runParts`, Appendix F). The nodes between Start and End run **once per dot**: the shader sets `uv` to the dot's own position before evaluating any input, so Coordinates, textures, pictures, Math, Mouse and sound can all differ from dot to dot.

- A purple **Motion** wire (socket kind `vec`, a vec3 in shaders) runs from Start through the behavior nodes to End. It carries the push the dot gets. Each behavior adds its own push to what comes in, so behaviors are chained in any order and dropped onto the wire like any inserted node.
- **Start:** Count; Layout (Scatter, or Grid with Columns: rows follow from Count, dots are Spread / (Columns − 1) apart, centered on Spawn X/Y); where dots spawn (Spawn X/Y, Spread, and *Spawn mask*, a picture whose bright parts they spawn on: it tries 24 spots and keeps a bright one; a dot that finds none stays hidden and tries again next frame; in a grid each place is decided once, at the start, by whether the mask is brighter than 0.5); Starting speed; Life (0 = forever, each dot varies 0.6–1.4×). It gives each dot's position, speed, birthplace, age, life so far (0–1) a fixed random number, and its Column and Row in the grid (0–1, row 0 on top).
- **End:** Motion, Look (Glow adds up, Solid covers, Picture stamps an image, with black as transparent, upright or turned forward; in a grid also Lines, drawn between tied dots with Size as thickness, and Surface, one sheet with Picture stretched over it), Color, Size, Slow down (fades speed by `exp(-Slow down · dt)` each step), Sideways only (shown and used only when Start's Layout is Grid), Top speed, Edges (open, bounce, wrap) Hold (above 0.5 the dot stays at its spawn place, which follows Spawn X/Y in a grid) and Die (above 0.5 the dot is reborn).
- **Behaviors:** Follow (steer to a point, around it, or away with a negative speed; Reach limits it to nearby dots, Ease in is how close it starts slowing), Crowd (keep apart, copy neighbors; also gives Crowding), Wander (smooth noise), Push (a plain push), Climb (toward the brighter parts of a picture), Collide and Springs (below).
- **Collide** makes dots bounce off things. **With** says off what: Picture (its parts brighter than Threshold are solid), Dots (each other) or Both. A dot is a disc as wide as its Size, for the picture, the other dots and the edges of the frame alike. Dots with Size 0 meet no other dots. The node passes Motion through and only signs up (`c.wall`); Particles End does the colliding after the speed limit and before Hold and Edges, first with dots (`hitDots`), then with the picture (`hitPic`), so the order of the behaviors does not matter and there can be several. Bounce and Friction work the same for everything, and for the frame when Edges is on Bounce.
  - **Picture:** a place is solid when the middle of the disc or one of 8 places on its rim is (`ring`). The way from the old place to the new one is checked in steps of 0.008 (24 at most), then halved 4 times to find the surface. The direction away from the wall comes from 8 samples 0.006 around the spot that touches. Outside the frame (0–1) nothing is solid.
  - Speed into the wall is turned around and multiplied by Bounce. Speed along it drops by up to Friction × the change in the other direction, so with Friction 1 a dot stays on a slope of up to 45 degrees. The rest of the step is spent sliding.
  - A dot whose middle is inside, because the wall moved, is pushed to the nearest open place (8 directions, 0.004 to 0.128 away, at most 0.05 per step) and gets some speed that way. With no open place that near, it stands still. When only its rim is inside, it gets a small push out.
  - **Dots:** the zone runs 12 small steps a frame. Before each one, `cells` draws every dot into a table of squares that covers −0.5 to 1.5 and holds each dot's place in the state texture and its Size. With one Size for all, squares are 0.7 × Size wide and hold one dot, and the drawing order turns around every step so dots in the same square take turns. When Size differs from dot to dot, squares are as wide as the widest dot (0.5 at most, looked up every 30 frames by `widest`) and hold 16; which of the 16 places a dot takes changes every step.
  - `hitDots` looks at the squares around the dot (`around`): 5 × 5, or 3 × 3 with 16 places each. For each overlap the dot moves half of it away, friction takes away up to Friction × the overlap from sliding, and the sum is multiplied by 1.5 / the number of contacts. Overlapping dots move apart at 0.4 per second at most, and keep at most 0.1 per second of that as speed, so dots that start in the same spot do not explode. Big and small dots share the push evenly; giving big ones more weight squashes the small ones.
  - **Hit** is 1 while the dot touches what With names, or the edge of the frame with Edges on Bounce. It looks 0.002 plus the distance the dot moves in a frame ahead. It is worked out from where the dot is, so nothing is stored. When Size depends on Hit, the dot counts as a point here.
- **Swarm** is a group of Follow, Crowd and Wander with Motion in and out, for use inside a zone.
- **Springs** ties each dot of a grid to its neighbors: up, down, left, right, the diagonals, and two steps away. Threads ties only up and down. Force along each tie is `(length − rest)·k + (speed difference along the tie)·q`, with `k = 10^(1 + 3·Stiffness)`; Keep shape weighs the diagonal and two-step ties, and Length (up and down) and Width (left and right) scale the rest lengths; diagonal ties use both. **Bend** multiplies the rest length of ties along the body by `1 − Bend` at the left column through 1 in the middle to `1 + Bend` at the right, so the body curves to the left (negative: right). `k` and `q` are capped by the time step (`0.09/dt²`, `0.05/dt`), so it can never blow up. A zone with Springs runs 12 small steps per frame. Ties to hidden dots are skipped, so a Spawn mask cuts out shapes.
- **Squeezing and bending a body:** Stiffness, Length, Width and Bend can differ per dot (wire Row, a wave, a sore spot…). Both dots of a tie use the average of their two values; for that the shader works out the wired inputs a second time as the neighbor sees them (`c.nb`), so the forces cancel out and changing shape alone never moves the body as a whole. A tie that is shortened (rest length `r` below its normal length `b`) uses `max(r, min(b, 0.9·current length))` as its rest length: it draws in gently, because a sudden change would fold the body through itself. Setting Length far below 0.5 at once can still fold a long body.
- **Sideways only** (1) makes Slow down leave movement along the body free. The body's direction at a dot is the line from the dot below it to the one above. A wave of Bend running from head to tail, with Slow down around 50 and Sideways only at 1, makes the body swim forward.
- **Memory per dot:** a Feedback Zone, on its own or inside a group (Smooth, Hold, Count…), that uses something from Particles Start keeps its values per dot instead of per pixel (`onDots` follows the wires back; it stops at Particles End and at other nodes worked out on the CPU, such as Time). Each value gets its own pair of textures with one pixel per dot (`C.mem`), starts again when the dot is born, and moves on once per frame, or every small step if dots can be reborn. Sample's Average gives the dot's own value there. Zones that don't use Particles Start still work over the picture, also when they are wired into the dots.
- Behaviors outside a zone pass Motion through unchanged.

Each frame, before the Feedback Zones:
1. **Field**, only if something reads neighbors: all dots are drawn as blurry 14 px points, adding up, into a 128×128 target holding the sum of velocities and the count. The cost grows with the number of dots, not with pairs of dots.
2. **Move and seed:** two passes over textures with one pixel per dot. One holds position and velocity (`uSt`), the other age, random number and birthplace (`uSd`). Both work out rebirth from the same values, so they always agree.
3. **Look:** a pass for each dot's color and size.
4. **Draw:** points that read those textures in the vertex shader, into a texture at the picture's size. Dots smaller than 1.5 px are dimmed instead.

End's output is a texture from the last step, so it may be wired back into the zone. R restarts the dots. Muting either end mutes both. Text is sampled without its smaller copies inside a zone, because sample points that jump would otherwise pick the blurriest one.

### 7.4 Feedback Zone (`fstart` … `fend`)

**Meaning:** Start outputs what End received on the previous frame (or audio block). This is the only way to make feedback; there are no two-way wires, and other loops are refused (section 4).

**Start node:**
- Params: **Steps per frame** (`steps`, 1–32 simulation substeps per frame).
- Items with a kind, `flt` or `col`. Each item's input `i<id>` is its **initial value** (used on the first frame, after Reset, when Time is reset, and when a different patch is opened).
- Outputs: `v<id>`, plus `dt` (Delta Time: frame seconds ÷ steps; in sound, a constant 128 / sampleRate).
- A **Reset loop** button.

**End node:** inputs `n<id>`, outputs `v<id>` (the value just written).

**Images:**
- Each item is a pair of full-resolution float textures (ping-pong), keyed `startId_itemId`, at the current render size. They are resized by copying when the size changes.
- **One-pixel values:** each zone value is judged on its own. If nothing in its shader depends on `uv` or `uPx`, apart from reading other such values, it is the same everywhere and is stored at 1×1 with the same result (`readsUv`, `flatZones`). Inside a Sample, `uv` is one fixed point, so reading a memory picture at one spot still counts as one value. Start only emits the values that are used. This keeps Smooth and Hold cheap.
- **Order:** a zone that reads another zone runs after it (`orderZones`; the values of one zone stay together). A zone that has already run this frame has swapped, so for another zone its "before" value is in the older texture (`zOld`). Without this, a zone that follows a moving point would join places from two different frames.
- Each frame, for `steps` iterations, render every item's next state into the back texture (a `st` compile), then swap.
- `uZI…` is the "init" flag: 1 on the first frame, so the shader uses the initial-value input instead of the texture. If that input takes work (more than one expression), it sits inside an `if`, so later frames don't pay for it.
- All values of one step share the same copies (Blur, Sharpen), drawn once per step (`STEP`).
- Viewers read the current texture.

**Sound:** per item, two `ps-loop` audio worklet nodes that share a buffer: one writes what End receives in a block of 128 samples, the other plays it from Start in the next block. Blocks are stamped with their number, so the step is always exactly one block, whichever node runs first. Do not use a `DelayNode` here except as a fallback without worklets: Chrome adds a block of its own to any loop through one, so the loop splits into two that take turns (Hold flips between two values, Count runs two counts, Smooth takes twice as long). For 50 ms after the node is built and after Reset, only the initial value comes out and the loop's own way back is silent; then the loop carries on from what it made of it. The browser sometimes skips a worklet for one block. The two sides notice this and use the last block again, because one block of silence would turn a held number into 0 for good.

**Muting** either node mutes both. A muted zone passes the initial values straight through.

**Numbers entering a group:** a group input marked `num` (Hold's Value and Gate) goes through a `ConstantSourceNode` with a `k-rate` offset, so in sound it is read once per block. That lets Hold keep one steady value. When the wire carries several values, each channel gets a source of its own, so Hold keeps a whole chord, each value with its own Gate if there are several.

### 7.4b Delay for pictures (`delaypic`)

Delay is one node with two forms. `delayType`, called from `retype` on every `refresh`, turns `delayline` into `delaypic` while its input is a color, or a number that differs over the picture (`picNum` follows the wire back to a node that only exists in pictures). Anything else, or no wire, turns it back. The sockets are `in`, `time` and `out` in both forms, so wires stay. They are named after what is wired in: Value, Audio or Color, and Value when nothing is. A number that is the same everywhere, such as Time or an LFO, stays on the sound side.

- **Memory:** the last frames lie side by side in one sheet, a half-float texture of at most 8192 × 4096 pixels (256 MB), or as large as the graphics card allows. It is used as a ring: the newest frame takes the place of the oldest. It holds 0.25, 0.5, 1, 2 or 5 seconds, whichever is just enough for Time. Up to 2 seconds it keeps 60 frames a second, beyond that 30. A frame is as large as the picture being drawn, but at most 1365 pixels wide for 0.25 s, 1024 for 0.5 s, 682 for 1 s, 512 for 2 s and 455 for 5 s.
- **How far back:** an unwired Time is read as it is. A wired one is drawn at 16 × 16 every 10 frames, once per value of a diamond, and its highest value counts, falling off slowly. More room is made at once, less only after 90 frames of having too much. The frames already kept are copied into the new sheet.
- **Reading:** each pixel works out its own Time, so it can look at its own moment, and mixes the two frames nearest to it. Moments before the start are black.
- **Keeping:** once per drawn frame, before the first thing that reads it. A frame that comes a little early or late still counts as one. After a longer gap, for example while the picture was off screen, the missing frames are filled with the current one. Nothing is kept while paused. Reset clears it, and so does opening another patch.
- In a Feedback Zone it gives echoes of a picture.

### 7.4a Spectrograms (`s2i`, `i2s`)

Sound can be drawn as a picture, changed by any image node, and played again.

- **Picture:** 1024 rows from 40 Hz to 16 kHz, evenly spaced in octaves, low at the bottom. Brightness is amplitude to the power 0.5. The right edge is now; the left edge is Length seconds ago.
- **Sound to Spectrogram:** the `ps-ear` worklet takes a 4096-sample Hann window every 1024 samples and posts one column. Columns go into a 512 × 1024 float texture used as a ring (`specFill`, once per frame before anything reads it).
- **Its preview:** the node shows a square canvas (`EARUI`) with the same picture its Color output gives: the last Length seconds, newest at the right, high pitches at the top. Each posted column is also written into a 512 × 1024 canvas used as a ring, and the preview copies the part it needs. It redraws only when a column arrives or Length, size or mute changes. If Length is wired to something that changes, the preview uses the node's own Length.
- **Spectrogram to Sound:** once per frame `runVoices` draws the wired picture at x = Position into a 1 × 1024 target (exact floats with `packF`), reads it back and posts it to `ps-voice`. While one exists, Feedback Zones run at 1024 px or more, so pitch detail is kept.
- **Phase:** a picture has no phase, so `ps-voice` makes it up. Each peak keeps a running phase at its exact frequency, shared by the bins around it. A peak counts as a tone if it stands 3 to 5 times above its surroundings or has stayed put for 4 to 8 frames. Everything else gets random phase each frame. Without that split, white noise comes back as warbling tones.
- **Safety:** each frame is turned down to at most the loudness of a loud tone, since a bright picture means every pitch at once. With no new column for 1.5 s (a hidden tab) it goes silent.
- **Added by themselves (`bridgeKinds`):** after the user connects a wire (dragging, picking from the menu with a wire pending, or dropping a node on a wire), the app walks the picture nodes, reroutes, Math, switches and zone ends the new wire touches. Where a real sound (`isSound`) reaches a picture node's Color input (`picIn`), it puts Sound to Spectrogram in between. Where a picture (`isPicture`) reaches a sound input, it puts Spectrogram to Sound in between, at Position 1 (the newest moment, so the least delay). They are normal nodes: visible, movable, deletable.
  - A converter already fed by the same source is reused, so one sound going to Blur and to Math gets one Sound to Spectrogram.
  - The order of wiring doesn't matter. Math or a switch with a picture on another input counts as a picture node.
  - If a Feedback Zone item carries a sound that only goes to picture nodes, the item becomes Color, so the converters sit outside the loop. If the sound also goes to a sound node, the loop stays sound.
  - It is part of the same undo step, nodes spread to make room, and nothing happens on load. Slow waves, plain numbers and sounds wired into number settings are left alone.
  - A sound dropped on a picture node, or a picture node dropped on a sound wire, picks the Color input before the number inputs.
- **Delay:** about 0.1 s at Position 1. A lower Position adds (1 − Position) × Length: 0.95 with a 4 s Length adds 0.2 s.
- **Limits:** mono, nothing above 16 kHz, and low notes less than about 25 Hz apart blur into each other.
- **Checks:** a 440 Hz tone comes back at 440 Hz within 0.2 dB. For white noise, the spread of bin loudness (standard deviation ÷ mean) is 0.52 to 0.56 at every window length; true noise gives 0.52.

**Talking Piano (example):** Sound File → Filter (High shelf, 1.5 kHz, +24 dB, since the overtones that carry consonants are quiet) → **Sound to Notes** → Keyboard → Piano (Hardness 1, Release 60 ms, Knock 0, Soundboard 0.15, Room 0) → Speakers. Sound to Notes is a group of ordinary nodes (template `notes`, only in this example, not in the Add menu). As code it would be:

```
for i in 0..30:                                  # Repeat Zone, outputs set to diamonds
  this, next = lowest * 2^(i/6), this * 1.0595   # Key Pitch: two piano keys per repeat, 62 keys, 110 Hz to 3.7 kHz
  thisKey = loudness(audio, this)                # Key Loudness: band pass, Level, times Sensitivity, square root
  nextKey = loudness(audio, next)
  loud = max(oneBelow, thisKey)                  # Pick Key: a key plays only if it is louder than its neighbors
  frequency = thisKey > oneBelow ? this : this / 1.0595
  plays = loud > max(twoBelow, nextKey, threshold)
  steady = |loud - loud 30 ms ago| < loud / 4    # Strike > Steady: hold the note until its loudness changes
  pulse  = fract(time * repeat + 0.618 * frequency) < 0.7        # Strike > Pulse: keys strike at different moments
  gate   = plays * max(steady, pulse)
  velocity = loud
  twoBelow, oneBelow = thisKey, nextKey          # carried to the next repeat
```

- The group is made to be read: inside are only five boxes between Repeat Start and Repeat End (Key Pitch, Key Loudness twice, Pick Key, Strike), and all Math is inside the box it belongs to. Settings only one box needs (Sensitivity, Repeat) stay on that box.
- The notes go through a **Keyboard** named “Visualize” (Octave 2, Octaves 6) on their way to the Piano. It is only there to show the keys being played and does not change the notes.
- Holding a note until its loudness has really changed matters most for the sound: about 200 strikes a second over all keys. Striking every loud key 75 times a second is just as understandable to a speech recognizer but buzzes and no longer sounds like a piano.
- Picking only keys that stand out keeps the real pitches of the voice, so the notes ring clearly.
- A Text node shows the words in an Image Output, because people understand a speaking piano far better when they know the text.
- The recording (`SNDS` name `asknot`) is 7.7 s of John F. Kennedy's inaugural address, 20 January 1961: "Ask not what your country can do for you. Ask what you can do for your country." It is in the public domain, from Wikimedia Commons (File:JFK inaugural address.ogg), with noise removed, loudness evened out and pauses shortened. The app holds it as a 24 kHz mono MP3 of about 31 KB. It is not printed in this document; any clear recording of a voice works.

### 7.5 Perception (CPU analysis of rendered pictures)

For nodes with `percept` (Number, Sample in average mode, Time with a wired speed):

1. Each declared pin is compiled as its own program (`cc.inp = [nodeId, socket]`).
   - `img` pins render at `psize` (default 64).
   - `val` pins render 1 pixel with `packF`.
   - `c1` pins render 1 pixel of color.
2. Every frame, all due jobs (rate-limited by `every` ms, default 33) are packed into a **512×512 atlas** and read with **one** `readPixels`.
3. Then `percept(n, R.img.image, psize, E.st, put, R)` runs, where:
   - `R = {img:{pin:Uint8Array RGBA}, val:{pin:number}, c1:{pin:[r,g,b]}, dt}`;
   - `E.st` is a persistent state object per node.
4. `put({outId: value})` stores the values in `PERC.get(id).vals` (shaders read them as uniforms through `c.pv`) and glides the node's ConstantSource outputs (`setTargetAtTime(v, now, 0.03)`). Perception outputs therefore work in both sound and images.

**Algorithms** (full code in Appendix B):
- **Number:** shows the value with N decimals (exponent form when it is huge or tiny) and a 120-sample history graph (blue line `#8fd3ff`, a zero line when 0 is in range).
- **Sample, average:** the mean color of a 64×64 render.

## 8. Groups

A group is a `group` node at one level plus, inside it, a `gin` node, a `gout` node and any nodes with `g = groupId`.

**Sockets:** `group.io = {ins, outs}` defines them.
- The group node shows its `sig` inputs as plain inputs and its other inputs as **params**:
  - `menu` → a menu whose options come from the param it feeds inside (`menuOpts`);
  - `col` → a color;
  - `flt` → a wireable number field, with the min/max/log/int/unit copied from the param it was made from; otherwise −10…10, sym, curve 2.
- Inside, `gin` outputs each input and `gout` takes each output.

**Audio:** group input/output channels are shared GainNodes (`sh(groupId,'i'|'o',itemId)`), so outside wires and inside wires meet at the same node. A number or color input with no wire uses a ConstantSource set to the field value (a color's brightness).

**Images:** group outputs are lazy getters that emit the `gout` input. A guard (`GBUSY`) returns 0 on re-entry, so groups can feed each other.

**Menus through groups:**
- A menu socket on `gin` wired to a menu param inside makes that inner param follow the group's menu (`menuVal` walks up through nested groups and reroute dots).
- `applyMenus()` pushes the values down after every change.
- Menu Switch items renamed or removed update the menu options on every group that exposes them (`menuRenamed`).

**Adding sockets:** drag a wire onto the dashed virtual socket of `gin` (adds an input) or `gout` (adds an output).
- The socket takes the name of the socket at the other end.
- Its kind is the other end's kind (`ctl` → `flt`; `trig` is refused; `menu` is refused on outputs).
- For a number it copies the range of the param it came from.
- Double-click a socket label to rename it; × removes it and its wires.

**Ctrl+G (group selection):**
1. Selected visible nodes (plus their zone partners) move inside a new group.
2. The group node is placed at the selection's center; `gin` goes 260 px left of the selection and `gout` 80 px right of it.
3. Every link crossing the boundary is replaced by:
   - a group socket (one per distinct outside source for inputs, one per distinct inside source for outputs);
   - an outside link to that socket;
   - an inside link from `gin` or to `gout`.
4. Trig links crossing the boundary are dropped. Menu inputs keep the value; number inputs keep the param range.

**Navigation:**
- **Tab** or double-click on a group enters it. On an AI Model it shows the layers of the model. **Tab** with nothing selected inside goes up one level.
- Breadcrumbs (`‹ Main › Group › Sub`) jump between levels.
- Each level remembers its own view (`G.rootVw`, `group.vw`); a level without a saved view fits its contents.
- Nodes not at the current level are hidden (`display:none`). The editor gets an `ingrp` class.

**Other operations:**
- Deleting a group deletes everything inside it.
- `gin`/`gout` cannot be deleted, copied or grouped on their own.
- Copying a group copies its insides.

**Custom library:** "Save group to Custom" (in the Custom category and in the main menu) stores the group subtree under its label in localStorage `procstudio.lib.v1`.
- Saving the same name again updates it.
- Each Custom entry adds an independent copy. × in the menu removes an entry.

## 9. Group templates, subgroups and automatic layout

**Sections:** a group input can carry `sec`, a section name. Numbers with the same `sec` are drawn like Blender's Location and Scale: the name on its own line, then the fields stacked with no gap, rounded only at the outer corners, labelled just X and Y, with a flat grey background and no slider fill. A section with one field is a single plain field with its own label. With unused sockets hidden, the full name (Scale Y) is shown. Transform and Blur (Size) set it themselves; so do Tile (Count) and Mirror (Mirror).

Many menu entries are **groups built from basic nodes** rather than code (Appendix A shows which; Appendix C lists every one with its insides). Examples: LFO, Smooth, Change, Hold, Clock, Map Range, Shape, Gradient, Hue/Saturation/Value, Checker, Transform, Tile, Mirror, Kaleidoscope, Mandelbrot, Echo, Distortion, Level, Audio Analyzer, Count, Piano, Acoustic Guitar, Movement, Color Match, Find Position, Swarm. The user can open any of them and see or change how it works.

**Template helpers:**
- `T(label, io, list, links, at)` (`at` is only a starting position) builds `{nodes, links}`: node 1 is the group, 2 is `gin`, 3 is `gout`, and `list` items become nodes 4… (inside group 1). In `links`, `'I'` = gin, `'O'` = gout, and numbers index `list`.
- `TN(..., subs)` = `T`, plus nested **subgroups**: each `[listIndex+4, templateKey, inputValues?]` replaces a placeholder `{type:'group'}` node with a copy of that template (`nestTpl`). Ids are renumbered; the group's insides are re-parented. With `F:` before the key, the copy is then opened up into a frame (`openUp`): its nodes move to the parent's level, wires that went through Group Input and Group Output are joined, a set value goes onto the one node that uses it (or into a Value or Color node in the frame when several do), and a Frame with the group's name goes around them. In examples a node type `T:key` places a group and `F:key` a frame.
- **Group or frame:** a part used once is a frame. A part used several times stays a group, and so does everything in the Add menu.
- `TB(label, io, {name: node}, 'a.out>b.in …', subs)` and `EB(…)` write a group or an example with named nodes instead of numbers. In `EB`, `fr:'Name'` on a node puts it in a frame with that name; the layout places what is in a frame together.
- Small templates for the parts of bigger ones:
  - `polar` (Radius, Angle from a center);
  - `polygon` and `star` (signed distance);
  - `edge` (soft edge from distance);
  - `fold` (fold angle into segments);
  - `toxy` (Polar to XY);
  - `rotate2d`, `zoom`, `maxis` (mirror one axis);
  - `zsq` (complex square plus C, used by Julia and Mandelbrot);
  - `burst` (a short burst of filtered noise: the knock of a key in Piano, the click of the pick in Acoustic Guitar);
  - `cdist` (how far apart two colors are, used by Color Match);
  - `weigh` (X and Y times brightness) and `keep` (keeps the last place while nothing is found), used by Find Position;
  - `softc`, `hardc`, `wavef`, `tubec` (the four types of Distortion);
  - `zpath` (one Mandelbrot step for the center), `zaway` (the same step for a pixel's distance from it) and `zback` (starts the center over when a pixel comes nearer to 0 than to it), used by Mandelbrot as groups;
  - `ecol` (a color for how fast a point escapes, used by Mandelbrot);
  - `thump` (a falling tone, used by Drum) and `kick`, `snare`, `hat`, `clap` (the four types of Drum).

**String** (Instruments) is a physical model, run in the `ps-string` worklet (`stringCore`, Appendix F):
- Up to 64 vibration modes at `f·n·sqrt((1 + B·n²)/(1 + B))` below 13 kHz, so overtones are stretched by the wire's stiffness. Stiffness B, string mass, hammer mass, felt stiffness K and exponent p are figures for real grand pianos by key, blended between keys.
- **Hammer:** solved at 4 times the sample rate. Force `F = K·compression^p` pushes hammer and string apart until they separate (about 3 ms at C2, 2 ms at C4, 0.7 ms at C7). Harder hits compress the felt more, which makes them brighter, not only louder. Velocity sets the hammer speed (`0.35 + 5.2·v^1.6` m/s) and Hardness scales K.
- **Strings** menu: Piano wire, or Steel / Nylon guitar strings (`GTR`). A guitar note is played on the highest open string at or below it, in E A D G B E tuning; its vibrating length, mass and stiffness follow from the fret. Stiffness comes from string thickness, length and pull: `B = π³·E·d⁴ / (64·T·L²)`. Guitar strings use up to 100 modes, lose more at high pitches, and fade faster near the body's strong resonances (103 and 196 Hz), where the body takes their energy.
- **Pluck:** the string is pulled aside with a set force at Position by something 1–15 mm wide (Hardness: narrow is bright), then let go. Mode n starts at `2h·sin(nπβ) / (n²π²β(1−β))`, smoothed by that width. The steady pull is subtracted with an 8 ms fade, so the note starts from silence instead of a click.
- **Two-stage fade:** after contact, each of the first 20 modes splits in two. Most of it fades at the full rate; 12–32 % of it, slightly out of tune (Unison detune), fades at 0.28 of that rate.
- The output is the force on the bridge. Up to 16 strikes ring at once, or 64 when more than 12 channels arrive. **Several notes:** it plays one note for each value of the widest input, and an input with a single value counts for all of them, so a chord needs only one Gate (`processorOptions.w` holds how many values each input has). A pitch that is not above zero is a place that is not in use. While something is wired into a setting the setting itself is 0, so the worklet uses the node's own slider whenever that is not 0. A strike happens when a Gate rises; that Gate falling damps it over Release, unless Pedal is up (0.5 or more).

**Piano** (Instruments) is String + `burst` (lowpass at 260 Hz, 70 ms), then a Reverb of type Soundboard (0.5 s, 75 %), then a small Room (1.6 s, 12 %). The Soundboard and Room inputs set those two amounts. The Soundboard type builds its response from decaying resonances from 55 Hz to 7 kHz, the high ones fading sooner, slightly different in each ear.

**Acoustic Guitar** (Instruments) is String (Pluck, Steel or Nylon) + `burst` (bandpass at 3.2 kHz, 12 ms), then a Reverb of type Guitar body (0.5 s, 80 %), then a small Room (1.2 s, 10 %). The Guitar body type rings at the resonances measured on a Gibson Hummingbird (59, 103, 188, 202, 223, 231, 262, 315, 385, 481 and 749 Hz; D. Russell), with a crowd of short ones from 560 Hz to 9 kHz above them.

**Drum** (Instruments) has a Type (Kick, Snare, Hi-hat, Clap), Gate, Pitch and Decay (both multiply what the type uses) and Level. All four types are inside, each in its own frame, and a Menu Switch picks one:
- **Kick:** a sine that falls from 5 × 50 Hz to 50 Hz in 90 ms (`thump`) and fades in 0.45 s, plus a 12 ms click (`burst`).
- **Snare:** a falling tone at 180 Hz for the skin, plus noise above 1800 Hz for the wires.
- **Hi-hat:** 90 ms of noise above 8000 Hz.
- **Clap:** noise around 1300 Hz three times, at 0, 12 and 25 ms.
- Release is the same as Decay everywhere, so how long the Gate stays on makes no difference.

**Following things in a picture** takes three general groups (all in Analyze) instead of one tracking node:
- **Movement:** 1 where a picture differs by more than Threshold from a copy of itself that follows it over Time (a Feedback Zone), otherwise 0.
- **Color Match:** `max(0, 1 − d / Tolerance)`, where d is the distance to Target in RGB, scaled so black to white is 1.
- **Find Position:** the center and amount of the bright part of a mask. Sample (Average) of the color (x·m, y·m, m) gives `X = avg(x·m) / avg(m)`, the same for Y, and `Amount = avg(m)`. Found is `Amount > Smallest`; while nothing is found, a Feedback Zone holds the last position.

**Computer Vision** (group `vision`, in Analyze) finds hands, heads, the points of a body, a whole person, or how near things are (Depth). Inside, each choice is an AI Model, and five Menu Switches (Score, X, Y, Size, Factor) follow the Find menu. X and Y run from 0 to 1 with Y up. Found is `Score > Threshold`. Hands and Heads have Keep Order on, so each hand or head stays in its place, and Hands leaves out rows under Threshold, because its model always answers with hundreds of rows. The points of a body always come in the same order. Person and Depth answer with a picture in Factor. Depth is white where things are nearest and black where they are farthest, stretched over each picture. Only the model that is picked downloads and runs.

| Find | Model | What it gives |
|---|---|---|
| Hands | Palm Detection (MediaPipe, converted by PINTO0309) | up to 4 hands: middle and size of the palm |
| Heads | BlazeFace (MediaPipe, converted by garavv) | up to 4 heads: the nose, and the width of the head as Size. It leaves out what is under Threshold, so every head it gives counts as found. It is made for faces near the camera |
| Body | MoveNet Lightning (Google, converted by Xenova) | 17 points of one person, in this order: nose, eyes, ears, shoulders, elbows, wrists, hips, knees, ankles, left before right. The Camera picture is mirrored, so left and right trade places there |
| Person | Selfie Segmentation (MediaPipe, converted by onnx-community) | Factor, a picture of 256 × 256: 1 where there is a person, 0 everywhere else, soft at the edges. Everyone in the picture counts |

Another model is added by opening the group and giving it an item with the same name in each Menu Switch.

**Automatic layout (`arrange(nodes, links, size)`, source in Appendix F).** It lays out the inside of every template once (`tidy`, tracked by a `LAID` WeakSet), the top level of every example (`tidyTop`), and whatever the user tidies with **L** (`tidyNow`). It guarantees no overlapping nodes and no wire running right to left.

1. **Pieces:** nodes with no wires between them are laid out separately and stacked, 90 px apart.
2. **Columns:** the longest path from the left. Nodes with no inputs move right, next to what they feed. A zone's End is always right of its Start. Group Input is first, Group Output last.
3. **Order in each column:** a wire that spans columns gets a placeholder in every column it passes, shared by all wires from the same socket. Up to 24 sweeps sort each column by the average position of its neighbors' sockets and swap adjacent nodes whenever that removes crossings. The order with the fewest crossings wins.
4. **Heights:** 26 passes pull every node to where its wires run straight, using real socket positions, while keeping the order and minimum gaps (32 px between nodes, 24 px next to a dot, 12 px between dots). Each column is solved exactly by merging blocks that would overlap (least squares).
5. **Column spacing:** 70 px plus 6 px per wire source, up to 120 px. Nodes are centered in their column.
6. **Reroute dots only where needed:** each long wire is tested against every node box. It stays direct when it is clear; otherwise it goes through the farthest placeholder it can reach cleanly, and so on. A dot sits in the middle, right or left of its column, whichever keeps its wires clearest.

**Frames (`arrangeIn`):** what is in a frame is laid out on its own first. The frame then takes part in the layout around it as one block, with a row on its edge for every wire that enters or leaves. Frames can sit in frames. The box leaves 30 px at the sides and 60 px at the top, so frames never overlap other nodes.

**Tidy (L, or the main menu):** works on the selected nodes, or on everything at the current level if fewer than two are selected. It removes the existing reroute dots, lays out again, keeps the top-left corner in place, and keeps every node in the frame it was in (the smallest one around it). A frame that is only partly selected stays as it is. It is one undo step, and running it twice changes nothing.

## 10. Mute (M) and bypass

- Every node can be muted, with no exceptions and no refusal message. Speakers, Image Output and Scope have their own muted behavior (below); a Frame has nothing to mute.
  - Muted look: 60 % opacity, grey header, title struck through in red.
  - Muting a zone end mutes its start too, and the other way round.
- **Muted audio:** each output passes through the "matching" wired input (`passSock`):
  1. an input with the same digit suffix and a compatible kind;
  2. else one of the same kind;
  3. else any numeric input for a numeric output;
  4. a color output can take a numeric input.
  
  With no match, the output is 0. The instance is rebuilt when the set of wired inputs changes.
  - **Sound through picture wires (`soundThrough`):** a real sound also carries through color sockets as long as every node between it and the output is muted. So muting Sound to Spectrogram, Transform and Spectrogram to Sound together plays the original sound, undelayed. Muting only one of the two spectrogram nodes gives silence, since a picture can't be played and a sound can't be drawn without them.
- **Muted images:** the same pass-through rule in GLSL. A muted Sound to Spectrogram gives black.
- **Muting a group's `gout`** makes the group output zeros.
- A muted Speakers node disconnects its input; a muted Scope stops analysing; a muted Image Output draws black.

## 11. Editor UI

**Node element:**
- Header (title, collapse ▼, delete ×).
- Body rows, in this order:
  1. output rows (label right-aligned, socket right);
  2. a virtual output socket row, if any;
  3. custom UI;
  4. input rows;
  5. param rows (menu, color or field; a socket if wireable; × for removable items);
  6. "Reset loop" for Feedback Start;
  7. a virtual input row (plus a "+" add-item button on Index Switch and Number);
  8. resize handles (see Resize).
- Each node is its own stacking context (`isolation:isolate`), so sockets of a node underneath never show through or catch clicks.
- Title: `label`, or the def name. When collapsed or hidden, some nodes show their main menu value as the title (Math → its op, Oscillator → its wave, Filter → its type, the Shape group → its shape, and the Drum group → its type).

**Collapse (H, or the ▼ button):**
- Like Blender: the node becomes only its colored header, with nothing below it.
- **Every real socket stays visible**, wired or not, as an 11 px dot on the header's sides: inputs on the left edge, outputs on the right. Each side is spaced 13 px apart and centered vertically.
- The header is 30 px tall and grows only when a side needs more room: `max(30, 13·n + 4)` for n sockets on the busier side.
- Labels, fields, the node's own interface and the dashed "add socket" sockets are hidden. Reroutes and frames do not collapse.

**Hide unused (Shift+H, or Ctrl+H; macOS keeps Cmd+H for itself):** shows only wired rows, with their names, in two columns: inputs left, outputs right, level with each other.

**Resize:**
- Drag a node's left or right edge to change its width (140 to 1200 px); its opposite edge stays put. The edge strips are 8 px wide and lie under the sockets, so sockets keep priority; with a mouse, a socket's extra click area is 9 px sideways but only 4 px up and down, which leaves the edge free between them.
- A small corner grip (bottom right, visible on hover or when selected) changes the width too. On nodes with a graph, text box or piano keys it also changes that part's height (`tallBox`, 24 to 800 px). Pictures stay square: on those nodes the corner follows whichever direction was dragged further.
- Double-clicking an edge or the corner restores the default size.
- Canvases get as many pixels as they cover (`fitCanvas`): graphs while dragging, pictures on release. An Image Output renders at `clamp(its canvas width, 512, 2048)`, and feedback pictures at the largest size needed.
- One undo step per drag. The size is saved and copied with the node. A collapsed node sizes to its title and has no handles; Reroutes can't be resized.

**Rename:**
- A renamed node or group shows its original name after the new one, in grey and in parentheses: "Swim (Wave)". A group that is not one of the Add menu's own groups (made by the user, or saved in Custom) shows "(Group)": "My thing (Group)"; if it has no name it is just "Group". If there isn't room, the new name is shortened, not the original. Frames show only their own name.
- Double-click the title or press F2 for an inline input (max 40 chars). An empty name restores the original: the node's name, or for a group from the add menu the name it came with (`base`). Groups from older patches without `base` are recognized by their socket names on loading.
- Double-clicking a socket label renames group sockets, zone items, picked outputs of Data and AI Model and Menu Switch items (max 30 chars; Menu Switch names must be unique).

**Frames:** a translucent box with a header, resizable from the corner (minimum 160×40). Moving a frame moves every node fully inside it. Frames sit behind other nodes.

**Selection:**
- Click selects; Shift-click adds or removes.
- Dragging empty space with Shift or Cmd draws a box selection.
- **Ctrl drag cuts wires**, as in Blender. It starts on empty space or on a wire, with the left button (or the right button with Ctrl held). A thin dashed white line follows the pointer; every wire it crosses turns red and dashed, and all of them are removed on release as one undo step. Escape cancels. Only wires visible at the current group level can be cut. On a Mac, Ctrl click is also a right click, so the browser's `contextmenu` event is ignored during the drag, and a Ctrl click without a drag opens the add menu on release. Crossing test: each wire is sampled every 6 px and its segments are tested against each new segment of the pointer's path.
- **Option drag adds reroutes** (Alt on Windows), starting on empty space or on a wire. It is the only shortcut for it. Blender uses Shift right-drag, but some browsers, Brave among them, always open their own menu on that and a page can't stop it. It uses the same line as cutting, but crossed wires turn white. On release each crossed wire gets a Reroute where the line crossed it; wires leaving the same output share one, and so do wires that end in the same input, both at the average of their crossings. In the second case the wires meet in the dot, in the order they had, and a single wire goes on to the input. Sounds that go into Math's A together keep a dot each, since a stereo sound would lose its sides. The new dots are selected, and it is one undo step. Without a drag nothing happens.
- Plain dragging on empty space pans; a click on empty space clears the selection.
- Click a wire to select it. Delete or X removes it.

**Moving:**
- Nodes move after a 3 px threshold. The moved node is brought to the front.
- A single unconnected node dragged over a wire highlights the wire; dropping inserts it, using the best matching input and output, preferring the same kind (`insertPlan`).
- **A zone on a wire (`zoneOn`):** a Repeat or Feedback zone with nothing wired to it takes the wire as a new value, never into a setting like Iterations. Either end can be dropped, or both while both are selected. The value goes through the whole zone: source to Start, Start to End, End to where the wire went, so the result stays the same until something is put inside. Feedback End gets it straight from the source instead, because through Feedback Start it would stand still at its first frame; Start then gives the frame before. Motion and menu wires are left alone. Curve and Particles zones can't be dropped on wires, since they have only settings to take one.
- **Making room (`makeRoom`):** like Blender, the inserted node (or the whole zone) then moves right until it is 50 px clear of the node before it, and the node after it, with everything downstream of that at this level, moves right until it is 50 px clear of the inserted node. Nothing moves if there is already room, or if the wire ran backwards. A frame moves along when all its nodes do, and otherwise gets wider. The nodes glide there in 180 ms (`slide`). It is part of the same undo step as the drop.

**Wiring:**
- **Math puts any number of wires together in A** (7.3c): drop them all on it. B disappears then.
- **Group sockets:** an output with `when:[input id,[values]]` shows only while that menu input has one of the values, or while it is wired. An input with `as:<input id>` has no field and uses that other input while nothing is wired into it (pictures only).
- Drag from any socket. A temporary wire follows the pointer. Clicking a socket that can be either switches it between several values and one (7.3c).
- Dropping on a compatible socket links it.
- Dropping on a node body picks that node's first free compatible socket, or its first compatible one. On the ends of a Repeat or Feedback zone it picks a free value, or makes a new one, and never a setting.
- Dropping on an input that already has a wire adds to it or replaces it (7.3c).
- Dragging from a wired input detaches the wire plugged in last and lets you re-drop it.
- Dropping a new wire on empty canvas opens the **add menu filtered to nodes that fit**; the chosen node is placed there and auto-wired. When the drag came from an input, the node is placed to the left of the pointer.

**Show output (Ctrl/Cmd Shift click, `showOut`):** clicking a node adds a viewer for its first output that has none yet, wires it, and selects it. Clicking again adds one for the next output; when all have one, it selects the first. Clicking an output socket shows that output. The viewer goes to the right of the node, moved down until nothing overlaps. Its kind:
1. **Image Output** if the output is a color, or a number whose shader uses `uv` (it differs from pixel to pixel; `isPicture`).
2. **Speakers** if it is a sound (`isSound`): the wires are followed back to a sound source. An Oscillator below 20 Hz (unless a sound is wired into FM), a lowpass below 20 Hz, Envelope, and group outputs marked `num` (Hold, Smooth) are numbers.
3. **Number** otherwise, with every value of a diamond.

**Zoom and pan:**
- Wheel zooms around the pointer (0.1–2.5; pinch/ctrl-wheel is faster). Horizontal or Shift-wheel pans.
- Middle-drag pans.
- Two-finger touch pinch-zooms and pans, with the same limits.
- Home fits the view to the visible nodes (zoom 0.1–1).

**Add menu (Shift+A, right-click, or the + button):**
- A left column of categories (colored dots), hover to switch.
- A right list of entries, and a description line at the bottom showing the highlighted entry's description.
- A search box with focus. Typing searches all entries by tokens over label + keywords + category; labels that start with the first token sort first. Results show a category dot and name.
- Arrows move; Left/Right switch category when the search is empty; Enter adds; Escape closes.
- New nodes appear at the menu's world position.

**Main menu (☰, top-right):**
- New patch, Open…, Save, Save as…, Projects folder…, Save group to Custom, Tidy, Reset, Variations.
- An **Examples** submenu where each example shows a name and a one-line description. It opens on the left, so its arrow (‹) is on the left of the word. The list starts level with the top of the menu and scrolls, always ending 12 px above the bottom of the window.
- Loading an example replaces the patch, fits the view, resumes audio, and clicks the Start buttons of camera and mic nodes.

**Image Output node:** a square preview canvas and a **Show as background** toggle. Several pictures in one wire are shown in a grid (7.3c). The background is drawn full-screen behind the editor; only one output can be the background at a time.

**Timeline:** its own interface, from top to bottom: one button per line in the line's color (the picked one filled), × to remove the picked line, + to add one; the graph (120 px high, can be made taller at the node's corner); buttons `+` and `−` for points and a menu for the picked line's shape (Linear, Ease, Constant); then four fields: Min and Max of the line, Time and Value of the picked point. The names of the outputs have the colors of the lines, and a double click on a name renames it.
- The graph shows all lines, the picked one bright and with its points, a ruler with times on top (0 to 1 while Position or Length is wired) and an orange playhead. Dragging in the ruler moves the playhead.
- A press on the picked line adds a point there and drags it. A press on another line picks it. Ctrl/Cmd-click adds a point anywhere. Points stay between their neighbors, and Shift drags ten times finer. With the graph focused, the arrow keys move the picked point by 0.01 (Shift 0.001) and Delete or X removes it; one always stays.
- **Double click on the graph (`zoomTo`, `glideTo`):** the view glides in 0.34 s until the graph and its controls fill the screen, up to 8× zoom. The next double click, or Escape, glides back to exactly where the view was. The path grows around one still point, so nothing slides past. Turning the wheel or pressing the mouse stops the glide. The graph is drawn again at the new size, so it stays sharp. A point that the first of the two clicks added is taken back. With reduced motion set in the system, the view jumps.
- Edits are heard and seen at once, without rebuilding anything (`LINEP` tells the running copies). Only a new or removed line rebuilds the node.

**Piano Roll (`ROLLUI`):** one line per row, 20 px high without gaps, with its name on the left, so the rows make one grid. The shade changes every beat. Above the grid is a bar with the beat numbers; dragging in it moves the playhead, an orange line through all rows. Under the grid are a strip and Clear, which removes all notes. Notes are light blue, and white while they play.
- **Add:** a press on an empty square adds a note of one step, and dragging on makes it longer. It never starts inside another note or runs into the next one.
- **Move and resize:** dragging the right end of a note changes its length, dragging anywhere else moves it, also to other rows. Notes snap to whole steps, with Shift to quarters. Where a note lands on others in its row they are cut short, or go if they start under it. While dragging, everything it only passed over comes back (`lay`, from the state at the start of the drag).
- **Delete:** a right click (or Ctrl-click), also dragged across several notes, or a double click on a note that was already there.
- **Rows:** dragging the strip adds rows below or takes them away, from 1 to 24. A row with notes stays. The arrow keys do the same with the strip focused.
- **Names:** a row is called after what it plays (`rowPlays`, looked up four times a second while drawing): the note when Row reaches a Quantize ("C4"), or else the node that makes a sound and has the row's gate to itself, by its title or a Drum's type ("Snare"). The search follows Reroutes, groups and Number, and for Gate also Math. With nothing found it shows its place, counted from 0 at the top like the values in a Number. A double click on the name gives the row one of its own, which is saved and always wins; an empty name takes it away.
- **Keys:** with a row focused, Left and Right move along the steps, Shift with them changes the note's length, Up and Down change the row, Space or Enter adds or deletes a note, Delete deletes it.
- A double click on the bar zooms into the node, and the next one goes back.
- Edits are heard at once without rebuilding (`LINEP`). Only a new or removed row rebuilds the node.

**Color Ramp:** its own interface, from top to bottom: buttons `+`, `−`, Flip, Even, Presets; a 26 px bar showing the gradient; under it one marker per stop (a small house shape holding the stop's color, with a thin line up across the bar; the picked one is white); then the picked stop's Position field and color. Interpolation and Factor are normal rows below that.
- Dragging a marker moves its stop (×0.1 with Shift) and it may pass its neighbors. Pressing the bar picks the nearest stop and drags it from there. Ctrl/Cmd-click or double-click on the bar adds a stop there with the color the gradient has at that spot. Double-clicking a marker opens its color picker.
- `+` adds a stop halfway to the next one (the last: to the one before). `−` removes the picked one; one always stays. Flip mirrors the gradient, Even spaces the stops evenly. On a focused marker the arrow keys move it by 0.01 (Shift 0.001), Delete removes it and Enter opens the color picker.
- **Presets** opens a list under the button with the name and a small bar of each ready-made gradient. Picking one replaces all stops (one undo step) and keeps the Interpolation; they are normal stops afterwards. A press outside, scrolling, Escape or the button again closes it; the arrow keys move through it. Blackbody is the color of a glowing thing from 1000 to 12000 K (Planck's law through the CIE 1931 color matching functions, brightest channel at 1). Wavelength is light from 380 to 780 nm. Stops as `place#color`:
```js
{'Black to white':'0#000000 1#ffffff',
 'Blackbody':'0#ff3000 0.083#ff8800 0.107#ff972d 0.168#ffb463 0.318#ffdebc 0.502#fff9ff 1#c0d1ff',
 'Fire':'0#000000 0.3#8a0a00 0.55#f04a00 0.8#ffc02a 1#fffbe0',
 'Cold to hot':'0#1f3fc4 0.25#7fa8f5 0.5#f2f0ee 0.75#f29274 1#b80f26',
 'Wavelength':'0#000109 0.05#07002d 0.14#5600dc 0.17#5000e2 0.21#0000d4 0.25#004f9c 0.35#00bc00 0.42#00c900 0.47#a3b000 0.53#f26d00 0.58#fc0000 0.8#0f0300 1#000000',
 'Rainbow':'0#ff0000 0.167#ffff00 0.333#00ff00 0.5#00ffff 0.667#0000ff 0.833#ff00ff 1#ff0000',
 'Viridis':'0#440154 0.125#472d7b 0.25#3b528b 0.375#2c728e 0.5#21918c 0.625#28ae80 0.75#5ec962 0.875#addc30 1#fde725',
 'Magma':'0#000004 0.125#1d1147 0.25#51127c 0.375#832681 0.5#b73779 0.625#e75263 0.75#fc8961 0.875#fec488 1#fcfdbf'}
```
- Every drag, color change and button press is one undo step. Which stop is picked is not saved. Colors and positions are uniforms, so dragging never rebuilds a shader; adding or removing a stop does.
- Between two stops: `t = clamp((Factor − p₁) / max(p₂ − p₁, 1e-4), 0, 1)`, mixed in plain RGB. Ease uses `t²(3 − 2t)`; Constant keeps the left color until the next stop.

**Text node:** a two-line text box in the node. The words are drawn once on a large canvas (up to 4096 px, power-of-two size, with mipmaps) and placed by the shader: `q = (uv − center) / size · (em/w, em/h) + 0.5`. Size is the letter size as a fraction of the picture; lines are 1.2 apart.

**Shortcuts panel (?):** a grouped list (Nodes, Layout, Play, Project), showing ⌘ on Macs. It closes with ?, Escape or a click elsewhere.

**Toasts:** short messages at the bottom center, 2.2 s.

## 11b. Variations (V, or main menu → Variations)

A screen over the editor with nine live versions of the patch in a 3 × 3 grid: the patch as it is in the middle, eight with some settings moved around it. Above them are a Strength slider and the buttons New, Cancel and Keep.

- **Click a version:** it moves to the middle and eight new ones are made around it. A click on the middle one, or New, makes eight others around the same one.
- **Keep** (Enter) puts the middle one into the patch as a single undo step. **Cancel** (Escape) puts everything back, including what loops, particles and delays had drawn.
- **What changes (`varySlots`):** the numbers and colors that reach the picture as uniforms, found by following its shaders, and the numbers of the nodes that lead to Speakers. Colors of a Color Ramp count too. Menus, wires, text, files and the volume of Speakers stay. With nodes selected, only those and what is inside them. Each version changes about a third of them, at least 2 and at most 10 for the picture and the same for the sound.
- **How far (`nudge`):** every version has fixed random numbers, so dragging Strength moves all eight along the same direction. A setting moves along its slider, less when it is close to 0, and stays inside its range. A color shifts its hue, and a little of its saturation and lightness. 0% changes nothing.
- **Picture:** the one behind the nodes, otherwise a selected Image Output, otherwise the first one in view. All nine use the same shaders. For each, its values are put into the nodes, and `ZST`, `PAST`, `PARTS`, `PH` and `CT` (loops, delays, dots, phases, copies) are swapped for its own. New versions start with a copy of what the middle one has drawn (`memsFrom`).
- **Sound:** the version under the pointer or the keyboard focus is heard, otherwise the middle one. A patch without a changeable picture shows the wave of what is heard.
- **Speed:** versions are drawn at up to 512 × 512. When frames take longer than 30 ms they go down to 384 and 256, and then only four or two of the eight are drawn per frame. The middle one and the one that is heard are drawn every time.

**Trying nodes on a wire (V with a wire selected):** the same screen without Strength and Keep. The middle is the patch as it is, and each of the eight others has another node on the selected wire, with its name in the corner.

- **Which nodes (`TRY`):** a list for each kind of wire, with starting settings that make a visible or audible difference: pictures, numbers that reach a picture (number and picture nodes), numbers that only reach a sound, sounds, and Motion wires between particle nodes. The order is random, and the same node is not on the screen twice while others are left.
- **Click one:** the screen closes, the node goes onto the wire with room made for it, and it is selected. That is one undo step. A click on the middle, or New, brings eight others. Escape or Cancel leaves the patch as it was.
- **Picture:** a tile is built once per frame until all are there (`tryBuild`): its node is put on the wire, the shaders are made and kept with the tile (`v.B`), and the node is taken off again (`tryOff`). A tile that is one color, or looks the same as the middle after 8 frames, is replaced by another node, at most 24 times. The Image Output is the one the wire reaches, first the one behind the nodes.
- **Sound:** the node of the tile under the pointer or the focus is on the wire for as long as it is heard.
- A wire that reaches no Image Output and no Speakers shows a short message instead.

```css
#vary{position:fixed;inset:0;z-index:40;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:max(10px,env(safe-area-inset-top)) 10px max(10px,env(safe-area-inset-bottom));background:var(--bg)}#vary[hidden]{display:none}.vg{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;width:min(100%,calc(100dvh - 66px))}.vb{display:flex;gap:6px;width:min(100%,460px);height:32px}.vb .fld{height:32px;touch-action:none}.vb .fld:focus-visible{outline:2px solid var(--acc)}.vb button{min-height:32px;padding:0 12px}.vt{display:block;min-height:0;padding:0;border:0;border-radius:6px;overflow:hidden;background:#000;aspect-ratio:1;cursor:pointer}.vt canvas{display:block;width:100%;height:100%}.vt.mid{box-shadow:0 0 0 2px var(--mute)}.vt{position:relative}.vt span{position:absolute;left:6px;bottom:6px;max-width:calc(100% - 12px);padding:2px 7px;border-radius:5px;background:#000b;color:#fff;font-size:13px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;pointer-events:none}.vt span:empty{display:none}.vt.wait canvas,.vt.wait span{opacity:0}.vt.off{visibility:hidden}#vary.try .fld,#vary.try [data-v=keep]{display:none}#vary.try .vb{justify-content:center}.vt.on{box-shadow:0 0 0 2px var(--ink)}
```
```html
<div id="vary" hidden role="dialog" aria-label="Variations"><div class="vb"><div class="fld" tabindex="0" role="slider" aria-label="Strength" aria-valuemin="0" aria-valuemax="100"><b></b><span>Strength</span><em></em></div><button type="button" data-v="new">New</button><button type="button" data-v="cancel">Cancel</button><button type="button" data-v="keep">Keep</button></div><div class="vg"></div></div>
```
```js
/* ---------- trying nodes on a wire ----------
   Variations with a wire selected: the same nine tiles, and each one has another node on that wire. For a picture, every tile is built once: its node is put on the wire, the shaders are made and kept (B), and the node is taken off again before anything is shown. For a sound, the node is on the wire for as long as its tile is heard. TRY: [name, menu entry, settings, inputs that get the wire as well, colors of a ramp] */
const TRYC=(op,b)=>['Math: '+capw(op),'Math',{type:'color',op,b,fac:facDef(op)}],TRYN=(op,b)=>['Math: '+capw(op)+(b==null?'':' '+b),'Math',{op,b:b??.5}],
  TRY={col:[['Blur','Blur',{size:.05,sizey:.05}],['Blur: across','Blur',{size:.12,sizey:0}],['Sharpen','Sharpen',{amount:3,size:.01}],['Sort: Right','Sort',{dir:'right'}],['Sort: Up','Sort',{dir:'up'}],['Pixel Sort','Pixel Sort',{}],['Pixel Sort: Up','Pixel Sort',{i1:'up'}],['Emboss','Emboss',{}],['Tile','Tile',{}],['Tile: across','Tile',{i2:6,i3:1}],['Mirror','Mirror',{}],['Mirror: both ways','Mirror',{i2:1,i3:1}],['Kaleidoscope','Kaleidoscope',{}],['Kaleidoscope: 12','Kaleidoscope',{i2:12,i3:15}],['Transform: closer','Transform',{i5:3,i7:3}],['Transform: turned','Transform',{i4:45}],['Transform: stretched','Transform',{i5:6}],
      ['Warp: Uphill','Warp',{i5:'Uphill',i3:.4},['i2']],['Warp: Around','Warp',{i5:'Around',i3:.4},['i2']],['Warp: By color','Warp',{i3:.3},['i2']],['Hue','Hue / Saturation / Value',{i1:.75}],['Hue: opposite','Hue / Saturation / Value',{i1:0}],['No color','Hue / Saturation / Value',{i2:0}],['More color','Hue / Saturation / Value',{i2:2}],['Color Ramp: Magma','Color Ramp',{},0,'Magma'],['Color Ramp: Rainbow','Color Ramp',{},0,'Rainbow'],['Color Ramp: Viridis','Color Ramp',{},0,'Viridis'],['Color Ramp: Cold to hot','Color Ramp',{},0,'Cold to hot'],['Color Match','Color Match',{i3:.6}],
      TRYC('difference','#ffffff'),TRYC('difference','#3060ff'),TRYC('multiply','#ff8040'),TRYC('color dodge','#808080'),TRYC('color burn','#808080'),TRYC('overlay','#ff2080')],
    flt:[TRYN('multiply',2),TRYN('multiply',4),TRYN('multiply',.5),TRYN('multiply',-1),TRYN('add',.5),TRYN('subtract',.5),TRYN('power',2),TRYN('power',.5),TRYN('modulo',.5),TRYN('greater than',.5),TRYN('minimum',.5),TRYN('maximum',.5),TRYN('sine'),TRYN('fraction'),TRYN('absolute'),['Map Range: turned around','Map Range',{i4:1,i5:0}]],
    num:[TRYN('multiply',.5),TRYN('multiply',.75),TRYN('multiply',1.25),TRYN('multiply',1.5),TRYN('multiply',2),TRYN('multiply',3),TRYN('multiply',4),['Smooth','Smooth',{}],['Smooth: slow','Smooth',{i2:1}],['Delay','Delay',{time:.25}]],
    sig:[['Filter: Lowpass','Filter',{type:'lowpass',cutoff:700,q:2}],['Filter: Highpass','Filter',{type:'highpass',cutoff:1200}],['Filter: Bandpass','Filter',{type:'bandpass',cutoff:900,q:4}],['Filter: Notch','Filter',{type:'notch',cutoff:900,q:1}],['Echo','Echo',{i3:.6,i4:.5}],['Echo: short','Echo',{i2:.03,i3:.8,i4:.5}],['Echo: long','Echo',{i2:.6,i3:.6,i4:.5}],['Reverb','Reverb',{mix:.5}],['Reverb: huge','Reverb',{size:7,mix:.7}],['Chorus','Chorus',{}],['Chorus: deep','Chorus',{i2:3,i3:.008,i4:.6}],['Distortion: Soft clip','Distortion',{i3:8,i5:.5}],['Distortion: Wavefold','Distortion',{i2:'Wavefold',i3:6,i5:.4}],['Distortion: Tube','Distortion',{i2:'Tube',i3:10,i5:.5}],['Compressor','Compressor',{}]],
    vec:[['Follow','Follow',{}],['Follow: swirl','Follow',{swirl:1.5}],['Follow: away','Follow',{speed:-.6}],['Crowd','Crowd',{}],['Crowd: together','Crowd',{avoid:-1,copy:1}],['Wander','Wander',{}],['Wander: wild','Wander',{str:2.5,scale:12}],['Push: down','Push',{y:-1}],['Push: up','Push',{y:.8}],['Push: sideways','Push',{x:1,y:0}],['Collide','Collide',{with:'dots'}]]};
const builtNow=()=>({progs,CACHE,PASSES,FLAT,zprogs}),useBuilt=B=>{({progs,CACHE,PASSES,FLAT,zprogs}=B)};
/* puts one of them on the wire. Gives its id, or null when it doesn't fit there */
function tryPut(c,l){const[,en,p,also,ramp]=c,e=ENTRIES.find(e=>e.l===en),A=node(l.from.n),B=node(l.to.n),x=A.x+els.get(A.id).offsetWidth+ROOM,y=(A.y+B.y)/2;let n;
  if(e.tpl){const g=tplOf(e.tpl),t=g.nodes.find(n=>n.g==null&&n.type==='group');t.p={...t.p,...p};n=node(pasteGraph(g,x,y)[0])}else n=addNode(e.t,{...e.p,...p},x,y);
  if(ramp){n.stops=rampSet(ramp);rebuildNode(n);rerender(n)}
  const q=insertPlan(n.id,l);if(!q)return null;rmLink(l);const ok=addTyped(l.from,{n:n.id,s:q.i});for(const s of also||[])addTyped(l.from,{n:n.id,s});return ok&&addTyped({n:n.id,s:q.o},l.to)?n.id:null}
/* takes it off again: the nodes and wires are the very same as before */
function tryOff(){const K=VARY.keep,had=new Set(K.nodes);for(const l of[...G.links])if(!K.links.includes(l))rmLink(l);for(const n of[...G.nodes])if(!had.has(n)){const I=inst.get(n.id);if(I)killInst(I);inst.delete(n.id);els.get(n.id)?.remove();els.delete(n.id);SEL.delete(n.id)}
  const back=K.links.filter(l=>!G.links.includes(l));G.nodes=[...K.nodes];G.links=[...K.links];back.forEach(l=>wire(l,true));G.nid=K.nid;G.lid=K.lid;
  /* a Math after the wire can have turned to colors */for(const n of G.nodes)if(JSON.stringify(n.p)!==K.p.get(n)){n.p=JSON.parse(K.p.get(n));rebuildNode(n)}refresh()}
function tryBuild(v){const V=VARY,was=builtNow(),live=memsNow(),dirty=imgDirty;let ok=false;try{if(tryPut(v.c,V.wire)!=null){refresh();useBuilt({progs:new Map(),CACHE:new Map(),PASSES:new Map(),FLAT:new Set(),zprogs:[]});useMems(v.M);buildPics([node(V.out)],false);ok=progs.has(V.out);
    if(ok)v.B={...builtNow(),nodes:G.nodes,links:G.links,I:new Map(G.nodes.filter(n=>!V.keep.nodes.includes(n)).map(n=>[n.id,inst.get(n.id)]))}}}finally{useBuilt(was);useMems(live);tryOff();imgDirty=dirty}return ok}
function tryNext(){const V=VARY;if(!V.pile.length){V.pile=[...V.all];for(let i=V.pile.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[V.pile[i],V.pile[j]]=[V.pile[j],V.pile[i]]}}
  /* not twice the same node on the screen, unless there is nothing else */const on=new Set(V.L.map(v=>v.c?.[1])),names=new Set(V.L.map(v=>v.c?.[0])),i=[V.pile.findIndex(c=>!on.has(c[1])),V.pile.findIndex(c=>!names.has(c[0]))].find(i=>i>=0);return i==null?null:V.pile.splice(i,1)[0]}
function trySet(j,c){const V=VARY,cell=V.cells[j],old=V.L[j];if(old)dropMems(old.M);V.L[j]=c?{c,M:newMems(),vals:[],at:0,n:0}:{off:1,M:newMems(),vals:[]};cell.classList.toggle('off',!c);cell.classList.toggle('wait',!V.snd);cell.lastChild.textContent=c?c[0]:'';cell.setAttribute('aria-label',c?c[0]:'');const x=cell.firstChild;x.getContext('2d').clearRect(0,0,x.width,x.height)}
function tryFill(){const V=VARY;varyHear(0);for(let j=1;j<9;j++){if(V.L[j])dropMems(V.L[j].M);V.L[j]=undefined}V.L=V.L.map(v=>v||{M:newMems(),vals:[],off:1});V.tries=0;V.lv=Math.max(0,V.lv-1);V.slow=0;for(let j=1;j<9;j++)trySet(j,tryNext())}
/* after a few frames: a picture that shows nothing, or no difference, makes way for another node */
function tryJudge(j){const V=VARY,v=V.L[j],look=c=>{const g=V.tiny.getContext('2d',{willReadFrequently:true});g.drawImage(c,0,0,32,32);return g.getImageData(0,0,32,32).data},a=look(V.cells[0].firstChild).slice(),b=look(V.cells[j].firstChild);let d=0,flat=0,was=0;for(let i=0;i<a.length;i++){d+=Math.abs(a[i]-b[i]);flat=Math.max(flat,Math.abs(b[i]-b[i%4]));was=Math.max(was,Math.abs(a[i]-a[i%4]))}
  if((d/3072<.8||flat<6&&was>=6)&&V.tries<24){V.tries++;const c=tryNext();if(c)return trySet(j,c)}V.cells[j].classList.remove('wait')}
function tryOpen(l){const S=srcOf(l.to.n,l.to.s)||l,k=sdesc(l.from.n,l.from.s,'o').k,snd0=isSound(S.from.n,S.from.s),pics=G.nodes.filter(n=>n.type==='imgout'&&progs.has(n.id)&&(n.id===l.to.n||reaches(l.to.n,null,'imgout'))),o=pics.find(n=>n.id===l.to.n)||pics.find(n=>n.id===G.bg)||pics.find(vis)||pics[0],snd=snd0||!o&&(l.to.n!=null&&(node(l.to.n).type==='output'||reaches(l.to.n,null,'output'))),
    all=k==='vec'?TRY.vec:snd0?TRY.sig:k==='col'?TRY.col:snd?TRY.num:picNum(S)?[...TRY.flt,...TRY.col]:TRY.flt;
  if(k==='menu'||k==='trig'||!snd&&!o)return toast('Nothing to see or hear after this wire yet');
  const was={vals:[],M:memsNow(),at:0};varyShell({T:[],was,out:snd?null:o.id,snd,wire:l,all,pile:[],tiny:Object.assign(document.createElement('canvas'),{width:32,height:32}),keep:{nodes:G.nodes,links:G.links,nid:G.nid,lid:G.lid}});VARY.keep.nodes=[...G.nodes];VARY.keep.links=[...G.links];VARY.keep.p=new Map(G.nodes.map(n=>[n,JSON.stringify(n.p)]));tryFill()}
function tryPick(j){const V=VARY,v=V.L[j],l=V.wire;if(!j)return tryFill();if(!v?.c)return;varyClose(false);pushUndo();const id=tryPut(v.c,l);if(id==null)return undo();refresh();makeRoom([id],l.from.n,l.to.n);bridgeKinds(id);selL=null;SEL.clear();SEL.add(id);paintSel();drawWires();commit()}
/* a sound: the node of the tile that is heard sits on the wire */
function tryHear(j){const V=VARY;if(!V.snd||V.on===j)return;if(V.on)tryOff();V.on=0;if(j&&V.L[j].c){if(tryPut(V.L[j].c,V.wire)==null)tryOff();else{refresh();V.on=j}}}
/* ---------- Variations ----------
   Nine versions of the patch at once: the patch as it is in the middle, and eight with some of their numbers and colors moved. All nine share the same nodes and shaders. For each one its values are put in, its picture is drawn, and its own memories (loops, particles, delays, copies) are used. L: the versions, the middle one first. T: the settings that may change. hear: the version whose values the sound uses */
let VARY=null;
const memsNow=()=>({ZST,PAST,PARTS,PH,CT}),useMems=M=>{({ZST,PAST,PARTS,PH,CT}=M)},newMems=()=>({ZST:new Map(),PAST:new Map(),PARTS:new Map(),PH:new Map(),CT:new Map()});
function dropMems(M){const was=memsNow();useMems(M);if(gl&&!GLOST){ZST.forEach(freeZ);PAST.forEach(dropPast);PARTS.forEach(freePart);for(const k of[...CT.keys()])freeC(k)}useMems(was)}
/* a new version goes on from what the one in the middle has drawn, so a loop that grew from the mouse isn't empty */
function memsFrom(A,size){for(const[k,a]of A.ZST){const z=zstate(k,FLAT.has(k)?1:Math.min(size,a.size));for(let i=0;i<2;i++)copyTo(z.fb[i],z.size,a.tex[i]);z.cur=a.cur;z.frames=a.frames;z.rs=a.rs;z.ran=a.ran}
  for(const[k,a]of A.PAST){const R=pastSheet(Math.min(size,a.s),a.sec);pastInto(R,a);PAST.set(k,Object.assign(R,{at:a.at,on:a.on,T:a.T,ask:size}))}
  for(const[k,a]of A.PH)PH.set(k,{...a});
  for(const[id,a]of A.PARTS){const D=PARTS.get(id)||{};PARTS.set(id,D);if(!a.st||a.fresh)continue;const F=zfmt(),twin=(L,s=a.S)=>L.map(t=>{const u=target(s,F.type);copyTo(u.fb,s,t.tex);return u});D.S=a.S;D.shape=a.shape;D.rs=a.rs;D.cur=a.cur;D.mc=a.mc;D.wide=a.wide;D.fresh=false;D.st=twin(a.st);D.sd=twin(a.sd);D.look=target(a.S,cfmt().type);copyTo(D.look.fb,a.S,a.look.tex);D.field=target(128,cfmt().type,true);copyTo(D.field.fb,128,a.field.tex);
    D.mem=new Map([...a.mem||[]].map(([k,L])=>[k,twin(L)]));D.buf=dotSpots(a.S)}
  gl.bindFramebuffer(gl.FRAMEBUFFER,null)}
/* the settings that reach this picture as plain numbers or colors, or that the sound comes from. Menus, wires, text, files and how loud the speakers are stay */
function varySlots(out){const T=[],by=new Map(),mine=n=>{if(!SEL.size)return true;for(let m=n;m;m=node(m.g))if(SEL.has(m.id))return true;return false},
    add=(n,p,k)=>{if(!n||!p||p.sel||n.type==='output'||!mine(n))return;const id=n.id+'.'+p.id,t=by.get(id);if(t){t[k]=1;return}const v=n.p[p.id];if(p.col?!/^#/.test(v):!isFinite(v))return;const o={n,p,get:()=>n.p[p.id],set:v=>{n.p[p.id]=v},[k]:1};by.set(id,o);T.push(o)},
    ramp=(id,i)=>{const n=node(id),s=n?.stops?.[i],k=id+'.stop'+i;if(!s||by.has(k)||!mine(n))return;const o={n,ramp:1,p:{id:'stop'+i,label:'Color '+(i+1),col:true},get:()=>n.stops[i].c,set:v=>{n.stops[i].c=v},pic:1};by.set(k,o);T.push(o)};
  const seen=new Set(),q=[...out?.grid||[out]];while(q.length){const P=q.pop();if(!P||seen.has(P))continue;seen.add(P);for(const x of P.uni||[])if(x.p&&!x.samp&&!x.alive)add(x.n,x.p,'pic');
    for(const x of P.smp||[]){if(x.kind==='cache')q.push(CACHE.get(x.key));else if(x.kind==='stop')(node(x.nid)?.stops||[]).forEach((_,i)=>ramp(x.nid,i));else if(x.kind==='phase'&&!x.src.samp)add(x.src.n,x.src.p,'pic');else if(x.kind==='dots'){const C=PARTS.get(node(x.nid)?.pair);if(C)q.push(...C.P,...C.M.values(),C.pic)}}
    for(const z of P.zones||[])for(const Z of zprogs)if(Z.zid===z)q.push(Z.P);q.push(...P.tm||[],...P.first||[],...P.next||[],...(P.more||[]).flat())}
  for(const n of G.nodes)if(DEFS[n.type].build&&!n.mute&&reaches(n.id,null,'output'))for(const p of paramsOf(n))if(!p.sel&&!p.col&&!p.int&&!isDriven(n.id,p.id)&&shown(n,p))add(n,p,'snd');
  return T}
/* moves a value by g (about -2 to 2) times s. A small number moves a little and a large one more, so each stays in the range it was used in */
function nudge(p,v,g,s){if(!s)return v;if(p.col){const[r,b,c]=hex(v),mx=Math.max(r,b,c),mn=Math.min(r,b,c),d=mx-mn,l=(mx+mn)/2,sat=d?d/(1-Math.abs(2*l-1)||1):0;let h=d?(mx===r?((b-c)/d+6)%6:mx===b?(c-r)/d+2:(r-b)/d+4)/6:Math.abs(g*7.3)%1;h=(h+g*s*.35+1)%1;const S=clamp(sat+(sat<.05?.5:.2)*Math.abs(g)*s*(sat>.7?-1:1),0,1),L=clamp(l+(l>.5?-1:1)*Math.abs(g)*s*.12,0,1),
      a=S*Math.min(L,1-L),f=k=>{const j=(k+h*12)%12;return Math.round(255*(L-a*Math.max(-1,Math.min(j-3,9-j,1)))).toString(16).padStart(2,'0')};return'#'+f(0)+f(8)+f(4)}
  v=+v;const inside=v>=p.min&&v<=p.max;let w;if(!inside||p.sym||p.max-p.min>1e3&&!p.log&&!(p.curve>1))w=v*(1+.8*g*s)+(v?0:g*s*.12);else{const t=toT(p,v),z=p.log?0:toT(p,clamp(0,p.min,p.max));w=toV(p,t+g*s*(.05+.6*Math.min(p.log?.3:Math.abs(t-z),.4)))}
  if(inside)w=clamp(w,p.min,p.max);if(p.int){w=Math.round(w);if(w===Math.round(v))w=clamp(v+Math.sign(g),p.min,p.max)}return w}
const gauss=()=>{const r=Math.sqrt(-2*Math.log(1-Math.random()))*Math.cos(2*Math.PI*Math.random());return clamp(Math.abs(r)<.35?Math.sign(r||1)*.35:r,-2,2)};
function varyNew(){const V=VARY,k=new Map();for(const w of['pic','snd']){const I=V.T.map((t,i)=>t[w]?i:-1).filter(i=>i>=0);for(let i=I.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[I[i],I[j]]=[I[j],I[i]]}I.slice(0,clamp(Math.ceil(I.length*.35),2,10)).forEach(i=>k.set(i,gauss()))}return{g:k,vals:null,M:newMems(),at:0}}
function varyMix(){const V=VARY,m=V.L[0].vals;for(const v of V.L.slice(1))v.vals=m.map((x,i)=>v.g.has(i)?nudge(V.T[i].p,x,v.g.get(i),V.s):x);V.L.forEach((v,j)=>{const c=V.cells[j];c.title=j?V.T.map((t,i)=>v.vals[i]===m[i]?'':ttl(t.n)+' '+t.p.label+' '+(t.p.col?v.vals[i]:fmt(v.vals[i],t.p.u))).filter(Boolean).join('\n'):''});varyHear(V.hear)}
const varyPut=v=>VARY.T.forEach((t,i)=>t.set(v.vals[i]));
function varyHear(j){const V=VARY,v=V.L[j];V.hear=V.wire&&!V.snd?0:j;V.cells.forEach((c,i)=>c.classList.toggle('on',i===j));if(V.wire)return tryHear(j);varyPut(v);varySnd(v.vals)}
/* puts values in as if their sliders were dragged there */
const varySnd=vals=>VARY.T.forEach((t,i)=>{const I=t.snd&&inst.get(t.n.id);if(I)setP(t.n,I,t.p,vals[i])});
function varyFill(){const V=VARY;for(const v of V.L.slice(1))dropMems(v.M);V.L.length=1;for(let i=0;i<8;i++)V.L.push(varyNew());V.cells.forEach(c=>{const x=c.firstChild;x.getContext('2d').clearRect(0,0,x.width,x.height)});V.lv=Math.max(0,V.lv-1);V.slow=0;varyMix()}
/* the memories of a version that is left behind go, except the ones the patch came with */
const varyLeave=v=>{if(v.M!==VARY.was.M)dropMems(v.M)};
function varyPick(j){const V=VARY,v=V.L[j];if(V.wire)return tryPick(j);if(j){V.back.push(V.L[0].vals);varyLeave(V.L[0]);V.L[0]=v;V.L[j]={M:newMems()};useMems(v.M);v.M.PAST.forEach(R=>{R.full=0})}V.hear=0;V.hold=true;varyFill();V.cells[0].animate?.([{transform:'scale(.92)'},{transform:'none'}],{duration:160,easing:'ease-out'})}
function varyBack(){const V=VARY;if(!V.back.length)return;const vals=V.back.pop();varyLeave(V.L[0]);V.L[0]=V.back.length?{vals,M:newMems()}:V.was;useMems(V.L[0].M);V.hear=0;varyFill()}
function varyOpen(){if(VARY)return;if(LOOK)closeLook();if(imgDirty)renderImages();const w=selL!=null&&G.links.find(l=>l.id===selL);if(w)return tryOpen(w);const outs=G.nodes.filter(n=>n.type==='imgout'&&progs.has(n.id)),o=outs.find(n=>n.id===G.bg)||outs.find(n=>SEL.has(n.id))||outs.find(vis)||outs[0],T=varySlots(progs.get(o?.id));if(!T.length)return toast('There are no numbers or colors here to change');
  varyShell({T,was:{vals:T.map(t=>t.get()),M:memsNow(),at:0},out:T.some(t=>t.pic)?o.id:null});varyFill()}
function varyShell(more){const el=$('#vary');el.hidden=false;el.classList.toggle('try',!!more.wire);el.setAttribute('aria-label',more.wire?'Try nodes':'Variations');const box=el.querySelector('.vg');box.innerHTML='<button type="button" class="vt"><canvas></canvas><span></span></button>'.repeat(9);const B=[...box.children],cells=[4,0,1,2,3,5,6,7,8].map(i=>B[i]);cells.forEach((c,i)=>{c.dataset.i=i;c.setAttribute('aria-label',i?'Variation '+i:'Current version')});cells[0].classList.add('mid');
  VARY={...more,L:[more.was],cells,s:.5,lv:0,slow:0,next:1,hear:0,back:[],an:null,focus:document.activeElement};if(VARY.out==null){VARY.an=ctx.createAnalyser();VARY.an.fftSize=1024;master.connect(VARY.an)}varyBar();cells[0].focus({preventScroll:true})}
function varyClose(keep){const V=VARY;if(!V)return;if(V.on)tryOff();const v=V.L[0],end=keep?v:V.was,changed=keep&&v!==V.was;V.T.forEach((t,i)=>t.set(V.was.vals[i]));if(changed)pushUndo();
  if(keep!==null){V.T.forEach((t,i)=>t.set(end.vals[i]));varySnd(end.vals)}
  const all=new Set([V.was.M,...V.L.map(v=>v.M)]);all.delete(end.M);useMems(end.M);all.forEach(dropMems);if(V.an)try{master.disconnect(V.an)}catch(e){}
  VARY=null;$('#vary').hidden=true;$('#vary .vg').innerHTML='';imgDirty=true;if(keep===null)return;commit();
  if(changed){for(const t of V.T){if(t.ramp)RAMPS.get(t.n.id)?.();else if(t.p.col){const c=els.get(t.n.id)?.querySelector(`input[data-c="${t.p.id}"]`);if(c)c.value=t.get()}else showP(t.n,t.p)}refresh();commit()}V.focus?.focus?.({preventScroll:true})}
const varyBar=()=>{const f=$('#vary .fld');f.querySelector('b').style.width=VARY.s*100+'%';f.querySelector('em').textContent=Math.round(VARY.s*100)+'%';f.setAttribute('aria-valuenow',Math.round(VARY.s*100))};
/* When nine take too long they get smaller first, and then take turns. The one in the middle and the one that is heard are drawn every time */
const VLV=[[512,8],[384,8],[256,8],[256,4],[256,2]];
function varyDraw(need,step,feel){const V=VARY,P=V.out!=null&&progs.get(V.out),ms=(lastT-(V.t||lastT));V.t=lastT;if(ms>0&&ms<250){V.slow=V.slow*.95+(ms>30?1:0)*.05;if(V.slow>.6&&V.lv<VLV.length-1){V.lv++;V.slow=0}}
  if(!P){feel();const c=V.cells[V.hear].firstChild;varyWave(c);return}
  const[px,n]=VLV[V.lv],css=Math.ceil(V.cells[0].clientWidth*(devicePixelRatio||1)),Z=Math.max(64,Math.min(px,Math.ceil(css/32)*32)),dt0=DT,live=V.L[0].M,todo=new Set([0,V.hear]);for(let i=0;i<n;i++){todo.add(V.next);V.next=V.next%8+1}
  let judge=0;const base=V.wire&&{...builtNow(),nodes:G.nodes,links:G.links};
  for(const i of todo){const v=V.L[i],W=i?v.B:null;if(V.wire&&i&&!W)continue;useMems(v.M);varyPut(v);if(W){useBuilt(W);G.nodes=W.nodes;G.links=W.links;W.I.forEach((I,k)=>inst.set(k,I));if(!v.at)memsFrom(live,px)}else if(i){if(!v.at)memsFrom(live,px);/* the same particle programs, with dots of their own */for(const[id,C]of live.PARTS){const D=PARTS.get(id)||{};PARTS.set(id,D);for(const k of['P','M','on','sees','steps','near','pic'])D[k]=C[k]}for(const[id,D]of PARTS)if(!live.PARTS.has(id)){freePart(D);PARTS.delete(id)}for(const[k,t]of CT)if(FRAME-t.used>30)freeC(k)}
    DT=v.at?Math.min(.1,Math.max(.001,(lastT-v.at)/1000)):dt0;v.at=lastT;step(i?px:need);if(i===V.hear)feel();drawOut(W?progs.get(V.out):P,Z);const c=V.cells[i].firstChild;if(c.width!==Z)c.width=c.height=Z;c.getContext('2d').drawImage(glc,0,glc.height-Z,Z,Z,0,0,Z,Z);if(W){useBuilt(base);G.nodes=base.nodes;G.links=base.links;W.I.forEach((_,k)=>inst.delete(k));if(++v.n===8)judge=i}}
  if(judge)tryJudge(judge);DT=dt0;useMems(live);varyPut(V.L[V.hear]);if(V.wire){const i=V.L.findIndex(v=>v.c&&!v.B);if(i>0&&!tryBuild(V.L[i]))trySet(i,V.tries++<24?tryNext():null)}}
/* a patch without a picture shows the sound that is heard */
function varyWave(c){const W=Math.max(64,Math.round(c.clientWidth*dpr)),g=c.getContext('2d'),b=new Float32Array(1024);if(c.width!==W)c.width=c.height=W;VARY.an.getFloatTimeDomainData(b);let z=0;while(z<500&&!(b[z]<=0&&b[z+1]>0))z++;if(z===500)z=0;g.clearRect(0,0,W,W);g.beginPath();for(let i=0;i<512;i++)g.lineTo(i/511*W,W/2-clamp(b[z+i],-1,1)*W*.42);g.strokeStyle='#6fd3a8';g.lineWidth=2*dpr;g.stroke()}
{const el=$('#vary'),f=el.querySelector('.fld'),cell=e=>{const c=e.target.closest?.('.vt');return c?+c.dataset.i:-1},set=s=>{VARY.s=clamp(s,0,1);varyBar();varyMix()};
  el.addEventListener('pointerover',e=>{const i=cell(e);if(VARY&&!VARY.hold&&i!==VARY.hear)varyHear(Math.max(0,i))});el.addEventListener('pointermove',e=>{if(!VARY?.hold||Math.abs(e.movementX)+Math.abs(e.movementY)<2)return;VARY.hold=false;const i=Math.max(0,cell(e));if(i!==VARY.hear)varyHear(i)});el.addEventListener('focusin',e=>{const i=cell(e);if(VARY&&i>=0&&e.target.matches(':focus-visible'))varyHear(i)});
  el.addEventListener('click',e=>{const i=cell(e),b=e.target.closest('[data-v]')?.dataset.v;if(b==='keep'||b==='cancel')return varyClose(b==='keep');if(i<0&&!b)return;varyPick(Math.max(0,i));/* after a click, Enter keeps */if(e.detail&&VARY)VARY.cells[0].focus({preventScroll:true})});
  f.addEventListener('pointerdown',e=>{if(e.button)return;e.preventDefault();f.focus();f.setPointerCapture(e.pointerId);const x0=e.clientX,s0=VARY.s,w=f.clientWidth,mv=ev=>set(s0+(ev.clientX-x0)/w*(ev.shiftKey?.1:1)),up=()=>{f.removeEventListener('pointermove',mv);f.removeEventListener('pointerup',up);f.removeEventListener('pointercancel',up)};f.addEventListener('pointermove',mv);f.addEventListener('pointerup',up);f.addEventListener('pointercancel',up)});
  addEventListener('keydown',e=>{const V=VARY;if(!V)return;const k=e.key.toLowerCase(),mod=e.metaKey||e.ctrlKey,a=document.activeElement;if(!mod&&k===' '&&!a?.closest('#vary button:focus-visible')){e.preventDefault();a?.blur?.();return}e.stopImmediatePropagation();if(k==='tab')return;
    const at=[...el.querySelectorAll('.vt')],i=at.indexOf(a),d={arrowleft:-1,arrowright:1,arrowup:-3,arrowdown:3}[k];
    if(mod){if(k==='z'){e.preventDefault();varyBack()}else if(k==='s'||k==='o')e.preventDefault();return}
    if(a===f&&d){e.preventDefault();set(VARY.s+(d===1||d===-3?.05:-.05))}else if(d&&i>=0){e.preventDefault();at[clamp(i+d,0,8)].focus({focusVisible:true})}
    else if(k==='r'){for(const v of V.L.slice(1)){v.M.PAST.forEach(dropPast);v.M.PAST.clear()}resetTime()}else if(k==='escape'||k==='v'){e.preventDefault();varyClose(false)}else if(k==='enter'&&!(a?.matches('#vary button:focus-visible')&&+a.dataset.i!==0)){e.preventDefault();varyClose(true)}},true);
  for(const t of['copy','cut','paste'])addEventListener(t,e=>{if(VARY)e.stopImmediatePropagation()},true)}
```

## 12. Keyboard and mouse shortcuts

| Key | Action |
|---|---|
| Shift A / right-click / + | Add menu at the pointer |
| X, Delete, Backspace | Delete selected nodes (or the selected wire) |
| Shift X / Shift Delete | Delete and keep wires: reconnect each outside consumer to a compatible upstream source (`dissolve`) |
| Ctrl/Cmd Z, Ctrl Shift Z, Ctrl Y | Undo / redo (150 steps, whole-graph snapshots) |
| Ctrl/Cmd C / X / V | Copy / cut / paste. Uses the system clipboard as JSON `{procstudio:1,nodes,links}` and falls back to an internal clipboard. Paste goes at the pointer. |
| Ctrl D or Shift D | Duplicate. The copy starts on top of the original and sticks to the mouse (`grab`): a left click or Enter places it (on a wire, it is inserted), Escape or a right click removes it. Other keys wait until then. The placing click does nothing else. One undo step |
| Ctrl A | Select all at the current level |
| H | Collapse / expand the selected nodes |
| Shift H, Ctrl H | Hide / show unused sockets |
| L | Tidy the selection, or everything at this level |
| M | Mute / unmute the selected nodes (zone partners follow) |
| Ctrl G | Group the selection |
| Ctrl/Cmd Shift click | Show a node's output in a new Image Output, Speakers or Number |
| Tab | Enter the selected group or AI Model / go up a level |
| F2 or double-click the title | Rename |
| Ctrl S / Ctrl Shift S / Ctrl O | Save project / save as / open project |
| Space | Pause or play sound and visuals |
| R | Reset |
| V, with a wire selected | Try nodes on that wire (section 11b) |
| V | Open Variations. Inside it: arrow keys move, Enter keeps, Escape or V cancels, Ctrl/Cmd Z goes back one pick, R resets, Space pauses |
| Home | Fit view |
| Double-click a Timeline graph, or the bar above a Piano Roll's grid | Zoom into it, and back (11) |
| Escape | Close the shortcuts panel, or clear the selection |
| Keyboard node focused | A W S E D F T G Y H U J K O L P ; ' play semitones 0–17; Z / X shift the octave |

On a Mac, Cmd works wherever Ctrl is listed, except Cmd H. Shortcuts are ignored while typing in an input, select or textarea.

## 13. Persistence

- **Autosave:** 250 ms after any change, to localStorage `procstudio.patch.v1`. The view saved is the root-level view. On boot the app loads it if present; otherwise the canvas is blank, with no nodes at all. Inside a host that supports `window.claude.hot`, its saved data wins. If the saved patch cannot be opened, a copy is kept under `procstudio.patch.v1.backup` and a toast says so. If storage is full, a toast says so once.
- **Undo:** `pushUndo()` before every user change stores `ser()`. Undo or redo reloads the graph while keeping the view and level.
- **Project files (`.pstudio`):**

  ```json
  { "format":"procedural-studio-project", "version":1, "saved":"<ISO date>",
    "patch":{ "nodes":[…], "links":[…], "nid":N, "lid":N, "bg":null, "view":{"x":0,"y":0,"z":1} } }
  ```

  - MIME `application/x-procedural-studio`. The tab title becomes `<name> · Procedural Studio`, with `• ` in front while there are changes not saved to a file.
  - **Ctrl S** saves to the current file handle (asking again for permission if needed). The first save asks for a location, starting in the projects folder.
  - **Projects folder:** the first time, a directory picker asks where to put it. A folder named "Procedural Studio Projects" is created there, unless the chosen folder already has that name. The handle is stored in IndexedDB `procstudio` / store `kv` / key `projdir`.
  - **Ctrl Shift S** always asks.
  - **Ctrl O** opens through the picker. Files that are plain graph JSON are also accepted. If a file cannot be opened, the current patch stays as it was.
  - **Fallback** when the File System Access API is missing or the page is inside an iframe:
    - with a host downloads capability (`claude.use('downloads')` → `DL.save({filename,data})`), use it;
    - else a Blob download of `<name>.pstudio`;
    - open falls back to `<input type=file>`.
  - Dropping a `.pstudio` file on the editor opens it.
  - Loading an example or a new patch forgets the current file.
- **Images and sounds:** dropping an image file on the editor creates an Image Texture node at that spot; dropping a sound file creates a Sound File node.
- **Sound files:** `SNDS` maps a name (a hash of the file) to the file as a data URL, and `SBUF` maps it to the decoded sound. Nodes, undo steps and the in-app clipboard hold only the name, so a long song does not slow anything down. Autosave, project files, saved groups and copied text add `sounds: {name: dataURL}` for the names they use, and loading or pasting puts those back into `SNDS`.
- **First visit:** with no saved patch, the app opens blank. A saved patch comes back as it was.

## 14. Sensors and inputs

- **Mouse:** x and y in 0…1 over a square region centered in the editor (y up), plus button (0/1). Available to shaders as `uMouse`.
- **Keyboard node:** clickable on-screen keys plus the computer keyboard while focused. Outputs Frequency, Gate (0/1; it drops for 5 ms when a new note is played while one is held), Velocity and Note (MIDI number). Params are Velocity (how hard your own keys are struck, 0.7 like the Piano's default; wireable), Octave, Octaves (how many are shown, 1–8) and Glide (wireable). Z/X change the octave.
- **Notes into the Keyboard:** it also takes Frequency, Gate and Velocity, one note or many (channels as in Chords, up to 31). Each sounding note lights its key, stronger the louder it is (`--v` = √velocity mixes orange into the key's color), and fades over about 60 ms so fast notes stay visible. The notes are passed on to the outputs, so a Keyboard can sit between anything that makes notes and an instrument. You can play along: your key takes a channel that is silent just then (from 31 down; if none is, the highest one) and is the newest note while held. A wired Frequency without a Gate counts as on. This part is the `ps-keys` worklet; a Keyboard with nothing wired into Frequency or Gate keeps its native 11 channels. `ksig` rebuilds the node when that changes.
- **Chords:** with nothing wired in, the Keyboard's Frequency and Gate are 11-channel signals. Channel 0 is the newest held key. Channels 1–10 are one held key each, taking the channel that has been free the longest. See **Several values in one wire** (7.3c) for what other nodes do with them. While nothing is wired to its Gate, the place of a key that is let go becomes unused (`NIL`), which an Oscillator plays as silence; the last key stays, so a patch with only Frequency wired keeps sounding as with one note.
- **Camera:** a "Start camera" button. Uses `getUserMedia({video})`; each frame the video is drawn mirrored and cover-cropped into a 512×512 canvas and uploaded as a texture. Before it starts, or if access is refused, the node shows a message and outputs black. Camera and microphone stop as soon as their node is gone.
- **Microphone:** a "Start microphone" button. Uses `getUserMedia` with echo cancellation, noise suppression and auto gain all off → MediaStreamSource → Audio output.
- **Files and links.** Image Texture, Sound File, Data and AI Model have a link field, an Open button and a status line. In AI Model a small button with a folder beside the link takes the place of Open. It opens a list with Select file and the ready models (`AIPRE`), each with what it does and its size. `https://` is added when missing; Enter or leaving the field starts the download. A file takes the place of a link and the other way around, each as one undo step. Files dropped on the editor make the node that fits: pictures, sounds, `.onnx` and `.ort`, `.json`, `.geojson`, `.csv` and `.tsv`.
  - What comes back is read as what the node wants (`webParse`), so a sound in an Image Texture is an error that says so.
  - **Every** downloads again after that many seconds (1 at the fastest, 0 is only once), and **Fetch** whenever it turns on. Both show only while the node uses a link, and neither runs while paused or muted.
  - While it downloads and after a failure the last result stays. The status line says what went wrong: an error number from the site, a web page instead of a file, no numbers, a model that cannot be opened, no internet, 30 seconds without anything arriving, or a site that does not allow downloads from web apps (CORS). A browser does not tell a wrong address from a site that refuses, so those share one message.
  - A project saves only the link and downloads again when opened. Nodes with the same link share one result. Requests carry no cookies and no referrer. There is no field for a key, because it would be saved in the project.
  - A picture, a sound or data from a file is saved in the project. A model is too big for that: the project saves its name, the browser keeps the file, and on another computer the status line asks for it.
- **Data** (JSON, or a table with commas, semicolons or tabs): a list of every number found (300 at most), each with its value. Clicking one adds or removes its output, as one undo step. A list is a diamond with its first 31 values; channel 0 repeats the first one. Lists inside a list of 8 or fewer count as separate values ("coordinates 3"). True and false are 1 and 0, and anything that is not a number is 0. A table without a heading row names its columns "Column 1" and so on. New data with the same shape only moves the values, so sound does not click; a new shape builds the node again and drops the wires of outputs that are gone.
- **AI Model** (a file in the ONNX format, known by its first bytes):
  - Its inputs are the model's own. An input with a color for every pixel is a Color input; every other one is a number input, and one that wants a list takes a whole diamond in order. The model runs whenever something that goes in has changed and it is done with the last picture, 30 times a second at most. With no picture wired in it does not run.
  - An answer of numbers appears in the same list as data. An answer with a row for each thing found gives one entry per column, and each output is a diamond with one value per row. **Rows** (1 to 31) sets how many. If the model itself says it can give more rows than it did, the output is a diamond from the start, and rows it did not give are not in use. **Keep Order** (Off, On; default Off) keeps each thing in one place of the diamond: every row of a new answer takes the place of the old row it is closest to, judged by the picked values, and values that jump around count less (`aiKeep`). The place of a row that is gone is held for a third of a second and at least two answers. New rows take a free place. With it on there is also **Threshold** (0 to 1, wireable, default 0): rows whose first picked value is under it are left out before places are given, and 0 leaves none out. An answer that is a single row gives **All** (a diamond), **Largest**, **Place of largest** (counted from 0) and each value by itself; **Columns** cuts such a row into rows of that length. Places that are not in use are `NIL`. Outputs are named after the column when the model names its columns (`score_x_y`), and can be renamed with a double click.
  - An answer that is a picture (1, 3 or 4 colors, at least 16 px a side) becomes a Color output. **Output Range** says which numbers are black and white: Stretch (the lowest and highest in the picture), 0 to 1, -1 to 1, 0 to 255.
  - **Input Range** says which numbers the model wants for black and white: 0 to 1, -1 to 1, 0 to 255, or ImageNet (0 to 1 with ImageNet's average and spread). It is not shown when the model takes whole bytes. **Size** (32 to 1024, default 256) shows only when the model leaves the size of its picture open.
  - The model runs in a worker, so sound and picture never wait for it. It starts on the processor. If the first run takes over 0.3 seconds, or the three after it over 60 ms on average, the graphics card is tried once and kept when it needs less than 0.7 of the time. The answer is shown before the try.
  - **Ready models:** Stable Diffusion, Line Drawing, Rain Princess, Mosaic and Candy. Picking one sets the link, Input Range, Output Range and Size and keeps the first picture wired in and the wire to what follows (`aiPreset`, one undo step). These and Depth are known to be slow on the processor, so they begin on the graphics card when there is one (`aiHeavy`), and go to the processor if that fails.
  - The status line shows the size of the file and how long one run takes. The browser keeps the last 8 models (Cache storage `procstudio.models`), so they open without downloading; pressing Enter in the link field gets a new copy. Nothing that goes into a model leaves the computer.
  - **Inside a model.** A double-click or Tab opens it (`openModel`): its layers from left to right in the order they run, cut into rows that fit the screen, with the path at the top like in a group. It is only for looking. The keys that change nodes rest meanwhile, Escape goes back one level, Home shows everything.
    - The layers are read from the file (`onnxRead`, `aiLayers`). What does not depend on the inputs is left out and counted as Weights. An activation or normalization that follows a layer, and nothing else uses, is written on it as Then. Reshape, Transpose, Cast and the like are not shown when they only follow a layer.
    - A model with more than 16 layers folds repeats: the same run of layers (same kind, window, step and wiring) twice or more in a row, at least 4 layers together, is one box such as "4 × Convolution, Add" (`aiBoxes`). A double-click opens it. Over 60 layers, it first shows one box per repeat.
    - A click on a layer shows the pictures it makes from what goes into the node right now, one small picture per channel, 64 at most, each from its lowest value in black to its highest in white. A click on one shows it alone. For this the model is opened a second time with the layer as an extra output: the bytes `graph { output { name } }` go at the end of the file, and ONNX merges them in. It runs again whenever the node runs, and stops when nothing is selected.
    - A model in the ORT format runs but its layers cannot be shown.
- **AI Model with Stable Diffusion.** The link of a Hugging Face page that holds the model in parts (`unet.onnx`, `text_encoder.onnx`, `vae_decoder.onnx` and the two lists of the tokenizer) gives the node words, a Color input, **Strength**, **Seed** and **Size**. It works with the version that needs one step, made for WebGPU with 16-bit numbers: SDXS-512-DreamShaper by IDKiro, made into ONNX by skillsafeai (CreativeML Open RAIL++-M license). A page without these files says "This page has no model the app can run. The link of an .onnx file on it may work". The node cannot be opened to see layers.
  - The link may name a version (`/tree/…`). The page is asked once which files it has and how big they are.
  - The files are big (882 MB here), so they download only after a click on **Download 882 MB** in the node. The status line counts the megabytes. The browser keeps them (Cache storage `procstudio.aiimage`), so later they come from the disk. A file that arrived is not downloaded again if a later one fails. All nodes with the same link share them.
  - With nothing wired into Color the picture comes from the words alone. Strength 0 gives the picture that is wired in, 1 only the words, and 0.5 keeps its rough shapes and colors. The same Seed always gives the same picture, and one between two whole numbers is a mix of both.
  - It draws again when the words, the picture or a setting has changed and the last picture is done. New words count when nothing was typed for 0.7 seconds. The last picture stays until the next is ready, and the status line shows the time one took.
  - **Size** is the width and height of the picture. The files are made for 512. Another size is written over the 12 fixed shapes in them when they are opened (`resize`), and changing it opens them again. On an Apple M1 with 8 GB one picture takes about 0.8 seconds at 512, 0.46 at 384, 0.36 at 320 and 0.21 at 256. The first comes 10 to 20 seconds after the files are there. It uses 2 to 3 GB of memory.
  - Drawing: the picture is shrunk to an eighth of Size and turned into the code the model works in with one matrix, instead of a model of its own. That is mixed into the noise the model starts from, with its average nearly taken out and each of the four layers brought back to a spread of 1. Then come one step of the model and the decoder.
  - It needs WebGPU with 16-bit numbers and says so when the browser has none. Nothing leaves the computer. The worker ends when the last node with that link is gone, which frees its memory.
- **Sound File:** its file or link, and the sound's outline, filled up to where it is playing. Any format the browser can decode; an unreadable file leaves the node as it was and shows a toast. `ps-sample` plays it (1 or 2 channels, smooth interpolation between samples).
  - **Play: Repeat** loops while Gate is above 0.5 and stops when it falls. **Once** starts from the beginning whenever Gate rises and plays to the end. Starts, stops and restarts fade over 128 samples so they never click.
  - **Speed** changes speed and pitch together, like a tape.
- **Device Tilt:** tilt X/Y (−1…1) from `deviceorientation` and Shake (0…1) from `devicemotion`. Phones only.
- **Image Texture:** a picture from a file or a link, cover-cropped to 768², stored in the node as a JPEG data URL, and sampled with linear filtering. With no image, a colorful default checker is shown.

## 15. Categories

In this order: Input, Signal, Texture, Color, Math, Convert, Analyze, Utilities, Effects, Instruments, Particles, Transform, Output, Custom. Header colors are in Appendix A.

- Repeat Zone and Feedback Zone appear once each, in Utilities.
- Their end nodes, Group Input and Group Output are not separate menu entries.

## 16. Design rules (keep these when extending)

They are in [RULES.md](RULES.md).

## 17. Suggested build order and checks

1. Canvas, nodes, sockets, wires, params UI, add menu, selection, undo, autosave.
2. Audio engine with Number, Oscillator, Noise, Filter, Delay, Reverb, Panner, Envelope, Speakers, Scope, Math (worklet).
3. Shader compiler with Coordinates, Time, Color, Noise/Voronoi textures, Math (GLSL), Image Output, and the background.
4. Audio↔image bridges (sampled uniforms; packF readback).
5. Groups: Ctrl+G, navigation, sockets, menu pass-through. Then templates with nesting and auto-layout.
6. Repeat Zone, then Feedback Zone (textures and audio delay), then Blur/Sharpen/Sample caches.
7. Picture atlas, Number, Sample average. Then sensors and Text.
8. Project files, clipboard, custom library, examples.

**Acceptance checks** (the original passed these):
- A Curve Zone with X = 0.3·cos T + 0.5, Y = 0.3·sin T + 0.5, set to Filled, covers 0.2827 of the picture (π·0.09). It still does with To at −2π or 20 (within 0.001). A five-pointed star drawn in one stroke has no hole in the middle.
- The Shape template renders Circle, Ring, Polygon and Star.
- Kaleidoscope, Transform, Mirror and Mandelbrot produce stable images.
- An LFO wired into a Number shows a moving value.
- The Mouse into a Number shows 0.5 at the center.
- All examples load with no console errors. Node counts after loading, dots, frames and group insides included: talk 109, vocoder 77, spectro 49, swarm 121, cloth 29, words 11, synth 97, drums 464, gen 114, hands 105, paint 55, neon 81, julia 56, mandel 148, melt 16, hole 342, pendulum 726, ink 489, rd 24.
- In every example and group: no overlapping nodes, no wire running right to left.
- A Repeat Zone of 4 with Oscillator (220 · (Iteration + 1)) × 0.1 added onto a carried value plays 220, 440, 660 and 880 Hz at 0.1 each; Iterations 2 leaves the first two. In the Talking Piano, a speech recognizer hears "what your country can do for you".
- A Repeat Zone of 8 that moves a picture 1/64 to the side each time gives exactly the picture moved by 1/8, also as a zone of 4 inside a zone of 2. Blur in a zone of 3 gives exactly three Blurs in a row.
- Sort puts a ramp of X in reverse when sorted by 1 − X (largest error 0.5 of 255), and leaves it alone with Mask at 0.
- Opening all examples twice does not raise the number of zone textures held.
- Count reaches 5 after 5 gate pulses in both sound and images; every Math operation gives the same result in both.
- Two sounds panned hard left and right into Math on Mix at 50% come out at half level, each still on its own side.
- A white Color wired through a Feedback Zone, Index Switch or Color Ramp arrives in sound as 1.
- Dragging Time's Speed never makes its output jump.
- Smooth inside a Particles Zone, fed with Random, settles on each dot's own random number.
- In sound, Smooth at 0.1 s reaches 63% of a step in 0.1 s; Count goes up by exactly 1 per gate.
- Save, then reopen, a `.pstudio` file round-trips the patch exactly.

---

# Part 2 — Reference data (generated from the running app)

## A. Add-menu entries, in menu order

Categories in order, with header colors: Input `#b4553e`, Signal `#2b8790`, Texture `#c4692c`, Color `#9c8a22`, Math `#3a78ad`, Convert `#5f8a2f`, Analyze `#a3487f`, Utilities `#5b6573`, Effects `#7853ad`, Instruments `#8c5a3c`, Particles `#7a4fc0`, Transform `#4f6fb8`, Output `#8f3535`, Custom `#2f7d52`.

### Input
- **Number** — node `number`. "A number to set. Extra inputs put several numbers together in a diamond. With something wired in, it shows every value and a short history. Click a value to give it its own output." _(search words: number value constant float integer display show readout monitor viewer debug inspect graph separate split unpack diamond list chord)_
- **Color** — node `icolor`. "A constant color from a picker." _(search words: rgb constant picker swatch)_
- **Time** — node `time`. "Seconds since start." _(search words: animate seconds clock frame)_
- **Coordinates** — node `coords`. "Where each pixel is: X, Y, distance to the center and angle around it, and how large a pixel is." _(search words: uv texture coordinate position xy angle polar)_
- **Keyboard** — node `keyboard`. "An on-screen piano you play with the mouse or your computer keyboard. Notes wired in light up their keys and are passed on. It can play several notes at once." _(search words: keyboard piano keys midi notes play gate pitch instrument)_
- **Camera** — node `camera`. "The live camera picture." _(search words: camera webcam video vision sight eye live)_
- **Microphone** — node `mic`. "The live sound from the microphone." _(search words: microphone mic audio input hearing ear voice record live)_
- **Device Tilt** — node `motion`. "How the device is tilted, and how hard it is shaken." _(search words: motion tilt accelerometer gyroscope orientation shake phone vestibular)_
- **Mouse** — node `mouse`. "Where the pointer is on screen, from 0 to 1, and whether a button is held." _(search words: mouse pointer cursor position xy click touch interactive)_
- **Sound File** — node `sfile`. "A sound from a file or a link. It plays while Gate is on, or with Once, one time through whenever Gate turns on." _(search words: sound audio file link url web sample music song voice recording wav mp3 upload load play clip loop)_
- **Data** — node `data`. "Numbers from JSON or a table (CSV), from a file or a link. Every picked value has its own output." _(search words: data json csv table numbers web request http fetch internet online url link address api download)_

### Signal
- **Oscillator** — node `osc`. "A repeating wave, from very slow to high pitched: sine, square, saw or triangle." _(search words: osc sine sin wave square saw sawtooth triangle tri tone audio)_
- **Noise** — node `noise`. "A random signal: white, pink or brown." _(search words: white pink brown static hiss rain rumble audio)_
- **Smooth** — group template `smooth`. "Follows its input gradually over a set time." _(search words: smooth lag slew glide ease inductor follow)_
- **Change** — group template `change`. "How fast its input is changing, per second or across a picture." _(search words: change rate derivative differentiator speed velocity acceleration difference slope gradient edge steepness)_
- **Hold** — group template `hold`. "Keeps its input as it was, either while Gate is on or until Gate turns on again." _(search words: hold freeze latch register sample and hold s&h grab stepped steps memory remember store pause still stop capture picture snapshot)_
- **LFO** — group template `lfo`. "A slow repeating wave." _(search words: low frequency oscillator wobble vibrato tremolo modulate animate)_
- **Clock** — group template `clock`. "Pulses at a tempo: a gate on every step, the phase through the step and a running step count." _(search words: clock tempo bpm beat pulse metronome rhythm tick trigger)_
- **Count** — group template `count`. "How many times its gate has turned on. Reset sets it back to 0." _(search words: count counter tally number of times steps increment accumulate)_
- **Envelope** — node `env`. "Rises when Gate turns on, settles to Sustain, and falls when Gate turns off." _(search words: adsr envelope attack decay sustain release gate note amp vca contour)_
- **Timeline** — node `timeline`. "Draws how values change over time. Each line is an output. A wired Position reads the lines at that place." _(search words: timeline curve graph keyframe animation automation automate draw over time fade ramp shape map waveshaper intro ending)_
- **Piano Roll** — node `roll`. "Plays the notes drawn on its grid, over and over. Gate is on while a row has a note, and Row goes from 0 for the lowest row to 1 for the highest. A wired Position plays the notes at that place." _(search words: piano roll notes melody chords sequencer steps drum beat rhythm pattern grid channel rack loop midi arpeggio song compose)_
- **Random** — node `random`. "A new random number Rate times a second, between Min and Max. Every wire from it gets its own number." _(search words: random rand number dice chance noise several diamond)_

### Texture
- **Gradient Texture** — group template `gradient`. "A smooth gradient across the image." _(search words: linear radial ramp spherical)_
- **Noise Texture** — node `noisetex`. "Cloudy fractal noise." _(search words: perlin fbm fractal clouds random)_
- **Checker Texture** — group template `checker`. "Alternating squares of two colors." _(search words: grid squares board)_
- **Mandelbrot Fractal** — group template `mandel`. "A Mandelbrot set texture." _(search words: fractal mandelbrot complex escape set)_
- **Image Texture** — node `imgtex`. "A picture from a file or a link." _(search words: image picture photo file link url web texture bitmap upload load jpg png)_
- **Text** — node `text`. "Words drawn as an image." _(search words: text words letters type font title label write)_
- **Curve Zone** — zone pair: cstart + cend. "Draws a curve. The nodes between Start and End run for every point along it and give its X and Y." _(search words: curve zone parametric equation line path plot graph function lissajous spiral heart circle spirograph rose draw)_
- **Shape** — group template `shape`. "A circle, ring, polygon or star." _(search words: shape circle ring polygon star sdf triangle square hexagon disc)_
- **Voronoi Texture** — node `voronoi`. "Cell pattern with a random color per cell." _(search words: cells worley cellular stone)_

### Color
- **Hue / Saturation / Value** — group template `hsv`. "Shifts hue and changes saturation and brightness." _(search words: hsv hue saturation brightness value adjust)_
- **Color Ramp** — node `ramp`. "Maps a number from 0 to 1 onto a gradient of any number of colors." _(search words: colorramp gradient map lut blackbody temperature wavelength spectrum rainbow fire preset)_
- **Separate Color** — node `sepcol`. "Splits a color into Red, Green and Blue, or Hue, Saturation and Value." _(search words: split rgb hsv channels red green blue hue saturation)_
- **Combine Color** — node `combcol`. "Builds a color from Red, Green and Blue, or Hue, Saturation and Value." _(search words: join merge rgb hsv channels)_

### Math
- **Math** — node `math`. "Adds, mixes, blends and compares numbers, sounds and colors." _(search words: add subtract multiply divide power sine min max gain vca ring mix blend color mixer crossfade lerp screen overlay difference darken lighten dodge burn invert negative opposite distance length hypotenuse pythagoras)_
- **Quantize** — node `quant`. "Snaps a 0–1 value to the notes of a scale, as a frequency and a note number." _(search words: quantize scale note pitch musical key snap pentatonic major minor midi)_
- **Map Range** — group template `maprange`. "Remaps its input from one range to another." _(search words: remap rescale range normalize lerp)_

### Convert
- **Sound to Spectrogram** — node `s2i`. "Draws the last few seconds of a sound: time goes right, pitch goes up, and louder is brighter." _(search words: spectrogram spectrum encode audio picture fft)_
- **Spectrogram to Sound** — node `i2s`. "Plays a picture as sound, one column at a time: height is pitch and brightness is loudness." _(search words: spectrogram spectrum decode audio picture resynth)_

### Analyze
- **Audio Analyzer** — group template `analyzer`. "Splits a sound into Bass, Mid, High and Loudness numbers." _(search words: audio analyzer bass mid high loudness spectrum react visualizer)_
- **Movement** — group template `movement`. "White where a picture is changing, black where it is still." _(search words: movement motion detect change difference moving activity camera track)_
- **Color Match** — group template `match`. "White where a picture is close to a color, fading to black as it gets further from it." _(search words: color match key chroma find select mask green screen track)_
- **Find Position** — group template `locate`. "Where the bright part of a picture is, and how much of the picture it fills." _(search words: find position track tracker locate where center blob follow)_
- **Computer Vision** — group template `vision`. "Finds hands, heads, the points of a body, a whole person or how near things are in a picture with an AI model." _(search words: computer vision ai model track tracker tracking hand hands head face body pose skeleton people detect find camera person mask cut out background green screen segment depth distance near far)_
- **AI Model** — node `aisd`, which becomes `ai` or `aipic` with another model. "Runs an AI model in the ONNX format, from a file or a link. It has the inputs and results the model was made with. It starts with Stable Diffusion, which takes words and a rough picture." _(search words: ai model onnx neural network machine learning detect hand face pose depth classify style web url link stable diffusion image generate prompt words draw)_
- **Level** — group template `level`. "How loud a sound is right now, as a number." _(search words: loudness volume amplitude envelope follower rms meter audio react)_

### Utilities
- **Feedback Zone** — zone pair: fstart + fend. "Carries values from one step to the next: one frame for images, a few milliseconds for sound." _(search words: feedback loop previous last frame history trails echo simulation zone accumulate counter)_
- **Repeat Zone** — zone pair: rstart + rend. "Runs the nodes between Repeat Start and Repeat End many times, carrying values around the loop." _(search words: loop repeat iterate for zone recursion iteration)_
- **Group** — group template `empty`. "An empty group." _(search words: group subgraph nodegroup container node group)_
- **Index Switch** — node `idxsw`. "Passes through the input numbered Index. Each value in a diamond counts as one input." _(search words: index switch select pick choose list array)_
- **Reroute** — node `reroute`. "A dot for bending and splitting wires." _(search words: reroute dot wire elbow route knot)_
- **Frame** — node `frame`. "A labeled box. Moving it moves the nodes inside." _(search words: frame box label comment note organize)_
- **Menu Switch** — node `menusw`. "Passes through the input picked in its dropdown." _(search words: menu switch select choose dropdown option enum)_

### Effects
- **Blur** — node `blur`. "Softens a color by averaging it with its surroundings, with Gaussian or even (Box) weighting." _(search words: blur soft smooth gaussian defocus glow bokeh)_
- **Sharpen** — node `sharpen`. "Brings out edges and fine detail in a color by pushing it away from its blurred surroundings." _(search words: sharpen crisp detail unsharp mask edges enhance)_
- **Sort** — node `sort`. "Sorts the pixels of each row or column by a value from 0 to 1. Without a Sort by, it sorts by brightness. Pixels where Mask is below 0.5 stay where they are." _(search words: sort order arrange line up pixels hue value brightness rows columns)_
- **Pixel Sort** — group template `pixsort`. "Sorts neighboring pixels from dark to bright. Only pixels with a brightness between Min and Max move." _(search words: glitch streaks smear melt databend order brightness)_
- **Emboss** — group template `emboss`. "Lights a picture as if it had bumps. Without a Height, its own brightness is the height." _(search words: emboss bump relief light lighting shade shadow height map 3d gloss shiny)_
- **Filter** — node `filter`. "Shapes a sound: lowpass, highpass, bandpass, notch and more." _(search words: lowpass highpass bandpass notch lpf hpf bpf vcf eq)_
- **Delay** — node `delayline`. "Gives back a number, sound or picture as it was a set time ago." _(search words: delay line time shift later wait past slit scan echo)_
- **Echo** — group template `delay`. "Repeats its input with fading echoes." _(search words: echo delay feedback repeat)_
- **Reverb** — node `reverb`. "Room and hall ambience." _(search words: room hall space ambience)_
- **Chorus** — group template `chorus`. "Adds three slightly delayed copies that drift in and out of tune, spread from left to right." _(search words: chorus ensemble voices detune wide thick flanger double)_
- **Compressor** — group template `compressor`. "Turns a sound down while it is louder than Threshold. A sound in Sidechain is measured in its place." _(search words: compressor limiter dynamics loudness sidechain ducking pump)_
- **Distortion** — group template `dist`. "Soft clip, hard clip, wavefold or tube saturation." _(search words: overdrive saturation drive fuzz clip wavefolder fold tube)_
- **Panner** — node `pan`. "Places a sound left or right." _(search words: stereo pan left right)_

### Instruments
- **String** — node `string`. "A string struck by a felt hammer or plucked. It fades like a real one, and hitting it harder makes it brighter." _(search words: string piano guitar harp pluck hammer struck physical model acoustic)_
- **Piano** — group template `piano`. "A piano: struck strings that ring while the gate is on and are damped when it turns off." _(search words: piano keys grand upright instrument keyboard strings hammer acoustic)_
- **Acoustic Guitar** — group template `guitar`. "An acoustic guitar with steel or nylon strings, plucked when the gate turns on." _(search words: acoustic guitar steel nylon classical folk pluck strum strings instrument)_
- **Drum** — group template `drum`. "A drum that is hit when Gate turns on: kick, snare, hi-hat or clap. Pitch and Decay make it higher or longer." _(search words: drum kick bass drum snare hi-hat hihat hat clap percussion beat hit 808 drum machine)_

### Particles
- **Particles Zone** — zone pair: pstart + pend, with Motion wired between them. "Thousands of dots. The nodes between Start and End run for every dot and decide how it moves and looks." _(search words: particles zone dots points crowd swarm sparks fire rain snow emitter simulation agents)_
- **Swarm** — group template `swarm`. "Makes dots move as a swarm: they follow a point, avoid each other, copy their neighbors and wander." _(search words: swarm crowd flock boids birds fish follow mouse particles)_
- **Follow** — node `pfollow`. "Steers dots toward a point, around it, or with a negative speed away from it." _(search words: follow attract seek target mouse orbit swirl repel flee)_
- **Crowd** — node `pcrowd`. "Makes dots keep apart and move like the ones around them." _(search words: crowd flock avoid separate align neighbors boids density)_
- **Springs** — node `psprings`. "Ties dots that spawn in a grid to their neighbors, like cloth, rope or jelly, and squeezes, stretches or bends them." _(search words: springs spring cloth rope jelly soft body string thread rubber tie muscles squeeze stretch contract bend flex swim creature worm eel jellyfish)_
- **Wander** — node `pwander`. "Makes dots drift in slowly changing directions." _(search words: wander noise turbulence drift random curl)_
- **Push** — node `ppush`. "Pushes dots by an amount across and an amount up." _(search words: push force gravity wind add custom)_
- **Collide** — node `pcollide`. "Makes dots bounce off the bright parts of a picture, off each other, or both. Hit is 1 while a dot touches something." _(search words: collide collision bounce wall solid obstacle floor ground hit land rain sand heap pile)_
- **Climb** — node `pclimb`. "Steers dots toward the brighter parts of a picture." _(search words: climb gradient attract picture bright trail slime edges)_

### Transform
- **Sample** — node `sampleat`. "Its Color input at one point (X, Y), or averaged over the whole image." _(search words: sample at coordinates uv lookup move average mean overall brightness whole image)_
- **Transform** — group template `transform`. "Moves, rotates and stretches an image." _(search words: move offset translate rotate scale zoom stretch squash)_
- **Warp** — group template `warp`. "Moves parts of its input by a second input. A picture moves by color, toward bright parts or around them; a sound moves in time." _(search words: warp distort displace bend twirl swirl flow pinch ripple melt marble wobble vibrato displacement wavy fm phase modulation)_
- **Tile** — group template `tile`. "Repeats an image in a grid." _(search words: repeat grid tiles wrap)_
- **Mirror** — group template `mirror`. "Mirrors an image left-right and/or top-bottom." _(search words: reflect flip symmetry)_
- **Kaleidoscope** — group template `kaleido`. "Folds an image into mirrored slices around the center." _(search words: kaleido radial symmetry mandala segments)_

### Output
- **Speakers** — node `output`. "Plays a signal through your speakers." _(search words: output destination audio out master sound)_
- **Image Output** — node `imgout`. "Shows an image." _(search words: viewer preview render display)_
- **Oscilloscope** — node `scope`. "Shows a sound as a waveform, or as a spectrum of its pitches." _(search words: scope waveform spectrum frequency pitch analyzer viewer)_

### Custom
- **Save group to Custom** — action: save the selected group. "Keeps the selected group here, under its name." _(search words: save add library custom store keep)_

## B. Node types (every `DEFS` entry)

Dynamic nodes are listed with no items; their "Dynamic sockets" code shows what each item adds.

### `osc` — Oscillator  (category: Signal, width 200px)
- Flags: audio build; GLSL
- Outputs: `out` Audio (sig)
- Inputs: `fm` FM in (sig)
- Params:
  - `wave` Wave: menu: sine / square / sawtooth / triangle (default sine)
  - `freq` Frequency: 0.01 … 20000, default 220 Hz [log], wireable (ctl)
  - `detune` Detune: -1200 … 1200, default 0 ct, wireable (ctl)
  - `amt` FM amount: 0 … 5000, default 200 Hz [curve 3], wireable (ctl), shown when `(v,wired)=>wired('fm')`
- Menu description: A repeating wave at audio rate: sine, square, saw or triangle.
- GLSL source:
```js
glsl(c){const f=c.in('freq','flt'),x=c.v('flt',c.phase(f)||`(uAT-${c.k('t0')})*${f}`).e;return{out:fl({sine:`sin(6.2831853*${x})`,triangle:`(4.*abs(fract(${x}-.25)-.5)-1.)`,square:`(fract(${x})<.5?1.:-1.)`,sawtooth:`(2.*fract(${x}+.5)-1.)`}[c.p.wave]||'0.')}}
```
- Audio build source:
```js
build(n,R){const o=R.osc(n.p.wave),f=R.gain(0);f.connect(o.frequency);return{t0:now(),ap:{freq:o.frequency,detune:o.detune,amt:f.gain},ins:{fm:f},outs:{out:o},set(id,v){if(id==='wave')o.type=v}}}
```

### `noise` — Noise  (category: Signal, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Params:
  - `color` Color: menu: white / pink / brown (default white)
  - `level` Level: 0 … 1, default 0.7 %, wireable (ctl)
- Menu description: A random signal: white, pink or brown.
- Audio build source:
```js
build(n,R){const g=R.gain(0.7);let src=null;
    return{ap:{level:g.gain},outs:{out:g},set(id,v){if(id!=='color')return;if(src){try{src.stop();src.disconnect()}catch(e){}}src=ctx.createBufferSource();src.buffer=noiseBuf(v);src.loop=true;src.connect(g);src.start()},
      kill(){try{src.stop();src.disconnect()}catch(e){}}}}
```

### `delayline` — Delay  (category: Effects, width 200px)
- Flags: audio build
- Its sockets are called Value (flt) until a sound is wired in, then Audio (sig). `delaySnd` asks `isSound` about what is wired in. The delay itself is the same for both, and exact to the sample.
- Outputs: `out` Value (flt) or Audio (sig)
- Inputs: `in` Value (flt) or Audio (sig)
- Params:
  - `time` Time: 0 … 5, default 0.3 s [curve 3], wireable (ctl)
- Menu description: Gives back a number, sound or picture as it was a set time ago.
- Audio build source:
```js
build(n,R){const d=R.add(ctx.createDelay(5));return{ins:{in:d},ap:{time:d.delayTime},outs:{out:d}}}
```

### `delaypic` — Delay  (category: Effects, width 200px)
- What Delay becomes while a picture is wired in (see 7.4b). Not in the menu.
- Flags: GLSL
- Outputs: `out` Color (col), or Value (flt) while a number is wired in
- Inputs: `in`, of the same kind
- Params:
  - `time` Time: 0 … 5, default 0.3 [curve 3, s], wireable (flt)

### `filter` — Filter  (category: Effects, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Inputs: `in` Audio (sig)
- Params:
  - `type` Type: menu: lowpass / highpass / bandpass / notch / peaking / lowshelf / highshelf / allpass (default lowpass)
  - `cutoff` Cutoff: 20 … 20000, default 1000 Hz [log], wireable (ctl)
  - `q` Resonance: 0.1 … 30, default 0.707 [log], wireable (ctl), shown when `v=>!/shelf/.test(v('type'))`
  - `gain` Gain: -24 … 24, default 0 dB, wireable (ctl), shown when `v=>/shelf|peaking/.test(v('type'))`
- Menu description: Shapes a sound: lowpass, highpass, bandpass, notch and more.
- Audio build source:
```js
build(n,R){const f=R.add(ctx.createBiquadFilter());
    if(R.copy&&!isDriven(n.id,'q')){let q=0.707;const db=()=>f.type==='lowpass'||f.type==='highpass'?20*Math.log10(Math.max(q,1e-3)):q;f.type=n.p.type||'lowpass';
      return{ap:{cutoff:f.frequency,q:{set value(v){q=v;f.Q.value=db()},cancelScheduledValues(){},setTargetAtTime(v){q=v;smooth(f.Q,db())}},gain:f.gain},ins:{in:f},outs:{out:f},set(id,v){if(id==='type'){f.type=v;f.Q.value=db()}}}}
    const qc=R.cs(0.707),sc=R.gain(1/32),ws=R.add(ctx.createWaveShaper()),c=new Float32Array(4097);
    for(let i=0;i<c.length;i++)c[i]=20*Math.log10(Math.max((i/4096*2-1)*32,1e-3));ws.curve=c;f.Q.value=0;qc.connect(sc);sc.connect(ws);let db=null;
    const route=t=>{const d=t==='lowpass'||t==='highpass';if(d===db)return;if(db!==null)try{(db?ws:qc).disconnect(f.Q)}catch(e){}(d?ws:qc).connect(f.Q);db=d};route(n.p.type||'lowpass');
    return{ap:{cutoff:f.frequency,q:qc.offset,gain:f.gain},ins:{in:f},outs:{out:f},set(id,v){if(id==='type'){f.type=v;route(v)}}}}
```

### `reverb` — Reverb  (category: Effects, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Inputs: `in` Audio (sig)
- Params:
  - `type` Type: menu: room / soundboard / guitar (default room)
  - `size` Size: 0.1 … 8, default 2.5 s [log]
  - `mix` Mix: 0 … 1, default 0.3 %, wireable (ctl)
- Menu description: Room and hall ambience.
- Audio build source:
```js
build(n,R){const dw=dryWet(R,1),cv=R.add(ctx.createConvolver()),m=R.cs(0),ng=R.gain(-1);dw.w.gain.value=0;dw.d.gain.value=1;m.connect(dw.w.gain);m.connect(ng);ng.connect(dw.d.gain);dw.i.connect(cv);cv.connect(dw.w);let tm;
    return{ins:{in:dw.i},ap:{mix:m.offset},outs:{out:dw.o},set(id,v,init){if(id!=='size'&&id!=='type')return;clearTimeout(tm);const go=()=>cv.buffer=impulse(+n.p.size,n.p.type);if(!init)tm=setTimeout(go,id==='size'?180:0);else if(id==='size')go()}}}
```

### `pan` — Panner  (category: Effects, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Inputs: `in` Audio (sig)
- Params:
  - `pan` Pan: -1 … 1, default 0, wireable (ctl)
- Menu description: Places a sound left or right.
- Audio build source:
```js
build(n,R){const p=R.add(ctx.createStereoPanner());return{ap:{pan:p.pan},ins:{in:p},outs:{out:p}}}
```

### `output` — Speakers  (category: Output, width 220px)
- Flags: audio build; custom UI
- Inputs: `in` Audio (sig)
- Params:
  - `vol` Volume: 0 … 1, default 0.5 %, wireable (ctl)
- Menu description: Plays a signal through your speakers.
- Audio build source:
```js
build(n,R){const i=R.gain(1),v=R.gain(0.5),an=R.add(ctx.createAnalyser());an.fftSize=2048;i.connect(v);v.connect(master);v.connect(an);return{ap:{vol:v.gain},ins:{in:i},an}}
```

### `string` — String  (category: Instruments, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Params:
  - `how` Played by: menu: hammer / pluck (default hammer)
  - `wire` Strings: menu: piano / steel / nylon (default piano)
  - `freq` Frequency: 16 … 8000, default 261.63 Hz [log], wireable (flt)
  - `gate` Gate: 0 … 1, default 0, wireable (flt)
  - `vel` Velocity: 0 … 1, default 0.7, wireable (flt)
  - `hard` Hardness: 0 … 1, default 0.5, wireable (flt)
  - `pos` Position: 0.01 … 0.5, default 0.12, wireable (flt)
  - `decay` Decay: 0.05 … 5, default 1 x [log], wireable (flt)
  - `stiff` Stiffness: 0 … 10, default 1 x [curve 3], wireable (flt)
  - `det` Unison detune: 0 … 20, default 1 ct [curve 2], wireable (flt)
  - `release` Release: 0.01 … 5, default 0.2 s [curve 2], wireable (flt)
  - `pedal` Pedal: 0 … 1, default 0, wireable (flt)
- Menu description: A string struck by a felt hammer or plucked. It fades like a real one, and hitting it harder makes it brighter.
- Audio build source:
```js
build(n,R){const ks=['freq','gate','vel','hard','pos','decay','stiff','det','release','pedal'],ap={};
    if(MATHOK){/* how many values each input has: a note for each, and an input with one value counts for all of them */const W=R.copy||INZ.has('n'+n.id)?{}:Object.fromEntries(ks.slice(0,8).map(k=>[k,wdIn(n.id,k)]).filter(x=>x[1])),w=R.add(new AudioWorkletNode(ctx,'ps-string',{numberOfInputs:8,numberOfOutputs:1,outputChannelCount:[1],processorOptions:{w:W}}));const ins={};ks.slice(0,8).forEach((k,i)=>{(ins[k]=R.gain(1)).connect(w,0,i)});ks.forEach(k=>ap[k]=w.parameters.get(k));return{ap,ins,outs:{out:w},set(id,v){if(id==='how'||id==='wire')w.port.postMessage({[id]:v})},kill(){w.port.postMessage('__stop')}}}
    if(!ctx.createScriptProcessor)return{};
    const core=stringCore(ctx.sampleRate),mg=R.add(ctx.createChannelMerger(ks.length)),sp=R.add(ctx.createScriptProcessor(512,ks.length,1)),z=R.gain(0);ks.forEach((k,i)=>{const c=R.cs(0);c.connect(mg,0,i);ap[k]=c.offset});mg.connect(sp);sp.connect(z);z.connect(ctx.destination);
    sp.onaudioprocess=e=>core.render(e.outputBuffer.getChannelData(0),Object.fromEntries(ks.map((k,i)=>[k,e.inputBuffer.getChannelData(i)])),n.p.how,n.p.wire);return{ap,outs:{out:sp},kill(){sp.onaudioprocess=null}}}
```

### `timeline` — Timeline  (category: Signal, width 300px)
- Flags: audio build, picture build, own interface (11), once per value of Position (`EACH`), always worked out in sound unless Position is wired
- Inputs: `pos` Position (flt)
- Outputs: `v<id>` one per line, named after it (flt)
- Params (hidden while Position is wired):
  - `len` Length: 0.1 … 3600, default 30 s [log], wireable (flt)
  - `play` Play: menu: repeat / once (default once)
- Menu description: Draws how values change over time. Each line is an output. A wired Position reads the lines at that place.
- **On its own** it plays from the left to the right in Length seconds, then stays at the end (Once) or starts over (Repeat). Reset starts it over. Changing Length keeps the place. A jump glides over one block of 128 samples, so it never clicks.
- **With Position wired** a line is a curve: 0 reads it at the left, 1 at the right, and values outside stay at the ends. Position can be a number, a sound (the curve then shapes the wave) or a picture (each pixel is looked up in the shader). A diamond gives one value per value.

| Line from 0 to 10 and back | Position | Result |
|---|---|---|
| Linear, highest in the middle | 0.25 | 5 |
| same | 0.1, 0.25 and 0.9 in a diamond | 2, 5 and 2 |
| same | X of Coordinates | a picture that is brightest in the middle |

- A line's value is Min + (Max − Min) × height. Ease is a smooth step between two points, Constant holds a point's height until the next one.
- Source:
```js
timeline:{name:'Timeline',cat:'Signal',w:300,ui:LINEUI,sink:n=>!isDriven(n.id,'pos'),outs:[],params:[],dyn:its=>({ins:[['pos','Position','flt']],outs:its.map(l=>['v'+l.id,l.name,'flt']),params:[P('len','Length',0.1,3600,30,{log:1,u:'s',mod:1,k:'flt',when:(v,w)=>!w('pos')}),{...S('play','Play',['repeat','once'],'once'),when:(v,w)=>!w('pos')}]}),
  build(n,R){const wired=isDriven(n.id,'pos'),N=n.items.length,st=()=>({L:n.items.map(l=>({...l,pts:l.pts.map(p=>[...p])})),loop:n.p.play==='repeat'}),I={ins:{},outs:{},ap:{}},g=I.ins.pos=R.gain(1),say=x=>{if(!R.copy)LINEX.set(n.id,x)},x=LINEX.get(n.id)||0;let put,end;
    if(MATHOK){const w=R.add(new AudioWorkletNode(ctx,'ps-line',{numberOfInputs:1,numberOfOutputs:N,outputChannelCount:Array(N).fill(1),channelCount:1,channelCountMode:'explicit',channelInterpretation:'discrete',processorOptions:{st:{...st(),x},wired,say:!R.copy}}));g.connect(w);w.port.onmessage=e=>say(e.data);I.ap.len=w.parameters.get('len');n.items.forEach((l,j)=>w.connect(I.outs['v'+l.id]=R.gain(1),j));put=m=>w.port.postMessage(m);end=()=>{w.port.onmessage=null;w.port.postMessage('__stop')}}
    else if(ctx.createScriptProcessor){const c=R.cs(30),mg=R.add(ctx.createChannelMerger(2)),sp=R.add(ctx.createScriptProcessor(256,2,N)),z=R.gain(0),q={...st(),x,q:{}},o=R.add(ctx.createChannelSplitter(N));I.ap.len=c.offset;g.connect(mg,0,0);c.connect(mg,0,1);mg.connect(sp);sp.connect(o);sp.connect(z);z.connect(ctx.destination);n.items.forEach((l,j)=>o.connect(I.outs['v'+l.id]=R.gain(1),j));
      sp.onaudioprocess=e=>{const i=e.inputBuffer,v=j=>i.getChannelData(j)[0];lineRun(q,wired?i.getChannelData(0):null,v(1),n.items.map((_,j)=>j<N?e.outputBuffer.getChannelData(j):null),ctx.sampleRate);say(q.x)};put=m=>Object.assign(q,m);end=()=>{sp.onaudioprocess=null}}
    else return I;
    const S=LINEP.get(n.id)||new Set(),f=()=>put(st());LINEP.set(n.id,S);S.add(f);I.seek=x=>put({x});I.set=(id,v,init)=>{if(id==='play'&&!init){f();imgDirty=true}};I.kill=()=>{S.delete(f);end()};return I},
  /* a wired position can be a different one in every pixel, so the picture works the lines out itself. Without one it shows what the sound side plays */
  glsl(c){const o={},n=c.n,w=isDriven(n.id,'pos');n.items.forEach((l,j)=>lazy(o,n.id,'v'+l.id,'flt',()=>{if(!w)return c.k('outv'+l.id);const f=c.v('flt',c.in('pos','flt')).e,p=i=>c.stop(i,l.id);let e=`${p(0)}.y`;
      for(let i=1;i<l.pts.length;i++){const a=p(i-1),b=p(i);if(l.m==='constant'){e=c.v('flt',`(${f}<${b}.x?${e}:${b}.y)`).e;continue}const k=c.v('flt',`clamp((${f}-${a}.x)/max(${b}.x-${a}.x,1e-5),0.,1.)`).e;e=c.v('flt',`mix(${e},${b}.y,${l.m==='ease'?`(${k}*${k}*(3.-2.*${k}))`:k})`).e}
      return`mix(${p(0)}.z,${p(0)}.w,${e})`}));return o}},
```
- The maths, shared by the worklet `ps-line` and the fallback without worklets:
```js

/* Timeline: how high a line is at a place. P = [[place, height], …] in order, both 0 to 1 */
function lineAt(P,m,x){let i=P.length-1;if(x<P[0][0])return P[0][1];while(P[i][0]>x)i--;const a=P[i],b=P[i+1];if(!b||m==='constant')return a[1];let k=(x-a[0])/Math.max(b[0]-a[0],1e-9);if(m==='ease')k*=k*(3-2*k);return a[1]+(b[1]-a[1])*k}
/* one block of every line. X: the wired position, or null to play on by itself. Without it, a block glides from where the last one ended, so a jump never clicks */
function lineRun(st,X,len,Y,sr){const n=Y[0].length,val=(l,x)=>l.lo+(l.hi-l.lo)*lineAt(l.pts,l.m,x);
  if(X){st.L.forEach((l,j)=>{const y=Y[j];if(y)for(let k=0;k<n;k++)y[k]=X[k]<0&&X[k]>-1e-20?X[k]:val(l,Math.max(0,Math.min(1,X[k])))});st.x=Math.max(0,Math.min(1,X[n-1]));return}

  let x=st.x+n/(Math.max(len,.01)*sr);if(x>=1)x=st.loop?x%1:1;st.x=x;
  st.L.forEach((l,j)=>{const y=Y[j],b=val(l,x),a=st.q[l.id]??b;st.q[l.id]=b;if(y)for(let k=0;k<n;k++)y[k]=a+(b-a)*(k+1)/n})}
/* one block of a Piano Roll. st.L: its rows from the top, {f: its number, on: [[start, end], …] in steps}, st.steps: how many steps, st.x: how far it has played (0 to 1), dur: seconds for one round, X: the wired position or null.
   F and G get the numbers and the gates: channel 0 is the note that started last, 1 and up are the rows. In F a place may be missing. With st.quiet a row without a note has no number, so a pitch made from it is silent */
function rollRun(st,X,dur,F,G,sr){const n=G[0].length,N=st.steps,J=st.L.length;for(const y of G)y.fill(0);
  if(X){for(let k=0;k<n;k++){if(X[k]<0&&X[k]>-1e-20)continue;const q=Math.max(0,Math.min(1,X[k]))*N+1e-4;for(let j=0;j<J;j++)for(const o of st.L[j].on)if(q>=o[0]&&q<o[1]){G[j+1][k]=1;break}}st.x=Math.max(0,Math.min(1,X[n-1]))}
  else{const d=N/(Math.max(dur,.01)*sr);let q=st.x*N,k=0;while(k<n){const m=Math.min(n,k+Math.max(1,Math.ceil((N-q)/d-1e-6)));for(let j=0;j<J;j++)for(const o of st.L[j].on){const a=Math.max(k,k+Math.ceil((o[0]-q)/d-1e-6)),b=Math.min(m,k+Math.ceil((o[1]-q)/d-1e-6));if(b>a)G[j+1].fill(1,a,b)}q+=(m-k)*d;if(q>=N-1e-6*d)q=Math.max(0,q-N);k=m}st.x=q/N}
  const was=st.was;for(let k=0;k<n;k++){let hit=false;for(let j=J-1;j>=0;j--){const g=G[j+1][k];if(g&&!was[j]){st.nw=j;hit=true}was[j]=g}const j=Math.min(st.nw,J-1);G[0][k]=hit?0:G[j+1][k];F[0][k]=st.L[j].f}
  for(let j=0;j<J;j++){const y=F[j+1],f=st.L[j].f;if(!y)continue;if(st.quiet){const g=G[j+1];for(let k=0;k<n;k++)y[k]=g[k]?f:-1e-30}else y.fill(f)}}
```
- The worklet:
```js
class Ln extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'len',defaultValue:30}]}
constructor(o){super();const p=o.processorOptions;this.st={...p.st,q:{}};this.wired=p.wired;this.say=p.say;this.k=0;this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else Object.assign(this.st,e.data)}}
process(i,o,p){const st=this.st,was=st.x;lineRun(st,this.wired?i[0][0]||Z0:null,p.len[0],o.map(y=>y[0]),sampleRate);if(this.say&&++this.k%8===0&&st.x!==this.was)this.port.postMessage(this.was=st.x);return this.on}}
registerProcessor('ps-line',Ln);
```
- The interface:
```js
/* Timeline: n.items has one entry per line: {id, name, lo, hi, m: linear, ease or constant, pts}. LSEL: the line and point being edited, LINEX: how far each one has played (0 to 1), LINEP: tells its running copies about an edit. A Piano Roll uses the last two as well */
const LSEL=new Map(),LINEX=new Map(),LINEP=new Map(),LMAX=16,newLine=id=>({id,name:'Line '+id,lo:0,hi:1,m:'ease',pts:[[0,0],[1,1]]});
const LF={lo:{id:'lo',label:'Min',min:-10,max:10,v:0,sym:1,curve:2},hi:{id:'hi',label:'Max',min:-10,max:10,v:1,sym:1,curve:2},pt:{id:'pt',label:'Time',min:0,max:1,v:0},pv:{id:'pv',label:'Value',min:0,max:1,v:0}};
const mmss=t=>{t=+t.toFixed(2);const m=Math.floor(t/60),r=+(t-m*60).toFixed(2);return m+':'+(r<10?'0':'')+r};
const LINEUI={html:()=>`<div class="tls"></div><canvas class="tl" tabindex="0" role="application" aria-label="Lines over time"></canvas><div class="rbt"><button type="button" data-r="add" title="Add a point" aria-label="Add a point">+</button><button type="button" data-r="rm" title="Remove the picked point" aria-label="Remove the picked point">−</button><select aria-label="Interpolation">${['linear','ease','constant'].map(m=>`<option value="${m}">${LBL[m]||m}</option>`).join('')}</select></div><div class="tlf">${Object.values(LF).map(p=>`<div class="fld" data-p="${p.id}"><b></b><span>${p.label}</span><em></em></div>`).join('')}</div>`,
  mount(el,n){const cv=el.querySelector('.tl'),g=cv.getContext('2d'),I=inst.get(n.id),tabs=el.querySelector('.tls'),sel=el.querySelector('select'),TOP=16,PAD=9;if(!LSEL.has(n.id))LSEL.set(n.id,{l:n.items[0].id,p:0});const Q=LSEL.get(n.id);let last=null,seen='';
    const line=()=>n.items.find(l=>l.id===Q.l)||n.items[0],pt=()=>line().pts[Q.p=clamp(Q.p,0,line().pts.length-1)],wired=()=>isDriven(n.id,'pos'),secs=()=>wired()||isDriven(n.id,'len')?0:+n.p.len;
    const W=()=>cv.clientWidth,H=()=>cv.clientHeight,px=x=>PAD+x*(W()-2*PAD),py=y=>TOP+7+(1-y)*(H()-TOP-14),color=l=>numHue(n.items.indexOf(l)),at=(l,x)=>lineAt(l.pts,l.m,x);
    const show=()=>{const l=line(),p=pt(),t=secs(),put=(id,w,v)=>{const f=el.querySelector(`[data-p=${id}]`);f.querySelector('b').style.width=clamp(w,0,1)*100+'%';f.querySelector('em').textContent=v};
      put('lo',toT(LF.lo,l.lo),fmt(l.lo));put('hi',toT(LF.hi,l.hi),fmt(l.hi));put('pt',p[0],t?mmss(p[0]*t):fmt(p[0]));put('pv',p[1],fmt(l.lo+(l.hi-l.lo)*p[1]));sel.value=l.m;
      el.querySelector('[data-r=rm]').disabled=l.pts.length<2;el.querySelector('[data-r=add]').disabled=l.pts.length>31;
      tabs.innerHTML=n.items.map(q=>`<button type="button" data-l="${q.id}" class="${q===l?'on':''}" style="--k:${color(q)}" aria-pressed="${q===l}">${esc(q.name)}</button>`).join('')+(n.items.length>1?'<button type="button" data-l="rm" title="Remove this line" aria-label="Remove this line">×</button>':'')+(n.items.length<LMAX?'<button type="button" data-l="add" title="Add a line" aria-label="Add a line">+</button>':'')};
    const paint=()=>{seen='';show()},edit=shape=>{LINEP.get(n.id)?.forEach(f=>f());if(shape)imgDirty=true;paint()};
    const add=(x,y)=>{const l=line();if(l.pts.length>31)return false;pushUndo();const p=[x,y??at(l,x)];let i=l.pts.findIndex(q=>q[0]>x);if(i<0)i=l.pts.length;l.pts.splice(i,0,p);Q.p=i;edit(1);return true};
    const cut=()=>{const l=line();if(l.pts.length<2)return;pushUndo();l.pts.splice(Q.p,1);Q.p=Math.max(0,Q.p-1);edit(1);commit()};
    const move=(x,y)=>{const P=line().pts,p=pt();p[0]=clamp(x,P[Q.p-1]?.[0]??0,P[Q.p+1]?.[0]??1);p[1]=clamp(y,0,1);edit()};
    const seek=x=>{x=clamp(x,0,1);LINEX.set(n.id,x);I.seek?.(x)};
    const spot=e=>{const r=cv.getBoundingClientRect(),X=(e.clientX-r.left)/r.width*W(),Y=(e.clientY-r.top)/r.height*H();return{X,Y,x:clamp((X-PAD)/(W()-2*PAD),0,1),y:clamp(1-(Y-TOP-7)/(H()-TOP-14),0,1),near:clamp(9/V().z,3,14)}};
    cv.addEventListener('pointerdown',e=>{if(e.button||peekKey(e))return;cv.focus({preventScroll:true});const s=spot(e);
      if(s.Y<TOP){if(!wired()){seek(s.x);D={move(ev){seek(spot(ev).x)},up(){}}}return}
      const dist=l=>{let d=1e9;for(let k=-4;k<=4;k++){const X=s.X+k*s.near/4,x=clamp((X-PAD)/(W()-2*PAD),0,1);d=Math.min(d,Math.hypot(px(x)-s.X,py(at(l,x))-s.Y))}return d},hit=l=>{let b=-1,d=s.near;l.pts.forEach((p,i)=>{const q=Math.hypot(px(p[0])-s.X,py(p[1])-s.Y);if(q<=d){d=q;b=i}});return b};
      const L=[line(),...n.items.filter(l=>l!==line())];let l=L.find(l=>hit(l)>=0),made=false;
      if(e.ctrlKey||e.metaKey){if(!add(s.x,s.y))return;made=true}
      else if(l){Q.l=l.id;Q.p=hit(l);paint()}
      else{l=L.find(l=>dist(l)<=s.near);if(!l)return;if(l!==line()){Q.l=l.id;Q.p=0;paint();return}if(!add(s.x))return;made=true;last={t:performance.now(),p:pt()}}
      const p0=[...pt()],c0=[e.clientX,e.clientY];let mv=false;
      D={move(ev){if(!mv&&Math.hypot(ev.clientX-c0[0],ev.clientY-c0[1])<3)return;if(!mv){mv=true;last=null;if(!made)pushUndo()}const r=cv.getBoundingClientRect(),k=ev.shiftKey?.1:1;move(p0[0]+(ev.clientX-c0[0])/r.width*W()/(W()-2*PAD)*k,p0[1]-(ev.clientY-c0[1])/r.height*H()/(H()-TOP-14)*k)},up(){if(mv||made)commit()}}});
    /* the first click of a double click may have put a point on the line: take it back */
    cv.addEventListener('dblclick',e=>{e.stopPropagation();if(last&&performance.now()-last.t<700&&line().pts.includes(last.p)&&line().pts.length>1){line().pts.splice(line().pts.indexOf(last.p),1);U.pop();edit(1);commit()}last=null;if(spot(e).Y>=TOP)zoomTo(n.id,el)});
    cv.addEventListener('contextmenu',e=>{if(e.ctrlKey){e.preventDefault();e.stopPropagation()}});
    cv.addEventListener('keydown',e=>{const d={ArrowLeft:[-1,0],ArrowRight:[1,0],ArrowUp:[0,1],ArrowDown:[0,-1]}[e.key];if(e.metaKey||e.ctrlKey||e.altKey)return;if(d){const k=e.shiftKey?.001:.01,p=pt();pushUndo();move(p[0]+d[0]*k,p[1]+d[1]*k);commit()}else if(['Delete','Backspace','x'].includes(e.key))cut();else if(e.key==='Escape'&&ZOOMED?.id===n.id)zoomTo(n.id,el);else return;e.preventDefault();e.stopPropagation()});
    tabs.addEventListener('click',e=>{const k=e.target.dataset.l;if(!k)return;if(k==='add'){pushUndo();const id=1+Math.max(...n.items.map(l=>l.id));n.items.push(newLine(id));Object.assign(Q,{l:id,p:0});rebuildNode(n);refresh();commit()}
      else if(k==='rm'){pushUndo();const l=line();G.links.filter(q=>q.from.n===n.id&&q.from.s==='v'+l.id).forEach(rmLink);n.items=n.items.filter(q=>q!==l);Object.assign(Q,{l:n.items[0].id,p:0});rebuildNode(n);refresh();commit()}else{Q.l=+k;Q.p=0;paint()}});
    el.querySelector('.rbt').addEventListener('click',e=>{const k=e.target.dataset.r;if(k==='rm')cut();else if(k==='add'){const P=line().pts,i=Q.p,a=P[i][0],b=P[i+1]?.[0]??(a<1?1:P[i-1]?.[0]??0);if(add((a+b)/2))commit()}});
    sel.addEventListener('change',()=>{pushUndo();line().m=sel.value;edit(1);commit();sel.blur()});
    el.querySelector('.tlf').addEventListener('pointerdown',e=>{const f=e.target.closest('.fld');if(!f||e.button||e.target.closest('input'))return;const id=f.dataset.p,p=LF[id],l=line(),pp=pt(),t=secs()||1,c0=e.clientX,w=f.getBoundingClientRect().width,v0=id==='pt'?pp[0]:id==='pv'?pp[1]:toT(p,l[id]);let mv=false;
      const to=v=>id==='pt'?move(v,pp[1]):id==='pv'?move(pp[0],v):(l[id]=toV(p,clamp(v,0,1)),edit());
      D={move(ev){if(!mv&&Math.abs(ev.clientX-c0)<3)return;if(!mv){mv=true;pushUndo()}to(v0+(ev.clientX-c0)/w*(ev.shiftKey?.1:1))},
        up(ev){if(mv)commit();else if(!ev.cancel){const now=id==='pt'?pp[0]*t:id==='pv'?l.lo+(l.hi-l.lo)*pp[1]:l[id];editField(f,{id:n.id,p:{[id]:now}},{ap:{},set:(_,v)=>{id==='pt'?move(v/t,pp[1]):id==='pv'?move(pp[0],l.hi===l.lo?pp[1]:(v-l.lo)/(l.hi-l.lo)):(l[id]=v,edit());setTimeout(paint)}},p)}}}});
    I.draw=()=>{const w=W(),h=H();if(!w||!h)return;const k=Math.min(dpr*Math.max(1,Math.ceil(V().z*2)/2),4096/w),t=secs(),x=n.mute?-1:LINEX.get(n.id)??0,key=[w,h,k,t,Math.round(px(x)*k),wired(),cv.width].join();if(key===seen)return;if(cv.width!==Math.round(w*k)||cv.height!==Math.round(h*k)){cv.width=Math.round(w*k);cv.height=Math.round(h*k)}if(!seen||t!==I.wasT){I.wasT=t;show()}
      g.setTransform(k,0,0,k,0,0);g.fillStyle='#15171a';g.fillRect(0,0,w,h);g.fillStyle='#24272c';g.fillRect(0,0,w,TOP);g.font='10px system-ui,sans-serif';g.textBaseline='middle';g.lineWidth=1;
      const span=t||1,room=span*52/(w-2*PAD),step=[.05,.1,.2,.25,.5,1,2,5,10,15,30,60,120,300,600,1200].find(q=>q>=room)||1800;
      for(let q=0;q<=span+1e-6;q+=step){const X=px(q/span);g.strokeStyle='#ffffff14';g.beginPath();g.moveTo(X,TOP);g.lineTo(X,h);g.stroke();const s=t?mmss(q):String(+q.toFixed(2)),m=g.measureText(s).width;g.fillStyle='#a5abb4';g.fillText(s,clamp(X-m/2,2,w-m-2),TOP/2)}
      for(const q of[0,.5,1]){g.strokeStyle='#ffffff14';g.beginPath();g.moveTo(PAD,py(q));g.lineTo(w-PAD,py(q));g.stroke()}
      const cur=line();for(const l of[...n.items.filter(l=>l!==cur),cur]){g.globalAlpha=l===cur?1:.5;g.strokeStyle=color(l);g.lineWidth=l===cur?2:1.5;g.lineJoin='round';g.beginPath();g.moveTo(px(0),py(at(l,0)));l.pts.forEach((p,i)=>{const X=px(p[0]),o=l.pts[i-1];if(o&&l.m==='constant')g.lineTo(X,py(o[1]));else if(o&&l.m==='ease')for(let q=1;q<24;q++){const u=o[0]+(p[0]-o[0])*q/24;g.lineTo(px(u),py(at(l,u)))}g.lineTo(X,py(p[1]))});g.lineTo(px(1),py(at(l,1)));g.stroke()}
      g.globalAlpha=1;cur.pts.forEach((p,i)=>{g.beginPath();g.arc(px(p[0]),py(p[1]),i===Q.p?4.5:3.5,0,7);g.fillStyle=i===Q.p?'#fff':color(cur);g.fill();g.lineWidth=1.5;g.strokeStyle='#15171a';g.stroke()});
      if(x>=0){const X=px(x);g.strokeStyle=g.fillStyle='#ff7a45';g.lineWidth=1;g.beginPath();g.moveTo(X,TOP-3);g.lineTo(X,h);g.stroke();g.beginPath();g.moveTo(X-5,3);g.lineTo(X+5,3);g.lineTo(X+5,9);g.lineTo(X,TOP-1);g.lineTo(X-5,9);g.fill()}
      seen=[w,h,k,t,Math.round(px(x)*k),wired(),cv.width].join()};
    el.closest('.node')?.querySelectorAll('.row.o>span').forEach((q,i)=>q.style.color=numHue(i));show()}};
```

### `roll` — Piano Roll  (category: Signal, width 440px)
- Flags: audio build, own interface (11), always worked out in sound unless Position is wired
- Inputs: `pos` Position (flt)
- Outputs: `row` Row and `gate` Gate (flt, diamonds with one value per row, the top row first)
- Params (BPM and Steps per beat are hidden while Position is wired):
  - `steps` Steps: 1 … 64, default 16 [integer]
  - `bpm` BPM: 20 … 300, default 120, wireable (flt)
  - `spb` Steps per beat: 1 … 8, default 4 [integer], wireable (flt)
- Menu description: Plays the notes drawn on its grid, over and over. Gate is on while a row has a note, and Row goes from 0 for the lowest row to 1 for the highest. A wired Position plays the notes at that place.
- A new one has 8 rows. It starts over at the end. One round takes Steps / (BPM / 60 × Steps per beat) seconds, exact to the sample. Reset starts it over.
- **Row** is a row's height: 0 for the lowest, 1 for the highest, the others evenly in between.
- **One instrument, many pitches:** Row goes through Quantize into the instrument's Frequency, and Gate into its Gate. When there are as many rows as the scale has notes in that range (scale notes × Octaves + 1, so 8 for one octave of Major), each row is the next note of the scale. Notes at the same time make a chord. **A different instrument on every row:** Gate goes into a Number, and a click on a value there gives it an output for a Drum, a Sound File or anything else with a Gate.
- A row's gate is 1 from the start of a note to its end. A note that touches the next one, also around the end of the grid, ends an eighth of a step early, so both are heard.
- Channel 0 is the note that started last (the highest one of a chord). Clicking Row or Gate makes it a circle that carries only that.
- Without a wire on Gate, rows that have no note send no number (`NIL`). Quantize passes that on, so an Oscillator is quiet between notes (`quietly`).
- With Position wired, 0 is the start of the first step and 1 the end of the last. A picture reads what is playing, like any other sound value.
- Source:
```js
/* one block of a Piano Roll. st.L: its rows from the top, {f: its number, on: [[start, end], …] in steps}, st.steps: how many steps, st.x: how far it has played (0 to 1), dur: seconds for one round, X: the wired position or null.
   F and G get the numbers and the gates: channel 0 is the note that started last, 1 and up are the rows. In F a place may be missing. With st.quiet a row without a note has no number, so a pitch made from it is silent */
function rollRun(st,X,dur,F,G,sr){const n=G[0].length,N=st.steps,J=st.L.length;for(const y of G)y.fill(0);
  if(X){for(let k=0;k<n;k++){if(X[k]<0&&X[k]>-1e-20)continue;const q=Math.max(0,Math.min(1,X[k]))*N+1e-4;for(let j=0;j<J;j++)for(const o of st.L[j].on)if(q>=o[0]&&q<o[1]){G[j+1][k]=1;break}}st.x=Math.max(0,Math.min(1,X[n-1]))}
  else{const d=N/(Math.max(dur,.01)*sr);let q=st.x*N,k=0;while(k<n){const m=Math.min(n,k+Math.max(1,Math.ceil((N-q)/d-1e-6)));for(let j=0;j<J;j++)for(const o of st.L[j].on){const a=Math.max(k,k+Math.ceil((o[0]-q)/d-1e-6)),b=Math.min(m,k+Math.ceil((o[1]-q)/d-1e-6));if(b>a)G[j+1].fill(1,a,b)}q+=(m-k)*d;if(q>=N-1e-6*d)q=Math.max(0,q-N);k=m}st.x=q/N}
  const was=st.was;for(let k=0;k<n;k++){let hit=false;for(let j=J-1;j>=0;j--){const g=G[j+1][k];if(g&&!was[j]){st.nw=j;hit=true}was[j]=g}const j=Math.min(st.nw,J-1);G[0][k]=hit?0:G[j+1][k];F[0][k]=st.L[j].f}
  for(let j=0;j<J;j++){const y=F[j+1],f=st.L[j].f;if(!y)continue;if(st.quiet){const g=G[j+1];for(let k=0;k<n;k++)y[k]=g[k]?f:-1e-30}else y.fill(f)}}
/* the processor */
class Rl extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'bpm',defaultValue:120},{name:'spb',defaultValue:4}]}
constructor(o){super();const p=o.processorOptions;this.st={...p.st,was:[],nw:0};this.wired=p.wired;this.say=p.say;this.k=0;this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else Object.assign(this.st,e.data)}}
process(i,o,p){const st=this.st;rollRun(st,this.wired?i[0][0]||Z0:null,st.steps*60/(Math.max(p.bpm[0],1)*Math.max(p.spb[0],.01)),o[0],o[1],sampleRate);if(this.say&&++this.k%8===0&&st.x!==this.was)this.port.postMessage(this.was=st.x);return this.on}}
registerProcessor('ps-roll',Rl);
/* Piano Roll: n.items has one entry per row, from the top: {name (only if it was renamed), on: [[start, length], …] in steps, in order} */
roll:{name:'Piano Roll',cat:'Signal',w:440,ui:ROLLUI,sink:n=>!isDriven(n.id,'pos'),ins:[['pos','Position','flt']],outs:[['row','Row','flt'],['gate','Gate','flt']],
  params:[P('steps','Steps',1,64,16,{int:1,u:'int'}),P('bpm','BPM',20,300,120,{mod:1,k:'flt',when:(v,w)=>!w('pos')}),P('spb','Steps per beat',1,8,4,{int:1,u:'int',mod:1,k:'flt',when:(v,w)=>!w('pos')})],
  build(n,R){const wired=isDriven(n.id,'pos'),J=n.items.length,quiet=quietly(n),I={ksig:quiet,ins:{},outs:{},ap:{}},g=I.ins.pos=R.gain(1),say=x=>{if(!R.copy)LINEX.set(n.id,x)},x=LINEX.get(n.id)||0;let put,end;
    const st=()=>({steps:rollN(n),quiet,L:n.items.map((l,j)=>({f:J>1?(J-1-j)/(J-1):0,on:rollOn(l,rollN(n))}))});
    if(MATHOK){const w=R.add(new AudioWorkletNode(ctx,'ps-roll',{numberOfInputs:1,numberOfOutputs:2,outputChannelCount:[J+1,J+1],channelCount:1,channelCountMode:'explicit',channelInterpretation:'discrete',processorOptions:{st:{...st(),x},wired,say:!R.copy}}));g.connect(w);w.port.onmessage=e=>say(e.data);for(const k of['bpm','spb'])I.ap[k]=w.parameters.get(k);
      w.connect(I.outs.row=R.gain(1),0);w.connect(I.outs.gate=R.gain(1),1);put=m=>w.port.postMessage(m);end=()=>{w.port.onmessage=null;w.port.postMessage('__stop')}}
    else if(ctx.createScriptProcessor){const cs=['bpm','spb'].map((k,j)=>{const c=R.cs([120,4][j]);I.ap[k]=c.offset;return c}),mg=R.add(ctx.createChannelMerger(3)),sp=R.add(ctx.createScriptProcessor(256,3,J+2)),z=R.gain(0),q={...st(),x,was:[],nw:0},F=I.outs.row=R.add(ctx.createChannelMerger(J+1)),G=I.outs.gate=R.add(ctx.createChannelMerger(J+1)),hz=n.items.map((_,j)=>{const c=R.cs(0);c.connect(F,0,j+1);return c.offset});
      g.connect(mg,0,0);cs.forEach((c,j)=>c.connect(mg,0,j+1));mg.connect(sp);sp.connect(z);z.connect(ctx.destination);const s=R.add(ctx.createChannelSplitter(32));sp.connect(s);for(let j=0;j<=J;j++)s.connect(G,j,j);s.connect(F,J+1,0);
      sp.onaudioprocess=e=>{const i=e.inputBuffer,o=e.outputBuffer,v=j=>i.getChannelData(j)[0],Y=Array.from({length:J+1},(_,j)=>o.getChannelData(j));rollRun(q,wired?i.getChannelData(0):null,q.steps*60/(Math.max(v(1),1)*Math.max(v(2),.01)),[o.getChannelData(J+1)],Y,ctx.sampleRate);hz.forEach((p,j)=>p.value=quiet&&!Y[j+1].includes(1)?NIL:q.L[j].f);say(q.x)};put=m=>Object.assign(q,m);end=()=>{sp.onaudioprocess=null}}
    else return I;
    const S=LINEP.get(n.id)||new Set(),f=()=>put(st());LINEP.set(n.id,S);S.add(f);I.seek=x=>put({x});I.set=(id,v,init)=>{if(!init&&id==='steps')f()};I.kill=()=>{S.delete(f);end()};return I}},
/* what a row of a Piano Roll plays, found by following its wires. ahead: the first answer f gives for a socket that value ch of an output reaches (0: a wire with that value alone). With math it also looks past Math.
   rowPlays: the note a Quantize after Row makes of it, or else the node that makes a sound and has the row's gate to itself */
const ahead=(id,s,ch,f,math,k=0)=>{if(k>20)return'';for(const l of G.links){if(l.from.n!==id||l.from.s!==s)continue;const t=node(l.to.n),q=l.to.s;if(!t||t.mute)continue;let r=f(t,q,ch);const go=(a,b,c=ch)=>{if(!r)r=ahead(a,b,c,f,math,k+1)};
    if(t.type==='reroute')go(t.id,'out');else if(t.type==='group')go(G.nodes.find(x=>x.type==='gin'&&x.g===t.id)?.id,q);else if(t.type==='gout')go(t.g,q);else if(t.type==='math'&&math)go(t.id,'value');
    else if(t.type==='number'){for(const p of t.picks||[]){const w=numSlot(t,p);if(w&&w[0]===q&&w[1]===ch)go(t.id,'v'+p,0)}if(!t.items?.length)go(t.id,'value')}
    if(r)return r}return''};
const rowPlays=(n,i)=>{const J=n.items.length,v=Math.fround(J>1?(J-1-i)/(J-1):0);
  return ahead(n.id,'row',i+1,(t,q)=>{if(t.type!=='quant'||q!=='value')return'';const m=qcalc(SCALES[t.p.scale]||SCALES.major,Math.max(0,NOTES.indexOf(t.p.root)),fixedNum(t,'oct'),fixedNum(t,'range'),v);return isFinite(m)?NOTES[m%12]+(Math.floor(m/12)-1):''})
    ||ahead(n.id,'gate',i+1,(t,q,ch)=>!ch&&[...insOf(t),...paramsOf(t).map(p=>[p.id,p.label])].some(([s,name])=>s===q&&name==='Gate')&&outsOf(t).some(o=>o[2]==='sig')?ttl({...t,hid:1}):'',true)};
/* Piano Roll. rowName: its own name, or else what it plays, or else its place, counted from 0 like the values in a Number. rollOn: where its notes start and end. A note that touches the next one ends an eighth of a step early, so both are heard */
const RMAX=24,newRows=()=>Array.from({length:8},()=>({on:[]})),rowName=(n,l)=>{const i=n.items.indexOf(l);return l.name||rowPlays(n,i)||String(i)},rollN=n=>clamp(Math.round(+n.p.steps)||16,1,64);
const rollOn=(l,N)=>{const L=l.on.filter(o=>o[0]<N);return L.map(([s,w],i)=>{const e=Math.min(N,s+w),next=i+1<L.length?L[i+1][0]:L[0][0]+N;return[s,next-e<.125?e-.125:e]})};
const ROLLUI={html:n=>'<div class="stb" title="Drag to move the playhead"><canvas></canvas><i></i></div>'+n.items.map(l=>`<div class="rrw"><span>${esc(rowName(n,l))}</span><canvas class="stp" tabindex="0" role="application" aria-label="Notes of ${esc(rowName(n,l))}"></canvas></div>`).join('')+'<div class="rse" tabindex="0" role="slider" aria-label="Rows" title="Drag for more or fewer rows"></div><div class="rbt"><button type="button" data-r="clear">Clear</button></div>',
  mount(el,n){const I=inst.get(n.id),bar=el.querySelector('.stb'),[B,ph]=bar.children,strip=el.querySelector('.rse');let seen='',lit=[],cx=0;
    const N=()=>rollN(n),beat=()=>isDriven(n.id,'spb')?4:clamp(Math.round(+n.p.spb)||4,1,8),wired=()=>isDriven(n.id,'pos');
    const R=[...el.querySelectorAll('.rrw')].map((row,j)=>({row,l:n.items[j],cv:row.querySelector('canvas'),sp:row.querySelector('span')}));ph.style.height=18+R.length*20+'px';
    strip.setAttribute('aria-valuemin',1);strip.setAttribute('aria-valuemax',RMAX);strip.setAttribute('aria-valuenow',R.length);
    /* names follow the wires and the settings of what they lead to, so they are looked up again four times a second */
    let next=0;const names=()=>{if(next>performance.now())return;next=performance.now()+250;R.forEach(({l,cv,sp})=>{const t=rowName(n,l);if(sp.textContent!==t){sp.textContent=sp.title=t;cv.setAttribute('aria-label','Notes of '+t)}})};
    /* a double click on a name gives the row one of its own, and an empty one takes it away */
    R.forEach(({l,sp})=>{sp.addEventListener('dblclick',e=>{e.stopPropagation();const inp=document.createElement('input'),own=rowName(n,l);inp.className='ren';inp.value=own;inp.setAttribute('aria-label','Row name');sp.replaceWith(inp);inp.focus();inp.select();let done=false;
      const end=ok=>{if(done)return;done=true;const v=inp.value.trim().slice(0,30);inp.replaceWith(sp);if(!ok||v===own||!v&&!l.name)return;pushUndo();delete l.name;if(v&&v!==rowName(n,l))l.name=v;next=0;names();commit()};
      inp.addEventListener('keydown',ev=>{ev.stopPropagation();if(ev.key==='Enter')end(true);else if(ev.key==='Escape')end(false)});inp.addEventListener('blur',()=>end(true))})});
    const edit=()=>{seen='';LINEP.get(n.id)?.forEach(f=>f());imgDirty=true},at=(cv,x)=>{const r=cv.getBoundingClientRect();return(x-r.left)/r.width},pos=(cv,x)=>clamp(at(cv,x),0,.99999)*N();
    const find=(l,q)=>l.on.find(o=>q>=o[0]&&q<o[0]+o[1]),edge=(cv,o,q)=>{const p=cv.getBoundingClientRect().width/N(),w=Math.min(o[1],N()-o[0])*p;return(o[0]+Math.min(o[1],N()-o[0])-q)*p<Math.min(8,w*.35)},cut=(l,o)=>{l.on=l.on.filter(x=>x!==o);edit()};
    /* puts a note into a row. The ones it lands on make room: they are cut short, or go if it starts before them */
    const lay=(l,o)=>{const a=o[0],b=a+o[1];l.on=[...l.on.flatMap(([s,w])=>s>=b||s+w<=a?[[s,w]]:s<a?[[s,a-s]]:[]),o].sort((p,q)=>p[0]-q[0]);edit()};
    const fresh=(l,q)=>{const s=Math.max(Math.floor(q),...l.on.filter(o=>o[0]<=q).map(o=>o[0]+o[1])),next=Math.min(N(),...l.on.filter(o=>o[0]>s).map(o=>o[0])),o=[s,Math.min(1,next-s)];lay(l,o);return o};
    const rowAt=(y,j)=>{const k=R.findIndex(r=>{const b=r.row.getBoundingClientRect();return y>=b.top&&y<b.bottom});return k>=0?k:y<R[0].row.getBoundingClientRect().top?0:y>=R.at(-1).row.getBoundingClientRect().bottom?R.length-1:j};
    let downs=[];
    R.forEach(({l,cv},j0)=>{cv.addEventListener('pointerdown',e=>{if(e.button===1||peekKey(e))return;cv.focus({preventScroll:true});const q0=pos(cv,e.clientX),hit=find(l,q0);cx=Math.floor(q0);
        if(e.button===2||e.ctrlKey){let did=false;const wipe=(x,y)=>{const r=R[rowAt(y,j0)],o=find(r.l,pos(r.cv,x));if(o){if(!did){did=true;pushUndo()}cut(r.l,o)}};let was=[e.clientX,e.clientY];wipe(...was);D={move(ev){const m=Math.ceil(Math.hypot(ev.clientX-was[0],ev.clientY-was[1])/4)||1;for(let k=1;k<=m;k++)wipe(was[0]+(ev.clientX-was[0])*k/m,was[1]+(ev.clientY-was[1])*k/m);was=[ev.clientX,ev.clientY]},up(){if(did)commit()}};return}
        downs=[...downs.slice(-1),!!hit];let did=false;if(!hit){pushUndo();did=true}const o=hit||fresh(l,q0),[s0,w0]=o,size=!hit||edge(cv,o,q0),keep=R.map(r=>r.l.on.filter(x=>x!==o).map(x=>[...x]));let mv=false;
        D={move(ev){if(!mv&&Math.hypot(ev.clientX-e.clientX,ev.clientY-e.clientY)<3)return;if(!did){pushUndo();did=true}mv=true;const g=ev.shiftKey?.25:1,d=Math.round((at(cv,ev.clientX)*N()-q0)/g)*g,j=size?j0:rowAt(ev.clientY,j0);R.forEach((r,k)=>r.l.on=keep[k].map(x=>[...x]));
            lay(R[j].l,size?[s0,clamp(w0+d,Math.min(g,w0),N()-s0)]:[clamp(s0+d,0,Math.max(0,N()-w0)),w0])},up(){if(did)commit()}}});
      cv.addEventListener('pointermove',e=>{if(D)return;const q=pos(cv,e.clientX),o=find(l,q);cv.style.cursor=o?edge(cv,o,q)?'ew-resize':'grab':''});
      /* a double click deletes a note, but not one that its first click has just made */
      cv.addEventListener('dblclick',e=>{e.stopPropagation();const o=find(l,pos(cv,e.clientX));if(downs[0]&&o){pushUndo();cut(l,o);commit()}downs=[]});
      cv.addEventListener('contextmenu',e=>{e.preventDefault();e.stopPropagation()});cv.addEventListener('focus',()=>seen='');cv.addEventListener('blur',()=>seen='');
      cv.addEventListener('keydown',e=>{if(e.metaKey||e.ctrlKey||e.altKey)return;const k=e.key,side={ArrowLeft:-1,ArrowRight:1}[k],o=find(l,cx=Math.min(cx,N()-1));if(side&&e.shiftKey){if(o&&o[1]+side>0&&o[0]+o[1]+side<=N()){pushUndo();cut(l,o);lay(l,[o[0],o[1]+side]);commit()}}else if(side){cx=(cx+side+N())%N();seen=''}else if(k==='ArrowUp'||k==='ArrowDown')R[j0+(k==='ArrowUp'?-1:1)]?.cv.focus({preventScroll:true});
        else if(k===' '||k==='Enter'){pushUndo();if(o)cut(l,o);else fresh(l,cx);commit()}else if(k==='Delete'||k==='Backspace'){if(o){pushUndo();cut(l,o);commit()}}else if(k==='Escape'&&ZOOMED?.id===n.id)zoomTo(n.id,el);else return;e.preventDefault();e.stopPropagation()})});
    const seek=e=>{const x=clamp(at(B,e.clientX),0,.99999);LINEX.set(n.id,x);I.seek?.(x)};
    bar.addEventListener('pointerdown',e=>{if(e.button||wired())return;e.preventDefault();seek(e);D={move:seek,up(){}}});
    bar.addEventListener('dblclick',e=>{e.stopPropagation();zoomTo(n.id,el)});
    el.querySelector('[data-r=clear]').addEventListener('click',()=>{if(!n.items.some(l=>l.on.length))return;pushUndo();n.items.forEach(l=>l.on=[]);edit();commit()});
    /* more or fewer rows. A row with notes stays */
    const rows=(c,before)=>{const used=1+n.items.findLastIndex(l=>l.on.length);c=clamp(c,Math.max(1,used),RMAX);if(c===n.items.length)return false;before();if(c<n.items.length)n.items.length=c;else while(n.items.length<c)n.items.push({on:[]});rebuildNode(n);refresh();return true};
    strip.addEventListener('pointerdown',e=>{if(e.button||peekKey(e))return;const c0=n.items.length;let did=false;D={move(ev){rows(c0+Math.round((ev.clientY-e.clientY)/V().z/20),()=>{if(!did)pushUndo();did=true})},up(){if(did)commit()}}});
    strip.addEventListener('keydown',e=>{const d={ArrowDown:1,ArrowUp:-1}[e.key];if(!d||e.metaKey||e.ctrlKey||e.altKey)return;e.preventDefault();e.stopPropagation();if(rows(n.items.length+d,pushUndo)){commit();els.get(n.id).querySelector('.rse').focus()}});
    const fit=(cv,k)=>{const w=cv.clientWidth,h=cv.clientHeight,W=Math.round(w*k),H=Math.round(h*k),g=cv.getContext('2d');if(cv.width!==W||cv.height!==H){cv.width=W;cv.height=H}g.setTransform(k,0,0,k,0,0);g.clearRect(0,0,w,h);return[g,w,h]};
    I.draw=()=>{const w=B.clientWidth;if(!w)return;names();const c=N(),b=beat(),k=Math.min(dpr*Math.max(1,Math.ceil(V().z*2)/2),4096/w),x=n.mute?-1:LINEX.get(n.id)??0,key=[w,k,c,b].join(),all=key!==seen,p=w/c;seen=key;ph.style.display=x<0?'none':'';ph.style.transform=`translateX(${(x*w).toFixed(1)}px)`;
      if(all){const[g,,h]=fit(B,k);g.font='10px system-ui,sans-serif';g.textBaseline='middle';g.fillStyle='#24272c';g.fillRect(0,0,w,h);g.fillStyle='#a5abb4';const e=p*b<16?Math.ceil(16/(p*b))*b:b;for(let i=0;i<c;i+=e)g.fillText(i/b+1,i*p+4,h/2)}
      R.forEach(({l,cv},j)=>{const on=x<0?-1:l.on.findIndex(o=>x*c>=o[0]&&x*c<o[0]+o[1]);if(!all&&on===lit[j])return;lit[j]=on;const[g,,h]=fit(cv,k);
        for(let i=0;i<c;i++){g.fillStyle=Math.floor(i/b)%2?'#212429':'#2b2f36';g.fillRect(i*p,0,p,h);g.fillStyle=i%b?'#0003':'#0008';g.fillRect(i*p,0,1,h)}g.fillStyle='#0005';g.fillRect(0,h-1,w,1);
        l.on.forEach(([s,q],i)=>{if(s>=c)return;const W=Math.min(q,c-s)*p;g.fillStyle=i===on?'#fff':'#8fd3ff';g.beginPath();g.roundRect(s*p+1,1.5,Math.max(2,W-1.5),h-4,Math.min(3,W/3));g.fill();if(W>14){g.fillStyle='#0005';g.fillRect(s*p+W-4,5,1.5,h-11)}});
        if(document.activeElement===cv&&cv.matches(':focus-visible')){g.strokeStyle='#fff';g.lineWidth=1.5;g.strokeRect(Math.min(cx,c-1)*p+1,1,p-2,h-2)}})}}};
```

### `random` — Random  (category: Signal, width 200px)
- Flags: audio build, always worked out in sound (`sink`)
- Outputs: `value` Value (flt), an endless diamond, or a circle after a click (7.3c)
- Params:
  - `rate` Rate: 0.1 … 200, default 4 Hz [log], wireable (flt)
  - `min` Min: -1000 … 1000, default 0 [sym, curve 3], wireable (flt)
  - `max` Max: -1000 … 1000, default 1 [sym, curve 3], wireable (flt)
  - `glide` Glide: 0 … 2, default 0 s [curve 2], wireable (flt)
- Menu description: A new random number Rate times a second, between Min and Max. Every wire from it gets its own number.
- Source:
```js
random:{name:'Random',cat:'Signal',sink:1,outs:[['value','Value','flt']],
  params:[P('rate','Rate',0.1,200,4,{mod:1,k:'flt',log:1,u:'Hz'}),P('min','Min',-1000,1000,0,{mod:1,k:'flt',sym:1,curve:3}),P('max','Max',-1000,1000,1,{mod:1,k:'flt',sym:1,curve:3}),P('glide','Glide',0,2,0,{mod:1,k:'flt',curve:2,u:'s'})],
  build:(n,R)=>rndInst(n,R,0),many:(n,R,W)=>rndInst(n,R,W),glsl:c=>({value:fl(c.rnd())})},
```
- `rndInst` and its helpers:
```js
/* a Random. Its output is an endless diamond (n.each, set on every new one): `tap` makes a new row of numbers for each wire. Pictures read the raw number between 0 and 1 (and the step with the glide in it), because Min and Max can be pictures */
let rndId=0;const endless=id=>{const n=node(id);return n?.type==='random'&&!!n.each&&!n.mute};
function rndInst(n,R,W){const id=R.copy?'c'+ ++rndId:n.id,I={ins:{},ap:{},outs:{},taps:new Map()},K=['rate','min','max','glide'];K.forEach(k=>{const c=R.cs(0),g=I.ins[k]=R.gain(1);c.connect(g);I.ap[k]=c.offset});
  I.tap=(key,w,raw)=>{const nm='value'+(key?'_'+key:'')+(raw?'_r':''),was=I.taps.get(nm);if(was?.w===w)return nm;I.untap(nm);let o,end=null;
    if(MATHOK){o=new AudioWorkletNode(ctx,'ps-random',{numberOfInputs:4,numberOfOutputs:1,outputChannelCount:[raw?2:w+1],processorOptions:{id,key,w,raw}});K.forEach((k,i)=>I.ins[k].connect(o,0,i));end=()=>{o.port.postMessage('__stop');K.forEach((k,i)=>{try{I.ins[k].disconnect(o,0,i)}catch(e){}})}}
    else{o=ctx.createConstantSource();o.start();const go=()=>{const v=Math.random();o.offset.value=raw?v:+n.p.min+(n.p.max-n.p.min)*v;t=setTimeout(go,1000/clamp(+n.p.rate||0.01,0.01,200))};let t=setTimeout(go);end=()=>clearTimeout(t)}
    I.taps.set(nm,{w,o,end});I.outs[nm]=o;return nm};
  I.untap=nm=>{const t=I.taps.get(nm);if(!t)return;t.end();try{t.o.disconnect()}catch(e){}I.taps.delete(nm);delete I.outs[nm]};
  I.kill=()=>{for(const nm of[...I.taps.keys()])I.untap(nm)};I.tap('',W);return I}
/* the output a wire really comes from: its own row of numbers if it hangs on an endless diamond */
const tapOf=(l,raw)=>{const I=inst.get(l.from.n);if(!I?.tap||!endless(l.from.n)&&!raw)return l.from.s;const e=endless(l.from.n);return I.tap(e?String(l.id):'',e?lw(l):wdAll(l.from.n,'value'),raw)};
```

### `number` — Number  (category: Input, width 200px)
- Inputs: `value`, and `i<id>` for every extra input (`n.items`)
- Outputs: `value` Value (flt), a diamond when there are extra inputs, and `v<k>` for every picked value (`n.picks`, `k` counts from 1, the label from 0)
- Params:
  - `dec` Decimals: 0 … 6, default 3 [integer], shown only while something is wired in
  - `value` Value: -10 … 10, default 0 [sym, curve 2], wireable (flt)
- The readout and its graph show only while something is wired in. Several wires in Value combine there, as on every input that can use several values.
- When the last wire goes, picked values without a wire are forgotten.
- Menu description: A number to set. Extra inputs put several numbers together in a diamond. With something wired in, it shows every value and a short history. Click a value to give it its own output.
- Source:
```js
number:{name:'Number',cat:'Input',w:200,percept:numRun,pins:{value:'val'},every:50,ui:NUMUI,sink:n=>numOn(n)&&numWide(n)>0,outs:[],params:[],virt:'i',
  dyn:(its,n)=>{let c=0;const one=!its.length;return{outs:[['value','Value','flt'],...(n.picks||[]).map(k=>['v'+k,String(k-1),'flt'])],params:[P('dec','Decimals',0,6,3,{int:1,u:'int',when:()=>numOn(n)}),...numIds(n).map(id=>{const w=Math.max(1,node(n.id)===n?wdIn(n.id,id):0),nm=one?'Value':w>1?`${c}–${c+w-1}`:String(c);c+=w;return P(id,nm,-10,10,0,{sym:1,curve:2,mod:1,k:'flt'})})]}},
  build(n,R){const I={ap:{},ins:{},outs:{}},ids=numIds(n),SP={},split=id=>SP[id]??=(sp=>(I.ins[id].connect(sp),sp))(R.add(ctx.createChannelSplitter(32)));ids.forEach(id=>{const c=R.cs(0),g=I.ins[id]=R.gain(1);c.connect(g);I.ap[id]=c.offset});const last=I.ins[ids.at(-1)];
    for(const k of n.picks||[]){const o=I.outs['v'+k]=R.gain(1),q=numSlot(n,k);if(q)q[1]&&!R.copy?split(q[0]).connect(o,q[1]):I.ins[q[0]].connect(o)}
    if(ids.length<2||R.copy||!wdAll(n.id,'value')){I.outs.value=last;return I}
    const m=I.outs.value=R.add(ctx.createChannelMerger(32));let c=1;
    for(const id of ids){const g=I.ins[id],w=wdIn(n.id,id);if(!w){if(c<32)g.connect(m,0,c++);if(g===last)g.connect(m,0,0);continue}
      const sp=split(id);for(let k=1;k<=w&&c<32;k++)sp.connect(m,k,c++);if(g===last)sp.connect(m,0,0)}return I},
  glsl(c){const o={value:{e:c.pick(numIds(c.n),'flt'),k:'flt'}};for(const k of c.n.picks||[])lazy(o,c.n.id,'v'+k,'flt',()=>{const q=numSlot(c.n,k);return!q?'0.':q[1]?c.ch(q[0],q[1]):c.in(q[0],'flt')});return o}},
/* a Number's inputs, whether one is wired, and how many values it shows. numSlot: which input the k-th value (from 1) comes from, and its place in that input's diamond (0: the input holds a single value) */
const numIds=n=>['value',...(n.items||[]).map(i=>'i'+i.id)],numOn=n=>!!n&&numIds(n).some(s=>isDriven(n.id,s)),numWide=n=>node(n.id)!==n?0:n.items?.length?wdAll(n.id,'value'):wdIn(n.id,'value');
const numSlot=(n,k)=>{let c=0;for(const id of numIds(n)){const w=node(n.id)===n?wdIn(n.id,id):0;if(k<=c+(w||1))return[id,w?k-c:0];c+=w||1}return null};
/* a click on a value in the list gives it an output (n.picks, counted from 1), another click takes it away */
function numPick(n,k){pushUndo();const L=n.picks||[];if(L.includes(k)){n.picks=L.filter(x=>x!==k);G.links.filter(l=>l.from.n===n.id&&l.from.s==='v'+k).forEach(rmLink)}else n.picks=[...L,k].sort((a,b)=>a-b);if(!n.picks.length)delete n.picks;rebuildNode(n);refresh()}
/* an input that goes takes its values' outputs along, and the ones after it move up */
function numShift(n,id){const at=numIds(n).indexOf(id),w=x=>wdIn(n.id,x)||1,a=numIds(n).slice(0,at).reduce((t,x)=>t+w(x),0),b=a+w(id),L=n.picks||[];G.links.filter(l=>l.from.n===n.id&&l.from.s!=='value').forEach(l=>{const k=+l.from.s.slice(1);if(k>a&&k<=b)rmLink(l);else if(k>b){wire(l,false);l.from.s='v'+(k-b+a)}});
  n.picks=L.filter(k=>k<=a||k>b).map(k=>k>b?k-b+a:k);if(!n.picks.length)delete n.picks}
```

### `scope` — Oscilloscope  (category: Output, width 220px)
- Flags: audio build; custom UI
- Outputs: `out` Through (sig)
- Inputs: `in` Audio (sig)
- Params:
  - `mode` View: menu: waveform / spectrum (default waveform)
- Menu description: Shows a signal as a waveform.
- Audio build source:
```js
build(n,R){const g=R.gain(1),an=R.add(ctx.createAnalyser());an.fftSize=2048;g.connect(an);return{ins:{in:g},outs:{out:g},an}}
```

### `group` — Group  (category: Utilities, width 200px)
- Flags: audio build; GLSL; dynamic sockets
- GLSL source:
```js
glsl(c){const go=G.nodes.find(x=>x.type==='gout'&&x.g===c.n.id),o={};for(const it of itemsOf(c.n).outs){const k=KK(it.k);lazy(o,c.n.id,'o'+it.id,k,()=>go?c.from(go,'o'+it.id,k):Z0(k))}return o}
```
- Audio build source:
```js
build(n,R){const io=itemsOf(n),I={ins:{},ap:{},outs:{}};
    for(const it of io.ins){const g=sh(n.id,'i',it.id);if(it.k==='sig')I.ins['i'+it.id]=g;else if(it.k!=='menu'){const c=R.cs(0);c.connect(g);I.ap['i'+it.id]=c.offset;I.ins['i'+it.id]=g}}
    for(const it of io.outs)I.outs['o'+it.id]=sh(n.id,'o',it.id);return I}
```
- Dynamic sockets source:
```js
(io,n)=>({ins:io.ins.filter(i=>i.k==='sig'||i.k==='vec').map(i=>['i'+i.id,i.name,i.k]),
    params:io.ins.filter(i=>i.k!=='sig'&&i.k!=='vec'&&!i.as).map(i=>Object.assign(i.k==='menu'?S('i'+i.id,i.name,menuOpts(n,i.id,i.v),i.v):i.k==='col'&&!i.any?C('i'+i.id,i.name,i.v||'#808080'):F('i'+i.id,i.name,i.min??-10,i.max??10,i.v??0,{k:i.k==='col'?'col':'flt',...(i.min!=null?{int:i.int,log:i.log,u:i.u,sym:i.sym,curve:i.curve}:{sym:1,curve:2}),...(i.sec?{sec:i.sec}:{})}),i.when?{when:v=>i.when[1].includes(v('i'+i.when[0]))}:{})),
    outs:io.outs.map(o=>['o'+o.id,o.name,o.k])})
```

### `gin` — Group Input  (category: Utilities, width 180px)
- Flags: audio build; GLSL; virtual socket: o; dynamic sockets
- GLSL source:
```js
glsl(c){const g=node(c.n.g),o={};for(const it of itemsOf(c.n).ins.filter(i=>i.k!=='menu')){const k=KK(it.k);lazy(o,c.n.id,'i'+it.id,k,()=>g?c.from(g,'i'+it.id,k):Z0(k))}return o}
```
- Audio build source:
```js
build(n,R){const cut=[],I={outs:{},kill(){for(const f of cut)try{f()}catch(e){}}};for(const it of itemsOf(n).ins){const s=sh(n.g,'i',it.id);if(it.num){/* each value is read once per step, so a loop inside keeps steady values instead of snippets of sound */const W=wdIn(n.g,'i'+it.id),one=()=>{const c=R.cs(0);c.offset.automationRate='k-rate';return c};
    if(W){const sp=R.add(ctx.createChannelSplitter(W+1)),m=R.add(ctx.createChannelMerger(W+1));s.connect(sp);cut.push(()=>s.disconnect(sp));for(let k=0;k<=W;k++){const c=one();sp.connect(c.offset,k);c.connect(m,0,k)}I.outs['i'+it.id]=m}
    else{const c=one();s.connect(c.offset);cut.push(()=>s.disconnect(c.offset));I.outs['i'+it.id]=c}}else I.outs['i'+it.id]=s}return I}
```
- Dynamic sockets source:
```js
io=>({outs:io.ins.map(i=>['i'+i.id,i.name,i.k])})
```

### `gout` — Group Output  (category: Utilities, width 180px)
- Flags: audio build; GLSL; virtual socket: i; dynamic sockets
- GLSL source:
```js
()=>({})
```
- Audio build source:
```js
build(n){const I={ins:{}};for(const it of itemsOf(n).outs)I.ins['o'+it.id]=sh(n.g,'o',it.id);return I}
```
- Dynamic sockets source:
```js
io=>({ins:io.outs.map(o=>['o'+o.id,o.name,o.k])})
```

### `icolor` — Color  (category: Input, width 200px)
- Flags: GLSL
- Outputs: `color` Color (col)
- Params:
  - `color` Color: color (default #e8643c)
- Menu description: A constant color from a picker.
- GLSL source:
```js
c=>({color:co(c.u('color'))})
```

### `coords` — Coordinates  (category: Input, width 200px)
- Flags: GLSL
- Outputs: `x` X (flt), `y` Y (flt), `d` Distance to center (flt), `a` Angle (flt), `px` Pixel Size (flt: 1 ÷ the size of the picture being drawn, so X + Pixel Size is the next pixel)
- Menu description: Where each pixel is: X, Y, distance to the center and angle around it, and how large a pixel is.
- GLSL source:
```js
()=>({px:fl('uPx'),x:fl('uv.x'),y:fl('uv.y'),d:fl('length(uv-.5)'),a:fl('fract(atan(uv.y-.5,uv.x-.5)/6.2831853+1.)')})
```

### `time` — Time  (category: Input, width 200px)
- Flags: audio build; GLSL; perception (pins {"speed":"val"}, size 64, every 0 ms, only when n=>isDriven(n.id,'speed'))
- Outputs: `t` Seconds (flt)
- Params:
  - `speed` Speed: 0 … 10, default 1 [curve 2], wireable (flt)
- Menu description: Seconds since start.
- GLSL source:
```js
c=>({t:fl(isDriven(c.n.id,'speed')?c.pv('t'):c.k('time'))})
```
- Audio build source:
```js
build(n,R){const c=R.cs(0),I={outs:{t:c},b:0,t0:now(),v:1,drv:false,at:t=>I.b+(t-I.t0)*I.v,
      from(b,v){const t=now();I.b=b;I.t0=t;I.v=v;c.offset.cancelScheduledValues(t);c.offset.setValueAtTime(b,t);c.offset.linearRampToValueAtTime(b+1e5*v,t+1e5)},
      set(id,v,init){if(!I.drv)I.from(init?0:I.at(now()),+v)},
      sync(){const on=isDriven(n.id,'speed'),E=PERC.get(n.id);if(on===I.drv)return;I.drv=on;if(on){const t=I.at(now());I.from(t,0);if(E)E.st.t=t}else I.from(E?.st.t??0,+n.p.speed)}};return I}
```
- Perception source:
```js
function timeRun(n,buf,sz,st,put,R){const I=inst.get(n.id);if(!I?.at)return;if(st.t==null)st.t=I.at(now());st.t+=(R.val.speed||0)*R.dt;put({t:st.t})}
```

### `noisetex` — Noise Texture  (category: Texture, width 200px)
- Flags: GLSL
- Outputs: `color` Color (col), `fac` Factor (flt)
- Params:
  - `scale` Scale: 0.1 … 100, default 5 [log], wireable (flt)
  - `detail` Detail: 1 … 8, default 4 [integer], wireable (flt)
  - `rough` Roughness: 0 … 1, default 0.5 %, wireable (flt)
  - `w` W: -100 … 100, default 0 [sym, curve 2], wireable (flt)
- Menu description: Cloudy fractal noise.
- GLSL source:
```js
glsl(c){const s=c.v('flt',c.in('scale','flt')).e,w=c.v('flt',c.in('w','flt')).e,d=c.v('flt',c.in('detail','flt')).e,r=c.v('flt',c.in('rough','flt')).e,p=c.v('v3',`vec3(uv*${s},${w})`).e,f=c.v('flt',`fbm(${p},${d},${r})`);
    return{fac:f,color:c.v('col',`vec3(${f.e},fbm(${p}+vec3(5.2,1.3,7.1),${d},${r}),fbm(${p}+vec3(9.4,3.7,2.8),${d},${r}))`)}}
```

### `voronoi` — Voronoi Texture  (category: Texture, width 200px)
- Flags: GLSL
- Outputs: `color` Color (col), `dist` Distance (flt)
- Params:
  - `scale` Scale: 0.1 … 100, default 6 [log], wireable (flt)
  - `w` W: -100 … 100, default 0 [sym, curve 2], wireable (flt)
- Menu description: Cell pattern with a random color per cell.
- GLSL source:
```js
glsl(c){const r=c.v('v4',`vor(vec3(uv*${c.in('scale','flt')},${c.in('w','flt')}))`).e;return{dist:fl(`${r}.x`),color:co(`${r}.yzw`)}}
```

### `blur` — Blur  (category: Effects, width 200px)
- Flags: GLSL
- Outputs: `color` Color (col)
- Params:
  - `kind` Type: menu: gaussian / box (default gaussian)
  - `size` Size X: 0 … 0.2, default 0.02 [curve 2], wireable (flt)
  - `sizey` Size Y: 0 … 0.2, default 0.02 [curve 2], wireable (flt)
  - `color` Color: color (default #ffffff), wireable
- Menu description: Softens a color by averaging it with its surroundings, with Gaussian or even (Box) weighting.
- GLSL source:
```js
()=>({})
```

### `sharpen` — Sharpen  (category: Effects, width 200px)
- Flags: GLSL
- Outputs: `color` Color (col)
- Params:
  - `amount` Amount: 0 … 5, default 1 [curve 2], wireable (flt)
  - `size` Size: 0 … 0.05, default 0.004 [curve 2], wireable (flt)
  - `color` Color: color (default #ffffff), wireable
- Menu description: Brings out edges and fine detail in a color by pushing it away from its blurred surroundings.
- GLSL source:
```js
()=>({})
```

### `sort` — Sort  (category: Effects, width 200px)
- Flags: GLSL
- Inputs: `by` Sort by (flt, 0 … 1; brightness of Color when nothing is wired)
- Outputs: `color` Color (col)
- Params:
  - `dir` Direction: menu [right, left, up, down], default right. The high end of each stretch
  - `mask` Mask: 0 … 1, default 1, wireable (flt). Pixels below 0.5 stay, and split a row into stretches
  - `color` Color: color (default #ffffff), wireable
- Menu description: Sorts the pixels of each row or column by a value from 0 to 1. Without a Sort by, it sorts by brightness. Pixels where Mask is below 0.5 stay where they are.
- GLSL source: none of its own. See Sort in 7.2.

### `sampleat` — Sample  (category: Transform, width 200px)
- Flags: GLSL; perception (pins {"color":"img"}, size 64, every 33 ms, only when n=>n.p.mode==='average')
- Outputs: `color` Color (col)
- Params:
  - `mode` Mode: menu: point / average (default point)
  - `x` X: -2 … 2, default 0.5 [sym, curve 2], wireable (flt), shown when `v=>v('mode')!=='average'`
  - `y` Y: -2 … 2, default 0.5 [sym, curve 2], wireable (flt), shown when `v=>v('mode')!=='average'`
  - `color` Color: color (default #ffffff), wireable
- Menu description: Its Color input at one point (X, Y), or averaged over the whole image.
- GLSL source:
```js
()=>({})
```
- Perception source:
```js
function sampleRun(n,buf,sz,st,put,R){const b=R.img.color;if(!b)return;let r=0,g=0,bb=0;for(let i=0;i<b.length;i+=4){r+=b[i];g+=b[i+1];bb+=b[i+2]}const N=b.length/4*255;put({r:r/N,g:g/N,b:bb/N})}
```

### `ramp` — Color Ramp  (category: Color, width 240px)
- Flags: GLSL; own interface
- Outputs: `color` Color (col)
- Own data: `stops`, default `[{"p":0,"c":"#000000"},{"p":1,"c":"#ffffff"}]`
- Params:
  - `interp` Interpolation: menu: linear / ease / constant (default linear)
  - `fac` Factor: 0 … 1, default 0.5, wireable (flt)
- Menu description: Maps a number from 0 to 1 onto a gradient of any number of colors.
- GLSL source:
```js
glsl(c){const f=c.v('flt',c.in('fac','flt')).e,m=c.p.interp;let e=`${c.stop(0)}.rgb`;for(let i=1;i<c.n.stops.length;i++){const a=c.stop(i-1),b=c.stop(i);if(m==='constant'){e=c.v('col',`(${f}<${b}.w?${e}:${b}.rgb)`).e;continue}
    const k=c.v('flt',`clamp((${f}-${a}.w)/max(${b}.w-${a}.w,1e-4),0.,1.)`).e;e=c.v('col',`mix(${e},${b}.rgb,${m==='ease'?`(${k}*${k}*(3.-2.*${k}))`:k})`).e}return{color:co(e)}}
```

### `math` — Math  (category: Math, width 200px)
- Outputs: `value` Value (flt, or col when Type is color)
- Params, in order:
  - `type` Type: value / color, shown for a color, or for Mix while neither A nor B is wired
  - `op` Operation (menu, wireable), default add. The five blend modes at the end (screen, overlay, soft light, color dodge, color burn) are listed only for colors
  - `a` A and `b` B: -10 … 10, default 0.5 [sym, curve 2], wireable. On colors each is a number or a color, switched with a small button on the row; mixing starts from colors (#e8643c and #3c7ee8). B is hidden for one-input operations, and while A is a bar, unless it is wired (7.3c)
  - `fac` Factor: 0 … 1 (%), wireable. Fades from A to the result. Shown for mix, the blend modes, and add/subtract/multiply/divide/minimum/maximum/difference on colors. Default 0.5 for mix and 1 for the rest; changing the operation swaps an untouched default
- Tables and helpers:
```js
const UNARY=new Set(['absolute','square root','floor','fraction','sine','cosine','logarithm','hyperbolic tangent','round','ceiling','sign','exponent','tangent','clamp 0 to 1','smoothstep']);
const MATH={add:'A+B',subtract:'A-B',multiply:'A*B',divide:'A/(abs(B)<1e-6?1e-6:B)',power:'(A==0.?(B==0.?1.:0.):pow(abs(A),B))',minimum:'min(A,B)',maximum:'max(A,B)',modulo:'mod(A,B)','less than':'(A<B?1.:0.)','greater than':'(A>B?1.:0.)',absolute:'abs(A)','square root':'sqrt(max(A,0.))',distance:'length(vec2(A,B))',floor:'floor(A)',fraction:'fract(A)',sine:'sin(A)',cosine:'cos(A)',arctan2:'atan(A,B)',logarithm:'log(max(A,1e-6))','hyperbolic tangent':'th(A)',round:'floor(A+.5)',ceiling:'ceil(A)',sign:'sign(A)',exponent:'exp(min(A,80.))',tangent:'tan(A)','clamp 0 to 1':'clamp(A,0.,1.)',smoothstep:'smoothstep(0.,1.,A)','ping-pong':'(abs(B)<1e-6?0.:abs(B)-abs(mod(A,2.*abs(B))-abs(B)))',mix:'B',difference:'abs(A-B)',screen:'1.-(1.-A)*(1.-B)',overlay:'(A<.5?2.*A*B:1.-2.*(1.-A)*(1.-B))','soft light':'(1.-2.*B)*A*A+2.*B*A','color dodge':'min(A/max(1.-B,1e-4),1.)','color burn':'1.-min((1.-A)/max(B,1e-4),1.)'};
/* Math on colors works on red, green and blue separately; a plain number counts for all three. */
/* Factor fades from A to the result. It shows for mixing and blending, and for simple arithmetic on colors */
const TINT=['screen','overlay','soft light','color dodge','color burn'],MIXES=new Set(['mix',...TINT]),FADES=new Set(['add','subtract','multiply','divide','minimum','maximum','difference']);
const facOn=n=>MIXES.has(n.p.op)||n.p.type==='color'&&FADES.has(n.p.op)||isDriven(n.id,'fac'),facDef=op=>op==='mix'?0.5:1;
const MATHOPS={flt:['add','subtract','multiply','divide','mix',...Object.keys(MATH).filter(o=>!FADES.has(o)&&!MIXES.has(o)||['minimum','maximum','difference'].includes(o))]};MATHOPS.col=[...MATHOPS.flt,...TINT];
/* on colors, A and B are each a color or a plain number, whichever was picked */
const MATHC={a:'#e8643c',b:'#3c7ee8'},isPick=(n,s)=>n?.p?.type==='color'&&(n.p[s]==null?MIXES.has(n.p.op):typeof n.p[s]==='string'),MIO={};
const mathIO=n=>{const k=n?.p?.type==='color'?'col':'flt',pa=isPick(n,'a'),pb=isPick(n,'b');return MIO[k+pa+pb]??={outs:[['value','Value',k]],params:[{...S('type','Type',['value','color'],'value'),when:(v,w,n)=>!n?.any},S('op','Operation',MATHOPS[k],'add'),
  ...[['a','A',pa],['b','B',pb]].map(([id,l,c])=>{const o=id==='b'?{when:(v,w,n)=>!UNARY.has(v('op'))&&!(n&&folds(n))}:{};return c?C(id,l,MATHC[id],o):F(id,l,-10,10,0.5,{sym:1,curve:2,k,...o})}),F('fac','Factor',0,1,1,{u:'%',when:(v,w,n)=>!!n&&facOn(n)&&!(folds(n)&&!isDriven(n.id,'b'))})]}};
/* mixing colors starts from colors, not numbers */
const greyHex=v=>'#'+Math.round(clamp(+v||0,0,1)*255).toString(16).padStart(2,'0').repeat(3);
function mathPicks(n){if(n.any||n.p.type!=='color'||!MIXES.has(n.p.op))return false;let ch=false;for(const s of['a','b'])if(typeof n.p[s]!=='string'){n.p[s]=n.p[s]==null||n.p[s]===.5?MATHC[s]:greyHex(n.p[s]);ch=true}return ch}
```
- Source:
```js
math:{name:'Math',cat:'Math',outs:[],params:[],rr:'type',dyn:(_,n)=>mathIO(n),sink:n=>folds(n)&&wdIn(n.id,'a')>0,
  build(n,R){if(!folds(n))return DEFS.math.calc(n,R);const F=foldInst(R,n.p.op,[['a',wdIn(n.id,'a')]],isSound(n.id,'value'));if(!isDriven(n.id,'b'))return{ins:F.ins,outs:{value:F.out},kill:F.kill};
    const I=DEFS.math.calc(n,R);F.out.connect(I.ins.a||I.ap.a);return{...I,ins:{...I.ins,...F.ins},kill(){F.kill();I.kill?.()}}},
  calc(n,R){if(MATHOK){const snd=isSound(n.id,'value'),w=R.add(new AudioWorkletNode(ctx,'ps-math',{numberOfInputs:snd?2:0,numberOfOutputs:1,outputChannelCount:[snd?2:1],...(snd?{channelCount:2,channelCountMode:'clamped-max'}:{})})),ga=snd&&R.gain(1),gb=snd&&R.gain(1);if(snd){ga.connect(w,0,0);gb.connect(w,0,1)}let was='';
      const I={snd,ins:snd?{a:ga,b:gb}:{},ap:{a:w.parameters.get('a'),b:w.parameters.get('b'),fac:w.parameters.get('fac')},outs:{value:w},set(id){if(id==='op')I.sync()},sync(){const m={op:n.p.op,fac:facOn(n)},k=m.op+m.fac;if(k!==was){was=k;w.port.postMessage(m)}},kill(){w.port.postMessage('__stop')}};return I}
    if(ctx.createScriptProcessor){const ca=R.cs(0),cb=R.cs(0),cf=R.cs(1),mg=R.add(ctx.createChannelMerger(3)),sp=R.add(ctx.createScriptProcessor(256,3,1)),z=R.gain(0);let f=MOPS.add;
      ca.connect(mg,0,0);cb.connect(mg,0,1);cf.connect(mg,0,2);mg.connect(sp);sp.connect(z);z.connect(ctx.destination);
      sp.onaudioprocess=e=>{const A=e.inputBuffer.getChannelData(0),B=e.inputBuffer.getChannelData(1),F=e.inputBuffer.getChannelData(2),t=facOn(n),O=e.outputBuffer.getChannelData(0);for(let k=0;k<O.length;k++){let v=f(A[k],B[k]);if(t)v=A[k]+(v-A[k])*F[k];O[k]=v===v&&Math.abs(v)!==Infinity?v:0}};
      return{ap:{a:ca.offset,b:cb.offset,fac:cf.offset},outs:{value:sp},set(id,v){if(id==='op')f=MOPS[v]||MOPS.add},kill(){sp.onaudioprocess=null}}}
    const ca=R.cs(0),cb=R.cs(0),neg=R.gain(-1),mul=R.gain(0),out=R.gain(1);mul.connect(out);
    const re=op=>{[ca,cb,neg].forEach(x=>{try{x.disconnect()}catch(e){}});
      if(op==='add'){ca.connect(out);cb.connect(out)}else if(op==='subtract'){ca.connect(out);cb.connect(neg);neg.connect(out)}else if(op==='multiply'){ca.connect(mul);cb.connect(mul.gain)}};
    return{ap:{a:ca.offset,b:cb.offset},outs:{value:out},set(id,v){if(id==='op')re(v)}}},
  many(n,R,W){if(!MATHOK)return null;const w=R.add(new AudioWorkletNode(ctx,'ps-math',{numberOfInputs:3,numberOfOutputs:1,outputChannelCount:[W+1]})),ins={},ap={};['a','b','fac'].forEach((k,i)=>{(ins[k]=R.gain(1)).connect(w,0,i);ap[k]=w.parameters.get(k)});const F=folds(n)&&foldInst(R,n.p.op,[['a',wdIn(n.id,'a')]],false);if(F){F.out.connect(ins.a);ins.a=F.ins.a}let was='';
    const I={snd:isSound(n.id,'value'),ins,ap,outs:{value:w},set(id){if(id==='op')I.sync()},sync(){const m={op:n.p.op,fac:facOn(n)},k=m.op+m.fac;if(k!==was){was=k;w.port.postMessage(m)}},kill(){w.port.postMessage('__stop');if(F)F.kill()}};return I},
  glsl(c){const col=c.p.type==='color',k=col?'col':'flt',all=folds(c.n),A=c.v(k,all?foldGl(c,c.p.op,[['a',wIn(c.n.id,'a')]],k):c.in('a',k)).e;if(all&&!isDriven(c.n.id,'b'))return{value:{e:A,k}};const B=c.v(k,c.in('b',k)).e,t=facOn(c.n)?c.v('flt',c.in('fac','flt')).e:null,f=x=>{const e=`(${MATH[c.p.op].replace(/A/g,A+x).replace(/B/g,B+x)})`;return t?`mix(${A+x},${e},${t})`:e};return{value:col?co(`vec3(${['.x','.y','.z'].map(f).join()})`):fl(f(''))}}},
```

### `rstart` — Repeat Start  (category: Utilities, width 210px)
- Flags: GLSL; virtual socket: 1; dynamic sockets
- Outputs: `i` Iteration (flt)
- Params:
  - `iters` Iterations: 1 … 256 (31 while an output is a diamond), default 32 [integer], wireable (flt)
  - `res` Resolution: 16 … 2048, default 2048 [integer, log], wireable (flt), shown only while the zone is drawn in passes (7.3)
- Menu description: Runs the nodes between Repeat Start and Repeat End many times, carrying values around the loop.
- GLSL source:
```js
c=>{const o={i:fl(zoned(c.n)?c.rep():'0.')};itemsOf(c.n).forEach(it=>{const k=KK(it.k);o['v'+it.id]={e:c.in('i'+it.id,k),k}});return o}
```
- Dynamic sockets source:
```js
(its,n)=>({params:[F('iters','Iterations',1,sendsAll(node(n?.pair))?31:256,32,{int:1,u:'int'}),F('res','Resolution',16,2048,2048,{int:1,u:'int',log:1,when:(v,w,n)=>{PASSES.clear();return!!n&&passes(n)}}),...its.map(it=>itemP('i',it))],outs:[...its.map(it=>['v'+it.id,it.name,it.k||'flt']),['i','Iteration','flt']]})
```

### `rend` — Repeat End  (category: Utilities, width 210px)
- Flags: GLSL; virtual socket: 1; dynamic sockets
- Params:
- GLSL source:
```js
()=>null
```
- Dynamic sockets source:
```js
its=>({params:its.map(it=>itemP('n',it)),outs:its.map(it=>['v'+it.id,it.name,it.k||'flt'])})
```

### `fstart` — Feedback Start  (category: Utilities, width 220px)
- Flags: audio build; GLSL; virtual socket: 1; dynamic sockets
- Outputs: `dt` Delta Time (flt)
- Params:
  - `steps` Steps per frame: 1 … 32, default 1 [integer]
- Menu description: Carries values from one step to the next: one frame for images, a few milliseconds for sound.
- GLSL source:
```js
()=>({})
```
- Audio build source:
```js
build(n,R){const dc=R.cs(128/ctx.sampleRate),ports=[],I={ap:{},outs:{dt:dc},loop:{},kill(){for(const p of ports)p.postMessage(0)}},gates=[],mutes=[];
    for(const it of itemsOf(n)){const W=R.copy?0:wdAll(n.id,'v'+it.id),lg=R.gain(1),pg=R.gain(1),o=R.gain(1),ig=R.gain(0),c0=R.cs(0);
      if(MATHOK){const key=++loopKey,mk=write=>R.add(new AudioWorkletNode(ctx,'ps-loop',{numberOfInputs:write?1:0,numberOfOutputs:1,outputChannelCount:[write?1:W?W+1:2],processorOptions:{key,write,many:W&&W+1}})),w=mk(true),r=mk(false);lg.connect(w);w.connect(quiet);r.connect(pg);ports.push(w.port,r.port)}
      else{const d=R.add(ctx.createDelay(1));d.delayTime.value=128/ctx.sampleRate;lg.connect(d);d.connect(pg)}
      pg.connect(o);c0.connect(ig);ig.connect(o);I.ap['i'+it.id]=c0.offset;if(W)(I.ins??={})['i'+it.id]=ig;I.outs['v'+it.id]=o;I.loop[it.id]=lg;gates.push(ig);mutes.push(pg)}
    const E=peer(n);if(E?.fz)for(const id in E.fz)if(I.loop[id])E.fz[id].connect(I.loop[id]);
    const span=()=>0.05;
    /* for a moment only the starting values come out, and then what the loop made of them */
    I.reset=()=>{const t=now(),d=span();gates.forEach(g=>{g.gain.cancelScheduledValues(t);g.gain.setValueAtTime(1,t);g.gain.setValueAtTime(0,t+d)});
      mutes.forEach(g=>{g.gain.cancelScheduledValues(t);g.gain.setValueAtTime(0,t);g.gain.setValueAtTime(1,t+d)})};
    I.reset();return I}
```
- Dynamic sockets source:
```js
its=>({params:[P('steps','Steps per frame',1,32,1,{int:1,u:'int'}),...its.map(it=>itemP('i',it))],outs:[...its.map(it=>['v'+it.id,it.name,it.k||'flt']),['dt','Delta Time','flt']]})
```

### `fend` — Feedback End  (category: Utilities, width 220px)
- Flags: audio build; GLSL; virtual socket: 1; dynamic sockets
- GLSL source:
```js
()=>({})
```
- Audio build source:
```js
build(n,R){const I={ap:{},outs:{},fz:{}};for(const it of itemsOf(n)){const g=R.gain(1),c=R.cs(0);c.connect(g);I.ap['n'+it.id]=c.offset;if(!R.copy&&wdAll(n.id,'v'+it.id))(I.ins??={})['n'+it.id]=g;I.outs['v'+it.id]=g;I.fz[it.id]=g}
    const S=peer(n);if(S?.loop)for(const id in I.fz)if(S.loop[id])I.fz[id].connect(S.loop[id]);return I}
```
- Dynamic sockets source:
```js
its=>({params:its.map(it=>itemP('n',it)),outs:its.map(it=>['v'+it.id,it.name,it.k||'flt'])})
```

### `keyboard` — Keyboard  (category: Input, width 260px)
- Flags: audio build; custom UI
- Inputs: `freq` Frequency (flt), `gate` Gate (flt)
- Outputs: `freq` Frequency (flt), `gate` Gate (flt), `vel` Velocity (flt), `note` Note (flt)
- Params:
  - `vel` Velocity: 0 … 1, default 0.7, wireable (flt)
  - `oct` Octave: 0 … 8, default 4 [integer]
  - `span` Octaves: 1 … 8, default 2 [integer]
  - `glide` Glide: 0 … 1, default 0 s [curve 2], wireable (flt)
- Menu description: An on-screen piano you play with the mouse or your computer keyboard. Notes wired in light up their keys and are passed on. It can play several notes at once.
- Audio build source:
```js
build(n,R){const sig=kbSig(n),hush=sig.includes('!'),slide=sig.includes('~');if(MATHOK&&/freq|gate/.test(sig))return kbThru(n,R,sig);
    const vc=R.cs(+n.p.vel),vg=R.gain(1);vc.connect(vg);const gd=probe(R,n.p.glide),f=R.cs(mtof(60)),g=R.cs(0),nt=R.cs(60),held=[],NV=10,mf=R.add(ctx.createChannelMerger(NV+1)),mg=R.add(ctx.createChannelMerger(NV+1));let el=null,turn=0;f.connect(mf,0,0);g.connect(mg,0,0);
    const vo=Array.from({length:NV},(_,i)=>{const hz=hush&&!i?mtof(60):0,a=R.cs(hz||NIL),b=R.cs(0);a.connect(mf,0,i+1);b.connect(mg,0,i+1);return{f:a.offset,g:b.offset,k:null,t:0,hz,on:!!hz}});let last=vo[0],heard=mtof(60);
    /* without Gate, only held keys sound, and the last one stays */
    const still=()=>{if(!hush)return;const t=now(),any=vo.some(v=>v.k!==null);for(const v of vo){const on=any?v.k!==null:v===last;if(on!==v.on){v.on=on;v.f.cancelScheduledValues(t);v.f.setValueAtTime(on?v.hz:NIL,t)}}};
    const press=k=>{const free=vo.filter(v=>v.k===null),v=(free.length?free:vo).reduce((a,b)=>b.t<a.t?b:a),t=now(),busy=v.k!==null;v.k=k;v.t=++turn;v.g.cancelScheduledValues(t);if(busy)v.g.setValueAtTime(0,t);const hz=mtof(kbLow(n)+k),gt=!slide?0:isDriven(n.id,'glide')?gd.val():+n.p.glide;v.f.cancelScheduledValues(t);v.f.setValueAtTime(gt>0.001?heard:hz,t);if(gt>0.001)v.f.setTargetAtTime(hz,t,gt/3);v.hz=heard=hz;v.on=true;last=v;v.g.setValueAtTime(1,t+0.005);still()};
    const lift=k=>{const t=now();for(const v of vo)if(k==null||v.k===k){v.k=null;v.t=++turn;v.g.cancelScheduledValues(t);v.g.setValueAtTime(0,t)}still()};
    const paint=()=>el?.querySelectorAll('[data-k]').forEach(k=>k.classList.toggle('on',held.includes(+k.dataset.k)));
    const play=(k,retrig)=>{const m=kbLow(n)+k,t=now(),gt=isDriven(n.id,'glide')?gd.val():+n.p.glide;f.offset.cancelScheduledValues(t);if(gt>0.001)f.offset.setTargetAtTime(mtof(m),t,gt/3);else f.offset.setValueAtTime(mtof(m),t);
      nt.offset.cancelScheduledValues(t);nt.offset.setValueAtTime(m,t);g.offset.cancelScheduledValues(t);if(retrig){g.offset.setValueAtTime(0,t);g.offset.setValueAtTime(1,t+0.005)}else g.offset.setValueAtTime(1,t)};
    const stop=()=>{const t=now();g.offset.cancelScheduledValues(t);g.offset.setValueAtTime(0,t)};
    return{ksig:sig,ins:{vel:vg},ap:{glide:gd.p,vel:vc.offset},outs:{freq:mf,gate:mg,vel:vg,note:nt},bind(e){el=e;paint()},set(id,v,init){if(id==='span'&&!init&&el){this.all();el.innerHTML=kbKeys(n)}},
      on(k){if(held.includes(k))return;const was=held.length>0;held.push(k);press(k);play(k,was);paint()},
      off(k){const i=held.indexOf(k);if(i<0)return;held.splice(i,1);lift(k);if(!held.length)stop();else if(i===held.length)play(held[held.length-1],false);paint()},
      all(){if(!held.length)return;held.length=0;lift();stop();paint()}}}
```
- Keys, notes passed through, and pointer/keyboard handling:
```js
const kbKeys=n=>{const O=clamp(Math.round(+n.p.span||2),1,8),W=[0,2,4,5,7,9,11],BK=[[1,0],[3,1],[6,3],[8,4],[10,5]],N=O*7+1;let h='';
    for(let o=0;o<O;o++)for(const sm of W)h+=`<i class="kw" data-k="${o*12+sm}"></i>`;h+=`<i class="kw" data-k="${O*12}"></i>`;
    for(let o=0;o<O;o++)for(const[sm,wi]of BK)h+=`<i class="kbk" data-k="${o*12+sm}" style="left:${((o*7+wi+.5+.185)/N*100).toFixed(2)}%;width:${(63/N).toFixed(2)}%"></i>`;return h};
/* the note number of the leftmost key */
const kbLow=n=>12*(Math.min(+n.p.oct,10-(+n.p.span||2))+1);
/* which of a Keyboard's note inputs have a wire */
const kbSig=n=>['freq','gate','vel'].filter(k=>isDriven(n.id,k)).join()+(quietly(n)?'!':'')+(reaches(n.id,'freq','string')?'':'~');
/* does nobody listen to this node's Gate? */
const quietly=n=>!G.links.some(l=>l.from.n===n.id&&l.from.s==='gate');
/* does this output lead to a node of some type, through groups and anything in between? */
function reaches(id,s,type){const seen=new Set(),q=[[id,s]];while(q.length){const[a,b]=q.pop();for(const l of G.links){if(l.from.n!==a||b!=null&&l.from.s!==b)continue;const n=node(l.to.n),k=n&&n.id+'.'+l.to.s;if(!n||seen.has(k))continue;seen.add(k);if(n.type===type)return true;
    if(n.type==='group'){const i=G.nodes.find(x=>x.type==='gin'&&x.g===n.id);if(i)q.push([i.id,l.to.s])}else if(n.type==='gout')q.push([n.g,l.to.s]);else q.push([n.id,null])}}return false}
function kbThru(n,R,sig){const w=R.add(new AudioWorkletNode(ctx,'ps-keys',{numberOfInputs:3,numberOfOutputs:4,outputChannelCount:[32,32,32,1],processorOptions:{wired:{freq:/freq/.test(sig),gate:/gate/.test(sig),vel:/vel/.test(sig)},hush:sig.includes('!'),slide:sig.includes('~'),vel:+n.p.vel}})),ins={},outs={},held=new Map(),lv=new Float32Array(128),to=new Float32Array(128),was=new Float32Array(128).fill(-1);let el=null,keys=[],t0=0;
  ['freq','gate','vel'].forEach((k,i)=>{const g=ins[k]=R.gain(1);g.connect(w,0,i)});['freq','gate','vel','note'].forEach((k,i)=>{const g=outs[k]=R.gain(1);w.connect(g,i)});const z=R.gain(0);w.connect(z,3);z.connect(ctx.destination);
  w.port.onmessage=e=>{to.fill(0);for(let i=0;i<e.data.length;i+=2)to[e.data[i]]=e.data[i+1]};const find=()=>{keys=el?[...el.querySelectorAll('[data-k]')].map(k=>[k,+k.dataset.k]):[];was.fill(-1)};
  return{ksig:sig,ins,outs,ap:{glide:w.parameters.get('glide')},bind(e){el=e;find()},
    set(id,v,init){if(id==='vel')w.port.postMessage({vel:+v});else if(id==='span'&&!init&&el){this.all();el.innerHTML=kbKeys(n);find()}else if(id==='oct')was.fill(-1)},
    on(k){if(held.has(k))return;const m=kbLow(n)+k;held.set(k,m);w.port.postMessage({on:m})},off(k){if(!held.has(k))return;w.port.postMessage({off:held.get(k)});held.delete(k)},all(){if(held.size)w.port.postMessage({off:'all'});held.clear()},
    draw(){if(!el)return;const t=performance.now(),f=Math.exp((t0-t)/60),lo=kbLow(n);t0=t;for(let m=0;m<128;m++){lv[m]=Math.max(to[m],lv[m]*f);if(lv[m]<.01)lv[m]=0}for(const[k,i]of keys){const m=lo+i,v=m<128?lv[m]:0;if(Math.abs(v-was[m])>.004||!v&&was[m]){was[m]=v;k.style.setProperty('--v',Math.sqrt(Math.min(1,v)).toFixed(3))}}},
    kill(){w.port.postMessage('__stop')}}}
const KBUI={html:n=>`<div class="kb" tabindex="0" role="group" aria-label="Piano keys">${kbKeys(n)}</div>`,
  mount(el,n){const kb=el.querySelector('.kb'),I=()=>inst.get(n.id);I()?.bind?.(kb);
    kb.addEventListener('pointerdown',e=>{const k=e.target.closest('[data-k]');if(!k)return;kb.focus();const v=+k.dataset.k;I()?.on(v);
      const up=()=>{I()?.off(v);removeEventListener('pointerup',up,true);removeEventListener('pointercancel',up,true)};addEventListener('pointerup',up,true);addEventListener('pointercancel',up,true)});
    kb.addEventListener('keydown',e=>{if(e.ctrlKey||e.metaKey||e.altKey)return;const k=e.key.toLowerCase();
      if(k in KEYMAP){e.preventDefault();e.stopPropagation();if(!e.repeat)I()?.on(KEYMAP[k]);return}
      if(k==='z'||k==='x'){e.preventDefault();e.stopPropagation();if(e.repeat)return;const p=paramsOf(n).find(p=>p.id==='oct');I()?.all();setP(n,I(),p,clamp(+n.p.oct+(k==='x'?1:-1),0,8));showP(n,p);commit();return}
      if(k==='escape'){e.stopPropagation();kb.blur()}});
    kb.addEventListener('keyup',e=>{const k=e.key.toLowerCase();if(k in KEYMAP){e.stopPropagation();I()?.off(KEYMAP[k])}});
    kb.addEventListener('blur',()=>I()?.all())}};
```

### `mouse` — Mouse  (category: Input, width 200px)
- Flags: audio build; GLSL
- Outputs: `x` X (flt), `y` Y (flt), `down` Button (flt)
- Menu description: Where the pointer is on screen, from 0 to 1, and whether a button is held.
- GLSL source:
```js
()=>({x:fl('uMouse.x'),y:fl('uMouse.y'),down:fl('uMouse.z')})
```
- Audio build source:
```js
build(n,R){const x=R.cs(MOUSE.x),y=R.cs(MOUSE.y),d=R.cs(MOUSE.d),f=()=>{smooth(x.offset,MOUSE.x);smooth(y.offset,MOUSE.y);smooth(d.offset,MOUSE.d)};MOUSE.L.add(f);
    return{outs:{x,y,down:d},kill(){MOUSE.L.delete(f)}}}
```

### `quant` — Quantize  (category: Math, width 200px)
- Flags: audio build; GLSL
- Outputs: `freq` Frequency (flt), `note` Note (flt)
- Params:
  - `value` Value: 0 … 1, default 0.5, wireable (flt)
  - `scale` Scale: menu: major / minor / pentatonic / minor pentatonic / blues / dorian / chromatic (default pentatonic)
  - `root` Root: menu: C / C# / D / D# / E / F / F# / G / G# / A / A# / B (default A)
  - `oct` Octave: 0 … 7, default 3 [integer], wireable (flt)
  - `range` Octaves: 1 … 5, default 2 [integer], wireable (flt)
- Menu description: Snaps a 0–1 value to the notes of a scale, as a frequency and a note number.
- GLSL source:
```js
glsl(c){const sc=SCALES[c.p.scale]||SCALES.major,L=sc.length,R=c.v('flt',`max(1.,floor(${c.in('range','flt')}+.5))`).e,v=c.in('value','flt'),
      i=c.v('flt',`min(${L}.*${R},floor(clamp(${v},0.,1.)*(${L}.*${R}+1.)))`).e,o=c.v('flt',`floor(${i}/${L}.+1e-4)`).e,d=c.v('flt',`${i}-${o}*${L}.`).e;
    let x=`${sc[L-1]}.`;for(let k=L-2;k>=0;k--)x=`(${d}<${k}.5?${sc[k]}.:${x})`;
    const m=c.v('flt',`12.*(floor(${c.in('oct','flt')}+.5)+1.)+${Math.max(0,NOTES.indexOf(c.p.root))}.+${x}+12.*${o}`).e;return{note:fl(m),freq:fl(`(440.*pow(2.,(${m}-69.)/12.))`)}}
```
- Audio build source:
```js
build(n,R){const msg=()=>({sc:SCALES[n.p.scale]||SCALES.major,root:Math.max(0,NOTES.indexOf(n.p.root))});
    if(MATHOK){const w=R.add(new AudioWorkletNode(ctx,'ps-quant',{numberOfInputs:0,numberOfOutputs:2,outputChannelCount:[1,1]})),gf=R.gain(1),gn=R.gain(1);w.connect(gf,0);w.connect(gn,1);w.port.postMessage(msg());
      return{ap:{value:w.parameters.get('value'),oct:w.parameters.get('oct'),range:w.parameters.get('range')},outs:{freq:gf,note:gn},set(id){if(id==='scale'||id==='root')w.port.postMessage(msg())},kill(){w.port.postMessage('__stop')}}}
    const c=R.cs(+n.p.value),sf=R.add(ctx.createWaveShaper()),sn=R.add(ctx.createWaveShaper());c.connect(sf);c.connect(sn);
    const upd=()=>{const K=8192,F=new Float32Array(K),M=new Float32Array(K);for(let k=0;k<K;k++){const m=qnote(n,k/(K-1)*2-1);M[k]=m;F[k]=440*2**((m-69)/12)}sf.curve=F;sn.curve=M};upd();
    return{ap:{value:c.offset},outs:{freq:sf,note:sn},set(id){if(id!=='value')upd()}}}
```

### `text` — Text  (category: Texture, width 220px)
- Flags: GLSL; custom UI
- Outputs: `color` Color (col), `fac` Factor (flt)
- Params:
  - `font` Font: menu: sans / serif / mono / impact (default sans)
  - `weight` Weight: menu: regular / bold (default bold)
  - `align` Align: menu: left / center / right (default center)
  - `size` Size: 0.01 … 1, default 0.2 [log], wireable (flt)
  - `x` Center X: -1 … 2, default 0.5, wireable (flt)
  - `y` Center Y: -1 … 2, default 0.5, wireable (flt)
  - `color` Color: color (default #ffffff), wireable
- Menu description: Words drawn as an image.
- GLSL source:
```js
glsl(c){const q=c.v('v2',`(uv-vec2(${c.in('x','flt')},${c.in('y','flt')}))/max(${c.in('size','flt')},1e-4)*vec2(${c.k('txw')},${c.k('txh')})+.5`).e,f=c.v('flt',`(q0==clamp(q0,0.,1.)?texture2D(${c.k('txt')},q0${c.sharp?',-14.':''}).r:0.)`.replace(/q0/g,q));return{fac:f,color:co(`(${c.in('color','col')}*${f.e})`)}}
```

### `cstart` — Curve Start  (category: Texture, width 210px)
- Flags: GLSL
- Outputs: `t` T (flt)
- Params:
  - `from` From: -100 … 100, default 0 [sym, curve 3], wireable (flt)
  - `to` To: -100 … 100, default 6.2832 [sym, curve 3], wireable (flt)
  - `pts` Points: 2 … 512, default 200 [log, integer], wireable (flt)
- Menu description: Draws a curve. The nodes between Start and End run for every point along it and give its X and Y.
- GLSL source:
```js
c=>({t:fl(c.in('from','flt'))})
```

### `cend` — Curve End  (category: Texture, width 210px)
- Flags: GLSL
- Outputs: `fac` Factor (flt), `dist` Distance (flt), `t` T (flt)
- Params:
  - `draw` Draw: menu: line / closed line / filled (default line)
  - `x` X: -1 … 2, default 0.5, wireable (flt)
  - `y` Y: -1 … 2, default 0.5, wireable (flt)
  - `th` Thickness: 0 … 0.5, default 0.01 [curve 2], wireable (flt), shown when `v=>v('draw')!=='filled'`
  - `soft` Softness: 0 … 0.2, default 0.004 [curve 2], wireable (flt)
- GLSL source:
```js
()=>null
```

### `pstart` — Particles Start  (category: Particles, width 220px)
- Flags: GLSL
- Outputs: `m` Motion (vec), `x` X (flt), `y` Y (flt), `vx` Speed X (flt), `vy` Speed Y (flt), `hx` Spawn X (flt), `hy` Spawn Y (flt), `age` Age (flt), `life` Life so far (flt), `rnd` Random (flt), `col` Column (flt), `row` Row (flt)
- Params:
  - `count` Count: 1 … 50000, default 4000 [log, integer], wireable (flt)
  - `layout` Layout: menu: scatter / grid (default scatter)
  - `cols` Columns: 1 … 250, default 40 [log, integer], wireable (flt), shown when `v=>v('layout')==='grid'`
  - `bx` Spawn X: -1 … 2, default 0.5, wireable (flt)
  - `by` Spawn Y: -1 … 2, default 0.5, wireable (flt)
  - `spread` Spread: 0 … 3, default 1 [curve 2], wireable (flt)
  - `where` Spawn mask: color (default #ffffff), wireable
  - `kick` Starting speed: 0 … 3, default 0 [curve 2], wireable (flt)
  - `life` Life: 0 … 60, default 0 s [curve 3], wireable (flt)
- Menu description: Thousands of dots. The nodes between Start and End run for every dot and decide how it moves and looks.
- GLSL source:
```js
c=>c.dot===c.n.id?{m:co('vec3(0.)'),x:fl('st.x'),y:fl('st.y'),vx:fl('st.z'),vy:fl('st.w'),hx:fl('sd.z'),hy:fl('sd.w'),age:fl('sd.x'),life:fl('(lf>0.?clamp(sd.x/lf,0.,1.):0.)'),rnd:fl('sd.y'),col:fl('(gc/max(uG.x-1.,1.))'),row:fl('(gr/max(uR-1.,1.))')}:{m:co('vec3(0.)'),...Object.fromEntries(['x','y','vx','vy','hx','hy','age','life','rnd','col','row'].map(k=>[k,fl('0.')]))}
```

### `pend` — Particles End  (category: Particles, width 220px)
- Flags: GLSL
- Outputs: `color` Color (col), `fac` Factor (flt)
- Inputs: `m` Motion (vec)
- Params:
  - `look` Look: menu: glow / solid / picture / lines / surface (default glow)
  - `pic` Picture: color (default #ffffff), wireable, shown when `v=>v('look')==='picture'||v('look')==='surface'`
  - `face` Facing: menu: upright / forward (default upright), shown when `v=>v('look')==='picture'`
  - `color` Color: color (default #ffffff), wireable
  - `size` Size: 0 … 0.5, default 0.012 [curve 3], wireable (flt), shown when `v=>v('look')!=='surface'`
  - `hold` Hold: 0 … 1, default 0, wireable (flt)
  - `drag` Slow down: 0 … 60, default 0 [curve 3], wireable (flt)
  - `side` Sideways only: 0 … 1, default 0, wireable (flt), shown when `(v,l,n)=>node(n.pair)?.p.layout==='grid'`
  - `max` Top speed: 0 … 5, default 1 [curve 2], wireable (flt)
  - `edge` Edges: menu: open / bounce / wrap (default open)
  - `die` Die: 0 … 1, default 0, wireable (flt)
- GLSL source:
```js
glsl(c){const s=c.v('v4',`texture2D(${c.k('dots')},uv)`).e;return{color:co(`${s}.rgb`),fac:fl(`min(${s}.a,1.)`)}}
```

### `pfollow` — Follow  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec)
- Inputs: `m` Motion (vec)
- Params:
  - `x` X: -1 … 2, default 0.5, wireable (flt)
  - `y` Y: -1 … 2, default 0.5, wireable (flt)
  - `str` Strength: 0 … 3, default 1, wireable (flt)
  - `speed` Speed: -3 … 3, default 0.5 [sym, curve 2], wireable (flt)
  - `swirl` Swirl: -2 … 2, default 0 [sym], wireable (flt)
  - `reach` Reach: 0 … 2, default 0 [curve 2], wireable (flt)
  - `ease` Ease in: 0.002 … 1, default 0.15 [log], wireable (flt)
- Menu description: Steers dots toward a point, around it, or with a negative speed away from it.
- GLSL source:
```js
glsl(c){const M=c.in('m','col');if(c.dot==null)return{m:co(M)};const q=c.v('v2',`vec2(${c.in('x','flt')},${c.in('y','flt')})-st.xy`).e,l=c.v('flt',`length(${q})`).e,u=c.v('v2',`${q}/(${l}+1e-4)`).e,s=c.v('flt',`${c.in('speed','flt')}*(.55+.9*sd.y)`).e,R=c.v('flt',c.in('reach','flt')).e;
    return{m:co(`(${M}+vec3((${u}*${s}*(${s}<0.?1.:smoothstep(0.,max(${c.in('ease','flt')},1e-4),${l}))+vec2(-${u}.y,${u}.x)*${s}*${c.in('swirl','flt')}-st.zw)*${c.in('str','flt')}*5.*(${R}>0.?1.-smoothstep(${R}*.5,${R},${l}):1.),0.))`)}}
```

### `pcrowd` — Crowd  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec), `near` Crowding (flt)
- Inputs: `m` Motion (vec)
- Params:
  - `avoid` Avoid: -3 … 3, default 0.6 [sym], wireable (flt)
  - `copy` Copy neighbors: 0 … 3, default 0.3, wireable (flt)
- Menu description: Makes dots keep apart and move like the ones around them.
- GLSL source:
```js
glsl(c){const M=c.in('m','col');if(c.dot==null)return{m:co(M),near:fl('0.')};const f=c.v('v4','texture2D(uField,st.xy)').e,e='1.5/128.',g=c.v('v2',`vec2(texture2D(uField,st.xy+vec2(${e},0.)).z-texture2D(uField,st.xy-vec2(${e},0.)).z,texture2D(uField,st.xy+vec2(0.,${e})).z-texture2D(uField,st.xy-vec2(0.,${e})).z)*uNorm`).e;
    return{near:fl(`(1.-exp(-${f}.z*uNorm*.25))`),m:co(`(${M}+vec3((${f}.xy/max(${f}.z,.001)-st.zw)*step(.01,${f}.z)*${c.in('copy','flt')}*5.-${g}/(1.+length(${g}))*${c.in('avoid','flt')}*3.5,0.))`)}}
```

### `psprings` — Springs  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec)
- Inputs: `m` Motion (vec)
- Params:
  - `tie` Tie: menu: sheet / threads (default sheet)
  - `str` Stiffness: 0 … 1, default 0.7, wireable (flt)
  - `shape` Keep shape: 0 … 1, default 0.3, wireable (flt)
  - `damp` Damping: 0 … 1, default 0.3, wireable (flt)
  - `len` Length: 0.1 … 4, default 1 [log], wireable (flt)
  - `wid` Width: 0.1 … 4, default 1 [log], wireable (flt), shown when `v=>v('tie')!=='threads'`
  - `bend` Bend: -1 … 1, default 0 [sym], wireable (flt)
- Menu description: Ties dots that spawn in a grid to their neighbors, like cloth, rope or jelly, and squeezes, stretches or bends them.
- GLSL source:
```js
glsl(c){const M=c.in('m','col');if(c.dot==null||node(c.dot)?.p.layout!=='grid')return{m:co(M)};const sheet=c.p.tie!=='threads',dt=c.v('flt','max(min(uDt,.05),1e-4)').e,q=c.v('flt',`min(${c.in('damp','flt')}*60.,.05/${dt})`).e,s=c.v('flt',c.in('shape','flt')).e,
    me=Object.fromEntries(['str','len','wid','bend'].map(p=>[p,c.v('flt',p==='len'||p==='wid'?`max(${c.in(p,'flt')},.05)`:c.in(p,'flt')).e])),stiff=a=>`min(pow(10.,1.+3.*${a}),.09/(${dt}*${dt}))`,k0=c.v('flt',stiff(me.str)).e,
    T=(x,y,w)=>{const need=['str',...(y?['len','bend']:[]),...(x?['wid']:[])].filter(p=>isDriven(c.n.id,p)),o=need.length?c.nb(need,x,y):[],a={...me};need.forEach((p,i)=>a[p]=`((${me[p]}+${p==='len'||p==='wid'?`max(${o[i]},.05)`:o[i]})*.5)`);
      const half=x/2<0?`(${(x/2).toFixed(1)})`:(x/2).toFixed(1),curl=`max(1.-${a.bend}*(uG.x>1.5?1.-2.*(gc+${half})/(uG.x-1.):0.),.05)`,rest=(l,w)=>x&&y?`length(vec2(${w},${l}*${curl}))`:x?`${Math.abs(x)}.*${w}`:`${Math.abs(y)}.*${l}*${curl}`;
      return`tie(st.xy,st.zw,gc+${x}.,gr+${y}.,uH*${rest(a.len,a.wid)},uH*${rest('1.','1.')},${need.includes('str')?stiff(a.str):k0}*${w},${q}*${w})`},
    L=[T(0,-1,'1.'),T(0,1,'1.'),T(0,-2,s),T(0,2,s)];if(sheet)L.push(T(-1,0,'1.'),T(1,0,'1.'),T(-2,0,s),T(2,0,s),...[[-1,-1],[1,-1],[-1,1],[1,1]].map(([x,y])=>T(x,y,`(.15+.85*${s})`)));
    return{m:co(`(${M}+vec3(${L.join('+')},0.))`)}}
```

### `pwander` — Wander  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec)
- Inputs: `m` Motion (vec)
- Params:
  - `str` Strength: 0 … 5, default 0.5 [curve 2], wireable (flt)
  - `scale` Scale: 0.2 … 40, default 5 [log], wireable (flt)
  - `rate` Change: 0 … 5, default 0.35 [curve 2], wireable (flt)
- Menu description: Makes dots drift in slowly changing directions.
- GLSL source:
```js
glsl(c){const M=c.in('m','col');if(c.dot==null)return{m:co(M)};const a=c.v('flt',`vn(vec3(st.xy*${c.in('scale','flt')},uTime*${c.in('rate','flt')}+sd.y*4.))*18.85`).e;return{m:co(`(${M}+vec3(vec2(cos(${a}),sin(${a}))*${c.in('str','flt')}*2.5,0.))`)}}
```

### `ppush` — Push  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec)
- Inputs: `m` Motion (vec)
- Params:
  - `x` X: -5 … 5, default 0 [sym, curve 2], wireable (flt)
  - `y` Y: -5 … 5, default -0.5 [sym, curve 2], wireable (flt)
- Menu description: Pushes dots by an amount across and an amount up.
- GLSL source:
```js
c=>({m:co(`(${c.in('m','col')}+vec3(${c.in('x','flt')},${c.in('y','flt')},0.))`)})
```

### `pclimb` — Climb  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec)
- Inputs: `m` Motion (vec)
- Params:
  - `pic` Picture: color (default #000000), wireable
  - `str` Strength: -5 … 5, default 1 [sym, curve 2], wireable (flt)
  - `look` Look around: 0.002 … 0.3, default 0.02 [log], wireable (flt)
- Menu description: Steers dots toward the brighter parts of a picture.
- GLSL source:
```js
glsl(c){const M=c.in('m','col');if(c.dot==null)return{m:co(M)};const L=c.v('flt',c.in('look','flt')).e,A=(x,y)=>c.at('pic',`uv.x+${x}*${L}`,`uv.y+${y}*${L}`),g=c.v('v2',`vec2(${A('1.','0.')}-${A('-1.','0.')},${A('0.','1.')}-${A('0.','-1.')})`).e;return{m:co(`(${M}+vec3(${g}/(length(${g})+.03)*${c.in('str','flt')}*2.,0.))`)}}
```

### `pcollide` — Collide  (category: Particles, width 200px)
- Flags: GLSL
- Outputs: `m` Motion (vec), `hit` Hit (flt)
- Inputs: `m` Motion (vec)
- Params:
  - `with` With: menu: picture / dots / both (default both)
  - `pic` Picture: color (default #000000), wireable, hidden when With is dots
  - `thr` Threshold: 0 … 1, default 0.5, wireable (flt), hidden when With is dots
  - `bounce` Bounce: 0 … 1, default 0.4, wireable (flt)
  - `rub` Friction: 0 … 1, default 0.5, wireable (flt)
- Menu description: Makes dots bounce off the bright parts of a picture, off each other, or both. Hit is 1 while a dot touches something.
- GLSL source:
```js
glsl(c){return{get m(){const M=c.in('m','col');if(c.dot!=null)c.wall();return co(M)},get hit(){return fl(c.dot==null?'0.':c.touch())}}}
```

### `camera` — Camera  (category: Input, width 220px)
- Flags: audio build; GLSL; custom UI
- Outputs: `color` Color (col)
- Menu description: The live camera picture.
- GLSL source:
```js
glsl(c){const S=c.cam(c.n.id);return{color:co(`texture2D(${S},clamp(uv,0.,1.)).rgb`)}}
```
- Audio build source:
```js
build(n){return{kill(){setTimeout(()=>{if(node(n.id)?.type!=='camera'){stopCam(n.id);CAMS.delete(n.id)}})}}}
```

### `sustain` — Sustain  (category: Signal, width 200px; not in the Add menu, used inside Hold)
- Flags: audio build
- Inputs: `in` Audio (sig)
- Outputs: `out` Audio (sig)
- Params: `gate` Gate: 0 … 1, default 0, wireable (flt); `hold` Hold: menu: while on / until next (default while on)
- Source:
```js
sustain:{name:'Sustain',cat:'Signal',outs:[['out','Audio','sig']],ins:[['in','Audio','sig']],params:[F('gate','Gate',0,1,0),S('hold','Hold',['while on','until next'],'while on')],
  build(n,R){const i=R.gain(1);if(!MATHOK)return{ins:{in:i},outs:{out:i}};const w=R.add(new AudioWorkletNode(ctx,'ps-sustain',{numberOfInputs:1,numberOfOutputs:1,channelCount:2,channelCountMode:'clamped-max'}));i.connect(w);
    return{ins:{in:i},outs:{out:w},ap:{gate:w.parameters.get('gate')},set(id,v){if(id==='hold')w.port.postMessage(v)},kill(){w.port.postMessage('__stop')}}}},
```

### `s2i` — Sound to Spectrogram  (category: Convert, width 200px)
- Flags: audio build, GLSL, `hears` and `sink` (its sound input counts as heard)
- Inputs: `in` Audio (sig)
- Outputs: `color` Color (col)
- Params: `len` Length: 0.5 … 10, default 4 [s], wireable (flt)

### `i2s` — Spectrogram to Sound  (category: Convert, width 200px)
- Flags: audio build
- Outputs: `out` Audio (sig)
- Params: `color` Color: color (default #000000), wireable; `pos` Position: 0 … 1, default 1, wireable (flt)

Source of both:
```js
s2i:{name:'Sound to Spectrogram',cat:'Convert',ui:EARUI,outs:[['color','Color','col']],ins:[['in','Audio','sig']],hears:1,sink:1,params:[F('len','Length',0.5,10,4,{u:'s'})],
  build(n,R){const i=R.gain(1);if(!MATHOK)return{ins:{in:i}};const w=R.add(new AudioWorkletNode(ctx,'ps-ear',{numberOfInputs:1,numberOfOutputs:1,outputChannelCount:[1],channelCount:1,channelCountMode:'explicit'}));i.connect(w);const z=R.gain(0);w.connect(z);z.connect(ctx.destination);
    const e=SPEC.get(n.id)||{q:[],head:0};SPEC.set(n.id,e);w.port.onmessage=m=>{earCol(e,m.data);e.q.push(m.data);if(e.q.length>500)e.q.shift()};return{ins:{in:i},kill(){w.port.postMessage('__stop')}}},
  glsl:c=>{const[t,h]=c.spec();return{color:c.v('col',`vec3(uv.y<0.||uv.y>1.?0.:texture2D(${t},vec2(${h}-(1.-min(uv.x,1.))*${c.in('len','flt')}*${(ctx.sampleRate/1024/512).toFixed(8)},uv.y)).r)`)}}},
```

### `mic` — Microphone  (category: Input, width 220px)
- Flags: audio build; custom UI
- Outputs: `out` Audio (sig)
- Params:
  - `gain` Gain: 0 … 4, default 1 [curve 2], wireable (ctl)
- Menu description: The live sound from the microphone.
- Audio build source:
```js
build(n,R){const g=R.gain(1),M=MICS.get(n.id);let src=null;if(M?.stream){src=ctx.createMediaStreamSource(M.stream);src.connect(g)}
    return{outs:{out:g},ap:{gain:g.gain},kill(){try{src&&src.disconnect()}catch(e){}setTimeout(()=>{if(MICS.has(n.id)&&node(n.id)?.type!=='mic')stopMic(n.id)})}}}
```

### `motion` — Device Tilt  (category: Input, width 220px)
- Flags: audio build; custom UI
- Outputs: `tx` Tilt X (flt), `ty` Tilt Y (flt), `shake` Shake (flt)
- Menu description: How the device is tilted, and how hard it is shaken.
- Audio build source:
```js
build(n,R){const a=R.cs(MOT.tx),b=R.cs(MOT.ty),c=R.cs(MOT.sh),f=()=>{smooth(a.offset,MOT.tx);smooth(b.offset,MOT.ty);smooth(c.offset,MOT.sh)};MOT.L.add(f);
    return{outs:{tx:a,ty:b,shake:c},kill(){MOT.L.delete(f)}}}
```

### `imgtex` — Image Texture  (category: Texture, width 220px)
- Flags: GLSL; custom UI; with a link also audio build, so its Every and Fetch are read
- Outputs: `color` Color (col), `alpha` Alpha (flt)
- Params:
  - `ext` Extension: menu: repeat / extend / clip (default repeat)
  - `every` Every (0 … 3600, default 0 s [curve 3]) and `get` Fetch (0 … 1, default 0), wireable (flt), only while the node uses a link
- Menu description: A picture from a file or a link.
- GLSL source:
```js
build(n,R){const I={outs:{color:R.cs(0),alpha:R.cs(0)}};return n.url?webRun(n,R,I):I},
  glsl(c){const S=c.t(c.n.id),q=c.p.ext==='repeat'?'fract(uv)':'clamp(uv,0.,1.)',v=c.v('v4',`texture2D(${S},${q})`).e,m=c.p.ext==='clip'?'(uv==clamp(uv,0.,1.)?1.:0.)':'1.';
    return{color:co(`(${v}.rgb*${m})`),alpha:fl(`(${v}.a*${m})`)}}
```

### `env` — Envelope  (category: Signal, width 200px)
- Flags: audio build
- Outputs: `value` Value (flt)
- Params:
  - `gate` Gate: 0 … 1, default 0, wireable (flt)
  - `attack` Attack: 0.001 … 10, default 0.01 s [log], wireable (ctl)
  - `decay` Decay: 0.001 … 10, default 0.2 s [log], wireable (ctl)
  - `sustain` Sustain: 0 … 1, default 0.6 %, wireable (ctl)
  - `release` Release: 0.001 … 10, default 0.4 s [log], wireable (ctl)
- Menu description: Rises when Gate turns on, settles to Sustain, and falls when Gate turns off.
- Audio build source:
```js
many(n,R,W){if(!MATHOK||['attack','decay','sustain','release'].some(k=>wdIn(n.id,k)))return null;const w=R.add(new AudioWorkletNode(ctx,'ps-env',{numberOfInputs:1,numberOfOutputs:1,outputChannelCount:[W+1]})),g=R.gain(1),ap={};g.connect(w);['attack','decay','sustain','release'].forEach(k=>ap[k]=w.parameters.get(k));return{ap,ins:{gate:g},outs:{value:w},kill(){w.port.postMessage('__stop')}}},
build(n,R){const ks=['gate','attack','decay','sustain','release'];
    if(MATHOK){const w=R.add(new AudioWorkletNode(ctx,'ps-env',{numberOfInputs:0,numberOfOutputs:1,outputChannelCount:[1]})),ap={};ks.forEach(k=>ap[k]=w.parameters.get(k));return{ap,outs:{value:w},kill(){w.port.postMessage('__stop')}}}
    if(ctx.createScriptProcessor){const cs=ks.map(()=>R.cs(0)),mg=R.add(ctx.createChannelMerger(5)),sp=R.add(ctx.createScriptProcessor(256,5,1)),z=R.gain(0),st={v:0,s:0,g:false},ap={};
      cs.forEach((c,i)=>{c.connect(mg,0,i);ap[ks[i]]=c.offset});mg.connect(sp);sp.connect(z);z.connect(ctx.destination);
      sp.onaudioprocess=e=>{const ch=i=>e.inputBuffer.getChannelData(i);envRun(st,ch(0),ch(1)[0],ch(2)[0],ch(3)[0],ch(4)[0],e.outputBuffer.getChannelData(0),ctx.sampleRate)};
      return{ap,outs:{value:sp},kill(){sp.onaudioprocess=null}}}
    return{}}
```

### `idxsw` — Index Switch  (category: Utilities, width 200px)
- Flags: audio build; GLSL; virtual socket: i; dynamic sockets
- Outputs: `out` Output (flt)
- Params:
  - `index` Index: 0 … the last input or value that is wired in, default 0 [integer, a typed number is kept inside the range], wireable (flt)
- Menu description: Passes through the input numbered Index. Each value in a diamond counts as one input.
- Source:
```js
idxsw:{name:'Index Switch',cat:'Utilities',w:200,sink:n=>packed(n)&&n.p.type!=='color',outs:[],params:[],virt:'i',
  dyn:(its,n)=>{const col=n.p?.type==='color',k=col?'col':'flt',L=slotsOf(n),num=it=>{const a=L.findIndex(s=>s.it===it),w=L.filter(s=>s.it===it).length;return w>1?`${a}–${a+w-1}`:String(a)};return{params:[F('index','Index',0,L.length-1,0,{int:1,u:'int',cap:1}),
    ...its.map(it=>col&&!n.any?C('i'+it.id,num(it),'#808080'):F('i'+it.id,num(it),-1000,1000,0,{sym:1,curve:3,k}))],outs:[['out','Output',k]]}},
  build(n,R){const out=R.gain(1),ic=R.cs(0),sc=R.gain(1/64),I={outs:{out},ins:{},ap:{index:ic.offset}};ic.connect(sc);
    slotsOf(n).forEach(({it,c:ch},j)=>{const ws=R.add(ctx.createWaveShaper()),c=new Float32Array(4097);for(let i=0;i<c.length;i++)c[i]=Math.abs((i/4096*2-1)*64-j)<0.5?1:0;ws.curve=c;sc.connect(ws);
      const g=R.gain(0),id='i'+it.id;ws.connect(g.gain);g.connect(out);if(!ch){const v=R.cs(0);v.connect(g);I.ap[id]=v.offset;return}
      if(ch===1){const q=I.ins[id]=R.gain(1);q.sp=R.add(ctx.createChannelSplitter(32));q.connect(q.sp)}I.ins[id].sp.connect(g,ch)});return I},
  glsl(c){const k=c.p.type==='color'?'col':'flt',x=c.v('flt',c.in('index','flt')).e,L=slotsOf(c.n);
    return{out:c.v(k,c.stage(L.length,(a,b)=>{let e=Z0(k);for(let j=b-1;j>=a;j--){const id='i'+L[j].it.id;e=`(abs(${x}-${j}.)<.5?${L[j].c?c.ch(id,L[j].c,null,k):c.in(id,k)}:${e})`}return e},TOGETHER.add,k).e)}}},
```

### `join` — Several wires  (hidden: not in the Add menu, never drawn)
Made by dropping a second wire on a wired input, see 7.3c.
- Source:
```js
join:{name:'Several wires',cat:'Utilities',outs:[],params:[],sink:n=>!!foldsTo(n)&&itemsOf(n).some(i=>wdIn(n.id,'i'+i.id)),
  dyn:(its,n)=>{const k=its.some(i=>{const l=linkTo(n.id,'i'+i.id);return l&&sdesc(l.from.n,l.from.s,'o').k==='col'})?'col':its.some(i=>{const l=linkTo(n.id,'i'+i.id);return l&&sdesc(l.from.n,l.from.s,'o').k==='sig'})?'sig':'flt';return{ins:its.map(i=>['i'+i.id,'Value',k]),outs:[['out','Output',k]]}},
  build(n,R){const op=foldsTo(n);if(op){if(!R.copy&&!AUD(n.id))return{outs:{out:R.cs(0)}};const F=foldInst(R,op,itemsOf(n).map(i=>['i'+i.id,wdIn(n.id,'i'+i.id)]),isSound(n.id,'out'));return{ins:F.ins,outs:{out:F.out},kill:F.kill}}
    const its=itemsOf(n),I={ins:{},outs:{}};its.forEach(i=>I.ins['i'+i.id]=R.gain(1));
    if(R.copy||!wdAll(n.id,'out')){const out=I.outs.out=R.gain(1),T=its.filter(i=>{const l=linkTo(n.id,'i'+i.id);return l&&tone(l.from.n,l.from.s)});(T.length?T:its.slice(-1)).forEach(i=>I.ins['i'+i.id].connect(out));return I}
    const m=I.outs.out=R.add(ctx.createChannelMerger(32));let c=1;
    its.forEach((it,j)=>{const g=I.ins['i'+it.id],w=wdIn(n.id,'i'+it.id),last=j===its.length-1;if(!w){if(c<32)g.connect(m,0,c++);if(last)g.connect(m,0,0);return}
      const sp=R.add(ctx.createChannelSplitter(32));g.connect(sp);for(let k=1;k<=w&&c<32;k++)sp.connect(m,k,c++);if(last)sp.connect(m,0,0)});return I},
  glsl(c){const op=foldsTo(c.n),k=KK(outsOf(c.n)[0][2])==='col'?'col':'flt';return{out:{e:op?foldGl(c,op,itemsOf(c.n).map(i=>['i'+i.id,wIn(c.n.id,'i'+i.id)]),k):c.pick(itemsOf(c.n).map(i=>'i'+i.id),k),k}}}},
```

### `reroute` — Reroute  (category: Utilities, width 200px)
- Flags: audio build; GLSL; drawn as dot; dynamic sockets
- Outputs: `out` Output (any)
- Inputs: `in` Input (any)
- Menu description: A dot for bending and splitting wires.
- GLSL source:
```js
glsl(c){const k=KK(rrKind(c.n));return{out:{e:c.in('in',k),k}}}
```
- Audio build source:
```js
build(n,R){const g=R.gain(1);return{ins:{in:g},outs:{out:g}}}
```
- Dynamic sockets source:
```js
(_,n)=>{const k=rrKind(n);return{ins:[['in','Input',k]],outs:[['out','Output',k]]}}
```

### `frame` — Frame  (category: Utilities, width 400px)
- Flags: frame
- Menu description: A labeled box. Moving it moves the nodes inside.

### `menusw` — Menu Switch  (category: Utilities, width 210px)
- Flags: audio build; GLSL; virtual socket: i; dynamic sockets
- Outputs: `out` Output (flt)
- Inputs: `i1` A (flt), `i2` B (flt)
- Params:
  - `menu` Menu: menu: A / B (default A)
- Menu description: Passes through the input picked in its dropdown.
- GLSL source:
```js
glsl(c){const its=itemsOf(c.n),k=c.p.type==='color'?'col':'flt',it=its.find(i=>i.name===c.p.menu)||its[0];return{out:{e:it?c.in('i'+it.id,k):Z0(k),k}}}
```
- Audio build source:
```js
build(n,R){const out=R.gain(1),I={ins:{},outs:{out}},gs={};for(const it of itemsOf(n)){const g=R.gain(0);g.connect(out);I.ins['i'+it.id]=g;gs[it.name]=g}
    I.set=(id,v)=>{if(id!=='menu')return;const its=itemsOf(n),sel=its.some(i=>i.name===v)?v:its[0]?.name;for(const nm in gs)gs[nm].gain.setTargetAtTime(nm===sel?1:0,now(),0.004)};return I}
```
- Dynamic sockets source:
```js
(its,n)=>{const k=n.p?.type==='color'?'col':'flt';return{params:[S('menu','Menu',its.length?its.map(i=>i.name):['—'],its[0]?.name??'—')],ins:its.map(i=>['i'+i.id,i.name,k]),outs:[['out','Output',k]]}}
```

### `sepcol` — Separate Color  (category: Color, width 200px)
- Flags: GLSL; rebuild on menu: mode; dynamic sockets
- Outputs: `r` Red (flt), `g` Green (flt), `b` Blue (flt)
- Params:
  - `mode` Mode: menu: rgb / hsv (default rgb)
  - `color` Color: color (default #e8643c), wireable
- Menu description: Splits a color into Red, Green and Blue, or Hue, Saturation and Value.
- GLSL source:
```js
glsl(c){const x=c.v('col',c.in('color','col')).e,v=c.p.mode==='hsv'?c.v('v3',`rgb2hsv(${x})`).e:x;return{r:fl(v+'.x'),g:fl(v+'.y'),b:fl(v+'.z')}}
```
- Dynamic sockets source:
```js
(its,n)=>{const h=n.p?.mode==='hsv';return{outs:[['r',h?'Hue':'Red','flt'],['g',h?'Saturation':'Green','flt'],['b',h?'Value':'Blue','flt']]}}
```

### `combcol` — Combine Color  (category: Color, width 200px)
- Flags: GLSL; rebuild on menu: mode; dynamic sockets
- Outputs: `color` Color (col)
- Params:
  - `mode` Mode: menu: rgb / hsv (default rgb)
  - `r` Red: 0 … 1, default 0.8, wireable (flt)
  - `g` Green: 0 … 1, default 0.4, wireable (flt)
  - `b` Blue: 0 … 1, default 0.2, wireable (flt)
- Menu description: Builds a color from Red, Green and Blue, or Hue, Saturation and Value.
- GLSL source:
```js
glsl(c){const v=`vec3(${c.in('r','flt')},${c.in('g','flt')},${c.in('b','flt')})`;return{color:co(c.p.mode==='hsv'?`hsv2rgb(${v})`:v)}}
```
- Dynamic sockets source:
```js
(its,n)=>{const h=n.p?.mode==='hsv';return{params:[S('mode','Mode',['rgb','hsv'],'rgb'),F('r',h?'Hue':'Red',0,1,0.8),F('g',h?'Saturation':'Green',0,1,0.4),F('b',h?'Value':'Blue',0,1,0.2)]}}
```

### `imgout` — Image Output  (category: Output, width 260px)
- Flags: GLSL; custom UI
- Params:
  - `color` Color: color (default #808080), wireable
- Menu description: Shows an image.
- GLSL source:
```js
()=>({})
```

### `sfile` — Sound File  (category: Input, width 240px)
- Flags: audio build; custom UI
- Outputs: `out` Audio (sig)
- Params:
  - `gate` Gate: 0 … 1, default 1, wireable (flt)
  - `speed` Speed: 0.1 … 4, default 1 x [log], wireable (flt)
  - `play` Play: menu: repeat / once (default repeat)
  - `every` Every (0 … 3600, default 0 s [curve 3]) and `get` Fetch (0 … 1, default 0), wireable (flt), only while the node uses a link
- Menu description: A sound from a file or a link. It plays while Gate is on, or with Once, one time through whenever Gate turns on.
- Audio build source:
```js
many(n,R,W){return this.build(n,R,W)},
  build(n,R,W){const B=sndOf(n);if(n.snd&&!B)readSnd(n.snd).then(b=>{const m=node(n.id);if(b&&m?.snd===n.snd)rebuildNode(m)});const I=playSnd(n,R,W,B);return n.url?webRun(n,R,I):I}
```

## C. Group templates (`TPL`)

Each is a group node with its Group Input (IN) and Group Output (OUT) and the nodes inside. Links read `from.socket→to.socket`; node numbers are local. A nested group that is a copy of another template is named instead of repeated; values written on it (`{"i2":…}`) are the settings of its inputs.

It uses these:
```js
/* the shape of a sound, green up to where it is playing */
function waveView(cv,I,B){const g=cv.getContext('2d');
    let was='',top=null,W=0;const peaks=()=>{W=cv.width;top=new Float32Array(W);if(!B)return;const x=B.getChannelData(0),s=x.length/W;let m=1e-6;for(let i=0;i<W;i++){let v=0;const e=Math.min(x.length,(i+1)*s);for(let j=Math.floor(i*s);j<e;j+=1+(s>>9))v=Math.max(v,Math.abs(x[j]));top[i]=v;m=Math.max(m,v)}for(let i=0;i<W;i++)top[i]/=m};
    I.draw=()=>{if(!cv.clientWidth)return;if(cv.width!==Math.round(cv.clientWidth*dpr)){cv.width=Math.round(cv.clientWidth*dpr);cv.height=Math.round(cv.clientHeight*dpr)}const at=Math.round((I.at<0?-1:I.at)*cv.width),k=at+'|'+cv.width+'|'+cv.height;if(k===was)return;was=k;if(!top||W!==cv.width)peaks();
      const H=cv.height,p=Math.max(2,Math.round(2*dpr));g.clearRect(0,0,W,H);for(let i=0;i<W;i+=p+1){let v=0;for(let j=i;j<i+p&&j<W;j++)v=Math.max(v,top[j]);const h=Math.max(1,v*H*.86);g.fillStyle=i<=at?'#6fd3a8':'#4b515b';g.fillRect(i,(H-h)/2,p,h)}}}
/* plays a sound with Gate, Speed and Play */
function playSnd(n,R,W,B){if(!MATHOK)return{};
  const w=R.add(new AudioWorkletNode(ctx,'ps-sample',{numberOfInputs:W?2:0,numberOfOutputs:1,outputChannelCount:[W?W+1:Math.min(2,B?.numberOfChannels||1)]})),ins={};if(W)['gate','speed'].forEach((k,i)=>{(ins[k]=R.gain(1)).connect(w,0,i)});const I={at:-1,ins,ap:{gate:w.parameters.get('gate'),speed:w.parameters.get('speed')},outs:{out:w},set(id,v){if(id==='play')w.port.postMessage({loop:v!=='once'})},kill(){w.port.postMessage('__stop')}};
    if(B)w.port.postMessage({d:Array.from({length:Math.min(2,B.numberOfChannels)},(_,c)=>B.getChannelData(c))});w.port.onmessage=e=>{I.at=e.data};return I}
```

### `data` — Data  (category: Input, width 260px)
- Flags: audio build; custom UI
- Outputs: `v<item id>` (flt) per picked value
- Params, only while the node uses a link:
  - `every` Every: 0 … 3600, default 0 s [curve 3], wireable (flt)
  - `get` Fetch: 0 … 1, default 0, wireable (flt)
- Menu description: Numbers from JSON or a table (CSV), from a file or a link. Every picked value has its own output.
- Source, with everything Image Texture, Sound File and AI Model share with it:
```js
/* ---------- files and links ----------
   Image Texture, Sound File, Data and AI Model load a file or a web address. The address is n.url. A file is kept in the node: n.img (a picture), n.snd (the name of a sound in SNDS) or n.txt (data). A model is too big for that, so the browser keeps it. n.fk names a file of data or a model by its content, and n.file is what it was called.
   AI Model has three types: `aipic` while its answer is a picture, `aisd` with Stable Diffusion and `ai` otherwise.
   WEBR: webKey → what came back, shared by every node that wants the same. WEBS: node → its download */
const WANT={imgtex:'image',sfile:'sound',data:'data',ai:'model',aipic:'model'},wantOf=n=>n.type==='aisd'?'model':WANT[n.type],WORD={image:'a picture',sound:'a sound',data:'data',model:'an AI model'};
const WEBR=new Map(),WEBS=new Map(),isAi=n=>n?.type==='ai'||n?.type==='aipic',isWeb=n=>n?.type==='data'||isAi(n),webKey=n=>WANT[n.type]&&(n.url||n.fk)?WANT[n.type]+' '+(n.url||n.fk):'',webOf=n=>WEBR.get(webKey(n)),webDrop=x=>{if(x?.src)URL.revokeObjectURL(x.src);if(x?.key)aiSend({op:'drop',key:x.key}).catch(()=>{})};let CSPAT=-1e9;
document.addEventListener('securitypolicyviolation',e=>{if(/connect/.test(e.effectiveDirective))CSPAT=performance.now()});
const webUrl=t=>{t=t.trim();if(!t)return'';try{const u=new URL(/^[a-z][a-z\d+.-]*:\/\//i.test(t)?t:'https://'+t);return/^https?:$/.test(u.protocol)?u.href:null}catch(e){return null}};
const webNum=v=>typeof v==='number'||typeof v==='boolean'?+v:typeof v==='string'&&v.trim()!==''?Number(v):NaN,isNum=v=>isFinite(webNum(v));
/* every number in the data. A path is a list of keys, and null in it stands for each item of a list */
function webFind(data){const out=new Map(),add=p=>{const k=JSON.stringify(p);if(!out.has(k)&&out.size<300)out.set(k,p)};
  const go=(v,p)=>{if(p.length>12||out.size>=300)return;if(Array.isArray(v)){if(p.includes(null)){if(v.length<=8)v.forEach((x,i)=>go(x,[...p,i]))}else v.slice(0,50).forEach(x=>go(x,[...p,null]))}
    else if(v&&typeof v==='object')for(const k of Object.keys(v))go(v[k],[...p,k]);else if(isNum(v))add(p)};go(data,[]);return[...out.values()]}
function webRead(v,p){for(let i=0;i<p.length;i++){if(p[i]===null)return Array.isArray(v)?v.map(x=>webRead(x,p.slice(i+1))):[];v=v?.[p[i]]}const x=webNum(v);return isFinite(x)?x:0}
const webName=p=>{const q=p.filter(k=>k!==null),l=q[q.length-1];return typeof l==='number'?`${q[q.length-2]??'Value'} ${l+1}`:l??'Value'};
/* the values of one output: a number, or up to 31 of a list */
const webVals=(n,it)=>{if(isAi(n))return aiVals(n,it);const d=webOf(n)?.data,v=d===undefined?0:webRead(d,it.path);return Array.isArray(v)?v.slice(0,31):v},webWide=(n,s)=>{const it=(n.items||[]).find(i=>'v'+i.id===s);if(it&&isAi(n))return aiWide(n,it);const v=it&&webVals(n,it);return Array.isArray(v)?v.length:0};
/* a table with commas, semicolons or tabs, as one list per column */
function webTable(t){const L=t.trim().split(/\r?\n/).slice(0,20000),D=[',',';','\t'].map(d=>[L[0].split(d).length,d]).sort((a,b)=>b[0]-a[0])[0][1];
  const row=l=>{const o=[];let c='',q=false;for(let i=0;i<l.length;i++){const x=l[i];if(q){if(x!=='"')c+=x;else if(l[i+1]==='"'){c+=x;i++}else q=false}else if(x==='"')q=true;else if(x===D){o.push(c);c=''}else c+=x}o.push(c);return o};
  const T=L.map(row),w=T[0].length;if(T.length<2||T.filter(x=>x.length===w).length<T.length*.9)return null;const head=T[0].some(x=>!isNum(x))?T.shift():null,o={};
  for(let i=0;i<w;i++){const c=T.map(x=>x[i]);if(c.some(isNum)){let k=head?.[i]?.trim()||'Column '+(i+1);while(k in o)k+=' ';o[k]=c}}return Object.keys(o).length?o:null}
/* reads what came back as what the node wants */
async function webParse(b,want,url){const h=new Uint8Array(await b.slice(0,8).arrayBuffer());if(/^\s*<(!doctype|html)/i.test(await b.slice(0,300).text()))throw Error(`This is a web page, not ${WORD[want]}`);
  if(want==='model'){if(h[0]===8&&h[1]>0&&h[1]<32||String.fromCharCode(...h.slice(4))==='ORTM')return aiOpen(b,url);throw Error('This is not an AI model in the ONNX format')}
  const pic=async()=>{const src=URL.createObjectURL(b);try{const im=new Image();await new Promise((y,x)=>{im.onload=y;im.onerror=x;im.src=src});return{kind:'image',img:squarePic(im),src,note:`${im.width} × ${im.height}`}}catch(e){URL.revokeObjectURL(src);return null}};
  const snd=async()=>{try{const buf=await ctx.decodeAudioData(await b.arrayBuffer());return{kind:'sound',buf,note:fmt(buf.duration,'s')}}catch(e){return null}};
  const dat=async()=>{const t=await b.text();let data;try{data=JSON.parse(t)}catch(e){data=t.slice(0,2000).includes('\0')?null:webTable(t)}if(data==null)return null;
    const paths=webFind(data);if(!paths.length)throw Error('There are no numbers in this data');return{kind:'data',data,paths,note:paths.length===1?'1 value':`${paths.length} values`}};
  const o=await{image:pic,sound:snd,data:dat}[want]();if(o)return o;throw Error(`This is not ${WORD[want]} the app can read`)}
const webSay=id=>{const n=node(id),t=els.get(id)?.querySelector('.sst'),S=WEBS.get(id);if(t&&n){const bad=S?.err||isAi(n)&&AIM.get(id)?.err,was=!t.textContent;t.textContent=S?.busy?(S.got>1e6?`Downloading… ${(S.got/1e6).toFixed(1)} MB`:'Downloading…'):bad||[webOf(n)&&n.fk&&n.file,webOf(n)?.note,isAi(n)&&AIM.get(id)?.ms&&Math.round(AIM.get(id).ms)+' ms'].filter(Boolean).join(', ');t.classList.toggle('bad',!S?.busy&&!!bad);if(was!==!t.textContent)requestAnimationFrame(drawWires)}};
/* models are big, so the browser keeps the last 8 */
const KEPT='procstudio.models',keptAt=k=>k.replace(/^file:/,'https://file.invalid/'),webKept=async k=>{try{return await(await(await caches.open(KEPT)).match(keptAt(k)))?.blob()}catch(e){}},webKeep=async(k,b)=>{try{const c=await caches.open(KEPT),url=keptAt(k);await c.delete(url);await c.put(url,new Response(b));for(const k of(await c.keys()).slice(0,-8))await c.delete(k)}catch(e){}};
async function webGet(id){const n=node(id),key=n&&webKey(n),url=n?.url,want=n&&WANT[n.type];if(!key)return;let S=WEBS.get(id);if(S?.busy&&S.key===key)return;S?.stop?.abort();const stop=new AbortController();S={key,busy:true,stop,at:performance.now()};WEBS.set(id,S);webSay(id);let late=0,R=null;const wait=()=>{clearTimeout(late);late=setTimeout(()=>{S.slow=true;stop.abort()},30000)};wait();
  try{if(want==='model'&&sdLink(url)){await sdFind(sdOf(url));clearTimeout(late);if(WEBS.get(id)===S&&node(id)===n){WEBS.delete(id);n.type='aisd';delete n.items;delete n.feed;webRebuild(n);commit()}return}
    let b=n.txt!=null?new Blob([n.txt]):want==='model'&&!(url&&WEBR.has(key))?await webKept(url||n.fk):null;const had=!!b;if(!b&&!url)throw Error(`Open ${n.file||'the file'} again. This browser no longer has it`);if(!b){const res=await fetch(url,{signal:stop.signal,credentials:'omit',referrerPolicy:'no-referrer',cache:WEBR.has(key)?'no-cache':'default'});if(!res.ok)throw Error(`The site answered with error ${res.status}`);
      /* the time limit starts again with every piece that arrives */const L=[],rd=res.body.getReader();for(let at=0;;){const{done,value}=await rd.read();if(done)break;L.push(value);S.got=(S.got||0)+value.length;wait();if(performance.now()-at>200){at=performance.now();webSay(id)}}b=new Blob(L,{type:res.headers.get('content-type')||''})}
    clearTimeout(late);R=await webParse(b,want,url);if(R.key&&!had)webKeep(url,b)}
  catch(e){if(e instanceof TypeError)await new Promise(y=>setTimeout(y,60));S.err=S.slow?'The site took too long to answer':!(e instanceof TypeError)?e.message:performance.now()-CSPAT<2000?'This page is not allowed to download. It works in the app on its own page':navigator.onLine===false?'There is no internet connection':'The address is wrong, or this site does not let web apps download from it'}
  clearTimeout(late);S.busy=false;if(WEBS.get(id)!==S)return webDrop(R);
  if(R)webPut(key,R);else webSay(id)}
function webPut(key,R){const was=WEBR.get(key);WEBR.delete(key);WEBR.set(key,R);if(was)setTimeout(webDrop,1000,was);const used=new Set(G.nodes.map(webKey));for(const[u,x]of WEBR){if(WEBR.size<=16)break;if(!used.has(u)){webDrop(x);WEBR.delete(u)}}
  for(const m of G.nodes)if(webKey(m)===key)webTake(m)}
/* puts what came back into a node. Only a change of shape builds it again; new numbers just move the values */
function webTake(n){const r=webOf(n);if(!r)return;const I=inst.get(n.id),S=WEBS.get(n.id);if(S&&!S.busy)delete S.err;if(r.kind==='model')return aiTake(n);
  if(r.kind==='image'){const t=els.get(n.id)?.querySelector('.itp');if(t){const was=t.hidden;t.src=r.src;t.hidden=false;if(was)requestAnimationFrame(drawWires)}imgDirty=true;return webSay(n.id)}
  if(r.kind==='data'&&I?.shape===webShape(n)){[I,...CPS.get(n.id)||[]].forEach(x=>x.put?.());webList(n);return webSay(n.id)}
  webRebuild(n)}
function webRebuild(n){const has=new Set(outsOf(n).map(o=>o[0])),ins=new Set(paramsOf(n).map(p=>p.id));G.links.filter(l=>l.from.n===n.id&&!has.has(l.from.s)||l.to.n===n.id&&!ins.has(l.to.s)).forEach(rmLink);rebuildNode(n);refresh()}
const webShape=n=>(n.items||[]).map(i=>i.id+':'+webWide(n,'v'+i.id)).join();
const webShow=v=>{const f=x=>String(Number.isInteger(x)?x:+x.toPrecision(5));if(Array.isArray(v))v=v.filter(x=>x!==NIL);return Array.isArray(v)?!v.length?'–':`${v.length} × ${v.slice(0,3).map(f).join(', ')}${v.length>3?'…':''}`:f(v)};
/* the values to pick from. The rows stay when only their numbers change, so a click never misses */
function webList(n){const L=els.get(n.id)?.querySelector('.wlist'),r=webOf(n),ai=isAi(n);if(!L||!ai&&!r?.data)return;const now=ai?aiPaths(n):r.paths,on=new Set((n.items||[]).map(i=>JSON.stringify(i.path))),all=[...now],have=new Set(all.map(p=>JSON.stringify(p)));for(const i of n.items||[])if(!have.has(JSON.stringify(i.path)))all.unshift(i.path);
  const K=all.map(p=>JSON.stringify(p)),off=k=>now.length>0&&!have.has(k),val=(p,k)=>off(k)?'missing':!now.length?'':webShow(ai?aiRead(n,p):webRead(r.data,p)),sig=K.map(k=>k+on.has(k)+off(k)).join(),was=L.hidden;L.hidden=!all.length;if(was!==L.hidden)requestAnimationFrame(drawWires);
  if(L._sig===sig){[...L.children].forEach((b,i)=>{b.lastChild.textContent=val(all[i],K[i])});return}L._sig=sig;const y=L.scrollTop;
  L.innerHTML=all.map((p,i)=>{const k=K[i],nm=ai?aiLabel(n,p):p.filter(x=>x!==null).map(x=>typeof x==='number'?x+1:x).join(' › ')||'Value';return`<button type="button" class="${on.has(k)?'on':''}${off(k)?' gone0':''}" aria-pressed="${on.has(k)}" data-w="${esc(k)}" title="${esc(nm)}"><span>${esc(nm)}</span><em>${esc(val(p,k))}</em></button>`}).join('');L.scrollTop=y}
const OPENS={image:['image','image/*'],sound:['sound','audio/*,.wav,.mp3,.m4a,.ogg,.flac'],data:['data','.json,.geojson,.csv,.tsv,.txt,application/json,text/csv'],model:['model','.onnx,.ort']};
const SRCUI={html:n=>{const k=wantOf(n),src=k==='image'&&(n.url?webOf(n)?.src:n.img);return`${k==='image'?`<img class="itp" alt=""${src?` src="${src}"`:' hidden'}>`:k==='sound'?'<canvas class="roll" aria-label="Sound"></canvas>':n.type==='aipic'||n.type==='aisd'?'':'<div class="wlist" hidden></div>'}${k==='model'?'<div class="two">':''}<input class="wurl" type="text" inputmode="url" spellcheck="false" autocomplete="off" aria-label="Link" placeholder="Link" value="${esc(n.url||'')}">${k==='model'?'<button type="button" class="prs" title="Choose a model" aria-label="Choose a model" aria-haspopup="menu"><svg viewBox="0 0 16 16"><path d="M1.5 3.5h4.2l1.6 2h7.2v7.5h-13z" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/></svg></button></div>':`<button type="button" class="itb">Open ${OPENS[k][0]}</button>`}<input class="fin" type="file" accept="${OPENS[k][1]}" hidden><small class="sst" role="status"></small>`},
  mount(el,n){const a=el.querySelector('.wurl'),L=el.querySelector('.wlist'),f=el.querySelector('.fin');const go=()=>{const u=webUrl(a.value);if(u===null){WEBS.get(n.id)?.stop?.abort();WEBS.set(n.id,{key:webKey(n),err:'This is not a web address'});return n.type==='aisd'?sdSay():webSay(n.id)}if(u!==(n.url||'')){pushUndo();WEBS.get(n.id)?.stop?.abort();WEBS.delete(n.id);const sd=n.type==='aisd';sdLeave(n);if(u){n.url=u;for(const k of['img','snd','fk','file','txt'])delete n[k]}else delete n.url;
        if(n.type==='data'&&n.items&&webOf(n)){const has=new Set(webOf(n).paths.map(p=>JSON.stringify(p)));n.items=n.items.filter(i=>has.has(JSON.stringify(i.path))||G.links.some(l=>l.from.n===n.id&&l.from.s==='v'+i.id))}sd?webRebuild(n):rebuildNode(n);refresh();imgDirty=true;commit()}else if(u)webGet(n.id)};
    a.addEventListener('keydown',e=>{e.stopPropagation();if(e.key==='Enter'){go();a.blur()}if(e.key==='Escape'){a.value=n.url||'';a.blur()}});a.addEventListener('change',()=>{if(webUrl(a.value)!==(n.url||''))go()});
    const pb=el.querySelector('.prs');pb?pb.addEventListener('click',()=>openPresets(pb,[['Select file',''],...Object.entries(AIPRE).map(([k,x])=>[k,`<small>${x.d}, ${x.mb} MB</small>`])],k=>AIPRE[k]?aiPreset(n,k):f.click())):el.querySelector('.itb').addEventListener('click',()=>f.click());f.addEventListener('change',()=>{if(f.files[0])openFile(n,f.files[0]);f.value=''});
    if(L){webList(n);L.addEventListener('wheel',e=>{if(L.scrollHeight>L.clientHeight)e.stopPropagation()});L.addEventListener('click',e=>{const b=e.target.closest('[data-w]');if(!b)return;const p=JSON.parse(b.dataset.w),its=n.items||[],i=its.findIndex(x=>JSON.stringify(x.path)===b.dataset.w);pushUndo();
      n.items=i<0?[...its,{id:Math.max(0,...its.map(x=>x.id))+1,name:isAi(n)?aiName(n,p):webName(p),path:p}]:its.filter((_,j)=>j!==i);const y=L.scrollTop;webRebuild(n);if(isAi(n))aiTake(n);const M=els.get(n.id)?.querySelector('.wlist');if(M)M.scrollTop=y;commit()})}
    if(WANT[n.type]==='sound')waveView(el.querySelector('.roll'),inst.get(n.id),sndOf(n));webSay(n.id)}};
const sndOf=n=>n.url?webOf(n)?.buf:SBUF.get(n.snd);
/* models that are known to work, with the settings they need. Rain Princess, Mosaic and Candy are Fast Neural Style from the ONNX Model Zoo (Apache 2.0). Line Drawing is Informative Drawings by Chan, Durand and Isola (MIT), made into ONNX by rocca */
const HF='https://huggingface.co/',aiPic1=(url,input,h,out,p)=>({type:'aipic',url:HF+url,feed:[{name:input,type:'float32',c:3,h,w:h,lay:'nchw'}],items:[{id:1,name:'Color',path:[out]}],p:{rng:'unit',orng:'unit',size:256,...p}}),
  aiStyle=(name,rev)=>aiPic1(`onnxmodelzoo/${name}-9/resolve/${rev}/${name}-9.onnx`,'input1',224,'output1',{rng:'byte',orng:'byte'});
const AIPRE={'Stable Diffusion':{d:'A new picture from words and a rough picture',mb:882,n:()=>({type:'aisd',url:SDURL,p:{}})},
  'Line Drawing':{d:'Pencil lines',mb:17,n:()=>aiPic1('rocca/informative-drawings-line-art-onnx/resolve/d38eccbd448cdcd228fb81d708506e5e60b41ccb/model.onnx','input',0,'output')},
  'Rain Princess':{d:'Bold brush strokes',mb:7,n:()=>aiStyle('rain-princess','205625e4c00565b6c0946814de6165116b271e58')},
  'Mosaic':{d:'Stained glass',mb:7,n:()=>aiStyle('mosaic','9a267ba8540fba8fb12bc78f3770e0fd9c923c56')},
  'Candy':{d:'Bright curls',mb:7,n:()=>aiStyle('candy','f24fcf558bd4564360f41cf3b5321975a33f962f')}};
const aiDepth=()=>aiPic1('onnx-community/depth-anything-v2-small/resolve/4472b7362082ad9968fee890ca0f1e5aca36b93d/onnx/model_fp16.onnx','pixel_values',0,'predicted_depth',{rng:'imagenet',orng:'stretch',size:252});
/* these are known to be slow on the processor, so they begin on the graphics card */
const aiHeavy=url=>!!url&&[aiDepth,...Object.values(AIPRE).map(x=>x.n)].some(f=>f().url===url);
/* puts one in a node. The first picture going in and the first picture coming out stay wired */
function aiPreset(n,k){const x=AIPRE[k].n();if(x.url===n.url)return;pushUndo();WEBS.get(n.id)?.stop?.abort();WEBS.delete(n.id);
  const pic=[...new Set(['color',...(n.feed||[]).flatMap((f,i)=>f.lay?['i'+(i+1)]:[])])],outs=n.type==='ai'?[]:sockList(n,'out').map(o=>o.id),li=G.links.find(l=>l.to.n===n.id&&pic.includes(l.to.s)),lo=G.links.filter(l=>l.from.n===n.id&&l.from.s===outs[0]),ends=[li&&{...li.from},lo.map(l=>({...l.to}))];
  if(li)rmLink(li);lo.forEach(rmLink);sdLeave(n);aiSweep(n.id);for(const q of['fk','file','items','feed','flat'])delete n[q];const{p,...rest}=x;Object.assign(n,rest);Object.assign(n.p,p);webRebuild(n);
  const sd=n.type==='aisd';if(ends[0])addLink(ends[0],{n:n.id,s:sd?'color':'i1'});for(const to of ends[1])addLink({n:n.id,s:sd?'color':'v1'},to);refresh();imgDirty=true;commit()}
/* a file from this computer takes the place of a link */
async function openFile(n,f,noUndo){const want=wantOf(n);if(want==='image')return loadImgFile(n,f,noUndo);if(want==='sound')return loadSndFile(n,f,noUndo);
  try{const txt=want==='data'?await f.text():null;if(txt?.length>2e6)throw Error('This file is too big to keep in a project. A link to it works');const u=new Uint8Array(await f.arrayBuffer());let h=2166136261;for(let i=0;i<u.length;i+=1+(u.length>>18))h=Math.imul(h^u[i],16777619);
    const R=await webParse(f,want),m=node(n.id);if(!m)return webDrop(R);if(!noUndo)pushUndo();WEBS.get(m.id)?.stop?.abort();WEBS.delete(m.id);delete m.url;m.fk='file:'+(h>>>0).toString(36)+u.length.toString(36);m.file=f.name;if(txt!=null)m.txt=txt;else webKeep(m.fk,f);if(m.type==='aisd'){sdLeave(m);webRebuild(m)}else rebuildNode(m);refresh();webPut(webKey(m),R);commit()}
  catch(e){WEBS.set(n.id,{key:webKey(n),err:e.message});n.type==='aisd'?sdSay():webSay(n.id)}}
/* starts the first download. After that, Every counts in seconds and Fetch starts one when it turns on */
function webRun(n,R,I){const ev=probe(R,+n.p.every),gt=R.cs(+n.p.get),an=R.add(ctx.createAnalyser()),z=R.gain(0),b=new Float32Array(2048);an.fftSize=2048;gt.connect(an);an.connect(z);z.connect(ctx.destination);I.ap={...I.ap,every:ev.p,get:gt.offset};I.ins=I.ins||{};if(R.copy)return I;let was=null;
  setTimeout(()=>{if(node(n.id)!==n||!webKey(n)||RESTS.has(n.id))return;const r=webOf(n);if(r){if(r.kind==='model'&&!aiSame(n,r)||r.kind==='data'&&I.shape!==webShape(n))webTake(n)}else if(WEBS.get(n.id)?.key!==webKey(n))webGet(n.id)});
  I.tick=()=>{if(paused||!webKey(n)||RESTS.has(n.id))return;/* it was resting until now */if(!webOf(n)&&WEBS.get(n.id)?.key!==webKey(n))return webGet(n.id);if(!n.url)return;an.getFloatTimeDomainData(b);let on=false;for(const v of b)if(v>.5){on=true;break}const s=isDriven(n.id,'every')?ev.val():+n.p.every,S=WEBS.get(n.id),go=on&&was===false||s>0&&performance.now()-(S?.at??-1e9)>=Math.max(1,s)*1000;was=on;if(go&&!S?.busy)webGet(n.id)};return I}
const WEBP=[P('every','Every',0,3600,0,{curve:3,u:'s',mod:1,k:'flt',when:(v,w,n)=>!!n?.url}),P('get','Fetch',0,1,0,{mod:1,k:'flt',when:(v,w,n)=>!!n?.url})];
DEFS.imgtex.params.push(...WEBP);DEFS.sfile.params.push(...WEBP);
Object.assign(DEFS,{
data:{name:'Data',cat:'Input',w:260,ui:SRCUI,outs:[],params:WEBP,
  dyn:its=>({outs:its.map(i=>['v'+i.id,i.name,'flt'])}),
  build(n,R){const I={outs:{},shape:webShape(n)},puts=[];for(const it of n.items||[]){const w=webWide(n,'v'+it.id),C=Array.from({length:w+1},()=>R.cs(0)),val=c=>{const v=webVals(n,it);return Array.isArray(v)?v[Math.max(0,c-1)]??0:v};
      if(w){const m=I.outs['v'+it.id]=R.add(ctx.createChannelMerger(w+1));C.forEach((x,c)=>x.connect(m,0,c))}else I.outs['v'+it.id]=C[0];C.forEach((x,c)=>{x.offset.value=val(c);let was=val(c);puts.push(()=>{const v=val(c);if(v===was)return;/* a place that is not in use has to say so exactly */if(v===NIL||was===NIL){x.offset.cancelScheduledValues(now());x.offset.setValueAtTime(v,now())}else smooth(x.offset,v);was=v})})}
    I.put=()=>puts.forEach(f=>f());return webRun(n,R,I)}}});
```

### `ai` and `aipic` — AI Model  (category: Analyze, width 260px)
- One menu entry. The node's type is `aipic` while the model answers with a picture, `aisd` with Stable Diffusion (next section) and `ai` otherwise.
- Flags: audio build; custom UI; reads its inputs like the other Analyze nodes (`percept`); `aipic` also shows the model's answer
- Inputs: `i1`, `i2`, … one per input of the model (col or flt)
- Outputs: `v<item id>` per picked value (flt), or per picture it answers with (col)
- Params: `rng` Input Range, `size` Size, `orng` Output Range, `cols` Columns, `rows` Rows, `keep` Keep Order, `least` Threshold (section 14), and `every` and `get` as on Data
- Menu description: Runs an AI model in the ONNX format, from a file or a link. It has the inputs and results the model was made with.
- Source:
```js
/* ---------- AI models ----------
   Takes models in the ONNX format. The inputs of the model become the inputs of the node (n.feed), and what it answers can be picked from the list, like data.
   ONNX Runtime Web does the work in a worker, so neither the sound nor the picture ever waits for it. It is the one thing the app gets from elsewhere, and only when there is a model. What goes into a model stays on this computer.
   AIM: node → its last answer. AIQ: the questions the worker has not answered yet */
const AIORT='https://cdn.jsdelivr.net/npm/onnxruntime-web@1.31.1/dist/';
function aiWorker(V){const M=new Map();let ort=null,line=Promise.resolve();
  const half=v=>{const f=new Float32Array([v]),x=new Int32Array(f.buffer)[0],s=x>>16&32768,e=(x>>23&255)-112,m=x&8388607;return e<=0?s:e>30?s|31744:s|e<<10|m>>13},whole=v=>{const e=v>>10&31,m=v&1023,s=v>>15?-1:1;return e?e===31?s*1e30:s*2**(e-15)*(1+m/1024):s*2**-14*m/1024};
  const KIND={float32:Float32Array,float64:Float64Array,float16:globalThis.Float16Array||Uint16Array,uint8:Uint8Array,int8:Int8Array,uint16:Uint16Array,int16:Int16Array,int32:Int32Array,uint32:Uint32Array,int64:BigInt64Array,uint64:BigUint64Array,bool:Uint8Array};
  const open=(b,ep)=>ort.InferenceSession.create(b,{executionProviders:[ep],logSeverityLevel:3});
  const tensor=f=>{const T=KIND[f.type];if(!T)throw Error('This model takes values the app cannot make');const d=new T(f.shape.reduce((a,b)=>a*b,1)),put=/int64/.test(f.type)?v=>BigInt(Math.round(v)):T===Uint16Array&&f.type==='float16'?half:/int/.test(f.type)?Math.round:v=>v;
    if(f.px){const{px,w,h,c:C,hwc}=f,lut=Array.from({length:3},(_,c)=>Array.from({length:256},(_,v)=>put(f.rng==='byte'?v:f.rng==='signed'?v/127.5-1:f.rng==='imagenet'?(v/255-[.485,.456,.406][c])/[.229,.224,.225][c]:v/255)));
      for(let y=0;y<h;y++)for(let x=0;x<w;x++){const s=((h-1-y)*w+x)*4,p=y*w+x;if(C===1)d[p]=lut[0][Math.round(.2126*px[s]+.7152*px[s+1]+.0722*px[s+2])];else for(let c=0;c<C;c++)d[hwc?p*C+c:c*w*h+p]=c<3?lut[c][px[s+c]]:put(f.rng==='byte'?255:1)}}
    else for(let i=0;i<d.length;i++)d[i]=put(f.v.length===1?f.v[0]:f.v[i]??0);return new ort.Tensor(f.type,d,f.shape)};
  const job=async({op,key,buf,feeds,only,card:first})=>{if(op==='drop'){const S=M.get(key);M.delete(key);await S?.s.release();return{}}
    if(!ort)try{const o=await import(V+'ort.webgpu.min.mjs');o.env.wasm.wasmPaths=V;o.env.wasm.numThreads=1;o.env.logLevel='error';ort=o}catch(e){throw Error('The part of the app that runs models could not be downloaded')}
    if(op==='open'){const b=new Uint8Array(buf);let s=null,cpu=null;if(first&&navigator.gpu)try{s=await open(b,'webgpu');cpu=b}catch(e){}if(!s)try{s=await open(b,'wasm')}catch(e){throw Error('This model could not be opened')}M.set(key,{s,b:cpu?null:b,cpu,n:0,t:0});return{ins:s.inputMetadata.map(x=>({name:x.name,type:x.type,shape:x.shape?[...x.shape]:[]})),outs:[...s.outputNames],most:Object.fromEntries(s.outputMetadata.map(x=>[x.name,x.shape?[...x.shape]:[]]))}}
    const S=M.get(key);if(!S)throw Error('This model is no longer open');const F={};for(const k in feeds)F[k]=tensor(feeds[k]);const go=async s=>{const t0=performance.now(),r=await s.run(F),o={};for(const k in r){const t=r[k];if(!KIND[t.type]||only&&k!==only){t.dispose();continue}const g=await t.getData();o[k]={d:t.type==='float16'&&g instanceof Uint16Array?Float32Array.from(g,whole):typeof g[0]==='bigint'?Float32Array.from(g,Number):g instanceof Float32Array?g.slice():Float32Array.from(g),s:[...t.dims]};t.dispose()}return{o,ms:performance.now()-t0}};
    /* a model that began on the graphics card and fails there goes to the processor */
    let A;try{A=await go(S.s)}catch(e){if(!S.cpu)throw e;S.s=await open(S.cpu,'wasm');A=await go(S.s)}S.cpu=null;
    /* a slow model tries the graphics card once and stays there if that is faster: right after the first run if that took over 0.3 seconds, or else when the next three took over 60 ms on average. The first run on the card is always slow, so the second one counts. The answer goes out before the try */
    const card=async ms=>{const b=S.b;S.b=null;if(ms>60&&navigator.gpu)try{const g=await open(b,'webgpu');await go(g);if((await go(g)).ms<ms*.7){const w=S.s;S.s=g;await w.release()}else await g.release()}catch(e){}};
    if(S.b){if(++S.n>1)S.t+=A.ms;else if(A.ms>300)A.next=()=>card(A.ms);if(S.n>3)A.next=()=>card(S.t/3)}
    return A};
  onmessage=e=>{line=line.then(()=>job(e.data)).then(({next,...r})=>{postMessage({id:e.data.id,...r},Object.values(r.o||{}).map(x=>x.d.buffer));return next?.()},x=>postMessage({id:e.data.id,err:String(x?.message||x)}))}}
const AIM=new Map(),AIQ=new Map();let AIW=null,AIN=0;
const aiSend=(m,tr=[])=>new Promise((y,x)=>{const fail=()=>{AIW=null;AIQ.forEach(q=>q.x(Error('This page is not allowed to run AI models. They run in the app on its own page')));AIQ.clear()};
  if(!AIW){if(m.op==='drop')return y();try{AIW=new Worker(URL.createObjectURL(new Blob([`(${aiWorker})(${JSON.stringify(AIORT)})`],{type:'text/javascript'})),{type:'module'});AIW.onmessage=e=>{const q=AIQ.get(e.data.id);AIQ.delete(e.data.id);e.data.err?q?.x(Error(e.data.err)):q?.y(e.data)};AIW.onerror=fail}catch(e){fail();return x(Error('This browser cannot run AI models'))}}
  m.id=++AIN;AIQ.set(m.id,{y,x});AIW.postMessage(m,tr)});
/* an input with a color for every pixel takes a picture. Every other one takes numbers */
function aiFeed(x){const s=x.shape.map(v=>typeof v==='number'&&v>0?v:0),q=s.length===4&&s[0]<2?s.slice(1):s.length===3?s:[],ch=v=>v===1||v===3||v===4,big=(...v)=>v.every(v=>!v||v>=8),chw=q.length&&(ch(q[0])||!q[0]&&!ch(q[2]))&&big(q[1],q[2]),hwc=q.length&&!chw&&ch(q[2])&&big(q[0],q[1]);
  return{name:x.name,type:x.type,...(chw||hwc?{c:(chw?q[0]:q[2])||3,h:chw?q[1]:q[0],w:chw?q[2]:q[1],lay:(s.length===4?'n':'')+(chw?'chw':'hwc')}:{s:s.map(v=>v||1)})}}
async function aiOpen(b,url){const key='m'+(++AIN),r=await aiSend({op:'open',key,buf:await b.arrayBuffer(),card:aiHeavy(url)});return{kind:'model',key,blob:b,feed:r.ins.map(aiFeed),outs:r.outs,rows:Object.fromEntries(Object.entries(r.most).map(([k,s])=>{while(s.length>2&&s[0]===1)s.shift();return[k,s.length===2&&s[0]>1&&s[1]<=300?s[0]:0]})),note:b.size<1e5?Math.ceil(b.size/1e3)+' kB':(b.size/1e6).toFixed(1)+' MB'}}
const aiText=s=>capw(String(s).replace(/[<>&"']/g,'').replace(/[_\s]+/g,' ').trim()).slice(0,24)||'Value',aiSize=(n,f)=>f.lay?[f.w||f.h||n.p.size,f.h||f.w||n.p.size]:null,aiCount=f=>f.s.reduce((a,b)=>a*b,1);
/* an input for a list takes a whole diamond, in order */
const aiMany=(n,s)=>{const f=/^i\d+$/.test(s)&&n.feed?.[s.slice(1)-1];return!!f&&!f.lay&&aiCount(f)>1};
const aiPic=t=>{const s=t.s.length===4&&t.s[0]===1?t.s.slice(1):t.s,ch=v=>v===1||v===3||v===4;return s.length!==3?null:ch(s[0])&&s[1]>=16&&s[2]>=16&&(t.s.length===4||s[0]>1||Math.max(s[1],s[2])<=2*Math.min(s[1],s[2]))?{c:s[0],h:s[1],w:s[2]}:ch(s[2])&&s[0]>=16&&s[1]>=16?{c:s[2],h:s[0],w:s[1],hwc:1}:null};
/* an answer as rows and columns: one row for each thing found, or a single row. Columns cuts the numbers into rows of that length */
function aiTab(n,k){const t=AIM.get(n.id)?.res?.[k];if(!t)return null;const s=[...t.s],N=t.d.length,c=Math.round(n.p.cols||0);while(s.length>2&&s[0]===1)s.shift();if(c&&N%c===0)return{d:t.d,R:N/c,C:c};
  const R=s.length?s[0]:1,C=s.slice(1).reduce((a,b)=>a*b,1);return C>300&&R>1&&R<=300?{d:t.d,R:C,C:R,turn:1}:{d:t.d,R,C}}
const aiRows=(n,k)=>Math.max(AIM.get(n.id)?.rows?.[k]||0,aiTab(n,k)?.R||0);
function aiPaths(n){const out=[],M=AIM.get(n.id);for(const k of Object.keys(M?.res||{})){const{C}=aiTab(n,k);if(C>1&&aiRows(n,k)<2)out.push([k,'all'],[k,'max'],[k,'at']);for(let i=0;i<C&&out.length<300;i++)out.push([k,i])}return out}
function aiRead(n,[k,c]){const T=aiTab(n,k);if(!T)return 0;const{d,R,C,turn}=T;if(c==='all')return Array.from(d.slice(0,31));if(c==='max'||c==='at'){let b=0;for(let i=1;i<d.length;i++)if(d[i]>d[b])b=i;return d.length?c==='at'?b:d[b]:0}
  if(c>=C)return 0;const at=r=>turn?d[c*R+r]:d[r*C+c],K=n.p.keep==='on'&&AIM.get(n.id).keep?.[k],v=K?Array.from(K,o=>o?.r>=0?at(o.r):NIL):Array.from({length:Math.min(31,R)},(_,r)=>at(r));return aiRows(n,k)>1?v:v[0]??0}
/* Keep Order: each row of a new answer goes to the place of the old row it is closest to, judged by the picked values, so a hand stays in one place of the diamond. A value counts less the more it usually changes from one answer to the next (e), so a jumpy score does not outweigh the position. Rows whose first picked value is under Threshold count as gone: many detectors always answer with hundreds of rows, nearly all of them with a score near 0. The place of a row that is gone is held for a third of a second and at least two answers. A new row takes a free place first, then the one that has been held the longest */
function aiKeep(n,M,tn){if(n.p.keep!=='on'){delete M.keep;return}const old=M.keep||{};M.keep={};M.step??={};for(const k in M.res){const T=aiTab(n,k);if(!T||aiRows(n,k)<2&&!(webOf(n)?.rows?.[k]>1))continue;
  const W=Math.min(31,Math.round(n.p.rows||31)),pk=[...new Set((n.items||[]).filter(i=>i.path[0]===k&&typeof i.path[1]==='number'&&i.path[1]<T.C).map(i=>i.path[1]))],cs=pk.length?pk:Array.from({length:Math.min(T.C,300)},(_,c)=>c),
    val=(r,c)=>+(T.turn?T.d[c*T.R+r]:T.d[r*T.C+c])||0,ids=[];for(let r=0;r<T.R&&ids.length<W;r++)if(!(M.least>0)||!pk.length||val(r,pk[0])>=M.least)ids.push(r);
  const now=ids.map(r=>cs.map(c=>val(r,c))),P=Array.from({length:W},(_,i)=>{const o=old[k]?.[i];return o&&o.v.length===cs.length&&(tn-o.t<333||o.miss<2)?o:null});
  const E=M.step[k]?.length===cs.length?M.step[k]:M.step[k]=cs.map(()=>0),top=cs.map((_,j)=>now.reduce((m,v)=>Math.max(m,v[j]**2),0)),far=(r,p)=>now[r].reduce((s,x,j)=>s+(x-P[p].v[j])**2/(E[j]+top[j]*1e-4+1e-12),0),got=Array(W).fill(-1),free=new Set(now.keys()),L=[];
  now.forEach((_,r)=>P.forEach((o,p)=>{if(o)L.push([far(r,p),r,p])}));L.sort((a,b)=>a[0]-b[0]);for(const[,r,p]of L)if(free.has(r)&&got[p]<0){got[p]=r;free.delete(r)}
  /* two rows trade places while that brings them closer together */
  for(let go=true,t=0;go&&t<31;t++){go=false;for(let p=0;p<W;p++)for(let q=p+1;q<W;q++){const a=got[p],b=got[q];if(a>=0&&b>=0&&far(a,q)+far(b,p)<far(a,p)+far(b,q)-1e-12){got[p]=b;got[q]=a;go=true}}}
  for(const r of free){let p=P.findIndex((o,i)=>!o&&got[i]<0);if(p<0)p=got.map((g,i)=>[g,P[i]?.t,i]).filter(x=>x[0]<0).sort((a,b)=>a[1]-b[1])[0][2];got[p]=r}
  got.forEach((r,p)=>{const o=P[p];if(r>=0&&o&&!o.miss)now[r].forEach((x,j)=>{const c=(x-o.v[j])**2;E[j]=E[j]?E[j]*.9+c*.1:c})});
  M.keep[k]=P.map((o,p)=>got[p]>=0?{v:now[got[p]],r:ids[got[p]],t:tn,miss:0}:o&&{...o,r:-1,miss:o.miss+1})}}
/* some models name their columns in the name of the answer, like score_x_y */
const aiName=(n,[k,c])=>{if(typeof c==='string')return{all:'All',max:'Largest',at:'Place of largest'}[c];const C=aiTab(n,k)?.C,q=k.split('_');return C===1?aiText(k):q.length===C?aiText(q[c]):aiText(k)+' '+(c+1)},aiLabel=(n,p)=>{const m=(n.items||[]).find(i=>i.path[0]===p[0]&&i.path[1]===p[1]),l=AIM.get(n.id)?.res?aiName(n,p):m?.name||aiText(p[0]);return typeof p[1]==='string'&&Object.keys(AIM.get(n.id)?.res||{}).length>1?aiText(p[0])+' › '+l:l};
const aiWide=(n,it)=>{const w=n.type==='aipic'?0:it.path[1]==='all'?it.w||0:Math.min(n.p.rows||31,it.w||0);return w>1?w:0},aiVals=(n,it)=>{const v=aiRead(n,it.path),w=aiWide(n,it);return w?Array.from({length:w},(_,i)=>(Array.isArray(v)?v[i]:i?undefined:v)??NIL):Array.isArray(v)?v[0]??0:v};
const aiSame=(n,r)=>isAi(n)&&JSON.stringify(n.feed)===JSON.stringify(r.feed)&&AIM.get(n.id)?.key===r.key;
/* puts a model or its new answer into a node. Like with data, only a change of shape builds the node again */
function aiTake(n){const r=webOf(n);if(r?.kind!=='model')return;let M=AIM.get(n.id),ch=false;if(!aiSame(n,r)){if(JSON.stringify(n.feed)!==JSON.stringify(r.feed)){ch=true;n.feed=r.feed;delete n.flat}aiSweep(n.id);AIM.set(n.id,M={key:r.key,rows:{},tex:{},v:0});n.items=n.items?.filter(i=>r.outs.includes(i.path[0]));if(!n.items?.length)delete n.items}
  if(M.res){const pics=Object.keys(M.res).filter(k=>aiPic(M.res[k])),t=pics.length?'aipic':'ai',keep=t===n.type;if(!keep){n.type=t;delete n.items;ch=true}
    if(t==='aipic'){if(pics.join('|')!==(n.items||[]).map(i=>i.path[0]).join('|')){n.items=pics.map((k,i)=>({id:i+1,name:pics.length>1?aiText(k):'Color',path:[k]}));ch=true}M.v++}
    else{let flat=0;for(const k in M.res){const T=aiTab(n,k);/* a model can say it finds more things than it did this time */M.rows[k]=Math.max(M.rows[k]||0,Math.min(31,T.turn||n.p.cols?T.R:Math.max(T.R,r.rows[k]||0)));if(M.rows[k]<2&&T.C>3)flat=1}if(flat&&!n.flat){n.flat=1;ch=true}
      for(const i of n.items||[]){const T=aiTab(n,i.path[0]),w=!T?i.w:i.path[1]==='all'?Math.min(31,T.d.length):typeof i.path[1]==='string'?1:M.rows[i.path[0]];if(w!==i.w){i.w=w;ch=true}}}}
  const I=inst.get(n.id);if(ch||n.type==='ai'&&I?.shape!==webShape(n)){webRebuild(n);commit();return}
  [I,...CPS.get(n.id)||[]].forEach(x=>x?.put?.());const tn=performance.now();if(tn-(M.seen||0)>150){M.seen=tn;webList(n);webSay(n.id)}}
function aiSweep(id){for(const[k,M]of AIM)if(id===true||k===id||id===undefined&&!isAi(node(k))&&node(k)?.type!=='aisd'){for(const t of Object.values(M.tex))gl?.deleteTexture(t.tex);AIM.delete(k)}
  sdUse()}
const pinRead=(P,k,w,h)=>{const s=Math.max(w,h),T=percTarget(s);prepC(P,s,'out');paint(P,'out',T.fb,s,0,0,w,h);gl.bindFramebuffer(gl.FRAMEBUFFER,T.fb);const b=new Uint8Array(w*h*4);gl.readPixels(0,0,w,h,gl.RGBA,gl.UNSIGNED_BYTE,b);gl.bindFramebuffer(gl.FRAMEBUFFER,null);return b};
/* asks the model again when what goes in has changed and it is done with the last question */
function aiRun(n,E,tn){const r=webOf(n);if(r?.kind!=='model'||!gl)return;if(!aiSame(n,r))return aiTake(n);const M=AIM.get(n.id);if(M.busy||tn-(M.at||0)<33)return;const L=n.feed;if(L.some(f=>f.lay)&&!L.some((f,i)=>f.lay&&isDriven(n.id,'i'+(i+1))))return;
  const pins=Object.entries(E.Ps),feeds={},px={},read=pinRead;
  L.forEach((f,i)=>{const z=aiSize(n,f),id='i'+(i+1),mine=pins.filter(([k])=>k.split('/')[0]===id);if(!mine.length)return;
    if(z){const[w,h]=z.map(v=>Math.round(v)),b=px[id]=read(mine[0][1].P,'img',w,h),c=f.c;feeds[f.name]={type:f.type,px:b,w,h,c,hwc:f.lay.endsWith('hwc'),rng:/int8/.test(f.type)?'byte':n.p.rng,shape:[...(f.lay[0]==='n'?[1]:[]),...(f.lay.endsWith('chw')?[c,h,w]:[h,w,c])]}}
    else feeds[f.name]={type:f.type,shape:f.s,v:mine.map(([,Q])=>unpackF(read(Q.P,'val',1,1)))}});
  const lp=E.Ps.least,least=lp?unpackF(read(lp.P,'val',1,1)):0,sig=JSON.stringify([n.p.rng,least,Object.values(feeds).map(f=>[f.shape,f.v])]),old=M.px;if(sig===M.sig&&Object.keys(px).every(k=>{const a=px[k],b=old?.[k];if(b?.length!==a.length)return false;const x=new Uint32Array(a.buffer),y=new Uint32Array(b.buffer);for(let i=0;i<x.length;i++)if(x[i]!==y[i])return false;return true}))return;
  M.sig=sig;M.px=px;M.feeds=feeds;M.least=least;M.busy=true;M.at=tn;aiSend({op:'run',key:M.key,feeds}).then(a=>{M.res=a.o;M.ms=a.ms;delete M.err},e=>{M.err='The model stopped with an error';console.warn('AI model:',e.message);if(/no longer open/.test(e.message))M.key=0}).then(()=>{M.busy=false;if(AIM.get(n.id)!==M)return;const m=node(n.id);if(!m)return;if(M.err){M.seen=0;webSay(n.id)}else{aiKeep(m,M,performance.now());aiTake(m)}})}
/* the answer as a picture, made once for each answer */
function aiTex(id,i){const n=node(id),M=AIM.get(id);if(n?.type==='aisd')return sdTex(M);const k=n?.items?.find(x=>x.id===i)?.path[0],t=M?.res?.[k],q=t&&aiPic(t);if(!q)return blackTex();const e=M.tex[i]??={tex:gl.createTexture()},key=M.v+n.p.orng;if(e.key===key)return e.tex;e.key=key;
  const{c,h,w,hwc}=q,N=w*h,F=zfmt(),fl=F.type===gl.FLOAT&&F.lin,o=fl?new Float32Array(N*4):new Uint8ClampedArray(N*4),g=n.p.orng;let lo=0,hi=1;if(g==='signed')lo=-1;else if(g==='byte')hi=255;else if(g==='stretch'){lo=1e30;hi=-1e30;for(const v of t.d){if(v<lo)lo=v;if(v>hi)hi=v}}
  const m=(fl?1:255)/(hi-lo||1),full=fl?1:255;for(let y=0;y<h;y++)for(let x=0;x<w;x++){const p=y*w+x,s=((h-1-y)*w+x)*4;for(let j=0;j<3;j++)o[s+j]=clamp((t.d[hwc?p*c+(c>2?j:0):(c>2?j*N:0)+p]-lo)*m,0,full);o[s+3]=full}
  gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,w,h,0,gl.RGBA,fl?gl.FLOAT:gl.UNSIGNED_BYTE,fl?o:new Uint8Array(o.buffer));texSet(gl.LINEAR);return e.tex}
const aiHasRows=n=>n.type==='ai'&&(n.items||[]).some(i=>i.w>1&&i.path[1]!=='all');
const AIP=(its,n)=>{const L=n.feed||[],one=L.filter(f=>f.lay).length<2;return[...L.map((f,i)=>f.lay?C('i'+(i+1),one?'Color':aiText(f.name),'#000000'):F('i'+(i+1),aiText(f.name),-10,10,0,{sym:1,curve:2})),{...S('rng','Input Range',['unit','signed','byte','imagenet'],'unit'),when:()=>L.some(f=>f.lay&&!/int8/.test(f.type))},P('size','Size',32,1024,256,{int:1,u:'int',when:()=>L.some(f=>f.lay&&!f.w&&!f.h)}),{...S('orng','Output Range',['stretch','unit','signed','byte'],'stretch'),when:()=>n.type==='aipic'},P('cols','Columns',0,100,0,{int:1,u:'int',when:v=>n.type==='ai'&&(n.flat||v('cols')>0)}),P('rows','Rows',1,31,31,{int:1,u:'int',when:()=>aiHasRows(n)}),{...S('keep','Keep Order',['off','on'],'off'),when:()=>aiHasRows(n)},F('least','Threshold',0,1,0,{when:v=>aiHasRows(n)&&v('keep')==='on'}),...WEBP]};
const AIDEF={name:'AI Model',cat:'Analyze',w:260,ui:SRCUI,sink:1,outs:[],params:WEBP,percept:aiRun,own:1,pins:n=>Object.fromEntries((n.feed||[]).flatMap((f,i)=>{const s='i'+(i+1),w=f.lay?0:Math.min(aiCount(f),wIn(n.id,s));return w?Array.from({length:w},(_,k)=>[s+'/'+(k+1),'val']):[[s,f.lay?'img':'val']]}).concat(aiHasRows(n)&&n.p.keep==='on'?[['least','val']]:[])),
  /* Rows and Columns change what the outputs carry */
  aiSet:n=>(id,v,init)=>{if(!init&&(id==='cols'||id==='rows'||id==='keep'))queueMicrotask(()=>{const M=AIM.get(n.id);if(M){delete M.keep;delete M.step}if(id==='cols'){if(M)M.rows={};n.items?.forEach(i=>delete i.w)}if(M?.res)aiTake(n)})}};
Object.assign(DEFS,{
ai:{...AIDEF,dyn:(its,n)=>({outs:its.map(i=>['v'+i.id,i.name,'flt']),params:AIP(its,n)}),build(n,R){const I=DEFS.data.build(n,R);I.set=AIDEF.aiSet(n);return I}},
aipic:{...AIDEF,hears:1,pic:1,dyn:(its,n)=>({outs:its.map(i=>['v'+i.id,i.name,'col']),params:AIP(its,n)}),glsl:c=>Object.fromEntries((c.n.items||[]).map(i=>['v'+i.id,co(`texture2D(${c.mdl(i.id)},clamp(uv,0.,1.)).rgb`)])),build:(n,R)=>webRun(n,R,{outs:Object.fromEntries((n.items||[]).map(i=>['v'+i.id,R.cs(0)]))})}});
```

**Inside a model** (opened with a double-click, see section 14):
```js
/* ---------- inside a model ----------
   A double-click on an AI Model shows its layers. They are read from the file itself and only shown, never changed, so none of it is in G. LOOK is what is open: {id: the node, L: its layers, at: the folds that are opened, view, sel, pk: the layer whose picture is shown} */
let LOOK=null;
/* the parts of an ONNX file (a protobuf message) that say how the layers are wired */
function onnxRead(u){const pb=(i,b)=>{const o=[],vi=()=>{let r=0,m=1,x,s=i;do{x=u[i++];r+=(x&127)*m;m*=128}while(x>127&&i<b);if(i-s>9){r=0n;for(let j=i-1;j>=s;j--)r=r<<7n|BigInt(u[j]&127);r=Number(BigInt.asIntN(64,r))}return r};
    while(i<b){const t=vi(),f=Math.floor(t/8),w=t%8;if(w===0)o.push([f,vi()]);else if(w===2){const l=vi();o.push([f,i,i+l]);i+=l}else if(w===1||w===5){const l=w===1?8:4;o.push([f,i,i+l]);i+=l}else throw Error('protobuf');if(i>b)throw Error('protobuf')}return o};
  const T=new TextDecoder(),str=e=>T.decode(u.subarray(e[1],e[2])),all=(M,f)=>M.filter(e=>e[0]===f),sub=(M,f)=>{const e=M.find(e=>e[0]===f);return e?pb(e[1],e[2]):[]},one=(M,f)=>{const e=M.find(e=>e[0]===f);return e?str(e):''};
  const ints=(M,f)=>all(M,f).flatMap(e=>{if(e.length<3)return[e[1]];const o=[];for(let i=e[1];i<e[2];){let r=0,m=1,x;do{x=u[i++];r+=(x&127)*m;m*=128}while(x>127);o.push(r)}return o});
  const tens=e=>{const M=pb(e[1],e[2]);return{name:one(M,8),dims:ints(M,1)}},info=e=>{const M=pb(e[1],e[2]);return{name:one(M,1),shape:all(sub(sub(sub(M,2),1),2),1).map(d=>pb(d[1],d[2]).find(q=>q[0]===1)?.[1]||0)}};
  const g=sub(pb(0,u.length),7),I=all(g,5).map(tens);
  return{nodes:all(g,1).map(e=>{const M=pb(e[1],e[2]),at={};for(const a of all(M,5)){const A=pb(a[1],a[2]),i=ints(A,8),t=A.find(q=>q[0]===5);at[one(A,1)]=i.length?i:t?tens(t):A.find(q=>q[0]===3)?.[1]}return{ins:all(M,1).map(str),outs:all(M,2).map(str),op:one(M,4),at}}),init:I,ins:all(g,11).map(info),outs:all(g,12).map(info),shapes:all(g,13).map(info)}}
const OPN={Conv:'Convolution',ConvTranspose:'Transposed Convolution',Gemm:'Fully Connected',MatMul:'Matrix Multiply',GlobalAveragePool:'Global Average',GlobalMaxPool:'Global Maximum',Relu:'ReLU',PRelu:'PReLU',LeakyRelu:'Leaky ReLU',ReduceMean:'Average',ReduceSum:'Sum',ReduceMax:'Maximum',Concat:'Join',Upsample:'Resize',Mul:'Multiply',Sub:'Subtract',Div:'Divide',Neg:'Negate',Pow:'Power',LRN:'Local Normalization'},opName=o=>OPN[o]||o.replace(/([a-z])([A-Z])/g,'$1 $2');
/* what follows a layer and has nothing else to work with counts as a part of it. The ones in QUIET only change how the numbers are stored */
const PARTOF=new Set('Relu,PRelu,LeakyRelu,Clip,Sigmoid,HardSigmoid,HardSwish,Elu,Selu,Celu,Gelu,FastGelu,QuickGelu,Tanh,Softplus,Softsign,Mish,Swish,BatchNormalization,InstanceNormalization,GroupNormalization'.split(',')),QUIET=new Set('Identity,Cast,QuantizeLinear,DequantizeLinear,Reshape,Transpose,Squeeze,Unsqueeze,Flatten,Dropout'.split(','));
/* the layers in the order they run. Everything that does not depend on the inputs, like the learned numbers, is left out and only counted */
function aiLayers(u){const g=onnxRead(u),W=new Map(),dims=new Map(),L=[],from=new Map(),use=new Map(),live=[],mul=d=>d.reduce((a,b)=>a*b,1),shape=new Map([...g.shapes,...g.ins,...g.outs].filter(x=>x.shape.length&&x.shape.every(v=>v>0)).map(x=>[x.name,x.shape]));
  for(const t of g.init){W.set(t.name,mul(t.dims));dims.set(t.name,t.dims)}
  const add=l=>{L.push({then:[],ins:[],w:0,...l,shape:shape.get(l.pic)});return L.length-1};for(const i of g.ins)if(!W.has(i.name))from.set(i.name,add({t:'Input',name:i.name,io:1,out:i.name,pic:i.name}));
  for(const n of g.nodes){const li=[...new Set(n.ins.filter(i=>i&&!W.has(i)))];if(!li.length||n.op==='Shape'||n.op==='Size'){const t=n.at.value,c=li.length?0:t?.dims?mul(t.dims):n.ins.reduce((a,i)=>a+(W.get(i)||0),0);for(const o of n.outs){W.set(o,c);const d=t?.dims||dims.get(n.ins[0]);if(d)dims.set(o,d)}continue}live.push({...n,li});for(const i of li)use.set(i,(use.get(i)||0)+1)}
  for(const o of g.outs)use.set(o.name,(use.get(o.name)||0)+1);
  for(const n of live){const src=n.li.map(i=>from.get(i)).filter(i=>i!=null),w=/Conv|Gemm|MatMul|Norm|PRelu|LSTM|GRU|^(Add|Sub|Mul|Div)$/.test(n.op)?n.ins.reduce((a,i)=>a+(W.get(i)||0),0):0,p=L[src[0]],quiet=QUIET.has(n.op);
    if(n.li.length===1&&p&&!p.io&&p.out===n.li[0]&&use.get(p.out)===1&&(quiet||PARTOF.has(n.op)||['Add','Sub','Mul','Div'].includes(n.op))){p.out=n.outs[0];p.w+=w;if(!quiet){p.pic=p.out;p.shape=shape.get(p.pic);if(PARTOF.has(n.op))p.then.push(opName(n.op))}from.set(n.outs[0],src[0]);continue}
    const d=dims.get(n.ins[1]),grp=n.at.group>1,i=add({t:n.op==='Conv'&&grp?d&&d[1]>1?'Grouped Convolution':'Depthwise Convolution':n.op==='MatMul'&&n.li.length===1?'Fully Connected':opName(n.op),op:n.op,ins:[...new Set(src)],out:n.outs[0],pic:n.outs[0],w,k:n.at.kernel_shape||(/^Conv/.test(n.op)&&d?d.slice(2):null),step:n.at.strides?.[0]>1?n.at.strides[0]:0});for(const o of n.outs)from.set(o,i)}
  for(const o of g.outs)if(from.has(o.name))add({t:'Output',name:o.name,io:2,ins:[from.get(o.name)],pic:o.name});
  L.forEach((l,i)=>l.sig=[l.t,l.k,l.step,l.then,l.io?i:'',l.ins.map(j=>i-j>30?'far':i-j)].join('|'));return L}
/* what one level shows. In a long model, a run of layers that comes several times in a row is one box, {a, b: its layers, r: how many times, p: how many layers each time} */
function aiBoxes(L,{a,b,r=1,p}){const each=(q,k)=>Array.from({length:q},k);if(r>1)return r*p>60?each(r,(_,i)=>({a:a+i*p,b:a+(i+1)*p,r:1,part:i+1})):each(b-a,(_,i)=>({a:a+i,b:a+i+1}));if(b-a<=16)return each(b-a,(_,i)=>({a:a+i,b:a+i+1}));
  const best=i=>{let B=null;for(let p=1;p<=60&&i+2*p<=b;p++){let r=1;for(let ok=true;ok&&i+(r+1)*p<=b;){for(let j=i+r*p;j<i+(r+1)*p&&ok;j++)ok=L[j].sig===L[j-p].sig&&!L[j].io;if(ok)r++}if(r>1&&r*p>3&&!(B&&B.b-B.a>=r*p))B={a:i,b:i+r*p,r,p}}return B},A=[],T=each(b-a,(_,i)=>best(a+i));
  for(let i=a;i<b;){const B=T[i-a];if(B&&!T.slice(i-a+1,i-a+B.p).some(q=>q&&q.b-q.a>B.b-B.a)){A.push(B);i=B.b}else{A.push({a:i,b:i+1});i++}}return A}
const bigNum=v=>Math.round(v).toLocaleString('en').replace(/,/g,' '),dimText=s=>{s=[...s];while(s.length>1&&s[0]===1)s.shift();return s.join(' × ')};
const lookName=(L,x)=>{const l=L[x.a];if(x.b-x.a===1)return l.io?aiText(l.name):l.t;if(x.part)return'Part '+x.part;const T=[...new Set(L.slice(x.a,x.a+x.p).map(l=>l.t))];return`${x.r} × ${T.slice(0,3).join(', ')}${T.length>3?'…':''}`};
function lookRows(L,x){const l=L[x.b-1],w=L.slice(x.a,x.b).reduce((a,l)=>a+l.w,0),one=x.b-x.a===1,o=[];if(!one)o.push(['Layers',x.b-x.a]);if(one&&l.k?.length)o.push(['Window',l.k.join(' × ')]);if(one&&l.step)o.push(['Step',l.step]);if(l.shape)o.push(['Size',dimText(l.shape)]);if(w)o.push(['Weights',bigNum(w)]);if(one&&l.then.length)o.push(['Then',l.then.join(', ')]);return o}
const lookCol=(L,x)=>{const l=L[x.a];return x.b-x.a>1?CATS.Utilities:l.io?CATS[l.io===1?'Input':'Output']:/Conv|Gemm|MatMul/.test(l.op)?CATS.Texture:/Pool|Resize|Upsample|Pad|Slice|DepthToSpace|SpaceToDepth/.test(l.op)?CATS.Transform:CATS.Math};
/* a line with straight parts and round corners */
const cornered=P=>{let d=`M${P[0]}`;for(let i=1;i<P.length-1;i++){const[a,b,c]=[P[i-1],P[i],P[i+1]],t=(p,q)=>{const l=Math.hypot(p[0]-q[0],p[1]-q[1])||1,k=Math.min(10,l/2)/l;return[q[0]+(p[0]-q[0])*k,q[1]+(p[1]-q[1])*k].map(v=>+v.toFixed(1))};d+=` L${t(a,b)} Q${b} ${t(c,b)}`}return d+` L${P.at(-1)}`};
/* draws one level: columns from left to right in the order the layers run, cut into rows that fit the shape of the screen */
function lookDraw(){const K=LOOK,L=K.L,lv=K.at.at(-1),X=aiBoxes(L,lv),of=new Map(),inner=lv.a>0||lv.b<L.length;X.forEach(x=>{for(let i=x.a;i<x.b;i++)of.set(i,x);x.in=new Set()});const gi={io:'Group Input',in:new Set()},go={io:'Group Output',in:new Set()};
  for(const x of X)for(let i=x.a;i<x.b;i++)for(const j of L[i].ins){const s=of.get(j)||gi;if(s!==x)x.in.add(s)}if(inner)L.forEach((l,i)=>{if(!of.has(i))for(const j of l.ins)if(of.has(j))go.in.add(of.get(j))});
  const last=x=>x===go||!x.io&&L[x.a].io===2,N=[...(X.some(x=>x.in.has(gi))?[gi]:[]),...X,...(go.in.size?[go]:[])];K.N=N;
  for(const x of N)x.c=Math.max(-1,...[...x.in].map(s=>s.c))+1;for(const x of N)if(x!==gi&&!x.in.size)x.c=0;const far=Math.max(...N.map(x=>x.c));if(go.in.size)go.c=far;
  const w=K.el.firstChild;w.innerHTML='<svg class="lw"></svg>'+N.map((x,i)=>`<div class="node ly${x.b-x.a>1?' more':''}" data-k="${i}"${x.io?'':' tabindex="0" role="button"'}><h3 style="--c:${x.io?CATS.Utilities:lookCol(L,x)}"><span title="${esc(x.io||lookName(L,x))}"><b>${esc(x.io||lookName(L,x))}</b></span></h3><div class="body">${x.io?'':lookRows(L,x).map(([a,b])=>`<p><span>${a}</span><em title="${esc(b)}">${esc(b)}</em></p>`).join('')}</div>${last(x)?'':'<i class="sock"></i>'}${[...x.in].map(()=>'<i class="sock in"></i>').join('')}</div>`).join('');
  N.forEach((x,i)=>{x.el=w.children[i+1];const n=x.in.size;x.h=Math.max(x.el.offsetHeight,38+n*16)});
  const cols=[];for(const x of N)(cols[x.c]??=[]).push(x);const CW=256,NW=190,tall=c=>c.reduce((a,x)=>a+x.h+18,-18),W=K.el.clientWidth,H=K.el.clientHeight;let Q=cols.length,z0=0;
  for(let q=Math.min(4,cols.length);q<=cols.length;q++){let h=0;for(let i=0;i<cols.length;i+=q)h+=Math.max(...cols.slice(i,i+q).map(tall))+80;const z=Math.min(W/(q*CW),H/h,.9);if(z>z0+1e-6){z0=z;Q=q}}
  const E=N.flatMap(x=>[...x.in].map(s=>({s,x}))),R=Array.from({length:Math.ceil(cols.length/Q)},()=>({up:[],dn:0})),row=x=>Math.floor(x.c/Q);let side=0;
  for(const e of E){const a=row(e.s),b=row(e.x);if(a===b){if(e.x.c-e.s.c>1){const U=R[a].up;let k=U.findIndex(q=>q.every(o=>o[1]<=e.s.c||o[0]>=e.x.c));if(k<0)k=U.push([])-1;U[k].push([e.s.c,e.x.c]);e.up=k}}else{e.d1=R[a].dn++;if(b-a>1){e.d2=R[b-1].dn++;e.m=side++}}}
  let y=0;R.forEach((q,i)=>{q.y=y;const C=cols.slice(i*Q,(i+1)*Q),h=Math.max(...C.map(tall)),t=y+q.up.length*10+14;C.forEach((c,j)=>{for(const x of c)x.y0=[...x.in].reduce((a,s)=>a+(row(s)===i?s.y+s.h/2:t+h/2),0)/(x.in.size||1);c.sort((a,b)=>a.y0-b.y0);let v=t+(h-tall(c))/2;for(const x of c){x.x=j*CW;x.y=v;v+=x.h+18}});q.b=t+h+16;y=q.b+q.dn*8+16});
  for(const x of N){x.el.style.cssText=`left:${x.x}px;top:${x.y}px;height:${x.h}px`;const S=[...x.in].sort((a,b)=>row(a)-row(b)||a.y-b.y),k=last(x)?0:1,so=x.el.querySelectorAll('.sock');x.at=new Map();x.oy=x.y+30+(x.h-30)/2;if(k)so[0].style.top=x.oy-x.y+'px';S.forEach((s,i)=>{const t=30+(i+.5)*(x.h-30)/S.length;x.at.set(s,x.y+t);so[i+k].style.top=t+'px'})}
  w.firstChild.innerHTML=E.map((e,i)=>{const x1=e.s.x+NW,y1=e.s.oy,x2=e.x.x,y2=e.x.at.get(e.s),j=i%4*5,a=x1+18+j,b=x2-18-j,q=R[row(e.s)];if(e.d1==null)return`<path class="w" d="${e.up==null?bez(x1,y1,x2,y2):cornered([[x1,y1],[a,y1],[a,q.y+6+e.up*10],[b,q.y+6+e.up*10],[b,y2],[x2,y2]])}"/>`;
    const g=q.b+e.d1*8,t=e.m==null?[]:[[-34-e.m*8,g],[-34-e.m*8,R[row(e.x)-1].b+e.d2*8]],h=t.length?t[1][1]:g;return`<path class="w" d="${cornered([[x1,y1],[a,y1],[a,g],...t,[b,h],[b,y2],[x2,y2]])}"/>`}).join('');
  K.box=[Math.min(0,-34-side*8),0,Math.min(Q,cols.length)*CW-66,y];if(lv.view)K.view={...lv.view};else lookFit();lookView();lookPick(null);paintCrumbs()}
function lookView(){const{x,y,z}=LOOK.view;LOOK.el.firstChild.style.transform=`translate(${x}px,${y}px) scale(${z})`;Object.assign(LOOK.el.style,{backgroundSize:24*z+'px '+24*z+'px',backgroundPosition:x+'px '+y+'px'})}
function lookFit(){const K=LOOK,[a,b,c,d]=K.box,W=K.el.clientWidth,H=K.el.clientHeight,z=clamp(Math.min((W-60)/(c-a),(H-110)/(d-b)),.05,1);K.view={z,x:(W-(c-a)*z)/2-a*z,y:Math.max(50,(H-(d-b)*z)/2)-b*z}}
function openModel(id){const n=node(id);if(!isAi(n)||!webKey(n))return;closeLook();const el=$('#look');el.hidden=false;el.innerHTML='<div class="lworld"></div><small class="lsay" role="status"></small><aside hidden></aside>';LOOK={id,el,view:{x:0,y:0,z:1},at:[],N:[]};document.body.classList.add('looking');SEL.clear();selL=null;paintSel();drawWires();if(!webOf(n)&&!WEBS.get(id)?.busy)webGet(id);paintCrumbs();lookTick()}
function closeLook(){if(!LOOK)return;lookPick(null);LOOK.el.hidden=true;LOOK.el.innerHTML='';LOOK=null;document.body.classList.remove('looking');paintCrumbs()}
/* i: how many folds stay open */
function lookTo(i){const K=LOOK;if(i<0)return closeLook();if(K.at[i]===K.at.at(-1))return;K.at.length=i+1;lookDraw()}
function lookInto(x){if(x?.b-x?.a>1){LOOK.at.at(-1).view={...LOOK.view};LOOK.at.push({...x,name:lookName(LOOK.L,x)});lookDraw()}}
/* the picture a layer makes. The same model is opened a second time with that layer as an extra output, which only needs the name of the layer at the end of the file, and gets the same inputs as the node */
function lookPick(x){const K=LOOK,old=K.pk;if(old?.key)aiSend({op:'drop',key:old.key}).catch(()=>{});K.pk=null;K.sel=x;K.N.forEach(q=>q.el?.classList.toggle('sel',q===x));const A=K.el.querySelector('aside');A.hidden=!x;if(!x)return;const l=K.L[x.b-1],pk=K.pk={name:l.pic,l};
  A.innerHTML=`<h4>${esc(lookName(K.L,x))}</h4><canvas aria-label="The picture this layer makes"></canvas><small role="status"></small>`;A.querySelector('canvas').addEventListener('click',e=>{if(!pk.g)return;const c=e.currentTarget.getBoundingClientRect(),i=Math.floor((e.clientX-c.left)/c.width*pk.g.c)+pk.g.c*Math.floor((e.clientY-c.top)/c.height*pk.g.r);pk.one=pk.one!=null?null:i<pk.g.n?i:null;lookPaint()});
  if(l.io===2)return lookTick();const T=new TextEncoder().encode(l.pic),vi=v=>{const o=[];while(v>127){o.push(v&127|128);v>>=7}o.push(v);return o},V=[10,...vi(T.length),...T],O=[98,...vi(V.length),...V],key='k'+(++AIN);
  new Blob([K.r.blob,new Uint8Array([58,...vi(O.length),...O])]).arrayBuffer().then(buf=>aiSend({op:'open',key,buf})).then(()=>{if(LOOK?.pk!==pk)return aiSend({op:'drop',key}).catch(()=>{});pk.key=key;lookTick()},()=>{pk.err='This layer cannot be shown';lookSay()});lookTick()}
function lookSay(){const K=LOOK,pk=K?.pk;if(!pk)return;const t=K.el.querySelector('aside small'),l=pk.l,n=node(K.id);t.textContent=pk.err||(pk.res?[dimText(pk.res.s),pk.one!=null?`Picture ${pk.one+1} of ${pk.g.all}`:pk.g?.all>pk.g?.n?`First ${pk.g.n} of ${pk.g.all} pictures`:''].filter(Boolean).join(', '):AIM.get(K.id)?.feeds?'Working…':'This model has not run yet')}
/* each channel is a small picture of its own, from its lowest value in black to its highest in white */
function lookPaint(){const pk=LOOK?.pk,t=pk?.res;if(!t)return;let s=[...t.s];while(s.length>1&&s[0]===1)s.shift();if(!s.length)s=[1];while(s.length>3)s.splice(0,2,s[0]*s[1]);const list=s.length===1;if(list){const n=s[0],w=n>32?Math.ceil(Math.sqrt(n)):n;s=[1,Math.ceil(n/w),w]}else if(s.length===2)s=[1,...s];
  const hwc=!list&&t.s.length>3&&(s[0]===s[1]?s[1]!==s[2]:s[1]!==s[2]&&s[2]<Math.min(s[0],s[1])),[C,H,W]=hwc?[s[2],s[0],s[1]]:s,N=Math.min(C,64),one=pk.one!=null&&pk.one<N?pk.one:null,m=one!=null?1:N,c=Math.ceil(Math.sqrt(m*H/W))||1,r=Math.ceil(m/c),cv=LOOK.el.querySelector('aside canvas'),full=Math.round((cv.clientWidth||276)*dpr),k=full/(c*W),tw=full/c,th=Math.max(list?16*dpr:1,H*k);
  pk.g={c,r,n:one!=null?1:N,all:C};cv.width=full;cv.height=Math.round(th*r);const g=cv.getContext('2d'),q=document.createElement('canvas');q.width=W;q.height=H;const qg=q.getContext('2d'),im=qg.createImageData(W,H),gap=m>1?dpr:0;g.imageSmoothingEnabled=k<1;
  for(let i=0;i<m;i++){const ch=one??i;let lo=Infinity,hi=-Infinity;const at=p=>hwc?p*C+ch:ch*H*W+p;for(let p=0;p<H*W;p++){const v=t.d[at(p)];if(v<lo)lo=v;if(v>hi)hi=v}const f=hi>lo?255/(hi-lo):0;for(let p=0;p<H*W;p++){const v=(t.d[at(p)]-lo)*f||0;im.data[p*4]=im.data[p*4+1]=im.data[p*4+2]=v;im.data[p*4+3]=255}qg.putImageData(im,0,0);g.drawImage(q,(i%c)*tw,Math.floor(i/c)*th,tw-gap,th-gap)}lookSay()}
function lookTick(){const K=LOOK;if(!K)return;const n=node(K.id);if(!isAi(n))return closeLook();const r=webOf(n),S=WEBS.get(n.id),say=K.el.querySelector('.lsay');
  if(!r){say.textContent=S?.err||'Downloading…';return}
  if(K.r!==r){K.r=r;K.L=null;K.at=[];if(K.pk)lookPick(null);r.layers??=r.blob.arrayBuffer().then(b=>aiLayers(new Uint8Array(b)));r.layers.then(L=>{if(LOOK!==K||K.r!==r)return;if(!L.some(l=>!l.io))throw 0;K.L=L;say.textContent='';K.at=[{a:0,b:L.length}];lookDraw()}).catch(e=>{if(e)console.warn(e);say.textContent='The layers of this model cannot be shown'});return}
  const pk=K.pk,M=AIM.get(n.id);if(!pk)return;if(pk.l.io===2){const t=M?.res?.[pk.name];if(t&&t!==pk.res){pk.res=t;lookPaint()}return lookSay()}
  if(pk.key&&!pk.busy&&!pk.err&&M?.feeds&&M.feeds!==pk.fed){pk.busy=true;pk.fed=M.feeds;aiSend({op:'run',key:pk.key,feeds:M.feeds,only:pk.name}).then(a=>{pk.res=a.o[pk.name];if(!pk.res)pk.err='This layer cannot be shown';else if(!pk.l.shape){pk.l.shape=pk.res.s}},()=>{pk.err='This layer cannot be shown'}).then(()=>{pk.busy=false;if(LOOK?.pk===pk){pk.err?lookSay():lookPaint();lookTick()}})}lookSay()}
setInterval(()=>LOOK&&lookTick(),60);
{const el=$('#look'),P=new Map();let tap={t:0},moved=0,gap=0;const zoom=(cx,cy,k)=>{const v=LOOK.view,b=el.getBoundingClientRect(),x=cx-b.left,y=cy-b.top,z=clamp(v.z*k,.05,2.5);v.x=x-(x-v.x)*z/v.z;v.y=y-(y-v.y)*z/v.z;v.z=z;lookView()},far=()=>{const[a,b]=[...P.values()];return Math.hypot(a[0]-b[0],a[1]-b[1])};
  el.addEventListener('wheel',e=>{if(e.target.closest('aside'))return;e.preventDefault();if(!e.ctrlKey&&(e.shiftKey||Math.abs(e.deltaX)>Math.abs(e.deltaY))){LOOK.view.x-=e.deltaX||e.deltaY;return lookView()}zoom(e.clientX,e.clientY,Math.exp(-e.deltaY*(e.ctrlKey?.01:.0015)))},{passive:false});
  el.addEventListener('pointerdown',e=>{if(e.target.closest('aside'))return;P.set(e.pointerId,[e.clientX,e.clientY]);if(P.size===1)moved=0;else gap=far();try{el.setPointerCapture(e.pointerId)}catch(_){}});
  el.addEventListener('pointermove',e=>{const o=P.get(e.pointerId);if(!o||!LOOK)return;const dx=e.clientX-o[0],dy=e.clientY-o[1];P.set(e.pointerId,[e.clientX,e.clientY]);moved+=Math.abs(dx)+Math.abs(dy);if(moved<4)return;LOOK.view.x+=dx/P.size;LOOK.view.y+=dy/P.size;if(P.size===2){const g=far(),[a,b]=[...P.values()];zoom((a[0]+b[0])/2,(a[1]+b[1])/2,g/(gap||g));gap=g}else lookView()});
  const up=e=>{if(!P.delete(e.pointerId)||!LOOK||moved>=4||e.type!=='pointerup')return;const d=document.elementFromPoint(e.clientX,e.clientY)?.closest('#look .ly'),x=d&&LOOK.N[+d.dataset.k],t=performance.now();if(x&&!x.io&&tap.x===x&&t-tap.t<400&&x.b-x.a>1){tap={t:0};return lookInto(x)}tap={x,t};if(!x||x.io)lookPick(null);else if(LOOK.sel!==x)lookPick(x)};el.addEventListener('pointerup',up);el.addEventListener('pointercancel',up);
  el.addEventListener('contextmenu',e=>e.preventDefault());
  /* while a model is open, the keys that change nodes rest */
  addEventListener('keydown',e=>{if(!LOOK||e.target.closest?.('input,textarea,select'))return;const k=e.key.toLowerCase(),mod=e.metaKey||e.ctrlKey,x=LOOK.N[+document.activeElement?.dataset?.k];if(!mod&&k===' '||mod&&(k==='s'||k==='o')||!menu.hidden)return;if($('#hint').classList.contains('show')&&k==='escape')return;e.stopImmediatePropagation();if(mod)return;
    if(k==='escape'&&LOOK.sel){e.preventDefault();lookPick(null)}else if(k==='escape'){e.preventDefault();lookTo(LOOK.at.length-2)}else if(k==='tab'&&!x){e.preventDefault();if(LOOK.sel?.b-LOOK.sel?.a>1)lookInto(LOOK.sel);else lookTo(LOOK.at.length-2)}else if(k==='home'&&LOOK.L){lookFit();lookView()}else if(k==='enter'&&x&&!x.io)LOOK.sel===x?lookInto(x):lookPick(x)},true);
  for(const t of['copy','cut','paste'])addEventListener(t,e=>{if(LOOK)e.stopImmediatePropagation()},true)}
```

### `aisd` — AI Model with Stable Diffusion  (category: Analyze, width 260px)
- The third type of AI Model. A new AI Model starts as this, with the link `SDURL`. A node also becomes `aisd` when its link is a Hugging Face page with Stable Diffusion in parts, and goes back to `ai` with another link or a file (`sdLeave`).
- Flags: GLSL; custom UI; reads its inputs like the Analyze nodes (`percept`)
- Inputs: `color` Color (col)
- Outputs: `color` Color (col)
- Params:
  - `strength` Strength: 0 … 1, default 0.5, wireable (flt)
  - `seed` Seed: 0 … 1000, default 0, wireable (flt)
  - `psize` Size: menu 256, 320, 384, 512, default 384
- Its words are in `n.txt`, like those of Text. "a glowing flower, black background" when nothing was typed.
- How it behaves is in section 14. Source:
```js
/* ---------- Stable Diffusion in AI Model ----------
   The link of a Hugging Face page that holds Stable Diffusion in parts, in the version that needs one step (SDXS), gives AI Model its third type, `aisd`. It takes words and a rough picture and answers with a new picture. One part reads the words, one draws in a small coded picture with four numbers for every 8 × 8 pixels, and one turns that into the picture.
   The files are big, so they are downloaded only after a click, and the browser keeps them (SDB). A worker does the drawing for every node with the same link. The part for the words is large and rarely needed, so it gets a worker of its own that ends when the words are read.
   SDS: link → what is known about it. st: '' or 'find' until it is looked up, 'none' without the files, 'load' while they download, 'have' with them. The last picture of a node is in AIM */
/* the model a new AI Model starts with: SDXS-512-DreamShaper by IDKiro, made into ONNX by skillsafeai (CreativeML Open RAIL++-M) */
const SDURL='https://huggingface.co/skillsafeai/sdxs-512-dreamshaper-onnx-webgpu/tree/b23bf8f4f809a0beb6d095bf52b5854e0b66caef';
const SDB='procstudio.aiimage',SDF=['tokenizer/vocab.json','tokenizer/merges.txt','vae_decoder.onnx','text_encoder.onnx','unet.onnx'],SDS=new Map();
const sdLink=u=>/^https:\/\/huggingface\.co\/([\w.-]+\/[\w.-]+)(?:\/tree\/([\w.-]+))?\/?$/.exec(u||''),sdOf=u=>{let S=SDS.get(u);if(!S)SDS.set(u,S={url:u,st:'',got:0,mb:0,err:'',words:new Map(),W:null,busy:false,last:0,at:0});return S};
function sdWorker(V,U,B){let ort=null,unet=null,dec=null,size=0;const file=async f=>{const r=await(await caches.open(B)).match(U+f);if(!r)throw Error('The model is no longer in this browser');return r};
  /* the files are made for pictures of 512. The size stands in the shapes of the inputs and outputs and in twelve small lists inside, so another one can be written over them */
  const resize=(b,n)=>{if(n===64)return b;const dv=new DataView(b.buffer),h=n/2,q=n/4,L=[[[1,1024,640],[1,h*h,640]],[[1,32,32,640],[1,h,h,640]],[[1,256,1280],[1,q*q,1280]],[[1,16,16,1280],[1,q,q,1280]]],is=(i,a)=>a.every((v,j)=>dv.getUint32(i+j*8,true)===v&&dv.getUint32(i+j*8+4,true)===0);
    const num=i=>{let r=0,m=1,c;do{c=b[i++];r+=(c&127)*m;m*=128}while(c>127);return[r,i]},walk=(i,e,at)=>{while(i<e){const[t,j]=num(i),f=t>>>3,w=t&7;if(w===2){const[l,k]=num(j),p=at+'.'+f;i=k+l;if((p==='.7.5'||p==='.7.1')&&l<400){for(let x=k;x+24<=i;x++)for(const[from,to]of L)if(x+from.length*8<=i&&is(x,from)){to.forEach((v,y)=>dv.setUint32(x+y*8,v,true));break}}else if(p==='.7'||/^\.7\.1[12](\.2(\.1(\.2(\.1)?)?)?)?$/.test(p))walk(k,i,p)}
      else if(w===0){const[v,k]=num(j);if(f===1&&/^\.7\.1[12]\.2\.1\.2\.1$/.test(at)){if(v===64)b[j]=n;else if(v===512){b[j]=n*8&127|128;b[j+1]=n*8>>7}}i=k}else i=j+(w===5?4:8)}};walk(0,b.length,'');return b};
  const open=async(f,n=64)=>ort.InferenceSession.create(resize(new Uint8Array(await(await file(f)).arrayBuffer()),n),{executionProviders:['webgpu'],logSeverityLevel:3}),one=async(s,...v)=>{const r=await s.run(Object.fromEntries(s.inputNames.map((k,i)=>[k,v[i]]))),t=r[s.outputNames[0]],d=(await t.getData()).slice();t.dispose();return d},T=(d,s,k='float32')=>new ort.Tensor(k,d,s);
  const ready=async()=>{if(ort)return;const a=await navigator.gpu?.requestAdapter();if(!a?.features.has('shader-f16'))throw Error('This browser cannot run this model on the graphics card');let o;try{o=await import(V+'ort.webgpu.min.mjs')}catch(e){throw Error('The part of the app that runs models could not be downloaded')}o.env.wasm.wasmPaths=V;o.env.wasm.numThreads=1;o.env.logLevel='error';ort=o};
  /* CLIP splits words into known pieces by joining the pair of letters that is highest in its list, again and again */
  const pieces=async s=>{const vocab=await(await file('tokenizer/vocab.json')).json(),rank=new Map((await(await file('tokenizer/merges.txt')).text()).split('\n').slice(1).filter(Boolean).map((l,i)=>[l,i])),to=(a,n)=>Array.from({length:n},(_,i)=>a+i),bs=[...to(33,94),...to(161,12),...to(174,82)],B=new Map(bs.map(b=>[b,String.fromCharCode(b)]));for(let i=0,q=256;i<256;i++)if(!B.has(i))B.set(i,String.fromCharCode(q++));
    const ids=[49406];for(const w of s.toLowerCase().match(/'s|'t|'re|'ve|'m|'ll|'d|\p{L}+|\p{N}|[^\s\p{L}\p{N}]+/gu)||[]){const p=[...new TextEncoder().encode(w)].map(b=>B.get(b));p[p.length-1]+='</w>';for(;;){let b=Infinity,k=-1;for(let i=0;i<p.length-1;i++){const r=rank.get(p[i]+' '+p[i+1])??Infinity;if(r<b){b=r;k=i}}if(k<0)break;p.splice(k,2,p[k]+p[k+1])}ids.push(...p.map(x=>vocab[x]??49407))}
    return[...ids.slice(0,76),...Array(77).fill(49407)].slice(0,77)};
  const noise=(n,len)=>{let a=Math.imul(n+1,2654435761)>>>0;const r=()=>{a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};return Float32Array.from({length:len},()=>Math.sqrt(-2*Math.log(1-r()))*Math.cos(2*Math.PI*r()))};
  /* what the coded picture is for a color (red, green, blue, 1). Measured: it is right for 95% of it, and a fourth model is not needed */
  const CODE=[[1.8,1.795,-.444,-.738],[1.508,3.821,-1.233,-2.51],[-3.53,2.216,.201,1.099],[-.49,1.657,-2.853,.998]];
  const draw=async({rgb,emb,str,seed,n})=>{if(size!==n){size=0;await unet?.release();await dec?.release();unet=await open('unet.onnx',n);dec=await open('vae_decoder.onnx',n);size=n}const N=n*n,t0=performance.now(),x=new Float32Array(4*N),L=new Float32Array(4*N),D=new Float32Array(4*N),f=Math.floor(seed),m=(seed-f)*Math.PI/2,a=noise(f,4*N),b=m>0?noise(f+1,4*N):a;
    for(let i=0;i<4*N;i++)x[i]=m>0?a[i]*Math.cos(m)+b[i]*Math.sin(m):a[i];
    /* the picture is pushed into the noise the model starts from. Its overall color counts little, and each of the four layers gets the spread the model expects */
    if(rgb){let all=0;for(let c=0;c<4;c++){const C=CODE[c];let s=0;for(let i=0;i<N;i++)s+=L[c*N+i]=C[0]*rgb[i]+C[1]*rgb[N+i]+C[2]*rgb[2*N+i]+C[3];s/=N;for(let i=0;i<N;i++){const v=L[c*N+i]-s;all+=v*v;D[c*N+i]=v+.07*s}}
      const q=.7*(1-str)/Math.max(str,.01)/Math.max(Math.sqrt(all/4/N),.4);for(let c=0;c<4;c++){let u=0,v=0;for(let i=0;i<N;i++)u+=x[c*N+i]+=q*D[c*N+i];u/=N;for(let i=0;i<N;i++)v+=(x[c*N+i]-u)**2;v=Math.sqrt(v/N)||1;for(let i=0;i<N;i++)x[c*N+i]/=v}}
    /* one step from step 999: take away the noise the model finds */
    const S=14.614646911621094,A=1/Math.sqrt(S*S+1),e=await one(unet,T(x,[1,4,n,n]),T(new Float32Array([999]),[1]),T(emb,[1,77,768])),back=rgb?Math.max(0,1-2*str):0,z=x.map((v,i)=>{const y=(v-S*A*e[i])/A;return y+(L[i]-y)*back}),o=await one(dec,T(z,[1,4,n,n])),W=n*8,P=W*W,px=new Uint8ClampedArray(P*4);
    for(let y=0;y<W;y++)for(let i=0;i<W;i++){const p=y*W+i,s=((W-1-y)*W+i)*4;for(let c=0;c<3;c++)px[s+c]=(o[c*P+p]/2+.5)*255;px[s+3]=255}return{px,w:W,ms:performance.now()-t0}};
  let line=Promise.resolve();onmessage=({data:m})=>{line=line.then(async()=>{await ready();if(m.words==null)return draw(m);const s=await open('text_encoder.onnx');return{emb:await one(s,T(BigInt64Array.from(await pieces(m.words),BigInt),[1,77],'int64'))}}).then(r=>postMessage(r,[(r.px||r.emb).buffer]),e=>postMessage({err:String(e?.message||e)}))}}
const sdNew=S=>{const w=new Worker(URL.createObjectURL(new Blob([`(${sdWorker})(${[AIORT,S.base,SDB].map(x=>JSON.stringify(x))})`],{type:'text/javascript'})),{type:'module'});return{end:()=>w.terminate(),ask:(m,tr=[])=>new Promise((y,x)=>{w.onmessage=e=>e.data.err?x(Error(e.data.err)):y(e.data);w.onerror=()=>x(Error('This page is not allowed to run AI models. They run in the app on its own page'));w.postMessage(m,tr)})}};
const sdStop=S=>{S.W?.end();S.W=null;S.busy=false},sdUse=()=>{for(const S of SDS.values())if(S.W&&!G.nodes.some(n=>n.type==='aisd'&&n.url===S.url))sdStop(S)};
const sdFail=(S,e)=>{console.warn('Stable Diffusion:',e.message);S.err=/^(This|The) /.test(e.message)?e.message:'The model stopped with an error';if(/no longer in this/.test(e.message)){S.st='none';S.got=0}sdSay()};
const sdSay=()=>{for(const n of G.nodes){const el=n.type==='aisd'&&els.get(n.id);if(!el)continue;const S=sdOf(n.url),M=AIM.get(n.id),b=el.querySelector('.sdl'),t=el.querySelector('.sst'),was=b.hidden+!t.textContent,bad=WEBS.get(n.id)?.err||S.err;b.hidden=S.st!=='none';b.textContent=`Download ${S.mb} MB`;t.textContent=S.st==='load'?`Downloading… ${Math.round(S.got/1e6)} of ${S.mb} MB`:bad||(S.st!=='have'?'':M?.px?Math.round(M.ms)+' ms':'Starting…');t.classList.toggle('bad',!!bad&&S.st!=='load');if(was!==b.hidden+!t.textContent)requestAnimationFrame(drawWires)}};
const sdHas=async f=>!!await(await caches.open(SDB)).match(f);
/* asks the page which files it has, once. The answer is kept with the files, so later it works without internet */
async function sdFind(S){if(S.st==='find')return S.wait;if(S.st)return;S.st='find';return S.wait=(async()=>{try{const c=await caches.open(SDB).catch(()=>{throw Error('This browser cannot keep the model')});let K=await(await c.match(S.url))?.json();
    if(!K){const[,name,rev='main']=sdLink(S.url),r=await fetch(`https://huggingface.co/api/models/${name}/revision/${rev}?blobs=true`,{credentials:'omit',referrerPolicy:'no-referrer'});if(!r.ok)throw Error(`The site answered with error ${r.status}`);const d=await r.json(),has=new Map(d.siblings.map(x=>[x.rfilename,x.size]));if(SDF.some(f=>!(has.get(f)>0)))throw Error('This page has no model the app can run. The link of an .onnx file on it may work');
      K={base:`https://huggingface.co/${name}/resolve/${d.sha}/`,files:SDF.map(f=>[f,has.get(f)])};await c.put(S.url,new Response(JSON.stringify(K)))}
    S.base=K.base;S.files=K.files;S.mb=Math.round(K.files.reduce((a,f)=>a+f[1],0)/1e6);S.err='';S.st=(await Promise.all(K.files.map(f=>sdHas(S.base+f[0])))).every(Boolean)?'have':'none'}catch(e){S.st='';S.err=e instanceof TypeError?await sdNet():e.message;throw Error(S.err)}finally{sdSay()}})()}
const sdNet=async()=>{await new Promise(y=>setTimeout(y,60));return performance.now()-CSPAT<2000?'This page is not allowed to download. It works in the app on its own page':navigator.onLine===false?'There is no internet connection':'The download did not work'};
/* every file goes straight to the browser's own store, piece by piece, so it never sits in memory. A file that is there already is not downloaded again */
async function sdGet(S){if(S.st!=='none')return;S.st='load';S.err='';S.got=0;sdSay();let slow=false;try{const c=await caches.open(SDB);
    for(const[f,size]of S.files){const u=S.base+f;if(await sdHas(u)){S.got+=size;continue}const from=S.got,stop=new AbortController();let late=0,said=0;const wait=()=>{clearTimeout(late);late=setTimeout(()=>{slow=true;stop.abort()},30000)};wait();
      try{const r=await fetch(u,{signal:stop.signal,credentials:'omit',referrerPolicy:'no-referrer',cache:'no-store'});if(!r.ok)throw Error(`The site answered with error ${r.status}`);
        await c.put(u,new Response(r.body.pipeThrough(new TransformStream({transform(p,k){S.got+=p.length;wait();if(performance.now()-said>250){said=performance.now();sdSay()}k.enqueue(p)}}))));if(S.got-from!==size){await c.delete(u);throw Error('The download was cut off')}}finally{clearTimeout(late)}}
    S.st='have'}
  catch(e){S.st='none';S.err=slow?'The site took too long to answer':e.name==='QuotaExceededError'?'There is not enough free space for the model':/^The /.test(e.message)?e.message:await sdNet()}sdSay()}
/* back to an AI Model that opens one file */
const sdLeave=n=>{if(n.type!=='aisd')return;n.type='ai';delete n.txt;AIM.delete(n.id)};
/* draws again when the words, the picture or a setting changed and the last picture is done */
function sdRun(n,E,tn){const S=sdOf(n.url);if(!gl||S.st!=='have'||S.err)return;let M=AIM.get(n.id);if(!M)AIM.set(n.id,M={tex:{},v:0});const w=wordsOf(n).trim();if(w!==M.w){M.wt=M.w==null?-1e9:tn;M.w=w}
  const emb=S.words.get(w);if(!emb){if(S.read||tn-M.wt<700)return;S.read=true;const W=sdNew(S);W.ask({words:w}).then(r=>{S.words.set(w,r.emb);if(S.words.size>12)S.words.delete(S.words.keys().next().value)}).catch(e=>sdFail(S,e)).then(()=>{W.end();S.read=false});return}
  /* with several nodes, the others get a turn first */
  if(S.busy||S.read||tn-(M.at||0)<33||S.last===n.id&&tn-S.at<120&&G.nodes.some(m=>m!==n&&m.type==='aisd'&&m.url===n.url&&!m.mute))return;M.at=tn;
  const val=k=>unpackF(pinRead(E.Ps[k].P,'val',1,1)),str=clamp(val('strength'),0,1),seed=clamp(val('seed'),0,1e6),c=+n.p.psize/8,z=c*4,px=isDriven(n.id,'color')?pinRead(E.Ps.color.P,'img',z,z):null,sig=[w,str,seed,c].join('|'),old=M.in;
  if(sig===M.sig&&!px===!old&&(!px||new Uint32Array(px.buffer).every((v,i)=>v===old[i])))return;M.sig=sig;M.in=px&&new Uint32Array(px.buffer);
  let rgb=null;if(px){const N=c*c;rgb=new Float32Array(3*N);for(let y=0;y<z;y++)for(let x=0;x<z;x++){const s=((z-1-y)*z+x)*4,p=(y>>2)*c+(x>>2);for(let j=0;j<3;j++)rgb[j*N+p]+=px[s+j]/4080}}
  const W=S.W??=sdNew(S);S.busy=true;W.ask({rgb,emb,str,seed,n:c}).then(r=>{if(S.W!==W)return;S.busy=false;S.last=n.id;S.at=performance.now();if(AIM.get(n.id)!==M)return;M.px=r.px;M.size=r.w;M.ms=r.ms;M.v++;imgDirty=true;sdSay()},e=>{if(S.W===W){sdStop(S);sdFail(S,e)}})}
function sdTex(M){if(!M?.px)return blackTex();const e=M.tex[0]??={tex:gl.createTexture()};if(e.key!==M.v){e.key=M.v;gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,M.size,M.size,0,gl.RGBA,gl.UNSIGNED_BYTE,new Uint8Array(M.px.buffer));texSet(gl.LINEAR)}return e.tex}
const SDUI={html:n=>TXTUI.html(n)+SRCUI.html(n)+'<button type="button" class="itb sdl" hidden></button>',mount(el,n){TXTUI.mount(el,n);SRCUI.mount(el,n);el.querySelector('.sdl').addEventListener('click',()=>sdGet(sdOf(n.url)));sdFind(sdOf(n.url)).catch(()=>{});sdSay()}};
DEFS.aisd={name:'AI Model',cat:'Analyze',w:260,ui:SDUI,words:'a glowing flower, black background',outs:[['color','Color','col']],ins:[['color','Color','col']],params:[F('strength','Strength',0,1,0.5),F('seed','Seed',0,1000,0),S('psize','Size',['256','320','384','512'],'384')],percept:sdRun,own:1,pins:{color:'img',strength:'val',seed:'val'},
  glsl:c=>({color:co(`texture2D(${c.mdl(0)},clamp(uv,0.,1.)).rgb`)})};
```

### `smooth` — Smooth
- Inputs: i1 `flt` *any* Value = 0 (-10…10); i2 `flt` Time = 0.2 (0…5, curve 2, s)
- Outputs: o3 `flt` *any* Value
- #4 `fstart` items [{"id":1,"name":"Value","k":"flt","any":1}] pair #5
- #5 `fend` pair #4
- #6 `math` *any* {"op":"subtract"}
- #7 `math` {"op":"divide"}
- #8 `math` {"op":"minimum","b":1}
- #9 `math` *any* {"op":"multiply"}
- #10 `math` *any* {"op":"add"}
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- Links: IN.i1→#4.i1, #11.out→#6.a, #4.v1→#6.b, #4.dt→#7.a, #13.out→#7.b, #7.value→#8.a, #6.value→#9.a, #8.value→#9.b, #12.out→#10.a, #9.value→#10.b, #10.value→#5.n1, #10.value→OUT.o3, IN.i1→#11.in, #4.v1→#12.in, IN.i2→#13.in

### `change` — Change
Over is Time or Picture. Over Time, Rate is the change per second. Over a Picture, Rate is how steep the brightness is, and X and Y are its slope to the right and upward. X, Y and Distance show only for Picture.

Written with `TB`:
```js
change:()=>TB('Change',{ins:[fr(1,'Value',0,-10,10,{any:1}),mi(3,'Over','Time'),fr(4,'Distance',0.004,0.0005,0.1,{curve:2,when:[3,['Picture']]})],outs:[{...fo(2,'Rate'),any:1},{...fo(5,'X'),when:[3,['Picture']]},{...fo(6,'Y'),when:[3,['Picture']]}]},{
  Z:{type:'fstart',items:[{id:1,name:'Previous',k:'flt',any:1}],pair:'E'},E:{type:'fend',pair:'Z'},d:{...op('subtract'),any:1},r:{...op('divide',{},'Per second'),any:1},s:{type:'group'},m:{...MSW(0,0,['Time','Picture']),any:1}},`
  I.i1>Z.i1 I.i1>E.n1 I.i1>d.a Z.v1>d.b d.value>r.a Z.dt>r.b I.i1>s.i1 I.i4>s.i2 r.value>m.i1 s.o5>m.i2 I.i3>m.menu m.out>O.o2 s.o3>O.o5 s.o4>O.o6`,[['s','F:slope']]),
```

### `holdsnd` — Hold, while a sound is wired in
- Inputs: i1 `sig` *any* *snd* Value; i2 `flt` Gate = 0 (0…1); i4 `menu` Hold = "while on"
- Outputs: o3 `sig` *any* Value
- #4 `sustain`
- Links: IN.i1→#4.in, IN.i2→#4.gate, IN.i4→#4.hold, #4.out→OUT.o3

### `hold` — Hold
- Inputs: i1 `flt` *any* *snd* Value = 0 (-10…10); i2 `flt` Gate = 0 (0…1); i4 `menu` Hold = "while on" (while on / until next)
- Outputs: o3 `flt` *any* Value
- #4 `fstart` items [{"id":1,"name":"Held","k":"flt","any":1},{"id":2,"name":"Gate","k":"flt"}] pair #5
- #5 `fend` pair #4
- #6 `math` “Gate on?” {"op":"greater than","b":0.5}
- #7 `math` “Was it off?” {"op":"less than","b":0.5}
- #8 `math` “Just turned on?” {"op":"multiply"}
- #9 `math` “Gate off?” {"op":"subtract","a":1}
- #10 `menusw` items while on / until next
- #11 `math` “Held or new” *any* {"op":"mix"}
- Links: IN.i1→#4.i1, IN.i2→#6.a, #4.v2→#7.a, #6.value→#8.a, #7.value→#8.b, #6.value→#9.b, #9.value→#10.i1, #8.value→#10.i2, IN.i4→#10.menu, #10.out→#11.fac, #4.v1→#11.a, IN.i1→#11.b, #11.value→#5.n1, #6.value→#5.n2, #11.value→OUT.o3

### `count` — Count
- Inputs: i1 `flt` Gate = 0 (0…1); i2 `flt` Reset = 0 (0…1)
- Outputs: o3 `flt` Count
- #4 `fstart` items [{"id":1,"name":"Count","k":"flt"},{"id":2,"name":"Gate","k":"flt"}] pair #5
- #5 `fend` pair #4
- #6 `math` {"op":"greater than","b":0.5}
- #7 `math` {"op":"less than","b":0.5}
- #8 `math` “Just turned on?” {"op":"multiply"}
- #9 `math` {"op":"add"}
- #10 `math` {"op":"less than","b":0.5}
- #11 `math` {"op":"multiply"}
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- Links: IN.i1→#6.a, #4.v2→#7.a, #12.out→#8.a, #7.value→#8.b, #13.out→#9.a, #8.value→#9.b, IN.i2→#10.a, #9.value→#11.a, #10.value→#11.b, #11.value→#5.n1, #6.value→#5.n2, #14.out→OUT.o3, #6.value→#12.in, #4.v1→#13.in, #11.value→#14.in

### `wave` — Travelling Wave
- Inputs: i1 `flt` Position = 0 (0…1); i2 `flt` Speed = 5 (-30…30, sym); i3 `flt` Waves = 9 (0…40); i4 `flt` Size = 0.2 (0…1)
- Outputs: o5 `flt` Value
- #4 `time`
- #5 `math` {"op":"multiply"}
- #6 `math` {"op":"subtract"}
- #7 `math` {"op":"sine"}
- #8 `math` {"op":"multiply"}
- #9 `reroute`
- Links: IN.i2→#4.speed, IN.i1→#5.a, IN.i3→#5.b, #5.value→#6.a, #4.t→#6.b, #6.value→#7.a, #7.value→#8.a, #9.out→#8.b, #8.value→OUT.o5, IN.i4→#9.in

### `swarm` — Swarm
- Inputs: i1 `vec` Motion; i2 `flt` X = 0.5 (-1…2); i3 `flt` Y = 0.5 (-1…2); i4 `flt` Follow = 0.6 (0…3); i5 `flt` Speed = 0.35 (0…3, curve 2); i6 `flt` Swirl = 0.4 (-2…2, sym); i7 `flt` Avoid = 0.5 (0…3); i8 `flt` Copy neighbors = 0.3 (0…3); i9 `flt` Wander = 0.4 (0…3)
- Outputs: o10 `vec` Motion
- #4 `pfollow`
- #5 `pcrowd`
- #6 `pwander`
- #7 `math` {"op":"multiply"}
- #8 `reroute`
- #9 `reroute`
- Links: IN.i1→#4.m, #4.m→#5.m, #5.m→#6.m, #6.m→OUT.o10, IN.i2→#4.x, IN.i3→#4.y, IN.i4→#4.str, IN.i5→#4.speed, IN.i6→#4.swirl, #8.out→#5.avoid, IN.i8→#5.copy, IN.i9→#7.a, IN.i5→#7.b, #9.out→#6.str, IN.i7→#8.in, #7.value→#9.in

### `burst` — Noise Burst
- Inputs: i1 `flt` Gate = 0 (0…1); i2 `flt` Level = 0.5 (0…1); i3 `menu` Filter = "lowpass"; i4 `flt` Cutoff = 260 (20…20000, log, Hz); i7 `flt` Resonance = 0.7 (0.1…30, log); i5 `flt` Decay = 0.07 (0.001…2, curve 2, s)
- Outputs: o6 `sig` Audio
- #4 `noise` {"color":"white","level":1}
- #5 `filter`
- #6 `env` {"attack":0.001,"sustain":0}
- #7 `math` “× Level” {"op":"multiply"}
- #8 `math` {"op":"multiply"}
- #9 `reroute`
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- Links: #4.out→#5.in, #9.out→#5.type, #10.out→#5.cutoff, #11.out→#5.q, IN.i1→#6.gate, IN.i5→#6.decay, IN.i5→#6.release, #6.value→#7.a, #12.out→#7.b, #5.out→#8.a, #7.value→#8.b, #8.value→OUT.o6, IN.i3→#9.in, IN.i4→#10.in, IN.i7→#11.in, IN.i2→#12.in

### `piano` — Piano
- Inputs: i1 `flt` Frequency = 261.63 (16…8000, log, Hz); i2 `flt` Gate = 0 (0…1); i3 `flt` Velocity = 0.7 (0…1); i4 `flt` Hardness = 0.5 (0…1); i5 `flt` Decay = 1 (0.05…5, log, x); i6 `flt` Release = 3 (0.01…5, curve 2, s); i7 `flt` Pedal = 0 (0…1); i8 `flt` Knock = 0.3 (0…1); i11 `flt` Soundboard = 0.75 (0…1); i10 `flt` Room = 0.12 (0…1)
- Outputs: o9 `sig` Audio
- #4 `string` {"how":"hammer"}
- #5 `math` {"op":"multiply"}
- #6 frame “Knock” = template `burst`, opened up
- #7 `math` {"op":"add"}
- #8 `reverb` “Soundboard” {"type":"soundboard","size":0.5,"mix":0.75}
- #9 `reverb` “Room” {"type":"room","size":1.6,"mix":0.12}
- #23 `reroute`
- #24 `reroute`
- #25 `reroute`
- #26 `reroute`
- Links: IN.i1→#4.freq, IN.i2→#4.gate, IN.i3→#4.vel, IN.i4→#4.hard, IN.i5→#4.decay, IN.i6→#4.release, IN.i7→#4.pedal, IN.i3→#5.a, IN.i8→#5.b, #23.out→#6.i1, #5.value→#6.i2, #24.out→#7.a, #6.o6→#7.b, #7.value→#8.in, #8.out→#9.in, #25.out→#8.mix, #26.out→#9.mix, #9.out→OUT.o9, IN.i2→#23.in, #4.out→#24.in, IN.i11→#25.in, IN.i10→#26.in

### `guitar` — Acoustic Guitar
- Inputs: i1 `menu` Strings = "steel"; i2 `flt` Frequency = 196 (16…8000, log, Hz); i3 `flt` Gate = 0 (0…1); i4 `flt` Velocity = 0.7 (0…1); i5 `flt` Hardness = 0.75 (0…1); i6 `flt` Position = 0.18 (0.01…0.5); i7 `flt` Decay = 1 (0.05…5, log, x); i8 `flt` Release = 0.12 (0.01…5, curve 2, s); i9 `flt` Let ring = 0 (0…1); i10 `flt` Pick click = 0.15 (0…1)
- Outputs: o11 `sig` Audio
- #4 `string` {"how":"pluck","wire":"steel","det":0.6}
- #5 `math` {"op":"multiply"}
- #6 frame “Pick click” = template `burst`, opened up {"i3":"bandpass","i4":3200,"i7":0.8,"i5":0.012}
- #7 `math` {"op":"add"}
- #8 `reverb` “Body” {"type":"guitar","size":0.5,"mix":0.8}
- #9 `reverb` “Room” {"type":"room","size":1.2,"mix":0.1}
- #23 `reroute`
- Links: IN.i1→#4.wire, IN.i2→#4.freq, IN.i3→#4.gate, IN.i4→#4.vel, IN.i5→#4.hard, IN.i6→#4.pos, IN.i7→#4.decay, IN.i8→#4.release, IN.i9→#4.pedal, IN.i4→#5.a, IN.i10→#5.b, #23.out→#6.i1, #5.value→#6.i2, #4.out→#7.a, #6.o6→#7.b, #7.value→#8.in, #8.out→#9.in, #9.out→OUT.o11, IN.i3→#23.in

### `thump`, `kick`, `snare`, `hat`, `clap`, `drum` — Drum and its parts
Source (`DRI`: the three inputs the types share):
```js
const DRI=[fr(1,'Gate',0,0,1),fr(2,'Pitch',1,0.25,4,{log:1,u:'x'}),fr(3,'Decay',1,0.1,5,{log:1,u:'x'})];
/* a tone that starts high and drops at once, like a drum skin right after the hit */
thump:()=>TB('Falling Tone',{ins:[fr(1,'Gate',0,0,1),fr(2,'Pitch',52,16,2000,{log:1,u:'Hz'}),fr(3,'Drop',4,0,10),fr(4,'Decay',0.45,0.001,4,{curve:2,u:'s'})],outs:[si(5,'Audio')]},{
  q:{type:'env',p:{attack:0.001,decay:0.09,sustain:0,release:0.09},label:'Quick fall'},dr:op('multiply',{},'× Drop'),up:op('add',{b:1}),fq:op('multiply',{},'× Pitch'),o:{type:'osc',p:{wave:'sine'}},e:{type:'env',p:{attack:0.001,sustain:0}},g:op('multiply')},`
  I.i1>q.gate q.value>dr.a I.i3>dr.b dr.value>up.a up.value>fq.a I.i2>fq.b fq.value>o.freq I.i1>e.gate I.i4>e.decay I.i4>e.release o.out>g.a e.value>g.b g.value>O.o5`),
kick:()=>TB('Kick',{ins:DRI,outs:[si(4,'Audio')]},{p:op('multiply',{b:50},'Pitch in Hz'),d:op('multiply',{b:0.45},'Seconds'),t:{type:'group',label:'Skin'},c:{type:'group',label:'Click'},a:op('add')},`
  I.i2>p.a I.i3>d.a I.i1>t.i1 p.value>t.i2 d.value>t.i4 I.i1>c.i1 t.o5>a.a c.o6>a.b a.value>O.o4`,[['t','thump',{i3:4}],['c','burst',{i2:0.3,i3:'lowpass',i4:4000,i5:0.012}]]),
snare:()=>TB('Snare',{ins:DRI,outs:[si(4,'Audio')]},{p:op('multiply',{b:180},'Pitch in Hz'),d:op('multiply',{b:0.14},'Skin seconds'),t:{type:'group',label:'Skin'},c:op('multiply',{b:1800},'Lowest pitch'),e:op('multiply',{b:0.24},'Wire seconds'),w:{type:'group',label:'Wires'},l:op('multiply',{b:0.6}),a:op('add')},`
  I.i2>p.a I.i3>d.a I.i1>t.i1 p.value>t.i2 d.value>t.i4 I.i2>c.a I.i3>e.a I.i1>w.i1 c.value>w.i4 e.value>w.i5 t.o5>l.a l.value>a.a w.o6>a.b a.value>O.o4`,[['t','thump',{i3:0.7}],['w','burst',{i2:0.6,i3:'highpass'}]]),
hat:()=>TB('Hi-hat',{ins:DRI,outs:[si(4,'Audio')]},{c:op('multiply',{b:8000},'Lowest pitch'),e:op('multiply',{b:0.09},'Seconds'),w:{type:'group',label:'Hiss'}},`
  I.i2>c.a I.i3>e.a I.i1>w.i1 c.value>w.i4 e.value>w.i5 w.o6>O.o4`,[['w','burst',{i2:1,i3:'highpass'}]]),
/* many hands never land together: the same burst three times, a few milliseconds apart */
clap:()=>TB('Clap',{ins:DRI,outs:[si(4,'Audio')]},{c:op('multiply',{b:1300},'Pitch in Hz'),e:op('multiply',{b:0.16},'Seconds'),w:{type:'group',label:'Hands'},x:{type:'delayline',p:{time:0.012}},y:{type:'delayline',p:{time:0.025}},a:{type:'math',p:{op:'add'},alt:['a']},l:op('multiply',{b:2.2})},`
  I.i2>c.a I.i3>e.a I.i1>w.i1 c.value>w.i4 e.value>w.i5 w.o6>x.in w.o6>y.in w.o6>a.a x.out>a.a y.out>a.a a.value>l.a l.value>O.o4`,[['w','burst',{i2:1,i3:'bandpass',i7:1.4}]]),
drum:()=>TB('Drum',{ins:[mi(1,'Type','Kick'),fr(2,'Gate',0,0,1),fr(3,'Pitch',1,0.25,4,{log:1,u:'x'}),fr(4,'Decay',1,0.1,5,{log:1,u:'x'}),fr(5,'Level',0.8,0,1.5)],outs:[si(6,'Audio')]},{
  ki:{type:'group'},sn:{type:'group'},ha:{type:'group'},cl:{type:'group'},m:MSW(0,0,['Kick','Snare','Hi-hat','Clap']),lv:op('multiply',{},'× Level')},`
  I.i2>ki.i1 I.i3>ki.i2 I.i4>ki.i3 I.i2>sn.i1 I.i3>sn.i2 I.i4>sn.i3 I.i2>ha.i1 I.i3>ha.i2 I.i4>ha.i3 I.i2>cl.i1 I.i3>cl.i2 I.i4>cl.i3
  ki.o4>m.i1 sn.o4>m.i2 ha.o4>m.i3 cl.o4>m.i4 I.i1>m.menu m.out>lv.a I.i5>lv.b lv.value>O.o6`,[['ki','F:kick'],['sn','F:snare'],['ha','F:hat'],['cl','F:clap']]),
```

### `movement` — Movement
- Inputs: i1 `col` Color = "#000000"; i2 `flt` Threshold = 0.08 (0…1, curve 2); i3 `flt` Time = 0.1 (0…5, curve 2, s)
- Outputs: o4 `flt` Factor
- #4 `fstart` items [{"id":1,"name":"Before","k":"col"}] pair #5
- #5 `fend` pair #4
- #6 `math` {"op":"divide"}
- #7 `math` {"op":"minimum","b":1}
- #8 `math` {"type":"color","op":"mix"}
- #9 `math` {"type":"color","op":"difference","fac":1}
- #10 `math` {"op":"greater than"}
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- Links: IN.i1→#4.i1, #4.dt→#6.a, IN.i3→#6.b, #6.value→#7.a, #7.value→#8.fac, #14.out→#8.a, #13.out→#8.b, #8.value→#5.n1, #11.out→#9.a, #4.v1→#9.b, #9.value→#10.a, #15.out→#10.b, #10.value→OUT.o4, IN.i1→#11.in, #11.out→#12.in, #12.out→#13.in, #4.v1→#14.in, IN.i2→#15.in

### `cdist` — Color Distance
- Inputs: i1 `col` Color 1 = "#000000"; i2 `col` Color 2 = "#ffffff"
- Outputs: o3 `flt` Distance
- #4 `math` {"type":"color","op":"difference","fac":1}
- #5 `sepcol` {"mode":"rgb"}
- #6 `math` “Red²” {"op":"power","b":2}
- #7 `math` “Green²” {"op":"power","b":2}
- #8 `math` “Blue²” {"op":"power","b":2}
- #9 `math` {"op":"add"}
- #10 `math` “Sum” {"op":"add"}
- #11 `math` “Average” {"op":"divide","b":3}
- #12 `math` {"op":"square root"}
- Links: IN.i1→#4.a, IN.i2→#4.b, #4.value→#5.color, #5.r→#6.a, #5.g→#7.a, #5.b→#8.a, #6.value→#9.a, #7.value→#9.b, #9.value→#10.a, #8.value→#10.b, #10.value→#11.a, #11.value→#12.a, #12.value→OUT.o3

### `match` — Color Match
- Inputs: i1 `col` Color = "#000000"; i2 `col` Target = "#ff3030"; i3 `flt` Tolerance = 0.3 (0…1)
- Outputs: o4 `flt` Factor
- #4 frame “Color Distance” = template `cdist`, opened up
- #5 `math` “÷ Tolerance” {"op":"divide"}
- #6 `math` “1 − Distance” {"op":"subtract","a":1}
- #7 `math` “At least 0” {"op":"maximum","b":0}
- Links: IN.i1→#4.i1, IN.i2→#4.i2, #4.o3→#5.a, IN.i3→#5.b, #5.value→#6.b, #6.value→#7.a, #7.value→OUT.o4

### `locate` — Find Position
- Inputs: i1 `flt` Factor = 0 (0…1); i2 `flt` Smallest = 0.002 (0…0.5, curve 3)
- Outputs: o3 `flt` X; o4 `flt` Y; o5 `flt` Amount; o6 `flt` Found
- #4 frame “Weight by Brightness” = template `weigh`, opened up
- #5 `sampleat` “Average” {"mode":"average"}
- #6 `sepcol` {"mode":"rgb"}
- #7 `math` “Middle X” {"op":"divide"}
- #8 `math` “Middle Y” {"op":"divide"}
- #9 `math` “Found?” {"op":"greater than"}
- #10 frame “Keep Last” = template `keep`, opened up
- #34 `reroute`
- #35 `reroute`
- Links: IN.i1→#4.i1, #4.o2→#5.color, #5.color→#6.color, #6.r→#7.a, #6.b→#7.b, #6.g→#8.a, #6.b→#8.b, #6.b→#9.a, IN.i2→#9.b, #7.value→#10.i1, #8.value→#10.i2, #9.value→#10.i3, #10.o4→OUT.o3, #10.o5→OUT.o4, #35.out→OUT.o5, #9.value→OUT.o6, #6.b→#34.in, #34.out→#35.in

### `vision` — Computer Vision
- Inputs: i1 `col` Color; i2 `menu` Find = Hands (Hands, Heads, Body, Person); i3 `flt` Threshold = 0.4 (0…1, not with Person)
- Outputs: o4 `flt` Found; o5 `flt` X; o6 `flt` Y; o7 `flt` Size (only with Hands and Heads); o8 `flt` Factor (only with Person, which has none of the others)

```js
vision:()=>{const m=(url,feed,out,cols,w,p)=>({type:'ai',url,feed,items:cols.map(([name,c],i)=>({id:i+1,name,path:[out,c],w})),p}),pic=(name,s,lay,type='float32')=>({name,type,c:3,h:s,w:s,lay}),num=(name,type='float32')=>({name,type,s:[1]}),pick=name=>({...MSW(0,0,['Hands','Heads','Body','Person','Depth']),label:name}),pts=[2,['Hands','Heads','Body']];
  return TB('Computer Vision',{ins:[ci(1,'Color','#000000'),mi(2,'Find','Hands'),{...fr(3,'Threshold',0.4,0,1),when:pts}],outs:[{...fo(4,'Found'),when:pts},{...fo(5,'X'),when:pts},{...fo(6,'Y'),when:pts},{...fo(7,'Size'),when:[2,['Hands','Heads']]},{...fo(8,'Factor'),when:[2,['Person','Depth']]}]},{
  h:{...m('https://raw.githubusercontent.com/PINTO0309/hand-gesture-recognition-using-onnx/e2deb2e024c855b2d7d875975c4ff3f636b6e83b/model/palm_detection/palm_detection_full_inf_post_192x192.onnx',[pic('input',192,'nchw')],'pdscore_boxx_boxy_boxsize_kp0x_kp0y_kp2x_kp2y',[['Score',0],['X',1],['Y',2],['Size',3]],31,{rows:4,keep:'on'}),label:'Hands'},
  f:{...m('https://huggingface.co/garavv/blazeface-onnx/resolve/a16bb9a2e4c9ce966518ef9b82beaa897dc71b28/blaze.onnx',[pic('image',128,'nchw'),num('conf_threshold'),num('max_detections','int64'),num('iou_threshold')],'selectedBoxes',[['Nose X',8],['Nose Y',9],['Left edge',1],['Right edge',3]],31,{rows:4,i3:4,i4:0.3,keep:'on'}),label:'Heads'},
  b:{...m('https://huggingface.co/Xenova/movenet-singlepose-lightning/resolve/ed0f314bb7356fd1dbf1e4f52c2d40791bf6534f/onnx/model.onnx',[pic('input',192,'nhwc','int32')],'output_0',[['Score',2],['X',1],['Y',0]],17,{rng:'byte'}),label:'Body'},
  p:{type:'aipic',url:'https://huggingface.co/onnx-community/mediapipe_selfie_segmentation/resolve/be49485c8e027524be38591817fc5cd31bd9d00e/onnx/model.onnx',feed:[pic('pixel_values',256,'nchw')],items:[{id:1,name:'Color',path:['alphas']}],p:{orng:'unit'},label:'Person'},
  d:{...aiDepth(),label:'Depth'},
  is:op('greater than',{b:-1},'Is there a head?'),wd:op('subtract',{},'Width of head'),ss:pick('Score'),sx:pick('X'),sy:pick('Y'),sz:pick('Size'),sf:pick('Factor'),fd:op('greater than',{},'Over Threshold?'),up:op('subtract',{a:1},'Up is 1')},`
  I.i1>h.i1 I.i1>f.i1 I.i1>b.i1 I.i1>p.i1 I.i1>d.i1 I.i3>f.i2 I.i3>h.least I.i2>ss.menu I.i2>sx.menu I.i2>sy.menu I.i2>sz.menu I.i2>sf.menu p.v1>sf.i4 d.v1>sf.i5 f.v1>is.a f.v4>wd.a f.v3>wd.b
  h.v1>ss.i1 is.value>ss.i2 b.v1>ss.i3 h.v2>sx.i1 f.v1>sx.i2 b.v2>sx.i3 h.v3>sy.i1 f.v2>sy.i2 b.v3>sy.i3 h.v4>sz.i1 wd.value>sz.i2
  ss.out>fd.a I.i3>fd.b sy.out>up.b fd.value>O.o4 sx.out>O.o5 up.value>O.o6 sz.out>O.o7 sf.out>O.o8`)},
```

### `weigh` — Weight by Brightness
- Inputs: i1 `flt` Factor = 0 (0…1)
- Outputs: o2 `col` Color
- #4 `coords`
- #5 `math` “X × Factor” {"op":"multiply"}
- #6 `math` “Y × Factor” {"op":"multiply"}
- #7 `combcol` {"mode":"rgb"}
- #8 `reroute`
- #9 `reroute`
- Links: #4.x→#5.a, #8.out→#5.b, #4.y→#6.a, IN.i1→#6.b, #5.value→#7.r, #6.value→#7.g, #9.out→#7.b, #7.color→OUT.o2, IN.i1→#8.in, #8.out→#9.in

### `keep` — Keep Last
- Inputs: i1 `flt` X = 0.5 (0…1); i2 `flt` Y = 0.5 (0…1); i3 `flt` Found = 0 (0…1)
- Outputs: o4 `flt` X; o5 `flt` Y
- #4 `fstart` {"i1":0.5,"i2":0.5} items [{"id":1,"name":"X","k":"flt"},{"id":2,"name":"Y","k":"flt"}] pair #5
- #5 `fend` pair #4
- #6 `idxsw` “Last or new X”, 2 inputs
- #7 `idxsw` “Last or new Y”, 2 inputs
- #8 `reroute`
- #9 `reroute`
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- Links: #8.out→#6.index, #4.v1→#6.i1, #9.out→#6.i2, #8.out→#7.index, #4.v2→#7.i1, #10.out→#7.i2, #6.out→#5.n1, #7.out→#5.n2, #11.out→OUT.o4, #12.out→OUT.o5, IN.i3→#8.in, IN.i1→#9.in, IN.i2→#10.in, #6.out→#11.in, #7.out→#12.in

### `clock` — Clock
- Inputs: i1 `flt` BPM = 120 (20…300); i2 `flt` Steps per beat = 2 (1…8, integer); i3 `flt` Gate length = 0.5 (0…1)
- Outputs: o4 `flt` Gate; o5 `flt` Phase; o6 `flt` Count
- #4 `time`
- #5 `math` {"op":"multiply"}
- #6 `math` {"op":"divide","b":60}
- #7 `math` {"op":"multiply"}
- #8 `math` {"op":"fraction"}
- #9 `math` {"op":"less than"}
- #10 `math` {"op":"floor"}
- #11 `reroute`
- #12 `reroute`
- Links: IN.i1→#5.a, IN.i2→#5.b, #5.value→#6.a, #4.t→#7.a, #6.value→#7.b, #7.value→#8.a, #8.value→#9.a, #12.out→#9.b, #7.value→#10.a, #9.value→OUT.o4, #11.out→OUT.o5, #10.value→OUT.o6, #8.value→#11.in, IN.i3→#12.in

### `polar` — Polar
- Inputs: i1 `flt` Center X = 0.5 (-1…2); i2 `flt` Center Y = 0.5 (-1…2); i3 `flt` Rotate = 0 (-360…360, °)
- Outputs: o4 `flt` Radius; o5 `flt` Angle
- #4 `coords`
- #5 `math` {"op":"subtract"}
- #6 `math` {"op":"subtract"}
- #7 `math` {"op":"distance"}
- #8 `math` {"op":"arctan2"}
- #9 `math` “Degrees → radians” {"op":"multiply","b":0.0174533}
- #10 `math` {"op":"subtract"}
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- Links: #4.x→#5.a, #11.out→#5.b, #4.y→#6.a, #12.out→#6.b, #5.value→#7.a, #6.value→#7.b, #6.value→#8.a, #5.value→#8.b, IN.i3→#9.a, #8.value→#10.a, #13.out→#10.b, #7.value→OUT.o4, #10.value→OUT.o5, IN.i1→#11.in, IN.i2→#12.in, #9.value→#13.in

### `polygon` — Polygon
- Inputs: i1 `flt` Radius = 0 (0…2); i2 `flt` Angle = 0 (-7…7); i3 `flt` Size = 0.25 (0…1); i4 `flt` Sides = 5 (3…16, integer)
- Outputs: o5 `flt` Distance
- #4 `math` “Slice size” {"op":"divide","a":6.2831853}
- #5 `math` {"op":"divide"}
- #6 `math` {"op":"add","b":0.5}
- #7 `math` {"op":"floor"}
- #8 `math` {"op":"multiply"}
- #9 `math` {"op":"subtract"}
- #10 `math` {"op":"cosine"}
- #11 `math` {"op":"multiply"}
- #12 `math` {"op":"subtract"}
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- #16 `reroute`
- #17 `reroute`
- #18 `reroute`
- #19 `reroute`
- Links: IN.i4→#4.b, IN.i2→#5.a, #4.value→#5.b, #5.value→#6.a, #6.value→#7.a, #7.value→#8.a, #4.value→#8.b, #8.value→#9.a, #14.out→#9.b, #9.value→#10.a, #10.value→#11.a, #16.out→#11.b, #11.value→#12.a, #19.out→#12.b, #12.value→OUT.o5, IN.i2→#13.in, #13.out→#14.in, IN.i1→#15.in, #15.out→#16.in, IN.i3→#17.in, #17.out→#18.in, #18.out→#19.in

### `star` — Star
- Inputs: i1 `flt` Radius = 0 (0…2); i2 `flt` Angle = 0 (-7…7); i3 `flt` Size = 0.25 (0…1); i4 `flt` Points = 5 (3…16, integer)
- Outputs: o5 `flt` Distance
- #4 `math` “Slice size” {"op":"divide","a":6.2831853}
- #5 `math` {"op":"divide"}
- #6 `math` {"op":"fraction"}
- #7 `math` {"op":"subtract","b":0.5}
- #8 `math` {"op":"absolute"}
- #9 `math` {"op":"multiply","b":1.1}
- #10 `math` {"op":"add","b":0.45}
- #11 `math` {"op":"multiply"}
- #12 `math` {"op":"subtract"}
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- Links: IN.i4→#4.b, IN.i2→#5.a, #4.value→#5.b, #5.value→#6.a, #6.value→#7.a, #7.value→#8.a, #8.value→#9.a, #9.value→#10.a, #10.value→#11.a, #14.out→#11.b, #15.out→#12.a, #11.value→#12.b, #12.value→OUT.o5, IN.i3→#13.in, #13.out→#14.in, IN.i1→#15.in

### `drawline` — Stroke

A glowing piece of line from the last mouse position to this one, there only if the button was held in both. Used by the Neon Drawing example, not in the Add menu.

```js
drawline:()=>TB('Stroke',{ins:[fr(1,'X',0.5,0,1),fr(2,'Y',0.5,0,1),fr(3,'Button',0,0,1),fr(4,'Last X',0.5,0,1),fr(5,'Last Y',0.5,0,1),fr(6,'Last Button',0,0,1),fr(7,'Size',0.02,0.002,0.2,{curve:2})],outs:[fo(8,'Factor')]},{
  c:{type:'coords'},dx:op('subtract',{},'Move X'),dy:op('subtract',{},'Move Y'),ax:op('subtract',{},'From last X'),ay:op('subtract',{},'From last Y'),px:op('multiply'),py:op('multiply'),p:op('add'),qx:op('multiply'),qy:op('multiply'),q:{...op('add'),items:[{id:1}],p:{op:'add',i1:1e-6}},al:op('divide'),cl:op('clamp 0 to 1',{},'How far along'),
  mx:op('multiply'),my:op('multiply'),ex:op('subtract'),ey:op('subtract'),d:op('distance'),r:op('divide',{},'In sizes'),s:op('multiply'),g:op('exponent',{},'Glow'),n:op('multiply',{b:-1}),b:op('multiply',{},'Held twice'),o:op('multiply')},`
  I.i1>dx.a I.i4>dx.b I.i2>dy.a I.i5>dy.b c.x>ax.a I.i4>ax.b c.y>ay.a I.i5>ay.b ax.value>px.a dx.value>px.b ay.value>py.a dy.value>py.b px.value>p.a py.value>p.b dx.value>qx.a dx.value>qx.b dy.value>qy.a dy.value>qy.b qx.value>q.a qy.value>q.b
  p.value>al.a q.value>al.b al.value>cl.a cl.value>mx.a dx.value>mx.b cl.value>my.a dy.value>my.b ax.value>ex.a mx.value>ex.b ay.value>ey.a my.value>ey.b ex.value>d.a ey.value>d.b d.value>r.a I.i7>r.b r.value>s.a r.value>s.b s.value>n.a n.value>g.a
  I.i3>b.a I.i6>b.b g.value>o.a b.value>o.b o.value>O.o8`)
```

### `edge` — Soft Edge
- Inputs: i1 `flt` Distance = 0 (-1…1); i2 `flt` Softness = 0.004 (0…0.2, curve 2)
- Outputs: o3 `flt` Factor
- #4 `math` {"op":"multiply","b":2}
- #5 `math` {"op":"maximum","b":0.0005}
- #6 `math` {"op":"divide"}
- #7 `math` {"op":"subtract","a":0.5}
- #8 `math` {"op":"clamp 0 to 1"}
- #9 `reroute`
- Links: IN.i2→#4.a, #4.value→#5.a, #9.out→#6.a, #5.value→#6.b, #6.value→#7.b, #7.value→#8.a, #8.value→OUT.o3, IN.i1→#9.in

### `fold` — Fold Angle
- Inputs: i1 `flt` Angle = 0 (-7…7); i2 `flt` Segments = 6 (1…32, integer)
- Outputs: o3 `flt` Angle
- #4 `math` “Slice size” {"op":"divide","a":6.2831853}
- #5 `math` {"op":"modulo"}
- #6 `math` {"op":"multiply","b":0.5}
- #7 `math` {"op":"subtract"}
- #8 `math` {"op":"absolute"}
- #9 `reroute`
- Links: IN.i2→#4.b, #9.out→#5.a, #4.value→#5.b, #4.value→#6.a, #5.value→#7.a, #6.value→#7.b, #7.value→#8.a, #8.value→OUT.o3, IN.i1→#9.in

### `toxy` — Polar to XY
- Inputs: i1 `flt` Radius = 0 (0…2); i2 `flt` Angle = 0 (-7…7); i3 `flt` Center X = 0.5 (-1…2); i4 `flt` Center Y = 0.5 (-1…2)
- Outputs: o5 `flt` X; o6 `flt` Y
- #4 `math` {"op":"cosine"}
- #5 `math` {"op":"sine"}
- #6 `math` {"op":"multiply"}
- #7 `math` {"op":"multiply"}
- #8 `math` {"op":"add"}
- #9 `math` {"op":"add"}
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- Links: IN.i2→#4.a, IN.i2→#5.a, #10.out→#6.a, #4.value→#6.b, #10.out→#7.a, #5.value→#7.b, #6.value→#8.a, #12.out→#8.b, #7.value→#9.a, #13.out→#9.b, #8.value→OUT.o5, #9.value→OUT.o6, IN.i1→#10.in, IN.i3→#11.in, #11.out→#12.in, IN.i4→#13.in

### `shape` — Shape
- Inputs: i1 `menu` Shape = "Circle"; i2 `flt` Center X = 0.5 (-1…2); i3 `flt` Center Y = 0.5 (-1…2); i4 `flt` Size = 0.25 (0…1); i5 `flt` Sides = 5 (3…16, integer, shown when i1 is Polygon or Star); i6 `flt` Rotate = 0 (-360…360, °, shown when i1 is Polygon or Star); i7 `flt` Thickness = 0.03 (0…0.5, shown when i1 is Ring); i8 `flt` Softness = 0.004 (0…0.2, curve 2)
- Outputs: o9 `flt` Factor; o10 `flt` Distance
- #4 frame “Polar” = template `polar`, opened up
- #5 `math` “Circle” {"op":"subtract"}
- #6 `math` {"op":"absolute"}
- #7 `math` “Ring” {"op":"subtract"}
- #8 frame “Polygon” = template `polygon`, opened up
- #9 frame “Star” = template `star`, opened up
- #10 `menusw` items Circle / Ring / Polygon / Star
- #11 frame “Soft Edge” = template `edge`, opened up
- #73 `reroute`
- #74 `reroute`
- #75 `reroute`
- #76 `reroute`
- #77 `reroute`
- #78 `reroute`
- #79 `reroute`
- #80 `reroute`
- #81 `reroute`
- #82 `reroute`
- #83 `reroute`
- #84 `reroute`
- Links: IN.i2→#4.i1, IN.i3→#4.i2, IN.i6→#4.i3, #4.o4→#5.a, #73.out→#5.b, #5.value→#6.a, #6.value→#7.a, #75.out→#7.b, #4.o4→#8.i1, #4.o5→#8.i2, #73.out→#8.i3, #76.out→#8.i4, #4.o4→#9.i1, #4.o5→#9.i2, IN.i4→#9.i3, IN.i5→#9.i4, #74.out→#10.i1, #7.value→#10.i2, #78.out→#10.i3, #79.out→#10.i4, #82.out→#10.menu, #10.out→#11.i1, #84.out→#11.i2, #11.o3→OUT.o9, #10.out→OUT.o10, IN.i4→#73.in, #5.value→#74.in, IN.i7→#75.in, IN.i5→#76.in, #8.o5→#77.in, #77.out→#78.in, #9.o5→#79.in, IN.i1→#80.in, #80.out→#81.in, #81.out→#82.in, IN.i8→#83.in, #83.out→#84.in

### `lfo` — LFO
- Inputs: i1 `menu` Wave = "sine"; i2 `flt` Rate = 2 (0.01…50, log, Hz); i3 `flt` Depth = 0.5 (0…5000, curve 3); i4 `flt` Center = 0.5 (-20000…20000, curve 3, sym)
- Outputs: o5 `flt` Value
- #4 `osc` {"freq":2}
- #5 `math` “× Depth” {"op":"multiply"}
- #6 `math` “+ Center” {"op":"add"}
- #7 `reroute`
- #8 `reroute`
- Links: IN.i1→#4.wave, IN.i2→#4.freq, #4.out→#5.a, #7.out→#5.b, #5.value→#6.a, #8.out→#6.b, #6.value→OUT.o5, IN.i3→#7.in, IN.i4→#8.in

### `gradient` — Gradient Texture
- Inputs: i1 `menu` Type = "Linear"
- Outputs: o2 `col` Color; o3 `flt` Factor
- #4 `coords`
- #5 `math` “X + Y” {"op":"add"}
- #6 `math` “Diagonal” {"op":"multiply","b":0.5}
- #7 `math` “Distance × 2” {"op":"multiply","b":2}
- #8 `math` “Radial” {"op":"subtract","a":1}
- #9 `math` {"op":"power","b":2}
- #10 `math` {"op":"subtract","a":1}
- #11 `math` {"op":"maximum","b":0}
- #12 `math` “Spherical” {"op":"square root"}
- #13 `menusw` items Linear / Diagonal / Radial / Spherical
- #14 `math` {"op":"clamp 0 to 1"}
- #15 `reroute`
- #16 `reroute`
- #17 `reroute`
- #18 `reroute`
- Links: #16.out→#13.i1, #4.x→#5.a, #4.y→#5.b, #5.value→#6.a, #6.value→#13.i2, #4.d→#7.a, #7.value→#8.b, #8.value→#13.i3, #7.value→#9.a, #9.value→#10.b, #10.value→#11.a, #11.value→#12.a, #12.value→#13.i4, #18.out→#13.menu, #13.out→#14.a, #14.value→OUT.o2, #14.value→OUT.o3, #4.x→#15.in, #15.out→#16.in, IN.i1→#17.in, #17.out→#18.in

### `hsv` — Hue / Saturation / Value
- Inputs: i1 `flt` Hue = 0.5 (0…1); i2 `flt` Saturation = 1 (0…2); i3 `flt` Value = 1 (0…2); i4 `flt` Factor = 1 (0…1); i5 `col` Color = "#e8643c"
- Outputs: o6 `col` Color
- #4 `sepcol` {"mode":"hsv"}
- #5 `math` “Hue + shift” {"op":"add"}
- #6 `math` {"op":"subtract","b":0.5}
- #7 `math` “Wrap hue” {"op":"fraction"}
- #8 `math` “Saturation ×” {"op":"multiply"}
- #9 `math` {"op":"minimum","b":1}
- #10 `math` “Value ×” {"op":"multiply"}
- #11 `combcol` {"mode":"hsv"}
- #12 `math` “Blend by Factor” {"type":"color","op":"mix"}
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- #16 `reroute`
- #17 `reroute`
- #18 `reroute`
- #19 `reroute`
- Links: IN.i5→#4.color, #4.r→#5.a, #15.out→#5.b, #5.value→#6.a, #6.value→#7.a, #7.value→#11.r, #4.g→#8.a, #16.out→#8.b, #8.value→#9.a, #9.value→#11.g, #4.b→#10.a, #17.out→#10.b, #10.value→#11.b, #14.out→#12.a, #11.color→#12.b, #19.out→#12.fac, #12.value→OUT.o6, IN.i5→#13.in, #13.out→#14.in, IN.i1→#15.in, IN.i2→#16.in, IN.i3→#17.in, IN.i4→#18.in, #18.out→#19.in

### `level` — Level
- Inputs: i1 `sig` Audio; i2 `flt` Smoothing = 0.08 (0.005…2, log, s)
- Outputs: o3 `flt` Level (`num`: always a number, never sound)
- #4 `math` “Square” {"op":"power","b":2}
- #5 `math` “Smoothing → Hz” {"op":"divide","a":0.159}
- #6 `filter` “Average (lowpass)” {"type":"lowpass","q":0.5}
- #7 `math` {"op":"square root"}
- Links: IN.i1→#4.a, IN.i2→#5.b, #4.value→#6.in, #5.value→#6.cutoff, #6.out→#7.a, #7.value→OUT.o3

### `softc` — Soft Clip
- Inputs: i1 `sig` Audio; i2 `flt` Drive = 4 (1…40, log, x)
- Outputs: o3 `sig` Audio
- #4 `math` {"op":"hyperbolic tangent"}
- #5 `math` “tanh(Drive)” {"op":"hyperbolic tangent"}
- #6 `math` {"op":"divide"}
- Links: IN.i1→#4.a, IN.i2→#5.a, #4.value→#6.a, #5.value→#6.b, #6.value→OUT.o3

### `hardc` — Hard Clip
- Inputs: i1 `sig` Audio
- Outputs: o2 `sig` Audio
- #4 `math` {"op":"maximum","b":-1}
- #5 `math` {"op":"minimum","b":1}
- Links: IN.i1→#4.a, #4.value→#5.a, #5.value→OUT.o2

### `wavef` — Wavefold
- Inputs: i1 `sig` Audio
- Outputs: o2 `sig` Audio
- #4 `math` {"op":"multiply","b":1.5708}
- #5 `math` {"op":"sine"}
- Links: IN.i1→#4.a, #4.value→#5.a, #5.value→OUT.o2

### `tubec` — Tube
- Inputs: i1 `sig` Audio
- Outputs: o2 `sig` Audio
- #4 `math` “Bias” {"op":"subtract","b":0.3}
- #5 `math` {"op":"hyperbolic tangent"}
- #6 `math` “Back to the middle” {"op":"add","b":0.2913}
- Links: IN.i1→#4.a, #4.value→#5.a, #5.value→#6.a, #6.value→OUT.o2

### `dist` — Distortion
- Inputs: i1 `sig` Audio; i2 `menu` Type = "Soft clip"; i3 `flt` Drive = 4 (1…40, log, x); i4 `flt` Mix = 1 (0…1, %); i5 `flt` Level = 0.8 (0…1.5)
- Outputs: o6 `sig` Audio
- #4 `math` “× Drive” {"op":"multiply"}
- #5 frame “Soft Clip” = template `softc`, opened up
- #6 frame “Hard Clip” = template `hardc`, opened up
- #7 frame “Wavefold” = template `wavef`, opened up
- #8 frame “Tube” = template `tubec`, opened up
- #9 `menusw` items Soft clip / Hard clip / Wavefold / Tube
- #10 `math` “Dry to wet” {"op":"mix"}
- #11 `math` “× Level” {"op":"multiply"}
- #38 `reroute`
- #39 `reroute`
- #40 `reroute`
- #41 `reroute`
- #42 `reroute`
- #43 `reroute`
- #44 `reroute`
- #45 `reroute`
- #46 `reroute`
- Links: IN.i1→#4.a, IN.i3→#4.b, #4.value→#5.i1, #41.out→#5.i2, #4.value→#6.i1, #4.value→#7.i1, #4.value→#8.i1, #5.o3→#9.i1, #6.o2→#9.i2, #7.o2→#9.i3, #8.o2→#9.i4, #43.out→#9.menu, #40.out→#10.a, #9.out→#10.b, #45.out→#10.fac, #10.value→#11.a, #46.out→#11.b, #11.value→OUT.o6, IN.i1→#38.in, #38.out→#39.in, #39.out→#40.in, IN.i3→#41.in, IN.i2→#42.in, #42.out→#43.in, IN.i4→#44.in, #44.out→#45.in, IN.i5→#46.in

### `rotate2d` — Rotate
- Inputs: i1 `flt` X = 0 (-2…2); i2 `flt` Y = 0 (-2…2); i3 `flt` Angle = 0 (-360…360, °)
- Outputs: o4 `flt` X; o5 `flt` Y
- #4 `math` “Degrees → radians” {"op":"multiply","b":0.0174533}
- #5 `math` {"op":"cosine"}
- #6 `math` {"op":"sine"}
- #7 `math` {"op":"multiply"}
- #8 `math` {"op":"multiply"}
- #9 `math` {"op":"multiply"}
- #10 `math` {"op":"multiply"}
- #11 `math` {"op":"add"}
- #12 `math` {"op":"subtract"}
- #13 `reroute`
- Links: IN.i3→#4.a, #4.value→#5.a, #4.value→#6.a, IN.i1→#7.a, #5.value→#7.b, #13.out→#8.a, #6.value→#8.b, #13.out→#9.a, #5.value→#9.b, IN.i1→#10.a, #6.value→#10.b, #7.value→#11.a, #8.value→#11.b, #9.value→#12.a, #10.value→#12.b, #11.value→OUT.o4, #12.value→OUT.o5, IN.i2→#13.in

### `warp` and `warpsnd` — Warp, for pictures and while a sound is wired in
Written with `TB` (Appendix F), named nodes and wires:
```js
warp:()=>TB('Warp',{ins:[{...ci(1,'Input','#ffffff'),snd:1},ci(2,'Warp by','#808080'),mi(5,'Direction','By color'),fr(3,'Amount',0.2,0,1,{curve:2})],outs:[co_(4,'Output')]},{
  xy:{type:'coords'},w:{type:'group'},ax:op('multiply',{},'× Amount'),ay:op('multiply',{},'× Amount'),x:op('add',{},'X, moved'),y:op('add',{},'Y, moved'),at:{type:'sampleat'}},`
  I.i2>w.i1 I.i5>w.i2 w.o3>ax.a I.i3>ax.b w.o4>ay.a I.i3>ay.b xy.x>x.a ax.value>x.b xy.y>y.a ay.value>y.b x.value>at.x y.value>at.y I.i1>at.color at.color>O.o4`,[['w','F:warpdir']]),
warpdir:()=>TB('Which Way',{ins:[ci(1,'Warp by','#808080'),mi(2,'Direction','By color')],outs:[fo(3,'X'),fo(4,'Y')]},{
  c:{type:'group'},s:{type:'group'},ux:op('multiply',{b:-0.1},'Uphill X'),uy:op('multiply',{b:-0.1},'Uphill Y'),ay:op('multiply',{b:0.1},'Around Y'),mx:MSW(0,0,['By color','Uphill','Around']),my:MSW(0,0,['By color','Uphill','Around'])},`
  I.i1>c.i1 I.i1>s.i1 s.o5>ux.a s.o6>uy.a s.o5>ay.a c.o2>mx.i1 ux.value>mx.i2 uy.value>mx.i3 c.o3>my.i1 uy.value>my.i2 ay.value>my.i3 I.i2>mx.menu I.i2>my.menu mx.out>O.o3 my.out>O.o4`,[['c','F:warpcol'],['s','change',{i3:'Picture',i4:0.016}]]),
warpcol:()=>TB('Red and Green',{ins:[ci(1,'Color','#808080')],outs:[fo(2,'X'),fo(3,'Y')]},{
  c:{type:'sepcol',p:{mode:'rgb'}},r:op('multiply',{b:2},'Red × 2'),g:op('multiply',{b:2},'Green × 2'),x:op('subtract',{b:1},'−1 to 1'),y:op('subtract',{b:1},'−1 to 1')},`
  I.i1>c.color c.r>r.a c.g>g.a r.value>x.a g.value>y.a x.value>O.o2 y.value>O.o3`),
warpsnd:()=>TB('Warp',{ins:[{id:1,name:'Input',k:'sig',snd:1},si(2,'Warp by'),fr(3,'Amount',0.2,0,1,{curve:2})],outs:[{id:4,name:'Output',k:'sig'}]},{
  up:op('add',{b:1},'0 to 2'),a:op('multiply',{},'× Amount'),t:op('multiply',{b:0.01},'Up to 20 ms late'),d:{type:'delayline'}},`
  I.i2>up.a up.value>a.a I.i3>a.b a.value>t.a t.value>d.time I.i1>d.in d.out>O.o4`),
```

### `warpsnd` — Warp
- Inputs: i1 `sig` *snd* Input; i2 `sig` Warp by; i3 `flt` Amount = 0.2 (0…1, curve 2)
- Outputs: o4 `sig` Output
- #4 `math` “0 to 2” {"op":"add","b":1}
- #5 `math` “× Amount” {"op":"multiply"}
- #6 `math` “Up to 20 ms late” {"op":"multiply","b":0.01}
- #7 `delayline`
- #8 `reroute`
- #9 `reroute`
- Links: IN.i2→#4.a, #4.value→#5.a, #8.out→#5.b, #5.value→#6.a, #6.value→#7.time, #9.out→#7.in, #7.out→OUT.o4, IN.i3→#8.in, IN.i1→#9.in

### `transform` — Transform
- Inputs: i1 `col` Color = "#ffffff"; i2 `flt` Offset X = 0 (-2…2); i3 `flt` Offset Y = 0 (-2…2); i4 `flt` Rotate = 0 (-360…360, °); i5 `flt` Scale X = 1 (0.05…20, log); i7 `flt` Scale Y = 1 (0.05…20, log); i10 `flt` Center X = 0.5 (0…1); i11 `flt` Center Y = 0.5 (0…1)
- Sections (`sec`): Offset (i2, i3), Rotate (i4), Scale (i5, i7), Center (i10, i11)
- Outputs: o6 `col` Color
- #4 `coords`
- #5 `math` “X − Offset” {"op":"subtract"}
- #6 `math` “Y − Offset” {"op":"subtract"}
- #7 `math` “− Center X” {"op":"subtract"}
- #8 `math` “− Center Y” {"op":"subtract"}
- #9 frame “Rotate” = template `rotate2d`, opened up
- #10 `math` “÷ Scale X” {"op":"divide"}
- #11 `math` “÷ Scale Y” {"op":"divide"}
- #12 `math` “+ Center X” {"op":"add"}
- #13 `math` “+ Center Y” {"op":"add"}
- #14 `sampleat`
- Links (reroutes left out): #4.x→#5.a, IN.i2→#5.b, #4.y→#6.a, IN.i3→#6.b, #5.value→#7.a, IN.i10→#7.b, #6.value→#8.a, IN.i11→#8.b, #7.value→#9.i1, #8.value→#9.i2, IN.i4→#9.i3, #9.o4→#10.a, IN.i5→#10.b, #9.o5→#11.a, IN.i7→#11.b, #10.value→#12.a, IN.i10→#12.b, #11.value→#13.a, IN.i11→#13.b, #12.value→#14.x, #13.value→#14.y, IN.i1→#14.color, #14.color→OUT.o6

### `tile` — Tile
- Inputs: i1 `col` Color = "#ffffff"; i2 `flt` Count X = 3 (1…32, log); i3 `flt` Count Y = 3 (1…32, log)
- Outputs: o4 `col` Color
- #4 `coords`
- #5 `math` “X × Count” {"op":"multiply"}
- #6 `math` “Y × Count” {"op":"multiply"}
- #7 `math` “Wrap 0 to 1” {"op":"fraction"}
- #8 `math` “Wrap 0 to 1” {"op":"fraction"}
- #9 `sampleat`
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- Links: #4.x→#5.a, #10.out→#5.b, #4.y→#6.a, IN.i3→#6.b, #5.value→#7.a, #6.value→#8.a, #7.value→#9.x, #8.value→#9.y, #12.out→#9.color, #9.color→OUT.o4, IN.i2→#10.in, IN.i1→#11.in, #11.out→#12.in

### `maxis` — Mirror Axis
- Inputs: i1 `flt` Value = 0 (-2…2); i2 `flt` Amount = 1 (0…1)
- Outputs: o3 `flt` Value
- #4 `math` {"op":"subtract","b":0.5}
- #5 `math` {"op":"absolute"}
- #6 `math` “Mirrored” {"op":"subtract","a":0.5}
- #7 `math` {"op":"subtract"}
- #8 `math` “× Amount” {"op":"multiply"}
- #9 `math` {"op":"add"}
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- Links: IN.i1→#4.a, #4.value→#5.a, #5.value→#6.b, #6.value→#7.a, #10.out→#7.b, #7.value→#8.a, #12.out→#8.b, #8.value→#9.a, #11.out→#9.b, #9.value→OUT.o3, IN.i1→#10.in, #10.out→#11.in, IN.i2→#12.in

### `mirror` — Mirror
- Inputs: i1 `col` Color = "#ffffff"; i2 `flt` Mirror X = 1 (0…1); i3 `flt` Mirror Y = 0 (0…1)
- Outputs: o4 `col` Color
- #4 `coords`
- #5 frame “Mirror Axis” = template `maxis`, opened up
- #6 frame “Mirror Axis” = template `maxis`, opened up
- #7 `sampleat`
- #34 `reroute`
- #35 `reroute`
- Links: #4.x→#5.i1, #34.out→#5.i2, #4.y→#6.i1, IN.i3→#6.i2, #5.o3→#7.x, #6.o3→#7.y, #35.out→#7.color, #7.color→OUT.o4, IN.i2→#34.in, IN.i1→#35.in

### `kaleido` — Kaleidoscope
- Inputs: i1 `col` Color = "#ffffff"; i2 `flt` Segments = 6 (1…32, integer); i3 `flt` Rotate = 0 (-360…360, °)
- Outputs: o4 `col` Color
- #4 frame “Polar” = template `polar`, opened up
- #5 frame “Fold Angle” = template `fold`, opened up
- #6 frame “Polar to XY” = template `toxy`, opened up
- #7 `sampleat`
- #48 `reroute`
- #49 `reroute`
- #50 `reroute`
- Links: IN.i3→#4.i3, #4.o5→#5.i1, IN.i2→#5.i2, #48.out→#6.i1, #5.o3→#6.i2, #6.o5→#7.x, #6.o6→#7.y, #50.out→#7.color, #7.color→OUT.o4, #4.o4→#48.in, IN.i1→#49.in, #49.out→#50.in

### `delay` — Echo
- Inputs: i1 `sig` Audio; i2 `flt` Time = 0.3 (0.003…2, log, s); i3 `flt` Feedback = 0.4 (0…0.95); i4 `flt` Mix = 0.35 (0…1, %)
- Outputs: o5 `sig` Audio
- #4 `fstart` items [{"id":1,"name":"Echo","k":"flt"}] pair #5
- #5 `fend` pair #4
- #6 `math` “Echo × Feedback” {"op":"multiply"}
- #7 `math` “Input + feedback” {"op":"add"}
- #8 `math` “Wet − Dry” {"op":"subtract"}
- #9 `math` “× Mix” {"op":"multiply"}
- #10 `math` “+ Dry” {"op":"add"}
- #11 `delayline`
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- #16 `reroute`
- #17 `reroute`
- #18 `reroute`
- Links: #12.out→#11.time, #4.v1→#6.a, #13.out→#6.b, #15.out→#7.a, #6.value→#7.b, #7.value→#11.in, #11.out→#5.n1, #4.v1→#8.a, #14.out→#8.b, #8.value→#9.a, #18.out→#9.b, #9.value→#10.a, #16.out→#10.b, #10.value→OUT.o5, IN.i2→#12.in, IN.i3→#13.in, IN.i1→#14.in, #14.out→#15.in, #15.out→#16.in, IN.i4→#17.in, #17.out→#18.in

### `chorus` — Chorus
One Delay makes three copies, because its Time gets a diamond of three slowly moving values. The Panner places them left, center and right and joins them.

```js
chorus:()=>TB('Chorus',{ins:[mx(1,'Audio',2),fr(2,'Rate',0.6,0.01,10,{log:1,u:'Hz'}),fr(3,'Depth',0.003,0,0.015,{curve:2,u:'s'}),fr(4,'Mix',0.5,0,1,{u:'%'})],outs:[si(5,'Audio')]},{
  v:{type:'number',p:{value:0.73,i1:1,i2:1.31},items:[{id:1},{id:2}],label:'Speed of each copy'},r:op('multiply',{},'× Rate'),l:{type:'group'},d:{type:'delayline',label:'Three copies'},w:{type:'number',p:{value:-0.8,i1:0,i2:0.8},items:[{id:1},{id:2}],label:'Place of each copy'},p:{type:'pan'},m:op('mix',{},'Dry to wet')},`
  v.value>r.a I.i2>r.b r.value>l.i2 I.i3>l.i3 I.i1>d.in l.o5>d.time d.out>p.in w.value>p.pan I.i1>m.a p.out>m.b I.i4>m.fac m.value>O.o5`,[['l','lfo',{i4:0.02}]]),
```

### `compressor` — Compressor
Gain = max(Level ÷ Threshold, 1) ^ (1 ÷ Ratio − 1). Sidechain is the sound that Level measures. With nothing wired in, that is Audio itself (`as:1`). A kick in Sidechain ducks the Audio.

```js
turndown:()=>TB('Turn Down',{ins:[fr(1,'Level',0,0,1),fr(2,'Threshold',0.1,0.001,1,{log:1}),fr(3,'Ratio',4,1,20,{log:1,u:'x'})],outs:[fo(4,'Gain')]},{
  o:op('divide',{},'÷ Threshold'),x:op('maximum',{b:1},'Only above it'),r:op('divide',{a:1},'1 ÷ Ratio'),e:op('subtract',{b:1}),g:op('power',{},'Gain')},`
  I.i1>o.a I.i2>o.b o.value>x.a I.i3>r.b r.value>e.a x.value>g.a e.value>g.b g.value>O.o4`),
compressor:()=>TB('Compressor',{ins:[mx(1,'Audio',2),{...mx(6,'Sidechain',2),as:1},fr(2,'Threshold',0.1,0.001,1,{log:1}),fr(3,'Ratio',4,1,20,{log:1,u:'x'}),fr(4,'Smoothing',0.05,0.005,2,{log:1,u:'s'}),fr(5,'Level',1,0,4,{curve:2})],outs:[si(7,'Audio')]},{
  l:{type:'group'},t:{type:'group'},m:op('multiply',{},'Audio × Gain'),v:op('multiply',{},'× Level')},`
  I.i6>l.i1 I.i4>l.i2 l.o3>t.i1 I.i2>t.i2 I.i3>t.i3 I.i1>m.a t.o4>m.b m.value>v.a I.i5>v.b v.value>O.o7`,[['l','level'],['t','F:turndown']]),
```

### `analyzer` — Audio Analyzer
- Inputs: i1 `sig` Audio; i2 `flt` Gain = 4 (0…50, curve 2)
- Outputs: o3 `flt` Bass; o4 `flt` Mid; o5 `flt` High; o6 `flt` Loudness
- #4 `filter` {"type":"lowpass","cutoff":150,"q":0.7}
- #5 `filter` {"type":"bandpass","cutoff":1000,"q":1}
- #6 `filter` {"type":"highpass","cutoff":4000,"q":0.7}
- #7 `group` “Level” = template `level`
- #8 `group` “Level” = template `level`
- #9 `group` “Level” = template `level`
- #10 `group` “Level” = template `level`
- #11 `math` {"op":"multiply"}
- #12 `math` {"op":"multiply"}
- #13 `math` {"op":"multiply"}
- #14 `math` {"op":"multiply"}
- #47 `reroute`
- #48 `reroute`
- #49 `reroute`
- Links: IN.i1→#4.in, IN.i1→#5.in, IN.i1→#6.in, IN.i1→#10.i1, #4.out→#7.i1, #5.out→#8.i1, #6.out→#9.i1, #7.o3→#11.a, #8.o3→#12.a, #9.o3→#13.a, #10.o3→#14.a, #48.out→#11.b, #48.out→#12.b, #48.out→#13.b, #47.out→#14.b, #11.value→OUT.o3, #12.value→OUT.o4, #13.value→OUT.o5, #49.out→OUT.o6, IN.i2→#47.in, #47.out→#48.in, #14.value→#49.in

### `maprange` — Map Range
- Inputs: i1 `flt` *any* Value = 0.5; i2 `flt` From Min = 0; i3 `flt` From Max = 1; i4 `flt` To Min = 0; i5 `flt` To Max = 1
- Outputs: o6 `flt` *any* Value
- #4 `math` *any* “Value − From Min” {"op":"subtract"}
- #5 `math` “From range” {"op":"subtract"}
- #6 `math` *any* “Position 0 to 1” {"op":"divide"}
- #7 `math` “To range” {"op":"subtract"}
- #8 `math` *any* {"op":"multiply"}
- #9 `math` *any* “+ To Min” {"op":"add"}
- #10 `reroute`
- Links: IN.i1→#4.a, IN.i2→#4.b, IN.i3→#5.a, IN.i2→#5.b, #4.value→#6.a, #5.value→#6.b, IN.i5→#7.a, IN.i4→#7.b, #6.value→#8.a, #7.value→#8.b, #8.value→#9.a, #10.out→#9.b, #9.value→OUT.o6, IN.i4→#10.in

### `checker` — Checker Texture
- Inputs: i1 `flt` Scale = 8 (0.1…100, log); i2 `col` Color 1 = "#e6e6e6"; i3 `col` Color 2 = "#2b2b2b"
- Outputs: o4 `col` Color; o5 `flt` Factor
- #4 `coords`
- #5 `math` “X × Scale” {"op":"multiply"}
- #6 `math` “Y × Scale” {"op":"multiply"}
- #7 `math` {"op":"floor"}
- #8 `math` {"op":"floor"}
- #9 `math` {"op":"add"}
- #10 `math` “Every other square” {"op":"modulo","b":2}
- #11 `math` {"type":"color","op":"mix"}
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- Links: #4.x→#5.a, #12.out→#5.b, #4.y→#6.a, IN.i1→#6.b, #5.value→#7.a, #6.value→#8.a, #7.value→#9.a, #8.value→#9.b, #9.value→#10.a, #10.value→#11.fac, #14.out→#11.a, IN.i3→#11.b, #11.value→OUT.o4, #13.out→OUT.o5, IN.i1→#12.in, #10.value→#13.in, IN.i2→#14.in

### `zsq` — Square + C
- Inputs: i1 `flt` X = 0 (-4…4); i2 `flt` Y = 0 (-4…4); i3 `flt` C real = 0 (-2…2); i4 `flt` C imaginary = 0 (-2…2)
- Outputs: o5 `flt` X; o6 `flt` Y; o7 `flt` Length²
- #4 `math` “X²” {"op":"multiply"}
- #5 `math` “Y²” {"op":"multiply"}
- #6 `math` {"op":"subtract"}
- #7 `math` {"op":"add"}
- #8 `math` “X × Y” {"op":"multiply"}
- #9 `math` {"op":"multiply","b":2}
- #10 `math` {"op":"add"}
- #11 `math` {"op":"add"}
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- #16 `reroute`
- Links: IN.i1→#4.a, IN.i1→#4.b, IN.i2→#5.a, IN.i2→#5.b, #4.value→#6.a, #5.value→#6.b, #6.value→#7.a, #13.out→#7.b, IN.i1→#8.a, IN.i2→#8.b, #8.value→#9.a, #9.value→#10.a, #15.out→#10.b, #4.value→#11.a, #5.value→#11.b, #7.value→OUT.o5, #10.value→OUT.o6, #16.out→OUT.o7, IN.i3→#12.in, #12.out→#13.in, IN.i4→#14.in, #14.out→#15.in, #11.value→#16.in

### `zaway` — Step Away from the Center
One step of the Mandelbrot formula for a pixel, worked out as its distance from the center, which takes the same step: Away × (2 × Center + Away) + Start. Used by Mandelbrot Fractal, not in the Add menu.

```js
zaway:()=>TB('Step Away from the Center',{ins:[fr(1,'Center X',0,-4,4),fr(2,'Center Y',0,-4,4),fr(3,'Away X',0,-4,4),fr(4,'Away Y',0,-4,4),fr(5,'Start X',0,-4,4),fr(6,'Start Y',0,-4,4),fr(7,'Count',0,0,256)],outs:[fo(8,'Away X'),fo(9,'Away Y'),fo(10,'Count')]},{
  px:op('add',{},'Pixel X'),py:op('add',{},'Pixel Y'),x2:op('multiply',{},'X²'),y2:op('multiply',{},'Y²'),l:op('add'),n:op('less than',{b:4},'Still inside?'),c:op('add',{},'Count'),bx:op('add'),by:op('add'),xx:op('multiply'),yy:op('multiply'),xy:op('multiply'),yx:op('multiply'),s:op('subtract'),d:op('add'),ox:op('add'),oy:op('add')},`
  I.i1>px.a I.i3>px.b I.i2>py.a I.i4>py.b px.value>x2.a px.value>x2.b py.value>y2.a py.value>y2.b x2.value>l.a y2.value>l.b l.value>n.a I.i7>c.a n.value>c.b c.value>O.o10 px.value>bx.a I.i1>bx.b py.value>by.a I.i2>by.b
  I.i3>xx.a bx.value>xx.b I.i4>yy.a by.value>yy.b xx.value>s.a yy.value>s.b I.i3>xy.a by.value>xy.b I.i4>yx.a bx.value>yx.b xy.value>d.a yx.value>d.b s.value>ox.a I.i5>ox.b d.value>oy.a I.i6>oy.b ox.value>O.o8 oy.value>O.o9`),
```

### `zpath` — Center Path
One step of the Mandelbrot formula for the center. A center that moves less than 0.0001 stays where it is, so rounding can't push it away from a point it should rest on. Used by Mandelbrot Fractal, not in the Add menu.

```js
zpath:()=>TB('Center Path',{ins:[fr(1,'X',0,-4,4),fr(2,'Y',0,-4,4),fr(3,'Center X',0,-4,4),fr(4,'Center Y',0,-4,4)],outs:[fo(5,'X'),fo(6,'Y')]},{
  q:{type:'group'},dx:op('subtract'),dy:op('subtract'),di:op('distance'),st:op('less than',{b:0.0001},'Standing still?'),x:{type:'idxsw',p:{type:'value'},items:zi(['1'],['2']),label:'Move or stay X'},y:{type:'idxsw',p:{type:'value'},items:zi(['1'],['2']),label:'Move or stay Y'}},`
  I.i1>q.i1 I.i2>q.i2 I.i3>q.i3 I.i4>q.i4 q.o5>dx.a I.i1>dx.b q.o6>dy.a I.i2>dy.b dx.value>di.a dy.value>di.b di.value>st.a st.value>x.index st.value>y.index q.o5>x.i1 I.i1>x.i2 q.o6>y.i1 I.i2>y.i2 x.out>O.o5 y.out>O.o6`,[['q','F:zsq']]),
```

### `zback` — Back to the Start
When a pixel is nearer to 0 than to the center, the center starts over at 0 and the pixel's distance is counted from there. The pixel itself stays in the same place. Without this, pixels that stay inside longer than the center come out wrong. Used by Mandelbrot Fractal, not in the Add menu.

```js
zback:()=>TB('Back to the Start',{ins:[fr(1,'Center X',0,-4,4),fr(2,'Center Y',0,-4,4),fr(3,'Away X',0,-4,4),fr(4,'Away Y',0,-4,4)],outs:[fo(5,'Center X'),fo(6,'Center Y'),fo(7,'Away X'),fo(8,'Away Y')]},{
  px:op('add',{},'Pixel X'),py:op('add',{},'Pixel Y'),p:op('distance',{},'Pixel to start'),a:op('distance',{},'Pixel to center'),n:op('less than',{},'Closer to the start?'),mx:op('multiply'),my:op('multiply'),cx:op('subtract'),cy:op('subtract'),ax:op('add'),ay:op('add')},`
  I.i1>px.a I.i3>px.b I.i2>py.a I.i4>py.b px.value>p.a py.value>p.b I.i3>a.a I.i4>a.b p.value>n.a a.value>n.b I.i1>mx.a n.value>mx.b I.i2>my.a n.value>my.b
  I.i1>cx.a mx.value>cx.b I.i2>cy.a my.value>cy.b I.i3>ax.a mx.value>ax.b I.i4>ay.a my.value>ay.b cx.value>O.o5 cy.value>O.o6 ax.value>O.o7 ay.value>O.o8`),
```

### `zoom` — Zoom
- Inputs: i1 `flt` Center X = 0 (-2…2); i2 `flt` Center Y = 0 (-2…2); i3 `flt` Size = 1 (0.0001…10, curve 3)
- Outputs: o4 `flt` X; o5 `flt` Y
- #4 `coords`
- #5 `math` {"op":"subtract","b":0.5}
- #6 `math` {"op":"multiply"}
- #7 `math` {"op":"add"}
- #8 `math` {"op":"subtract","b":0.5}
- #9 `math` {"op":"multiply"}
- #10 `math` {"op":"add"}
- #11 `reroute`
- #12 `reroute`
- Links: #4.x→#5.a, #5.value→#6.a, #11.out→#6.b, #6.value→#7.a, #12.out→#7.b, #4.y→#8.a, #8.value→#9.a, IN.i3→#9.b, #9.value→#10.a, IN.i2→#10.b, #7.value→OUT.o4, #10.value→OUT.o5, IN.i3→#11.in, IN.i1→#12.in

### `ecol` — Escape Colors
- Inputs: i1 `flt` Factor = 0 (0…1)
- Outputs: o2 `col` Color
- #4 `ramp` stops [{"p":0,"c":"#06041a"},{"p":1,"c":"#ffb35c"}]
- #5 `group` “LFO” = template `lfo` {"i2":0.05,"i3":0.5,"i4":0.5}
- #6 `group` “Hue / Saturation / Value” = template `hsv`
- #7 `math` “Never escaped?” {"op":"greater than","b":0.9995}
- #8 `math` {"type":"color","op":"mix","b":"#000000"}
- Links: IN.i1→#4.fac, #4.color→#6.i5, #5.o5→#6.i1, #6.o6→#8.a, IN.i1→#7.a, #7.value→#8.fac, #8.value→OUT.o2

### `mandel` — Mandelbrot Fractal
- Inputs: i1 `flt` Center X = -0.6; i2 `flt` Center Y = 0; i3 `flt` Size = 3 (0.000001…10, log); i6 `flt` Iterations = 80 (1…256, integer)
- Outputs: o4 `col` Color; o5 `flt` Factor (the square root of Count ÷ Iterations)

Each pixel carries its distance from the center instead of its place, because a place has too few digits once Size is under about 0.0002.

```js
mandel:()=>TB('Mandelbrot Fractal',{ins:[fi(1,'Center X',-0.6),fi(2,'Center Y',0),fr(3,'Size',3,0.000001,10,{log:1}),{id:6,name:'Iterations',k:'flt',v:80,min:1,max:256,int:1,u:'int'}],outs:[co_(4,'Color'),fo(5,'Factor')]},{
  z:{type:'group',p:{i1:0,i2:0}},S:{type:'rstart',p:{iters:80},items:zi(['Center X'],['Center Y'],['Away X'],['Away Y'],['Count']),pair:'E'},E:{type:'rend',pair:'S'},c:{type:'group'},a:{type:'group'},b:{type:'group'},
  d:op('divide',{},'Count ÷ Iterations'),p:op('square root'),e:{type:'group'}},`
  I.i3>z.i3 I.i6>S.iters S.v1>c.i1 S.v2>c.i2 I.i1>c.i3 I.i2>c.i4 S.v1>a.i1 S.v2>a.i2 S.v3>a.i3 S.v4>a.i4 z.o4>a.i5 z.o5>a.i6 S.v5>a.i7
  c.o5>b.i1 c.o6>b.i2 a.o8>b.i3 a.o9>b.i4 b.o5>E.n1 b.o6>E.n2 b.o7>E.n3 b.o8>E.n4 a.o10>E.n5 E.v5>d.a I.i6>d.b d.value>p.a p.value>e.i1 e.o2>O.o4 p.value>O.o5`,
  [['z','F:zoom'],['c','zpath'],['a','zaway'],['b','zback'],['e','F:ecol']])
```

### `keypitch` — Key Pitch
- Inputs: i1 `flt` Lowest note = 110 (20…1000, log, Hz); i2 `flt` Iteration = 0 (0…31)
- Outputs: o3 `flt` This key; o4 `flt` Next key
- #4 `math` {"op":"divide","b":6}
- #5 `math` {"op":"power","a":2}
- #6 `math` {"op":"multiply"}
- #7 `math` {"op":"multiply","b":1.0595}
- #8 `reroute`
- #9 `reroute`
- #10 `reroute`
- Links: IN.i2→#4.a, #4.value→#5.b, #5.value→#6.a, #9.out→#6.b, #6.value→#7.a, #10.out→OUT.o3, #7.value→OUT.o4, IN.i1→#8.in, #8.out→#9.in, #6.value→#10.in

### `keyvol` — Key Loudness
- Inputs: i1 `sig` Audio; i2 `flt` Frequency = 440 (20…20000, log, Hz); i4 `flt` Sensitivity = 1.4 (0…10, curve 2)
- Outputs: o3 `flt` Loudness
- #4 `filter` {"type":"bandpass","q":25}
- #5 `group` = template `level` {"i2":0.006}
- #6 `math` {"op":"multiply"}
- #7 `math` {"op":"square root"}
- #8 `reroute`
- Links: IN.i1→#4.in, IN.i2→#4.cutoff, #4.out→#5.i1, #5.o3→#6.a, #8.out→#6.b, #6.value→#7.a, #7.value→OUT.o3, IN.i4→#8.in

### `pickkey` — Pick Key
- Inputs: i1 `flt` Frequency = 440 (20…20000, log, Hz); i2 `flt` 2 keys below = 0 (0…1); i3 `flt` 1 key below = 0 (0…1); i4 `flt` This key = 0 (0…1); i5 `flt` Next key = 0 (0…1); i9 `flt` Threshold = 0.1 (0…1)
- Outputs: o6 `flt` Frequency; o8 `flt` Gate; o7 `flt` Loudness
- #4 `math` {"op":"greater than"}
- #5 `math` “Key below” {"op":"divide","b":1.0595}
- #6 `math` {"op":"mix","fac":0}
- #7 `math` “Louder key” {"op":"maximum"}
- #8 `math` “Neighbors” {"op":"maximum"}
- #9 `math` {"op":"maximum"}
- #10 `math` {"op":"greater than"}
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- Links: IN.i1→#5.a, IN.i4→#4.a, IN.i3→#4.b, #4.value→#6.fac, #5.value→#6.a, #11.out→#6.b, IN.i3→#7.a, IN.i4→#7.b, IN.i2→#8.a, IN.i5→#8.b, #8.value→#9.a, #12.out→#9.b, #13.out→#10.a, #9.value→#10.b, #6.value→OUT.o6, #14.out→OUT.o7, #10.value→OUT.o8, IN.i1→#11.in, IN.i9→#12.in, #7.value→#13.in, #13.out→#14.in

### `steady` — Steady
- Inputs: i1 `flt` Value = 0 (0…1)
- Outputs: o2 `flt` Steady
- #4 `delayline` {"time":0.03}
- #5 `math` {"op":"difference"}
- #6 `math` {"op":"multiply","b":0.25}
- #7 `math` {"op":"less than"}
- #8 `reroute`
- Links: IN.i1→#4.in, #8.out→#5.a, #4.out→#5.b, IN.i1→#6.a, #5.value→#7.a, #6.value→#7.b, #7.value→OUT.o2, IN.i1→#8.in

### `pulse` — Pulse
- Inputs: i1 `flt` Offset = 0 (0…1); i2 `flt` Rate = 60 (0…100, Hz)
- Outputs: o3 `flt` Gate
- #4 `time`
- #5 `math` {"op":"multiply"}
- #6 `math` {"op":"multiply","b":0.618}
- #7 `math` {"op":"add"}
- #8 `math` {"op":"fraction"}
- #9 `math` {"op":"less than","b":0.7}
- #10 `reroute`
- #11 `reroute`
- Links: #4.t→#5.a, #10.out→#5.b, IN.i1→#6.a, #5.value→#7.a, #11.out→#7.b, #7.value→#8.a, #8.value→#9.a, #9.value→OUT.o3, IN.i2→#10.in, #6.value→#11.in

### `strike` — Strike
- Inputs: i4 `flt` Frequency = 440 (20…20000, log, Hz); i1 `flt` Gate = 0 (0…1); i2 `flt` Loudness = 0 (0…1); i3 `flt` Repeat = 60 (0…100, Hz)
- Outputs: o6 `flt` Frequency; o5 `flt` Gate; o7 `flt` Velocity
- #4 `group` = template `steady`
- #5 `group` = template `pulse`
- #6 `math` “Hold or strike” {"op":"maximum"}
- #7 `math` {"op":"multiply"}
- #8 `reroute`
- #9 `reroute`
- #10 `reroute`
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- Links: IN.i2→#4.i1, IN.i4→#5.i1, IN.i3→#5.i2, #4.o2→#6.a, #5.o3→#6.b, #13.out→#7.a, #6.value→#7.b, #11.out→OUT.o6, #7.value→OUT.o5, #9.out→OUT.o7, IN.i2→#8.in, #8.out→#9.in, IN.i4→#10.in, #10.out→#11.in, IN.i1→#12.in, #12.out→#13.in

### `notes` — Sound to Notes
- Inputs: i1 `sig` Audio; i2 `flt` Lowest note = 110 (20…1000, log, Hz); i3 `flt` Threshold = 0.1 (0…1)
- Outputs: o5 `flt` Frequency; o6 `flt` Gate; o7 `flt` Velocity
- #4 `rstart` {"iters":31} items [{"id":1,"name":"Frequency","k":"flt"},{"id":2,"name":"Gate","k":"flt"},{"id":3,"name":"Velocity","k":"flt"},{"id":4,"name":"2 keys below","k":"flt"},{"id":5,"name":"1 key below","k":"flt"}] pair #5
- #5 `rend` `all:[1,2,3]` pair #4
- #6 `group` = template `keypitch`
- #7 `group` = template `keyvol`
- #8 `group` = template `keyvol`
- #9 `group` = template `pickkey`
- #10 `group` = template `strike`
- #11 `reroute`
- #12 `reroute`
- #13 `reroute`
- #14 `reroute`
- #15 `reroute`
- #16 `reroute`
- #17 `reroute`
- #18 `reroute`
- Links: #11.out→#6.i1, #4.i→#6.i2, #12.out→#7.i1, #6.o3→#7.i2, IN.i1→#8.i1, #6.o4→#8.i2, #13.out→#9.i1, #14.out→#9.i2, #15.out→#9.i3, #7.o3→#9.i4, #8.o3→#9.i5, #18.out→#9.i9, #9.o6→#10.i4, #9.o8→#10.i1, #9.o7→#10.i2, #10.o6→#5.n1, #10.o5→#5.n2, #10.o7→#5.n3, #17.out→#5.n4, #8.o3→#5.n5, #5.v1→OUT.o5, #5.v2→OUT.o6, #5.v3→OUT.o7, IN.i2→#11.in, IN.i1→#12.in, #6.o3→#13.in, #4.v4→#14.in, #4.v5→#15.in, #7.o3→#16.in, #16.out→#17.in, IN.i3→#18.in

### `flow` — Flow
Three sizes of Blur of Swirl, added up. Warp set to Around moves things around these hills, and that is the flow. Used by the Ink example, not in the Add menu.

Written with `TB`:
```js
flow:()=>TB('Flow',{ins:[fr(1,'Swirl',0,-10,10)],outs:[fo(3,'Flow')]},{
  s:{type:'blur',p:{size:0.03,sizey:0.03},label:'Small swirls'},m:{type:'blur',p:{size:0.08,sizey:0.08},label:'Medium swirls'},l:{type:'blur',p:{size:0.2,sizey:0.2},label:'Large swirls'},
  sw:op('multiply',{b:0.005}),mw:op('multiply',{b:0.024}),lw:op('multiply',{b:0.096}),a:{...op('add',{},'All sizes'),alt:['a']}},`
  I.i1>s.color I.i1>m.color I.i1>l.color s.color>sw.a m.color>mw.a l.color>lw.a sw.value>a.a mw.value>a.a lw.value>a.a a.value>O.o3`),
```

### `slope` — Slope
How steeply a picture gets brighter to the right and upward. Inside Change.

Written with `TB`:
```js
slope:()=>TB('Slope',{ins:[fr(1,'Value',0,-10,10),fr(2,'Distance',0.004,0.0005,0.1)],outs:[fo(3,'X'),fo(4,'Y'),fo(5,'Steepness')]},{
  c:{type:'coords'},r:op('add',{},'To the right'),l:op('subtract',{},'To the left'),u:op('add',{},'Above'),d:op('subtract',{},'Below'),R:{type:'sampleat'},L:{type:'sampleat'},U:{type:'sampleat'},D:{type:'sampleat'},
  x:op('subtract',{},'Right − left'),y:op('subtract',{},'Above − below'),w:op('multiply',{b:2},'Distance × 2'),X:op('divide',{},'Slope X'),Y:op('divide',{},'Slope Y'),
  q:op('distance')},`
  c.x>r.a I.i2>r.b c.x>l.a I.i2>l.b c.y>u.a I.i2>u.b c.y>d.a I.i2>d.b r.value>R.x c.y>R.y l.value>L.x c.y>L.y c.x>U.x u.value>U.y c.x>D.x d.value>D.y I.i1>R.color I.i1>L.color I.i1>U.color I.i1>D.color
  R.color>x.a L.color>x.b U.color>y.a D.color>y.b I.i2>w.a x.value>X.a w.value>X.b y.value>Y.a w.value>Y.b X.value>O.o3 Y.value>O.o4 X.value>q.a Y.value>q.b q.value>O.o5`),
```

### `grab` — Grab
A soft circle at the mouse, there only while the button is held. Used by the Ink example, not in the Add menu.

Written with `TB`:
```js
grab:()=>TB('Grab',{ins:[fr(1,'X',0.5,0,1),fr(2,'Y',0.5,0,1),fr(3,'Button',0,0,1),fr(4,'Size',0.05,0.01,0.5)],outs:[fo(5,'Grip')]},{
  so:op('multiply',{b:2},'Soft edge'),br:{type:'group',label:'Near the mouse'},h:{type:'group',label:'Take hold gently'},g:op('multiply',{},'While held')},`
  I.i1>br.i2 I.i2>br.i3 I.i4>br.i4 I.i4>so.a so.value>br.i8 I.i3>h.i1 br.o9>g.a h.o3>g.b g.value>O.o5`,[['br','shape'],['h','smooth',{i2:0.06}]]),
```

### `drag` — Drag
While the button is held, the ink near the mouse moves as far as the mouse does, and Swirl is what that leaves behind. Used by the Ink example, not in the Add menu.

Written with `TB`:
```js
drag:()=>TB('Drag',{ins:[fr(1,'Ink',0,0,1),fr(2,'X',0.5,0,1),fr(3,'Y',0.5,0,1),fr(4,'Button',0,0,1),fr(5,'Delta Time',0,0,1),fr(6,'Size',0.05,0.01,0.5),fr(9,'Swirl',12,0,100)],outs:[fo(7,'Ink'),fo(8,'Swirl')]},{
  g:{type:'group'},vx:{type:'group',label:'Speed X'},vy:{type:'group',label:'Speed Y'},p:{type:'group'},s:{type:'group'}},`
  I.i2>g.i1 I.i3>g.i2 I.i4>g.i3 I.i6>g.i4 I.i2>vx.i1 I.i3>vy.i1 I.i1>p.i1 g.o5>p.i2 vx.o2>p.i3 vy.o2>p.i4 I.i5>p.i5 g.o5>s.i1 vx.o2>s.i2 vy.o2>s.i3 I.i9>s.i4 I.i5>s.i5 p.o6>O.o7 s.o6>O.o8`,[['g','F:grab'],['vx','change'],['vy','change'],['p','F:pull'],['s','F:stir']]),
```

### `stir` — Stir
The swirl at the edges of a moving grip. Inside Drag.

Written with `TB`:
```js
stir:()=>TB('Stir',{ins:[fr(1,'Grip',0,0,1),fr(2,'Speed X',0,-10,10),fr(3,'Speed Y',0,-10,10),fr(4,'Strength',12,0,100),fr(5,'Delta Time',0,0,1)],outs:[fo(6,'Swirl')]},{
  e:{type:'group',label:'Edge of the grip'},a:op('multiply'),b:op('multiply'),t:op('subtract',{},'Turn'),k:op('multiply',{},'× Strength'),d:op('multiply',{},'This frame')},`
  I.i1>e.i1 e.o5>a.a I.i3>a.b e.o6>b.a I.i2>b.b a.value>t.a b.value>t.b t.value>k.a I.i4>k.b k.value>d.a I.i5>d.b d.value>O.o6`,[['e','change',{i3:'Picture'}]]),
```

### `drift` — Drift
Inside Ink. A slow push that keeps changing: numbers that swirl the ink a little everywhere.

Written with `TB`:
```js
drift:()=>TB('Drift',{ins:[fr(1,'Strength',6,0,50),fr(2,'Scale',3,0.1,20),fr(3,'Speed',0.15,0,5),fr(4,'Delta Time',0,0,1)],outs:[fo(5,'Swirl')]},{
  t:{type:'time'},n:{type:'noisetex',p:{detail:2}},h:op('subtract',{b:0.5},'Both ways'),k:op('multiply',{},'× Strength'),d:op('multiply',{},'This frame')},`
  I.i3>t.speed t.t>n.w I.i2>n.scale n.fac>h.a h.value>k.a I.i1>k.b k.value>d.a I.i4>d.b d.value>O.o5`),
```

### `warp` — Warp
Direction: By color moves by red (sideways) and green (up and down). Uphill moves the picture toward the brighter parts of Warp by, and Around moves it around them, counterclockwise around a bright spot.

Written with `TB`:
```js
warp:()=>TB('Warp',{ins:[{...ci(1,'Input','#ffffff'),snd:1},ci(2,'Warp by','#808080'),mi(5,'Direction','By color'),fr(3,'Amount',0.2,0,1,{curve:2})],outs:[co_(4,'Output')]},{
  xy:{type:'coords'},w:{type:'group'},ax:op('multiply',{},'× Amount'),ay:op('multiply',{},'× Amount'),x:op('add',{},'X, moved'),y:op('add',{},'Y, moved'),at:{type:'sampleat'}},`
  I.i2>w.i1 I.i5>w.i2 w.o3>ax.a I.i3>ax.b w.o4>ay.a I.i3>ay.b xy.x>x.a ax.value>x.b xy.y>y.a ay.value>y.b x.value>at.x y.value>at.y I.i1>at.color at.color>O.o4`,[['w','F:warpdir']]),
```

### `warpdir` — Which Way
Inside Warp.

Written with `TB`:
```js
warpdir:()=>TB('Which Way',{ins:[ci(1,'Warp by','#808080'),mi(2,'Direction','By color')],outs:[fo(3,'X'),fo(4,'Y')]},{
  c:{type:'group'},s:{type:'group'},ux:op('multiply',{b:-0.1},'Uphill X'),uy:op('multiply',{b:-0.1},'Uphill Y'),ay:op('multiply',{b:0.1},'Around Y'),mx:MSW(0,0,['By color','Uphill','Around']),my:MSW(0,0,['By color','Uphill','Around'])},`
  I.i1>c.i1 I.i1>s.i1 s.o5>ux.a s.o6>uy.a s.o5>ay.a c.o2>mx.i1 ux.value>mx.i2 uy.value>mx.i3 c.o3>my.i1 uy.value>my.i2 ay.value>my.i3 I.i2>mx.menu I.i2>my.menu mx.out>O.o3 my.out>O.o4`,[['c','F:warpcol'],['s','change',{i3:'Picture',i4:0.016}]]),
```

### `warpcol` — Red and Green
Inside Warp.

Written with `TB`:
```js
warpcol:()=>TB('Red and Green',{ins:[ci(1,'Color','#808080')],outs:[fo(2,'X'),fo(3,'Y')]},{
  c:{type:'sepcol',p:{mode:'rgb'}},r:op('multiply',{b:2},'Red × 2'),g:op('multiply',{b:2},'Green × 2'),x:op('subtract',{b:1},'−1 to 1'),y:op('subtract',{b:1},'−1 to 1')},`
  I.i1>c.color c.r>r.a c.g>g.a r.value>x.a g.value>y.a x.value>O.o2 y.value>O.o3`),
```

### `emboss` — Emboss
Light on a surface whose height is Height. Direction is where the light comes from (0° right, 90° top). With nothing wired into Height, the brightness of Color is the height (`as:1`).

Written with `TB`:
```js
emboss:()=>TB('Emboss',{ins:[ci(1,'Color','#808080'),{id:5,name:'Height',k:'flt',as:1},fr(6,'Direction',135,-360,360,{u:'°'}),fr(2,'Depth',0.1,0,1,{curve:3}),fr(3,'Shine',0.2,0,2)],outs:[co_(4,'Color')]},{
  g:{type:'group'},l:{type:'group'},d:op('multiply',{},'× Depth'),s:{type:'group'}},`
  I.i5>g.i1 g.o5>l.i1 g.o6>l.i2 I.i6>l.i3 l.o4>d.a I.i2>d.b I.i1>s.i1 d.value>s.i2 I.i3>s.i3 s.o4>O.o4`,[['g','change',{i3:'Picture'}],['l','F:facing'],['s','F:shade']]),
```

### `pixsort` — Pixel Sort
Sort with a mask: a pixel is sorted when it is neither darker than Min nor brighter than Max.

Written with `TB`:
```js
pixsort:()=>TB('Pixel Sort',{ins:[mi(1,'Direction','right'),fr(2,'Min',0.25,0,1),fr(3,'Max',0.8,0,1),ci(4,'Color','#ffffff')],outs:[co_(5,'Color')]},{
  d:op('less than',{},'Too dark'),b:op('greater than',{},'Too bright'),e:op('add',{},'Either one'),m:op('subtract',{a:1},'The rest'),s:{type:'sort'}},`
  I.i4>d.a I.i2>d.b I.i4>b.a I.i3>b.b d.value>e.a b.value>e.b e.value>m.b I.i1>s.dir m.value>s.mask I.i4>s.color s.color>O.o5`),
```

### `facing` — Facing the Light
Inside Emboss.

Written with `TB`:
```js
facing:()=>TB('Facing the Light',{ins:[fr(1,'X',0,-10,10),fr(2,'Y',0,-10,10),fr(3,'Direction',135,-360,360,{u:'°'})],outs:[fo(4,'Light')]},{
  a:op('multiply',{b:-0.0174533},'Degrees → radians'),c:op('cosine'),s:op('sine'),x:op('multiply'),y:op('multiply'),o:op('subtract')},`
  I.i3>a.a a.value>c.a a.value>s.a I.i1>x.a c.value>x.b I.i2>y.a s.value>y.b y.value>o.a x.value>o.b o.value>O.o4`),
```

### `shade` — Light and Shade
Inside Emboss.

Written with `TB`:
```js
shade:()=>TB('Light and Shade',{ins:[ci(1,'Color','#808080'),fr(2,'Light',0,-10,10),fr(3,'Shine',0.2,0,2)],outs:[co_(4,'Color')]},{
  lo:op('maximum',{b:-0.7}),hi:op('minimum',{b:1}),f:op('add',{b:1}),sh:{type:'math',p:{type:'color',op:'multiply'},label:'Light and shade'},p0:op('maximum',{b:0}),p:op('power',{b:3},'Only the brightest'),s:op('multiply',{},'× Shine'),o:{type:'math',p:{type:'color',op:'add'},label:'Highlight'}},`
  I.i2>lo.a lo.value>hi.a hi.value>f.a I.i1>sh.a f.value>sh.b hi.value>p0.a p0.value>p.a p.value>s.a I.i3>s.b sh.value>o.a s.value>o.b o.value>O.o4`),
```

### `pull` — Pull Along
Inside Drag.

Written with `TB`:
```js
pull:()=>TB('Pull Along',{ins:[fr(1,'Ink',0,0,1),fr(2,'Grip',0,0,1),fr(3,'Speed X',0,-10,10),fr(4,'Speed Y',0,-10,10),fr(5,'Delta Time',0,0,1)],outs:[fo(6,'Ink')]},{
  d:op('multiply',{},'Grip this frame'),x:op('multiply',{},'Move X'),y:op('multiply',{},'Move Y'),t:{type:'group'}},`
  I.i2>d.a I.i5>d.b I.i3>x.a d.value>x.b I.i4>y.a d.value>y.b I.i1>t.i1 x.value>t.i2 y.value>t.i3 t.o6>O.o6`,[['t','transform']]),
```

### `length3` — Length
The length of a color read as X, Y, Z: two Distances in a row.

Written with `TB`:
```js
length3:()=>TB('Length',{ins:[ci(1,'Position','#000000')],outs:[fo(2,'Length')]},{
  c:{type:'sepcol',p:{mode:'rgb'}},a:op('distance',{},'X and Y'),b:op('distance',{},'and Z')},`
  I.i1>c.color c.r>a.a c.g>a.b a.value>b.a c.b>b.b b.value>O.o2`),
```

### `raycam` — Camera
Where each pixel looks from (Position) and along which line (Direction). Distance is measured in sizes of the hole, Height is how far above the disk the camera is, and View is how wide it sees. Sideways is the squared length of position × direction. It stays the same along the whole path, so it is worked out once, here. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
raycam:()=>TB('Camera',{ins:[fr(1,'Distance',15,2,100),fr(2,'Height',9,-90,90,{u:'°'}),fr(3,'View',1.25,0.1,4)],outs:[co_(4,'Position'),co_(5,'Direction'),fo(6,'Sideways')]},{
  xy:{type:'coords'},x0:op('subtract',{b:0.5}),y0:op('subtract',{b:0.5}),x:op('multiply',{},'X × View'),y:op('multiply',{},'Y × View'),a:op('multiply',{b:0.0174533},'Degrees → radians'),c:op('cosine'),s:op('sine'),
  py:op('multiply',{},'Up'),pb:op('multiply',{},'Back'),pz:op('multiply',{b:-1}),p:{type:'combcol',p:{mode:'rgb',r:0}},
  yc:op('multiply'),dy:op('subtract',{},'Aim Y'),ys:op('multiply'),dz:op('add',{},'Aim Z'),d:{type:'combcol',p:{mode:'rgb'}},o:op('distance',{},'Off center'),l:op('distance',{b:1},'Length'),n:{type:'math',p:{type:'color',op:'divide'},label:'One long'},
  h0:op('multiply'),h:op('divide',{},'Sideways')},`
  xy.x>x0.a xy.y>y0.a x0.value>x.a I.i3>x.b y0.value>y.a I.i3>y.b I.i2>a.a a.value>c.a a.value>s.a I.i1>py.a s.value>py.b I.i1>pb.a c.value>pb.b pb.value>pz.a py.value>p.g pz.value>p.b
  y.value>yc.a c.value>yc.b yc.value>dy.a s.value>dy.b y.value>ys.a s.value>ys.b ys.value>dz.a c.value>dz.b x.value>d.r dy.value>d.g dz.value>d.b x.value>o.a y.value>o.b o.value>l.a d.color>n.a l.value>n.b
  I.i1>h0.a o.value>h0.b h0.value>h.a l.value>h.b p.color>O.o4 n.value>O.o5 h.value>O.o6`),
```

### `bend` — Bend Light
One step of a ray. Gravity pushes its direction toward the hole by 1.5 · Sideways / r⁵ (the path of light around a black hole that does not spin, with the size of the hole as 1). The step is longer far from the hole. A ray closer than 1 stops. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
bend:()=>TB('Bend Light',{ins:[ci(1,'Position','#000000'),ci(2,'Direction','#000000'),fr(3,'Sideways',0,0,100),fr(4,'Gravity',1,0,3),fr(5,'Step',0.1,0.01,0.5)],outs:[co_(6,'Position'),co_(7,'Direction')]},{
  r:{type:'group',label:'Distance to the hole'},in:op('greater than',{b:1},'Not swallowed'),s0:op('multiply',{},'Closer is slower'),st:op('multiply',{},'Step'),
  hh:op('power',{b:2},'Sideways²'),r5:op('power',{b:5},'Distance⁵'),q:op('divide'),g:op('multiply',{b:-1.5},'Pull'),gg:op('multiply',{},'× Gravity'),gs:op('multiply',{},'× Step'),
  f:{type:'math',p:{type:'color',op:'multiply'},label:'Toward the hole'},v:{type:'math',p:{type:'color',op:'add'},label:'New direction'},m:{type:'math',p:{type:'color',op:'multiply'},label:'Move'},p:{type:'math',p:{type:'color',op:'add'},label:'New position'}},`
  I.i1>r.i1 r.o2>in.a r.o2>s0.a I.i5>s0.b s0.value>st.a in.value>st.b I.i3>hh.a r.o2>r5.a hh.value>q.a r5.value>q.b q.value>g.a g.value>gg.a I.i4>gg.b gg.value>gs.a st.value>gs.b
  I.i1>f.a gs.value>f.b I.i2>v.a f.value>v.b v.value>m.a st.value>m.b I.i1>p.a m.value>p.b p.value>O.o6 v.value>O.o7`,[['r','F:length3']]),
```

### `crossing` — Hit the Disk
Whether this step went through the flat plane Y = 0 between Inner edge and Outer edge. Hit is that spot (red X, blue Z, green 1), or black. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
crossing:()=>TB('Hit the Disk',{ins:[ci(1,'Before','#000000'),ci(2,'Position','#000000'),ci(3,'Direction','#000000'),fr(4,'Inner edge',2.6,0,50),fr(5,'Outer edge',9,0,50)],outs:[co_(6,'Hit')]},{
  a:{type:'sepcol',p:{mode:'rgb'},label:'Before'},b:{type:'sepcol',p:{mode:'rgb'},label:'Now'},v:{type:'sepcol',p:{mode:'rgb'},label:'Direction'},yy:op('multiply',{},'Above × below'),c:op('less than',{b:0},'Went through'),
  t:op('divide',{},'How far past'),bk:{type:'math',p:{type:'color',op:'multiply'},label:'Way back'},h:{type:'math',p:{type:'color',op:'subtract'},label:'Where it hit'},r:{type:'group'},i:op('greater than',{},'Outside the inner edge'),o:op('less than',{},'Inside the outer edge'),
  io:op('multiply'),ok:op('multiply',{},'Hit the disk?'),w:{type:'math',p:{type:'color',op:'multiply'},label:'Only if it hit'}},`
  I.i1>a.color I.i2>b.color I.i3>v.color a.g>yy.a b.g>yy.b yy.value>c.a b.g>t.a v.g>t.b I.i3>bk.a t.value>bk.b I.i2>h.a bk.value>h.b h.value>r.i1 r.o2>i.a I.i4>i.b r.o2>o.a I.i5>o.b i.value>io.a o.value>io.b io.value>ok.a c.value>ok.b
  h.value>w.a ok.value>w.b w.value>O.o6`,[['r','F:length3']]),
```

### `firsttwo` — Keep Two Hits
Keeps the first and the second spot where a ray went through the disk. The second one is mostly the far side, seen over and under the hole. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
firsttwo:()=>TB('Keep Two Hits',{ins:[ci(1,'First','#000000'),ci(2,'Second','#000000'),ci(3,'Hit','#000000')],outs:[co_(4,'First'),co_(5,'Second')]},{
  a:{type:'group',label:'First'},b:{type:'group',label:'Second'},ea:op('less than',{b:0.5},'First is empty'),eb:op('less than',{b:0.5},'Second is empty'),na:op('subtract',{a:1},'First is taken'),k:op('multiply'),
  x:{type:'math',p:{type:'color',op:'multiply'}},y:{type:'math',p:{type:'color',op:'multiply'}},p:{type:'math',p:{type:'color',op:'add'}},q:{type:'math',p:{type:'color',op:'add'}}},`
  I.i1>a.i1 I.i2>b.i1 a.o2>ea.a b.o2>eb.a ea.value>na.b na.value>k.a eb.value>k.b I.i3>x.a ea.value>x.b I.i3>y.a k.value>y.b I.i1>p.a x.value>p.b I.i2>q.a y.value>q.b p.value>O.o4 q.value>O.o5`,[['a','F:length3'],['b','F:length3']]),
```

### `hotdisk` — Glowing Disk
The color and brightness of the disk at a hit. It is hotter near the hole, and Bright side lights the side that turns toward the camera. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
hotdisk:()=>TB('Glowing Disk',{ins:[ci(1,'Hit','#000000'),fr(2,'Inner edge',2.6,0,50),fr(3,'Outer edge',9,0,50),fr(4,'Speed',0.35,0,10),fr(5,'Brightness',1.8,0,10),fr(6,'Bright side',0.35,0,1)],outs:[co_(7,'Color'),fo(8,'Cover')]},{
  c:{type:'sepcol',p:{mode:'rgb'}},r:op('distance',{},'Distance'),t0:op('subtract'),t1:op('subtract'),t:op('divide',{},'0 inside, 1 outside'),
  g:{type:'group'},hs:{type:'ramp',stops:[{p:0,c:'#ffffff'},{p:.12,c:'#ffe9c4'},{p:.35,c:'#ffb25e'},{p:.65,c:'#e8641c'},{p:1,c:'#7a1d08'}]},e:{type:'group'},s1:op('multiply',{},'Gas × edges'),sd:op('divide',{},'Left to right'),sk:op('multiply',{},'× Bright side'),sa:op('subtract',{a:1}),sp:op('power',{b:3},'Coming toward us'),b0:op('multiply'),b:op('multiply',{},'Brightness'),o:{type:'math',p:{type:'color',op:'multiply'},label:'Color'},cv:op('multiply',{b:1.6}),cc:op('minimum',{b:1},'Cover')},`
  I.i1>c.color c.r>r.a c.b>r.b r.value>t0.a I.i2>t0.b I.i3>t1.a I.i2>t1.b t0.value>t.a t1.value>t.b c.r>g.i1 c.b>g.i2 r.value>g.i3 I.i4>g.i4 t.value>hs.fac t.value>e.i1 g.o5>s1.a e.o2>s1.b
  c.r>sd.a r.value>sd.b sd.value>sk.a I.i6>sk.b sk.value>sa.b sa.value>sp.a sp.value>b0.a I.i5>b0.b b0.value>b.a s1.value>b.b hs.color>o.a b.value>o.b s1.value>cv.a cv.value>cc.a o.value>O.o7 cc.value>O.o8`,[['g','F:gas'],['e','F:diskedge']]),
```

### `gas` — Swirling Gas
Noise stretched along the orbits, turning faster near the hole. Two copies fade into each other so the streaks never wind up. Inside Glowing Disk.

Written with `TB`:
```js
gas:()=>TB('Swirling Gas',{ins:[fr(1,'X',0,-50,50),fr(2,'Z',0,-50,50),fr(3,'Distance',1,0,50),fr(4,'Speed',0.35,0,10)],outs:[fo(5,'Gas')]},{
  an:op('arctan2',{},'Angle'),t:{type:'time'},tt:op('add',{},'Turning'),tw:op('multiply',{b:-0.45},'Twist'),aa:op('add'),c:op('cosine'),s:op('sine'),cs:op('multiply',{b:0.09}),ss:op('multiply',{b:0.09}),rr:op('multiply',{b:0.3},'Rings'),u:op('add'),
  n:{type:'noisetex',p:{scale:9,detail:4,rough:0.65}},sm:{type:'sampleat',label:'Noise around the hole'},sc:{type:'sepcol',p:{mode:'rgb'}},m0:op('subtract',{b:0.3}),m1:op('multiply',{b:2.4},'More contrast'),m:op('clamp 0 to 1')},`
  I.i2>an.a I.i1>an.b I.i4>t.speed an.value>tt.a t.t>tt.b I.i3>tw.a tt.value>aa.a tw.value>aa.b aa.value>c.a aa.value>s.a c.value>cs.a s.value>ss.a I.i3>rr.a rr.value>u.a cs.value>u.b n.fac>sm.color u.value>sm.x ss.value>sm.y sm.color>sc.color sc.r>m0.a m0.value>m1.a m1.value>m.a m.value>O.o5`),
```

### `diskedge` — Soft Edges
Fades the disk at its inner and outer edge. Inside Glowing Disk.

Written with `TB`:
```js
diskedge:()=>TB('Soft Edges',{ins:[fr(1,'Place',0,0,1)],outs:[fo(2,'Amount')]},{
  a:op('multiply',{b:9}),as:op('smoothstep',{},'Inner edge'),b:op('subtract',{a:1}),bm:op('maximum',{b:0}),bp:op('power',{b:1.4},'Fades outward'),m:op('multiply')},`
  I.i1>a.a a.value>as.a I.i1>b.b b.value>bm.a bm.value>bp.a as.value>m.a bp.value>m.b m.value>O.o2`),
```

### `nightsky` — Night Sky
Stars and a band of light, as a flat picture. Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
nightsky:()=>TB('Night Sky',{ins:[fr(1,'Stars',75,1,400),fr(2,'Milky Way',2,0,5)],outs:[co_(3,'Color')]},{
  a:{type:'voronoi',p:{scale:160}},sc:{type:'sepcol',p:{mode:'rgb'}},br:op('power',{b:5},'Few are bright'),sz:op('multiply',{b:0.24},'Bigger if bright'),sz1:op('add',{b:0.07}),q:op('divide'),i:op('subtract',{a:1}),i0:op('maximum',{b:0}),ip:op('power',{b:2},'Star'),bb:op('add',{b:0.25}),st:op('multiply'),
  tint:{type:'ramp',stops:[{p:0,c:'#9db8ff'},{p:.5,c:'#ffffff'},{p:1,c:'#ffc58a'}]},sl:{type:'math',p:{type:'color',op:'multiply'},label:'Star color'},
  xy:{type:'coords'},n:{type:'noisetex',p:{scale:5,detail:4,rough:0.66}},y0:op('subtract',{b:0.5},'Off the middle'),yn:op('subtract',{b:0.5}),yw:op('multiply',{b:0.7},'Wavy'),ya:op('add'),yk:op('multiply',{b:2.6}),y2:op('power',{b:2}),yi:op('multiply',{b:-1}),ye:op('exponent',{},'Band'),mn:op('power',{b:4},'Clouds'),mb:op('multiply'),mm:op('multiply'),mc:{type:'ramp',stops:[{p:.3,c:'#16307a'},{p:.5,c:'#3f5fc4'},{p:.66,c:'#a08be0'},{p:.8,c:'#ffd9c2'}]},ml:{type:'math',p:{type:'color',op:'multiply'},label:'Milky Way'},o:{type:'math',p:{type:'color',op:'add'}}},`
  I.i1>a.scale a.color>sc.color sc.r>br.a br.value>sz.a sz.value>sz1.a a.dist>q.a sz1.value>q.b q.value>i.b i.value>i0.a i0.value>ip.a br.value>bb.a ip.value>st.a bb.value>st.b sc.g>tint.fac tint.color>sl.a st.value>sl.b
  xy.y>y0.a n.fac>yn.a yn.value>yw.a y0.value>ya.a yw.value>ya.b ya.value>yk.a yk.value>y2.a y2.value>yi.a yi.value>ye.a n.fac>mn.a mn.value>mb.a ye.value>mb.b mb.value>mm.a I.i2>mm.b n.fac>mc.fac mc.color>ml.a mm.value>ml.b sl.value>o.a ml.value>o.b o.value>O.o3`),
```

### `skylook` — Look at the Sky
Reads the sky in the direction a ray ended up going. Black for a ray that never got away (closer than 8 at the end). Used by the Black Hole example, not in the Add menu.

Written with `TB`:
```js
skylook:()=>TB('Look at the Sky',{ins:[ci(1,'Sky','#000000'),ci(2,'Position','#000000'),ci(3,'Direction','#000000'),fr(4,'Speed',0.01,0,1)],outs:[co_(5,'Color')]},{
  d:{type:'sepcol',p:{mode:'rgb'}},fl:op('add',{b:1},'Flatten the sky'),u0:op('divide',{},'Across'),v0:op('divide',{},'Up'),t:{type:'time'},u1:op('add',{b:0.5}),u:op('add',{},'Drifting'),v:op('add',{b:0.5}),at:{type:'sampleat',label:'The sky there'},
  l:{type:'group'},g:op('greater than',{b:8},'Got away'),o:{type:'math',p:{type:'color',op:'multiply'},label:'Black if swallowed'}},`
  I.i3>d.color d.b>fl.a d.r>u0.a fl.value>u0.b d.g>v0.a fl.value>v0.b I.i4>t.speed u0.value>u1.a u1.value>u.a t.t>u.b v0.value>v.a I.i1>at.color u.value>at.x v.value>at.y I.i2>l.i1 l.o2>g.a at.color>o.a g.value>o.b o.value>O.o5`,[['l','F:length3']]),
```

### `fallstack` — Falling Stack
Four arms of length 1 with equal weights at the joints, hanging from a fixed point at 0, 0. Joints and speeds are colors: red is X, green is Y. A Feedback Zone keeps one value of each for the whole picture, and a Repeat Zone inside it takes 40 small steps per frame. Hold keeps the stack at the angle Lean. Grab the tip pulls the last joint to Hand. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
fallstack:()=>TB('Falling Stack',{ins:[fr(1,'Gravity',20,0,200),fr(2,'Lean',0,-90,90,{u:'°'}),fr(3,'Hold',0,0,1),ci(4,'Hand','#000000'),fr(5,'Grab the tip',0,0,1)],outs:[co_(6,'Joint 1'),co_(7,'Joint 2'),co_(8,'Joint 3'),co_(9,'Joint 4'),co_(10,'Speed of the tip')]},{
  up:{type:'group'},Z:{type:'fstart',items:zi(...[['Joint 1','col'],['Joint 2','col'],['Joint 3','col'],['Joint 4','col'],['Speed 1','col'],['Speed 2','col'],['Speed 3','col'],['Speed 4','col']]),pair:'E'},h:op('divide',{b:40},'40 small steps'),R:{type:'rstart',p:{iters:40},items:zi(...[['Joint 1','col'],['Joint 2','col'],['Joint 3','col'],['Joint 4','col'],['Speed 1','col'],['Speed 2','col'],['Speed 3','col'],['Speed 4','col']]),pair:'Q'},
  g:{type:'math',p:{type:'color',op:'mix'},label:'Goal of the tip'},gp:op('maximum',{},'Hold the tip'),st:{type:'group'},Q:{type:'rend',pair:'R'},E:{type:'fend',pair:'Z'}},`
  I.i2>up.i1 Z.dt>h.a I.i1>st.i9 h.value>st.i10 I.i3>st.i15 gp.value>st.i16 up.o5>g.a I.i4>g.b I.i5>g.fac g.value>st.i14 I.i3>gp.a I.i5>gp.b
  up.o2>Z.i1 E.v1>O.o6 up.o3>Z.i2 E.v2>O.o7 up.o4>Z.i3 E.v3>O.o8 up.o5>Z.i4 E.v4>O.o9 up.o2>st.i11 up.o3>st.i12 up.o4>st.i13 Z.v1>R.i1 R.v1>st.i1 st.o17>Q.n1 Q.v1>E.n1 Z.v2>R.i2 R.v2>st.i2 st.o18>Q.n2 Q.v2>E.n2 Z.v3>R.i3 R.v3>st.i3 st.o19>Q.n3 Q.v3>E.n3 Z.v4>R.i4 R.v4>st.i4 st.o20>Q.n4 Q.v4>E.n4 Z.v5>R.i5 R.v5>st.i5 st.o21>Q.n5 Q.v5>E.n5 Z.v6>R.i6 R.v6>st.i6 st.o22>Q.n6 Q.v6>E.n6 Z.v7>R.i7 R.v7>st.i7 st.o23>Q.n7 Q.v7>E.n7 Z.v8>R.i8 R.v8>st.i8 st.o24>Q.n8 Q.v8>E.n8 E.v8>O.o10`,[['up','F:upright'],['st','F:stackstep']]),
```

### `stackstep` — One Small Step
Inside Falling Stack. Lets every joint fall freely, then puts the arms back to their length twice. The new speed is how far each joint really moved, divided by the time.

Written with `TB`:
```js
stackstep:()=>TB('One Small Step',{ins:[ci(1,'Joint 1','#000000'),ci(2,'Joint 2','#000000'),ci(3,'Joint 3','#000000'),ci(4,'Joint 4','#000000'),ci(5,'Speed 1','#000000'),ci(6,'Speed 2','#000000'),ci(7,'Speed 3','#000000'),ci(8,'Speed 4','#000000'),fr(9,'Gravity',20,0,200),fr(10,'Time',0,0,0.1),ci(11,'Goal 1','#000000'),ci(12,'Goal 2','#000000'),ci(13,'Goal 3','#000000'),ci(14,'Goal 4','#000000'),fr(15,'Hold',0,0,1),fr(16,'Hold the tip',0,0,1)],outs:[co_(17,'Joint 1'),co_(18,'Joint 2'),co_(19,'Joint 3'),co_(20,'Joint 4'),co_(21,'Speed 1'),co_(22,'Speed 2'),co_(23,'Speed 3'),co_(24,'Speed 4')]},{
  f1:{type:'group',label:'Joint 1 falls'},f2:{type:'group',label:'Joint 2 falls'},f3:{type:'group',label:'Joint 3 falls'},f4:{type:'group',label:'Joint 4 falls'},k1:{type:'group'},k2:{type:'group',label:'Once more, for precision'},
  s1:{type:'group',label:'Speed 1'},s2:{type:'group',label:'Speed 2'},s3:{type:'group',label:'Speed 3'},s4:{type:'group',label:'Speed 4'}},`
  I.i1>f1.i1 I.i5>f1.i2 I.i9>f1.i3 I.i10>f1.i4 I.i11>f1.i5 I.i15>f1.i6 f1.o7>k1.i1 I.i1>k1.i5 k1.o9>k2.i1 I.i1>k2.i5 k2.o9>O.o17 k2.o9>s1.i1 I.i1>s1.i2 I.i10>s1.i3 s1.o4>O.o21 I.i2>f2.i1 I.i6>f2.i2 I.i9>f2.i3 I.i10>f2.i4 I.i12>f2.i5 I.i15>f2.i6 f2.o7>k1.i2 I.i2>k1.i6 k1.o10>k2.i2 I.i2>k2.i6 k2.o10>O.o18 k2.o10>s2.i1 I.i2>s2.i2 I.i10>s2.i3 s2.o4>O.o22 I.i3>f3.i1 I.i7>f3.i2 I.i9>f3.i3 I.i10>f3.i4 I.i13>f3.i5 I.i15>f3.i6 f3.o7>k1.i3 I.i3>k1.i7 k1.o11>k2.i3 I.i3>k2.i7 k2.o11>O.o19 k2.o11>s3.i1 I.i3>s3.i2 I.i10>s3.i3 s3.o4>O.o23 I.i4>f4.i1 I.i8>f4.i2 I.i9>f4.i3 I.i10>f4.i4 I.i14>f4.i5 I.i16>f4.i6 f4.o7>k1.i4 I.i4>k1.i8 k1.o12>k2.i4 I.i4>k2.i8 k2.o12>O.o20 k2.o12>s4.i1 I.i4>s4.i2 I.i10>s4.i3 s4.o4>O.o24`,[['f1','fall'],['f2','fall'],['f3','fall'],['f4','fall'],['k1','F:keepall'],['k2','F:keepall'],['s1','speedof'],['s2','speedof'],['s3','speedof'],['s4','speedof']]),
```

### `fall` — Fall
Inside One Small Step. New speed = speed + (weight + spring to the goal − brake) × time, new place = joint + new speed × time. A held joint has no weight.

Written with `TB`:
```js
fall:()=>TB('Fall',{ins:[ci(1,'Joint','#000000'),ci(2,'Speed','#000000'),fr(3,'Gravity',20,0,200),fr(4,'Time',0,0,0.1),ci(5,'Goal','#000000'),fr(6,'Pull',0,0,1)],outs:[co_(7,'Joint')]},{
  fre:op('subtract',{a:1},'Not held'),gh:op('multiply',{},'Weight'),gy:op('multiply',{b:-1},'Down'),gc:{type:'combcol',p:{mode:'rgb',r:0,b:0}},d:{type:'math',p:{type:'color',op:'subtract'},label:'Way to the goal'},k:{type:'math',p:{type:'color',op:'multiply',b:'#ffffff'},label:'Spring'},st:op('multiply',{a:900},'Strength'),br:op('multiply',{a:-45},'Brake'),bs:{type:'math',p:{type:'color',op:'multiply'},label:'Slows down'},f1:{type:'math',p:{type:'color',op:'add'},label:'Spring + brake'},f:{type:'math',p:{type:'color',op:'add'},label:'All forces'},ft:{type:'math',p:{type:'color',op:'multiply'},label:'× Time'},v:{type:'math',p:{type:'color',op:'add'},label:'New speed'},vt:{type:'math',p:{type:'color',op:'multiply'},label:'× Time'},p:{type:'math',p:{type:'color',op:'add'},label:'New place'}},`
  I.i6>fre.b I.i3>gh.a fre.value>gh.b gh.value>gy.a gy.value>gc.g I.i5>d.a I.i1>d.b I.i6>st.b I.i6>br.b d.value>k.a st.value>k.b I.i2>bs.a br.value>bs.b k.value>f1.a bs.value>f1.b gc.color>f.a f1.value>f.b f.value>ft.a I.i4>ft.b I.i2>v.a ft.value>v.b v.value>vt.a I.i4>vt.b I.i1>p.a vt.value>p.b p.value>O.o7`),
```

### `keepall` — Keep All Lengths
Inside One Small Step. Goes from the fixed end to the tip.

Written with `TB`:
```js
keepall:()=>TB('Keep All Lengths',{ins:[ci(1,'Joint 1','#000000'),ci(2,'Joint 2','#000000'),ci(3,'Joint 3','#000000'),ci(4,'Joint 4','#000000'),ci(5,'Before 1','#000000'),ci(6,'Before 2','#000000'),ci(7,'Before 3','#000000'),ci(8,'Before 4','#000000')],outs:[co_(9,'Joint 1'),co_(10,'Joint 2'),co_(11,'Joint 3'),co_(12,'Joint 4')]},{
  a:{type:'group',p:{i5:0},label:'Arm 1'},b:{type:'group',label:'Arm 2'},c:{type:'group',label:'Arm 3'},d:{type:'group',label:'Arm 4'}},`
  I.i1>a.i2 I.i5>a.i4 a.o7>b.i1 I.i2>b.i2 I.i5>b.i3 I.i6>b.i4 b.o7>c.i1 I.i3>c.i2 I.i6>c.i3 I.i7>c.i4 c.o7>d.i1 I.i4>d.i2 I.i7>d.i3 I.i8>d.i4 b.o6>O.o9 c.o6>O.o10 d.o6>O.o11 d.o7>O.o12`,[['a','keeplen',{i5:0}],['b','keeplen'],['c','keeplen'],['d','keeplen']]),
```

### `keeplen` — Keep the Length
Inside Keep All Lengths. Moves both ends along the direction the arm had **before** the step, by (length² − 1) ÷ (2 × old arm · new arm), shared between the ends that can move. Using the direction after the step looks the same but loses most of the energy within seconds, so the swinging dies.

Written with `TB`:
```js
keeplen:()=>TB('Keep the Length',{ins:[ci(1,'Upper end','#000000'),ci(2,'Lower end','#000000'),ci(3,'Upper before','#000000'),ci(4,'Lower before','#000000'),fr(5,'Upper end moves',1,0,1)],outs:[co_(6,'Upper end'),co_(7,'Lower end')]},{
  d:{type:'math',p:{type:'color',op:'subtract'},label:'Arm now'},n:{type:'math',p:{type:'color',op:'subtract'},label:'Arm before'},l:{type:'group',label:'Length²'},nd:{type:'group',label:'Along the old arm'},e:op('subtract',{b:1},'Too long by'),n2:op('multiply',{b:2}),q:op('divide'),w:op('add',{b:1},'Ends that move'),h:op('divide',{},'Share'),u:op('multiply',{},'Upper share'),fu:{type:'math',p:{type:'color',op:'multiply'},label:''},fl:{type:'math',p:{type:'color',op:'multiply'},label:''},a:{type:'math',p:{type:'color',op:'add'},label:'Upper end'},b:{type:'math',p:{type:'color',op:'subtract'},label:'Lower end'}},`
  I.i2>d.a I.i1>d.b I.i4>n.a I.i3>n.b d.value>l.i1 d.value>l.i2 n.value>nd.i1 d.value>nd.i2 l.o3>e.a nd.o3>n2.a e.value>q.a n2.value>q.b I.i5>w.a q.value>h.a w.value>h.b h.value>u.a I.i5>u.b n.value>fu.a u.value>fu.b n.value>fl.a h.value>fl.b
  I.i1>a.a fu.value>a.b I.i2>b.a fl.value>b.b a.value>O.o6 b.value>O.o7`,[['l','F:dot'],['nd','F:dot']]),
```

### `dot` — Dot Product
X × X + Y × Y of two colors. Inside Keep the Length.

Written with `TB`:
```js
dot:()=>TB('Dot Product',{ins:[ci(1,'A','#000000'),ci(2,'B','#000000')],outs:[fo(3,'Value')]},{m:{type:'math',p:{type:'color',op:'multiply'},label:''},s:{type:'sepcol',p:{mode:'rgb'}},a:op('add')},`I.i1>m.a I.i2>m.b m.value>s.color s.r>a.a s.g>a.b a.value>O.o3`),
```

### `speedof` — Speed
Inside One Small Step.

Written with `TB`:
```js
speedof:()=>TB('Speed',{ins:[ci(1,'Now','#000000'),ci(2,'Before','#000000'),fr(3,'Time',0.01,0,0.1)],outs:[co_(4,'Speed')]},{d:{type:'math',p:{type:'color',op:'subtract'},label:'How far'},s:{type:'math',p:{type:'color',op:'divide'},label:'Per second'}},`I.i1>d.a I.i2>d.b d.value>s.a I.i3>s.b s.value>O.o4`),
```

### `upright` — Leaning Tower
Where the joints of a straight, leaning stack are. Inside Falling Stack.

Written with `TB`:
```js
upright:()=>TB('Leaning Tower',{ins:[fr(1,'Lean',0.8,-90,90,{u:'°'})],outs:[co_(2,'Joint 1'),co_(3,'Joint 2'),co_(4,'Joint 3'),co_(5,'Joint 4')]},{a:{type:'group',label:'Arm 1'},b:{type:'group',label:'Arm 2'},c:{type:'group',label:'Arm 3'},d:{type:'group',label:'Arm 4'}},`
  I.i1>a.i2 I.i1>b.i2 I.i1>c.i2 I.i1>d.i2 a.o3>b.i1 b.o3>c.i1 c.o3>d.i1 a.o3>O.o2 b.o3>O.o3 c.o3>O.o4 d.o3>O.o5`,[['a','leanarm'],['b','leanarm'],['c','leanarm'],['d','leanarm']]),
```

### `leanarm` — One More Arm
Inside Leaning Tower.

Written with `TB`:
```js
leanarm:()=>TB('One More Arm',{ins:[ci(1,'Standing on','#000000'),fr(2,'Lean',0,-90,90,{u:'°'})],outs:[co_(3,'Joint')]},{r:op('multiply',{b:0.0174533},'Degrees → radians'),s:op('sine'),c:op('cosine'),a:{type:'combcol',p:{mode:'rgb',b:0}},o:{type:'math',p:{type:'color',op:'add'},label:'On top'}},`I.i2>r.a r.value>s.a r.value>c.a s.value>a.r c.value>a.g I.i1>o.a a.color>o.b o.value>O.o3`),
```

### `rounds` — Rounds
Counts the seconds of a round of 60. Hold is 1 for the first 2.6 seconds, while Lean grows slowly at first and then faster, and for the last 4, while the stack goes back up. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
rounds:()=>TB('Rounds',{ins:[fr(1,'Seconds',60,5,600),fr(2,'Stacking',4,0,60,{u:'s'}),fr(3,'Tipping over',2.6,0,60,{u:'s'})],outs:[fo(4,'Hold'),fo(5,'Lean')]},{Z:{type:'fstart',items:zi(['Seconds']),pair:'E'},t:op('add',{},'Time goes on'),f:op('modulo',{},'Second of this round'),E:{type:'fend',pair:'Z'},e:op('subtract',{},'Stacking starts'),g:op('greater than',{},'Stacking?'),b:op('less than',{},'Tipping?'),o:op('maximum',{},'Either one'),x:op('multiply',{b:2.1}),q:op('exponent',{},'Slow, then faster'),d:op('multiply',{b:0.2},'Degrees'),l:op('multiply',{},'Only while tipping')},`
  Z.v1>t.a Z.dt>t.b t.value>f.a I.i1>f.b f.value>E.n1 I.i1>e.a I.i2>e.b E.v1>g.a e.value>g.b E.v1>b.a I.i3>b.b g.value>o.a b.value>o.b o.value>O.o4 E.v1>x.a x.value>q.a q.value>d.a d.value>l.a b.value>l.b l.value>O.o5`),
```

### `handat` — Mouse to Joint
Turns the mouse position into the units of the joints. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
handat:()=>TB('Mouse to Joint',{ins:[fr(1,'X',0.5,0,1),fr(2,'Y',0.5,0,1),fr(3,'Size',0.07,0.001,1)],outs:[co_(4,'Place')]},{x:op('subtract',{b:0.5}),y:op('subtract',{b:0.5}),xs:op('divide'),ys:op('divide'),o:{type:'combcol',p:{mode:'rgb',b:0}}},`I.i1>x.a I.i2>y.a x.value>xs.a I.i3>xs.b y.value>ys.a I.i3>ys.b xs.value>o.r ys.value>o.g o.color>O.o4`),
```

### `drawstack` — Draw the Arms
The arms are one Curve Zone with five points, picked with an Index Switch. A Repeat Zone draws the circles. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
drawstack:()=>TB('Draw the Arms',{ins:[ci(1,'Joint 1','#000000'),ci(2,'Joint 2','#000000'),ci(3,'Joint 3','#000000'),ci(4,'Joint 4','#000000'),fr(5,'Size',0.07,0,1),fr(6,'Thickness',0.003,0,0.1,{curve:2}),fr(7,'Weights',0.0075,0,0.1,{curve:2})],outs:[fo(8,'Factor')]},{
  Z:{type:'cstart',p:{from:0,to:4,pts:4},pair:'E'},i:{type:'idxsw',p:{type:'color',i1:'#000000'},items:[1,2,3,4,5].map(id=>({id})),label:'Joint number T'},o:{type:'group'},x:{type:'sepcol',p:{mode:'rgb'}},E:{type:'cend',p:{soft:0.0008},pair:'Z'},
  R:{type:'rstart',p:{iters:5},items:zi(['Circles']),pair:'Q'},ri:{type:'idxsw',p:{type:'color',i1:'#000000'},items:[1,2,3,4,5].map(id=>({id})),label:'Joint number'},ro:{type:'group'},rx:{type:'sepcol',p:{mode:'rgb'}},b:{type:'group',label:'Weight'},m:op('maximum',{},'Add this circle'),Q:{type:'rend',pair:'R'},all:op('maximum',{},'Arms and weights')},`
  Z.t>i.index R.i>ri.index I.i1>i.i2 I.i1>ri.i2 I.i2>i.i3 I.i2>ri.i3 I.i3>i.i4 I.i3>ri.i4 I.i4>i.i5 I.i4>ri.i5 i.out>o.i1 I.i5>o.i2 o.o3>x.color x.r>E.x x.g>E.y I.i6>E.th ri.out>ro.i1 I.i5>ro.i2 ro.o3>rx.color rx.r>b.i2 rx.g>b.i3 I.i7>b.i4 R.v1>m.a b.o9>m.b m.value>Q.n1 E.fac>all.a Q.v1>all.b all.value>O.o8`,[['o','F:onscreen'],['ro','F:onscreen'],['b','shape',{i8:0.0008}]]),
```

### `onscreen` — Place on Screen
Joint × Size + 0.5. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
onscreen:()=>TB('Place on Screen',{ins:[ci(1,'Joint','#000000'),fr(2,'Size',0.07,0,1)],outs:[co_(3,'Place')]},{m:{type:'math',p:{type:'color',op:'multiply'},label:'× Size'},a:{type:'math',p:{type:'color',op:'add',b:'#808080'},label:'From the middle'},h:{type:'number',p:{value:0.5}}},`I.i1>m.a I.i2>m.b m.value>a.a h.value>a.b a.value>O.o3`),
```

### `lightline` — Line of Light
The line behind the tip, drawn into a Feedback Zone that fades slowly, plus a blurred copy added on top. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
lightline:()=>TB('Line of Light',{ins:[ci(1,'Joint','#000000'),ci(2,'Speed','#000000'),ci(3,'Color','#ffffff'),fr(4,'Size',0.07,0,1),fr(5,'Wipe',0,0,1)],outs:[co_(6,'Color')]},{
  p:{type:'group',label:'Tip'},v:{type:'math',p:{type:'color',op:'multiply'},label:'Speed on screen'},l:{type:'group'},k:{type:'math',p:{op:'mix',a:0.9988,b:0.96},label:'How much stays'},f:{type:'group'},b:{type:'blur',p:{size:0.022,sizey:0.022},label:'Glow'},a:{type:'math',p:{type:'color',op:'add',fac:1.5},label:'Add glow'}},`
  I.i1>p.i1 I.i4>p.i2 I.i2>v.a I.i4>v.b p.o3>l.i1 v.value>l.i2 I.i5>k.fac I.i3>f.i1 l.o4>f.i2 k.value>f.i3 f.o4>b.color f.o4>a.a b.color>a.b a.value>O.o6`,[['p','F:onscreen'],['l','F:tipline'],['f','F:paint']]),
```

### `tipline` — Line It Draws
Remembers the place and speed of the last frame and draws the piece in between. Inside Line of Light.

Written with `TB`:
```js
tipline:()=>TB('Line It Draws',{ins:[ci(1,'Place','#808080'),ci(2,'Speed','#000000'),fr(3,'Thickness',0.0021,0,0.1,{curve:2})],outs:[fo(4,'Factor')]},{
  Z:{type:'fstart',items:zi(['Last place','col'],['Last speed','col']),pair:'E'},h:op('divide',{b:3},'A third of the way'),a:{type:'group',label:'Leaving'},b:{type:'group',label:'Arriving'},s:{type:'group'},E:{type:'fend',pair:'Z'},n:op('multiply',{b:-1})},`
  I.i1>Z.i1 I.i2>Z.i2 I.i1>E.n1 I.i2>E.n2 Z.dt>h.a h.value>n.a Z.v1>a.i1 Z.v2>a.i2 h.value>a.i3 I.i1>b.i1 I.i2>b.i2 n.value>b.i3 Z.v1>s.i1 a.o4>s.i2 b.o4>s.i3 I.i1>s.i4 I.i3>s.i5 s.o6>O.o4`,[['a','F:ahead'],['b','F:ahead'],['s','F:stroke']]),
```

### `ahead` — Ahead
Inside Line It Draws.

Written with `TB`:
```js
ahead:()=>TB('Ahead',{ins:[ci(1,'Place','#808080'),ci(2,'Speed','#000000'),fr(3,'Time',0,-1,1)],outs:[co_(4,'Place')]},{m:{type:'math',p:{type:'color',op:'multiply'},label:'Speed × time'},a:{type:'math',p:{type:'color',op:'add'},label:''}},`I.i2>m.a I.i3>m.b I.i1>a.a m.value>a.b a.value>O.o4`),
```

### `stroke` — Smooth Stroke
A Bézier curve through four points as a Curve Zone. The speeds at both ends set the middle points, so fast movement gives a smooth line instead of corners. Inside Line It Draws.

Written with `TB`:
```js
stroke:()=>TB('Smooth Stroke',{ins:[ci(1,'From','#808080'),ci(2,'Leaving toward','#808080'),ci(3,'Arriving from','#808080'),ci(4,'To','#808080'),fr(5,'Thickness',0.0021,0,0.1,{curve:2})],outs:[fo(6,'Factor')]},{
  Z:{type:'cstart',p:{from:0,to:1,pts:14},pair:'E'},a:{type:'math',p:{type:'color',op:'mix'},label:''},b:{type:'math',p:{type:'color',op:'mix'},label:''},d:{type:'math',p:{type:'color',op:'mix'},label:''},e:{type:'math',p:{type:'color',op:'mix'},label:''},f:{type:'math',p:{type:'color',op:'mix'},label:''},g:{type:'math',p:{type:'color',op:'mix'},label:'Point on the curve'},x:{type:'sepcol',p:{mode:'rgb'}},E:{type:'cend',p:{soft:0.0008},pair:'Z'}},`
  I.i1>a.a I.i2>a.b I.i2>b.a I.i3>b.b I.i3>d.a I.i4>d.b a.value>e.a b.value>e.b b.value>f.a d.value>f.b e.value>g.a f.value>g.b Z.t>a.fac Z.t>b.fac Z.t>d.fac Z.t>e.fac Z.t>f.fac Z.t>g.fac g.value>x.color x.r>E.x x.g>E.y I.i5>E.th E.fac>O.o6`),
```

### `paint` — Fading Paint
New paint replaces old paint only where it is brighter, so the pieces of a line join without dots. Inside Line of Light and Veil.

Written with `TB`:
```js
paint:()=>TB('Fading Paint',{ins:[ci(1,'Color','#ffffff'),fr(2,'Factor',0,0,1),fr(3,'Keep',0.997,0,1)],outs:[co_(4,'Color')]},{
  Z:{type:'fstart',items:zi(['Paint','col']),pair:'E'},f:{type:'math',p:{type:'color',op:'multiply'},label:'Fades slowly'},n:{type:'math',p:{type:'color',op:'multiply'},label:'New paint'},m:{type:'math',p:{type:'color',op:'maximum'},label:'The brighter one'},E:{type:'fend',pair:'Z'}},`
  Z.v1>f.a I.i3>f.b I.i1>n.a I.i2>n.b f.value>m.a n.value>m.b m.value>E.n1 E.v1>O.o4`),
```

### `veil` — Veil
The area the last arm passes over, fading quickly. Used by the Falling Pendulum example, not in the Add menu.

Written with `TB`:
```js
veil:()=>TB('Veil',{ins:[ci(1,'Joint','#000000'),ci(2,'Tip','#000000'),ci(3,'Color','#ffffff'),fr(4,'Size',0.07,0,1),fr(5,'Strength',0.2,0,1),fr(6,'Keep',0.965,0,1)],outs:[co_(7,'Color')]},{
  p:{type:'group',label:'Joint before the tip'},q:{type:'group',label:'Tip'},s:{type:'group'},m:op('multiply',{},'See-through'),f:{type:'group'}},`
  I.i1>p.i1 I.i4>p.i2 I.i2>q.i1 I.i4>q.i2 p.o3>s.i1 q.o3>s.i2 s.o3>m.a I.i5>m.b I.i3>f.i1 m.value>f.i2 I.i6>f.i3 f.o4>O.o7`,[['p','F:onscreen'],['q','F:onscreen'],['s','F:sweep'],['f','F:paint']]),
```

### `sweep` — Area It Sweeps
A filled Curve Zone with four corners: both ends of the arm now and one frame ago. Inside Veil.

Written with `TB`:
```js
sweep:()=>TB('Area It Sweeps',{ins:[ci(1,'One end','#808080'),ci(2,'Other end','#808080')],outs:[fo(3,'Factor')]},{
  Z:{type:'fstart',items:zi(['One end before','col'],['Other end before','col']),pair:'E'},E:{type:'fend',pair:'Z'},C:{type:'cstart',p:{from:0,to:3,pts:3},pair:'D'},i:{type:'idxsw',p:{type:'color'},items:[1,2,3,4].map(id=>({id})),label:'Four corners'},x:{type:'sepcol',p:{mode:'rgb'}},D:{type:'cend',p:{draw:'filled',soft:0.0001},pair:'C'}},`
  I.i1>Z.i1 I.i2>Z.i2 I.i1>E.n1 I.i2>E.n2 C.t>i.index Z.v1>i.i1 Z.v2>i.i2 I.i2>i.i3 I.i1>i.i4 i.out>x.color x.r>D.x x.g>D.y D.fac>O.o3`),
```

## D. Examples (main menu → Examples)

The top level of each example. Positions are left out because the automatic layout sets them.

### `synth` — Keyboard Synth
"Two detuned saws and a sub through a filter envelope. Every note sends out a colored ripple."

- Shown as background: #35
- #1 `keyboard` {"oct":4,"glide":0.03}
- #2 `osc` {"wave":"sawtooth","detune":-7}
- #3 `osc` {"wave":"sawtooth","detune":7}
- #4 `math` {"op":"divide","b":2}
- #5 `osc` “Sub oscillator” {"wave":"square"}
- #6 `math` {"op":"add"}
- #7 `math` {"op":"multiply","b":0.6}
- #8 `math` {"op":"add"}
- #9 `env` {"attack":0.005,"decay":0.35,"sustain":0.55,"release":0.6}
- #10 `math` {"op":"multiply","b":3800}
- #11 `math` {"op":"add","b":280}
- #12 `filter` {"type":"lowpass","q":3.5}
- #13 `math` {"op":"multiply"}
- #14 `group` “Echo” = template `delay` {"i2":0.36,"i3":0.42,"i4":0.28}
- #15 `reverb` {"size":3.5,"mix":0.3}
- #16 `scope` {"mode":"spectrum"}
- #17 `output` {"vol":0.35}
- #18 `coords`
- #19 `math` {"op":"multiply","b":0.07}
- #20 `math` {"op":"add","b":0.03}
- #21 `math` {"op":"subtract"}
- #22 `math` {"op":"absolute"}
- #23 `math` {"op":"add","b":0.004}
- #24 `math` {"op":"divide","a":0.004}
- #25 `math` {"op":"multiply"}
- #26 `math` {"op":"add","b":0.12}
- #27 `math` {"op":"divide","b":12}
- #28 `math` {"op":"fraction"}
- #29 `combcol` {"mode":"hsv","g":0.75}
- #30 `fstart` items [{"id":1,"name":"Image","k":"col"}] pair #34
- #31 `group` “Transform” = template `transform` {"i4":1.2,"i5":1.035,"i7":1.035}
- #32 `math` {"type":"color","op":"mix","a":"#000000","fac":0.93}
- #33 `math` {"type":"color","op":"maximum","fac":1}
- #34 `fend` pair #30
- #35 `imgout`
- #89 `reroute`
- #90 `reroute`
- #91 `reroute`
- #92 `reroute`
- #93 `reroute`
- Links: #1.freq→#2.freq, #1.freq→#3.freq, #1.freq→#4.a, #4.value→#5.freq, #2.out→#6.a, #3.out→#6.b, #5.out→#7.a, #89.out→#8.a, #7.value→#8.b, #1.gate→#9.gate, #9.value→#10.a, #10.value→#11.a, #8.value→#12.in, #11.value→#12.cutoff, #12.out→#13.a, #90.out→#13.b, #13.value→#14.i1, #14.o5→#15.in, #15.out→#16.in, #16.out→#17.in, #9.value→#19.a, #19.value→#20.a, #18.d→#21.a, #20.value→#21.b, #21.value→#22.a, #22.value→#23.a, #23.value→#24.b, #24.value→#25.a, #9.value→#26.a, #91.out→#25.b, #1.note→#27.a, #27.value→#28.a, #92.out→#29.r, #25.value→#29.b, #30.v1→#31.i1, #31.o6→#32.b, #93.out→#33.a, #29.color→#33.b, #33.value→#34.n1, #34.v1→#35.color, #6.value→#89.in, #9.value→#90.in, #26.value→#91.in, #28.value→#92.in, #32.value→#93.in

### `vocoder` — Vocoder
"A voice shapes a synth, so its chords seem to talk. Both are split into bands of pitch, and each band of the synth is as loud as the same band of the voice."

A Repeat Zone runs once per band, 18 times. Each time it filters the voice and the synth around one pitch, multiplies the synth by the Level of the voice, adds that to the sound so far and moves on to a pitch 1.25 times higher. The bit of noise in the synth gives s and t something to sound with.

```js
vocoder:()=>EB({sf:{type:'sfile',fr:'Voice',snd:'asknot'},mi:{type:'mic',fr:'Voice'},vo:{...MSW(0,0,['Recording','Microphone']),fr:'Voice'},
  ch:{type:'roll',fr:'Synth',p:{bpm:30,steps:4,spb:1},items:[[],[[3,1]],[[1,1]],[[0,1],[2,1]],[[3,1]],[[0,1],[1,1],[2,1]],[[3,1]],[[0,1],[1,1]],[[2,1],[3,1]],[[1,1]],[[0,1]],[],[[2,1]],[[3,1]],[[0,1]]].map(on=>({on}))},qu:{type:'quant',fr:'Synth',p:{scale:'minor',root:'A',oct:2,range:2}},os:{type:'osc',fr:'Synth',p:{wave:'sawtooth'}},no:{type:'noise',fr:'Synth',p:{level:0.1}},sy:{...op('add'),fr:'Synth',alt:['a']},
  S:{type:'rstart',fr:'Bands',p:{iters:18,i2:120},items:zi(['Sound'],['Pitch']),pair:'E'},E:{type:'rend',fr:'Bands',pair:'S'},fv:{type:'filter',fr:'Bands',p:{type:'bandpass',q:6},label:'Voice band'},le:{type:'T:level',fr:'Bands',p:{i2:0.02}},fs:{type:'filter',fr:'Bands',p:{type:'bandpass',q:6},label:'Synth band'},mu:{...op('multiply',{},'Shape synth'),fr:'Bands'},ad:{...op('add'),fr:'Bands'},nx:{...op('multiply',{b:1.25},'Next pitch'),fr:'Bands'},
  ho:{type:'T:chorus'},co:{type:'T:compressor',p:{i5:3}},out:{type:'output'}},`
  sf.out>vo.i1 mi.out>vo.i2 ch.row>qu.value qu.freq>os.freq os.out>sy.a no.out>sy.b vo.out>fv.in S.v2>fv.cutoff fv.out>le.i1 sy.value>fs.in S.v2>fs.cutoff fs.out>mu.a le.o3>mu.b S.v1>ad.a mu.value>ad.b ad.value>E.n1 S.v2>nx.a nx.value>E.n2 E.v1>ho.i1 ho.o5>co.i1 co.o7>out.in`),
```

### `drums` — Drum Loop
"A Piano Roll holds the beat and a Timeline turns each drum on and off over four bars. A buzzing bass gets quieter on every kick, and everything is crunched together at the end."

```js
drums:()=>{const g=EB({tl:{type:'roll',fr:'Drums',p:{bpm:80},items:[[0,7],[4,12],[2,6,9],[0,7,13]].map(on=>({on:on.map(s=>[s,.5])}))},
  so:{type:'timeline',fr:'Drums',p:{len:12,play:'repeat'},items:[{id:1,name:'Kick',m:'constant',pts:[[0,1],[0.0625,0],[0.5,1]]},{id:2,name:'Snare',m:'constant',pts:[[0,1]]},{id:3,name:'Hi-hat',m:'constant',pts:[[0,1]]},{id:4,name:'Clap',m:'constant',pts:[[0,0],[0.375,1],[0.9375,0]]}],nw:440},
  hi:{...op('multiply'),fr:'Drums'},ea:{type:'number',fr:'Drums',picks:[1,2,3,4]},
  k:{type:'T:drum',fr:'Drums',p:{i1:'Kick'}},s:{type:'T:drum',fr:'Drums',p:{i1:'Snare'}},h:{type:'T:drum',fr:'Drums',p:{i1:'Hi-hat'}},c:{type:'T:drum',fr:'Drums',p:{i1:'Clap',i3:3,i4:0.94,i5:0.3}},
  tu:{type:'timeline',fr:'Bass',p:{len:12,play:'repeat'},items:[{id:1,name:'Pitch',m:'ease',pts:[[0,0.898],[0.079,0.858],[0.129,0.94],[0.169,0.661],[0.332,0.645],[0.5,0.793],[0.5,0.882],[0.583,0.834],[0.628,0.923],[0.666,0.66],[0.834,0.568],[1,0.433]]}],nw:440},
  qu:{type:'quant',fr:'Bass',p:{scale:'pentatonic',root:'B',oct:3,range:2}},no:{type:'osc',fr:'Bass',p:{wave:'triangle'}},bu:{type:'osc',fr:'Bass',p:{wave:'square',freq:7.82,amt:2446}},
  en:{type:'env',fr:'Bass',p:{attack:0.01,decay:0.2,sustain:0.6,release:0.4}},du:{type:'T:maprange',fr:'Bass',p:{i4:0.05,i5:0}},ba:{...op('multiply'),fr:'Bass'},
  mx:{...op('add'),alt:['a'],fr:'Crunch'},lo:{...op('multiply',{b:4.32}),fr:'Crunch'},sq:{...op('less than',{b:0.0129}),fr:'Crunch'},cr:{...op('mix',{fac:0.5}),fr:'Crunch'},
  sp:{type:'scope',p:{mode:'spectrum'}},out:{type:'output',p:{vol:0.5}}},`
  tl.gate>hi.a so.v1>hi.b so.v2>hi.b so.v3>hi.b so.v4>hi.b hi.value>ea.value ea.v1>k.i2 ea.v2>s.i2 ea.v3>h.i2 ea.v4>c.i2
  tu.v1>qu.value qu.freq>no.freq no.out>bu.fm ea.v1>en.gate en.value>du.i1 bu.out>ba.a du.o6>ba.b
  k.o6>mx.a s.o6>mx.a h.o6>mx.a c.o6>mx.a ba.value>mx.a mx.value>lo.a lo.value>cr.a lo.value>sq.a sq.value>cr.b cr.value>sp.in sp.out>out.in`);
  /* the clap is one hit: the two delays that repeat it are muted */
  const clap=g.nodes.find(n=>n.base==='Drum'&&n.p.i1==='Clap');for(const n of g.nodes)if(n.g===clap.id&&n.type==='delayline')n.mute=1;
  /* the bass goes above the wires from the drums */
  const b=g.nodes.find(n=>n.label==='Bass'),up=g.nodes.filter(n=>n.g==null&&n.x>=b.x&&n.x<b.x+b.fw&&n.y>=b.y&&n.y<b.y+b.fh);for(const n of up)n.y-=300;return g},
```

### `gen` — Generative Music
"One Random gives three wires a number each, and they play as a chord from a pentatonic scale, echoing over a low drone. Every note lights a glow in its own color."

- Shown as background: #18
- #1 `random` {"rate":2}, its output an endless diamond (`each`)
- #2 `quant` {"scale":"pentatonic","root":"G","oct":3,"range":2}
- #3 `osc` {"wave":"triangle"}
- #4 `math` {"op":"minimum","b":0.7}: cuts off the tops of the wave
- #5 `group` “Echo” = template `delay` {"i2":0.375,"i3":0.45,"i4":0.35}
- #6 `osc` “Low tone” {"wave":"sine","freq":98}
- #7 `math` {"op":"multiply","b":0.25}
- #8 `math` {"op":"add"}
- #9 `reverb` {"size":3,"mix":0.3}
- #10 `output` {"vol":0.25}
- #11 `group` “Place” = template `maprange` {"i2":55,"i3":79,"i4":0.12,"i5":0.88}
- #12 `group` “Shape” = template `shape` {"i4":0.05,"i8":0.2}
- #13 `math` {"op":"divide","b":12}
- #14 `math` {"op":"fraction"}
- #15 `combcol` {"mode":"hsv","g":0.7,"b":0.8}
- #16 `math` “Glows” {"type":"color","op":"multiply"}
- #17 `math` “All glows” {"type":"color","op":"add"}, A as a bar
- #18 `imgout`
- Links: #1.value→#2.value three times (each wire its own number), #2.freq→#3.freq, #3.out→#4.a, #4.value→#5.i1, #6.out→#7.a, #5.o5→#8.a, #7.value→#8.b, #8.value→#9.in, #9.out→#10.in, #2.note→#11.i1, #11.o6→#12.i2, #2.note→#13.a, #13.value→#14.a, #14.value→#15.r, #15.color→#16.a, #12.o9→#16.b, #16.value→#17.a, #17.value→#18.color. The tidy layout adds dots on two long wires.

### `hands` — Hand Theremin
"An AI model finds your hands in the camera picture. Each hand plays a note: left and right changes the pitch, up and down the loudness."

The hands come from Computer Vision.

Written with `EB` (Appendix F):

```js
hands:()=>EB({cam:{type:'camera'},vi:{type:'T:vision'},
  qu:{type:'quant',p:{scale:'pentatonic',root:'A',oct:3,range:2}},os:{type:'osc',p:{wave:'triangle'}},en:{type:'env',p:{attack:0.15,decay:0.1,sustain:1,release:0.5}},lo:op('multiply'),so:op('multiply'),rv:{type:'reverb',p:{size:3,mix:0.35}},out:{type:'output',p:{vol:0.4}},
  sh:{type:'T:shape',p:{i4:0.05,i8:0.12}},gl:op('multiply'),al:{...op('add'),alt:['a']},mx:{type:'math',p:{type:'color',op:'add',b:'#ffb03a'},label:'Glow'},im:{type:'imgout'}},`
  cam.color>vi.i1 vi.o5>qu.value qu.freq>os.freq vi.o4>en.gate en.value>lo.a vi.o6>lo.b os.out>so.a lo.value>so.b so.value>rv.in rv.out>out.in
  vi.o5>sh.i2 vi.o6>sh.i3 sh.o9>gl.a vi.o4>gl.b gl.value>al.a al.value>mx.fac cam.color>mx.a mx.value>im.color`,'im'),

```

### `paint` — Living Painting
"An AI model repaints the camera picture in bold brush strokes. Slow chords play, and the louder they get, the more of the painting shows."

AI Model runs Rain Princess, a Fast Neural Style model from the ONNX Model Zoo (Apache 2.0), on the camera picture. Piano Roll plays four slow chords through one Oscillator. Loudness of Audio Analyzer, read before the Reverb, is the Factor between the camera picture and the painting. It goes from about 0.2 between chords to 1.

```js
paint:()=>EB({cam:{type:'camera'},ai:AIPRE['Rain Princess'].n(),
  ro:{type:'roll',p:{bpm:75,steps:32},items:[[[0,5],[8,5]],[[16,5],[24,5]],[[0,5]],[[8,5],[16,5]],[[0,5],[24,5]],[[8,5],[16,5],[24,5]]].map(on=>({on}))},qu:{type:'quant',p:{scale:'minor pentatonic',root:'D',oct:3,range:1}},
  os:{type:'osc',p:{wave:'sawtooth'}},en:{type:'env',p:{attack:0.5,decay:0.3,sustain:0.8,release:0.9}},ch:op('multiply'),fi:{type:'filter',p:{type:'lowpass',cutoff:900}},rv:{type:'reverb',p:{size:3,mix:0.35}},out:{type:'output',p:{vol:0.3}},
  an:{type:'T:analyzer',p:{i2:1.5}},mx:{type:'math',p:{type:'color',op:'mix'}},im:{type:'imgout'}},`
  cam.color>ai.i1 ro.row>qu.value qu.freq>os.freq ro.gate>en.gate os.out>ch.a en.value>ch.b ch.value>fi.in fi.out>rv.in rv.out>out.in
  fi.out>an.i1 an.o6>mx.fac cam.color>mx.a ai.v1>mx.b mx.value>im.color`,'im'),
```

### `neon` — Neon Drawing
"Draw glowing strokes and an AI model turns them into a flower, over and over while you draw. Change its words to get something else."

A Feedback Zone holds the drawing and where the mouse was a frame ago. The group Stroke adds a glowing piece of line from there to where the mouse is now, in a color that slowly changes. AI Model makes a picture from the drawing with Stable Diffusion, and Smooth fades from one picture to the next. While the button is held, the drawing itself is added on top, so the stroke is there before the next picture is. R clears the drawing.

```js
neon:()=>EB({m:{type:'mouse'},t:{type:'time',p:{speed:0.08},label:'Color changes'},fr:op('fraction'),rp:{type:'ramp',stops:[{p:0,c:'#19e01f'},{p:0.3,c:'#c8f01a'},{p:0.5,c:'#ffe21a'},{p:0.75,c:'#ff5a8a'},{p:1,c:'#19e01f'}]},
  Z:{type:'fstart',items:[{id:1,name:'Drawing',k:'col'},{id:2,name:'X',k:'flt'},{id:3,name:'Y',k:'flt'},{id:4,name:'Button',k:'flt'}],pair:'E'},br:{type:'T:drawline'},mx:{type:'math',p:{type:'color',op:'mix'},label:'Draw'},E:{type:'fend',pair:'Z'},
  ai:{type:'aisd',url:SDURL,txt:'glowing neon flower, translucent petals, black background'},sm:{type:'T:smooth',p:{i2:0.25}},sh:{type:'T:smooth',p:{i2:0.3},label:'While you draw'},ad:{type:'math',p:{type:'color',op:'add'}},im:{type:'imgout'}},`
  t.t>fr.a fr.value>rp.fac rp.color>mx.b Z.v1>mx.a m.x>br.i1 m.y>br.i2 m.down>br.i3 Z.v2>br.i4 Z.v3>br.i5 Z.v4>br.i6 br.o8>mx.fac mx.value>E.n1 m.x>E.n2 m.y>E.n3 m.down>E.n4
  E.v1>ai.color ai.color>sm.i1 sm.o3>ad.a E.v1>ad.b m.down>sh.i1 sh.o3>ad.fac ad.value>im.color`,'im'),
```

### `julia` — Julia Morph
"A Julia set that morphs as its constant circles around the origin."

- Shown as background: #19
- #1 frame “Zoom” = template `zoom`, opened up {"i1":0,"i2":0,"i3":3.2}
- #2 `time`
- #3 `math` {"op":"multiply","b":0.13}
- #4 frame “C” = template `toxy`, opened up {"i1":0.7885,"i3":0,"i4":0}
- #5 `rstart` {"iters":110} items [{"id":1,"name":"X"},{"id":2,"name":"Y"},{"id":3,"name":"Count"}] pair #9
- #6 frame “Square + C” = template `zsq`, opened up
- #7 `math` “Still inside?” {"op":"less than","b":4}
- #8 `math` {"op":"add"}
- #9 `rend` pair #5
- #10 `math` {"op":"divide","b":110}
- #11 `math` {"op":"power","b":0.3}
- #12 `math` {"op":"multiply","b":2.5}
- #13 `math` {"op":"multiply","b":0.04}
- #14 `math` {"op":"add"}
- #15 `math` {"op":"fraction"}
- #16 `combcol` {"mode":"hsv","g":0.75}
- #17 `math` {"op":"greater than","b":0.999}
- #18 `math` {"type":"color","op":"mix","b":"#000000"}
- #19 `imgout`
- #64 `reroute`
- #65 `reroute`
- #66 `reroute`
- #67 `reroute`
- #68 `reroute`
- #69 `reroute`
- #70 `reroute`
- #71 `reroute`
- #72 `reroute`
- Links: #1.o4→#5.i1, #1.o5→#5.i2, #2.t→#3.a, #3.value→#4.i2, #64.out→#6.i1, #65.out→#6.i2, #4.o5→#6.i3, #4.o6→#6.i4, #6.o7→#7.a, #67.out→#8.a, #7.value→#8.b, #6.o5→#9.n1, #6.o6→#9.n2, #8.value→#9.n3, #9.v3→#10.a, #10.value→#11.a, #11.value→#12.a, #2.t→#13.a, #12.value→#14.a, #70.out→#14.b, #14.value→#15.a, #15.value→#16.r, #68.out→#16.b, #10.value→#17.a, #16.color→#18.a, #72.out→#18.fac, #18.value→#19.color, #5.v1→#64.in, #5.v2→#65.in, #5.v3→#66.in, #66.out→#67.in, #11.value→#68.in, #13.value→#69.in, #69.out→#70.in, #17.value→#71.in, #71.out→#72.in

### `mandel` — Mandelbrot Zoom
"Dives from the whole Mandelbrot set into a spiral that never ends."

It is the Mandelbrot Fractal group with a moving Size. The center is the spot −0.571819545989996, 0.540989052626748. The nearer you get to it, the more exactly the picture repeats: 11.7819 times smaller, it is the same picture without any turning, and every pixel escapes 39 steps later. So Size gets 11.7819 times smaller every 9 seconds. After 5 of these `minimum(time, 5 + fraction(time))` goes over the last one again and again, which can't be seen, because the edges move by about one pixel at the border of the screen and less inside. Factor² × 6 is the count ÷ 39, since Iterations is 234 = 6 × 39, so the colors repeat every 39 steps too.

```js
mandel:()=>EB({t:{type:'time',p:{speed:0.11}},lo:op('fraction'),de:op('add',{b:5}),st:op('minimum',{},'Steps down'),pw:op('power',{a:0.084876}),sz:op('multiply',{b:3},'Size'),m:{type:'T:mandel',p:{i1:-0.571819545989996,i2:0.540989052626748,i6:234}},
  sq:op('power',{b:2}),u:op('multiply',{b:6},'Color bands'),f:op('fraction'),r:{type:'ramp',stops:[{p:0,c:'#06041a'},{p:0.25,c:'#1b4b9b'},{p:0.5,c:'#e9f6ff'},{p:0.72,c:'#ffae35'},{p:0.88,c:'#7a1f2b'},{p:1,c:'#06041a'}]},img:{type:'imgout'}},`
  t.t>lo.a lo.value>de.a t.t>st.a de.value>st.b st.value>pw.b pw.value>sz.a sz.value>m.i3 m.o5>sq.a sq.value>u.a u.value>f.a f.value>r.fac r.color>img.color`,'img'),
```

### `spectro` — Spectrogram
"A piano is turned into a picture of its pitches, blurred sideways so the notes run together, and turned back into sound."

- #1 `keyboard` {"oct":4}
- #2 `group` “Piano” = template `piano`
- #3 `s2i` {"len":6}
- #4 `group` “Hold” = template `hold`
- #5 `blur` {"size":0.2,"sizey":0}
- #6 `i2s` {"pos":0.95}
- #7 `output` {"vol":1}
- #8 `imgout` “Before”
- #9 `imgout` “After”
- Links: #1.freq→#2.i1, #1.gate→#2.i2, #2.o9→#3.in, #3.color→#4.i1, #4.o3→#5.color, #5.color→#6.color, #6.out→#7.in, #4.o3→#8.color, #5.color→#9.color

### `melt` — Melting Clouds
"Glowing clouds that melt into long streaks. Pixel Sort lines up the pixels of every column from dark to bright."

```js
melt:()=>EB({t:{type:'time',p:{speed:0.05}},n:{type:'noisetex',p:{scale:3,detail:4}},r:{type:'ramp',stops:[{p:0,c:'#0b0a24'},{p:0.35,c:'#3a1c71'},{p:0.5,c:'#d7385e'},{p:0.62,c:'#ff8c42'},{p:0.75,c:'#ffe29a'},{p:1,c:'#7fd8ff'}]},p:{type:'T:pixsort',p:{i1:'down',i2:0.2,i3:0.75}},img:{type:'imgout'}},`
  t.t>n.w n.fac>r.fac r.color>p.i4 p.o5>img.color`,'img'),
```

### `rd` — Reaction Diffusion
"Blur and Sharpen in a Feedback Zone grow the camera picture into maze-like Turing patterns. Movement stirs them up."

- Not shown as background. Node positions are set by hand instead of by Tidy.
- #1 `camera`
- #2 `fstart` {"steps":1} items [{"id":1,"name":"Color","k":"col"}] pair #7
- #3 `blur` {"size":0.01,"sizey":0.01}
- #4 `sharpen` {"amount":3.63,"size":0.013}
- #5 `group` “Movement” = template `movement` {"i2":0.095,"i3":0.219}
- #6 `math` {"type":"color","op":"add"}
- #7 `fend` pair #2
- #8 `ramp` stops [{"p":0,"c":"#440154"},{"p":0.125,"c":"#472d7b"},{"p":0.25,"c":"#3b528b"},{"p":0.375,"c":"#2c728e"},{"p":0.5,"c":"#21918c"},{"p":0.625,"c":"#28ae80"},{"p":0.75,"c":"#5ec962"},{"p":0.875,"c":"#addc30"},{"p":1,"c":"#fde725"}] (the Viridis preset)
- #9 `imgout`
- #10 `imgout`
- Links: #1.color→#2.i1, #2.v1→#3.color, #3.color→#4.color, #1.color→#5.i1, #5.o4→#6.fac, #4.color→#6.a, #1.color→#6.b, #6.value→#7.n1, #7.v1→#8.fac, #8.color→#9.color, #5.o4→#10.color

### `hole` — Black Hole
"Light bending around a black hole. Each pixel follows a ray of light, and gravity turns it a little at every step."

Colors carry positions and directions here: red is X, green is Y, blue is Z. A Repeat Zone moves each ray 70 steps and carries four of them: Position, Direction, First hit and Second hit. After it, the sky is read in the bent direction, the two disk hits are laid over it, and a wide Blur adds the glow. The zone depends only on settings that stay put, so it is drawn once and kept (7.3). Only the gas and the sky are worked out every frame. Groups `raycam`, `bend`, `crossing`, `firsttwo`, `hotdisk`, `nightsky` and `skylook` are in Appendix C.

Written with `EB` (Appendix F):
```js
hole:()=>EB({cam:{type:'T:raycam'},Z:{type:'rstart',p:{iters:70},items:[{id:1,name:'Position',k:'col'},{id:2,name:'Direction',k:'col'},{id:3,name:'First hit',k:'col'},{id:4,name:'Second hit',k:'col'}],pair:'E'},b:{type:'T:bend'},h:{type:'T:crossing'},k:{type:'T:firsttwo'},E:{type:'rend',pair:'Z'},
  sky:{type:'T:nightsky'},look:{type:'T:skylook'},d2:{type:'T:hotdisk',label:'Second hit'},d1:{type:'T:hotdisk',label:'First hit'},m2:{type:'math',p:{type:'color',op:'mix'},label:'Second in front of sky'},m1:{type:'math',p:{type:'color',op:'mix'},label:'First in front'},gl:{type:'blur',p:{size:0.05,sizey:0.05},label:'Glow'},o:{type:'math',p:{type:'color',op:'add',fac:0.5},label:'Add glow'},img:{type:'imgout'}},`
  cam.o4>Z.i1 cam.o5>Z.i2 Z.v1>b.i1 Z.v2>b.i2 cam.o6>b.i3 Z.v1>h.i1 b.o6>h.i2 b.o7>h.i3 Z.v3>k.i1 Z.v4>k.i2 h.o6>k.i3 b.o6>E.n1 b.o7>E.n2 k.o4>E.n3 k.o5>E.n4
  sky.o3>look.i1 E.v1>look.i2 E.v2>look.i3 E.v4>d2.i1 E.v3>d1.i1 look.o5>m2.a d2.o7>m2.b d2.o8>m2.fac m2.value>m1.a d1.o7>m1.b d1.o8>m1.fac m1.value>gl.color m1.value>o.a gl.color>o.b o.value>img.color`,'img'),
```

### `pendulum` — Falling Pendulum
"Four arms stacked straight up tip over and swing. The tip traces a glowing line. Hold the mouse button to pull the tip."

One round takes 60 seconds. Once the stack is let go, its energy stays within about 0.3%, so it keeps swinging at full strength. The groups are in Appendix C.

Written with `EB` (Appendix F):
```js
pendulum:()=>EB({m:{type:'mouse'},sz:{type:'number',p:{value:0.07},label:'Size'},h:{type:'F:handat'},r:{type:'F:rounds'},st:{type:'T:fallstack'},t:{type:'time',p:{speed:0.035},label:'Color changes'},fr:op('fraction'),rp:{type:'ramp',stops:[{p:0,c:'#ff4f8b'},{p:.17,c:'#ff8a4c'},{p:.33,c:'#ffd86b'},{p:.5,c:'#45e6c4'},{p:.67,c:'#3b8dff'},{p:.84,c:'#9a5cff'},{p:1,c:'#ff4f8b'}]},
  ve:{type:'T:veil'},ln:{type:'T:lightline'},dr:{type:'T:drawstack'},a:{type:'math',p:{type:'color',op:'add',fac:1},label:'Line over veil'},o:{type:'math',p:{type:'color',op:'mix',b:'#fbf7ef'},label:'Arms on top'},img:{type:'imgout'}},`
  m.x>h.i1 m.y>h.i2 sz.value>h.i3 h.o4>st.i4 m.down>st.i5 r.o4>st.i3 r.o5>st.i2 t.t>fr.a fr.value>rp.fac st.o8>ve.i1 st.o9>ve.i2 rp.color>ve.i3 sz.value>ve.i4 st.o9>ln.i1 st.o10>ln.i2 rp.color>ln.i3 sz.value>ln.i4 r.o4>ln.i5
  st.o6>dr.i1 st.o7>dr.i2 st.o8>dr.i3 st.o9>dr.i4 sz.value>dr.i5 ln.o6>a.a ve.o7>a.b a.value>o.a dr.o8>o.fac o.value>img.color`,'img'),
```

### `ink` — Ink
"Ink that drifts and curls like a real liquid. Hold the mouse button and drag to pull it around."

A Feedback Zone keeps two values: Swirl, how fast each spot turns, and Ink, one smooth number per spot. Every frame Drag pulls the ink along with the mouse, and two Warps set to Around move both values with the flow. The Color Ramp comes after the zone, so the color bands stay sharp however long the ink has been mixed. Groups `flow`, `drag` and `drift` are in Appendix C.

Written with `EB` (Appendix F):
```js
ink:()=>EB({m:{type:'mouse'},nt:{type:'noisetex',p:{scale:4,detail:3,rough:0.55}},Z:{type:'fstart',items:zi(['Swirl'],['Ink']),pair:'E'},fl:{type:'F:flow'},dg:{type:'T:drag'},dr:{type:'F:drift'},
  ws:{type:'T:warp',p:{i5:'Around'},label:'Swirl flows'},wi:{type:'T:warp',p:{i5:'Around'},label:'Ink flows'},a:{...op('add'),items:[{id:1}]},k:op('multiply',{b:0.998},'Slow down'),fr:{type:'math',p:{op:'mix',fac:0.004},label:'Fresh ink'},E:{type:'fend',pair:'Z'},
  rp:{type:'ramp',stops:[{p:0.22,c:'#05030f'},{p:0.32,c:'#19c3c9'},{p:0.37,c:'#0b0820'},{p:0.43,c:'#3a1c8c'},{p:0.48,c:'#e0246a'},{p:0.52,c:'#ff9a3d'},{p:0.55,c:'#ffd09a'},{p:0.58,c:'#c2185b'},{p:0.64,c:'#12082e'},{p:0.7,c:'#1f7fd6'},{p:0.78,c:'#d8fff4'}]},em:{type:'T:emboss',p:{i2:0.03,i3:0.1}},img:{type:'imgout'}},`
  nt.fac>Z.i2 Z.v1>fl.i1 Z.v2>dg.i1 m.x>dg.i2 m.y>dg.i3 m.down>dg.i4 Z.dt>dg.i5 Z.dt>dr.i4 Z.v1>ws.i1 fl.o3>ws.i2 Z.dt>ws.i3 dg.o7>wi.i1 fl.o3>wi.i2 Z.dt>wi.i3
  ws.o4>a.a dg.o8>a.b dr.o5>a.i1 a.value>k.a k.value>E.n1 wi.o4>fr.a nt.fac>fr.b fr.value>E.n2 E.v2>rp.fac rp.color>em.i1 E.v2>em.i5 em.o4>img.color`,'img'),
```

### `swarm` — Swarm
"Glowing dots appear near the mouse and swarm after it. Hold the mouse button to push them apart."

- Shown as background: #3
- Node positions (x, y) are set by hand instead of by Tidy.
- #1 `pstart` {"count":41061,"layout":"scatter","cols":40,"bx":0.5,"by":0.5,"spread":1.2638746160766077,"where":"#ffffff","kick":0,"life":7.3084192171040145} pair #2 at (345, 677), unused sockets hidden
- #2 `pend` {"look":"glow","pic":"#ffffff","face":"upright","color":"#ffffff","size":0.003592904199273149,"hold":0,"drag":0,"side":0,"max":2.2650981711563163,"edge":"wrap","die":0.19194184922680413} pair #1 at (951, 527)
- #3 `imgout` {"color":"#808080"} at (1247, 245)
- #4 `mouse` at (-454, 465)
- #5 `group` “Swarm” = template `swarm` {"i2":0.5,"i3":0.5,"i4":0.8693229989387927,"i5":0.35,"i6":0.2,"i7":1.3691337241326322,"i8":1.2,"i9":0.7627020474137931} at (649, 435)
- #6 `ramp` {"interp":"linear","fac":0.5} stops [{"p":0,"c":"#000004"},{"p":0.125,"c":"#1d1147"},{"p":0.25,"c":"#51127c"},{"p":0.375,"c":"#832681"},{"p":0.5,"c":"#b73779"},{"p":0.625,"c":"#e75263"},{"p":0.75,"c":"#fc8961"},{"p":0.875,"c":"#fec488"},{"p":1,"c":"#fcfdbf"}] at (629, 791)
- #7 `group` “Shape” = template `shape` {"i1":"Circle","i2":0.5,"i3":0.5,"i4":0.11409525423089881,"i5":5,"i6":0,"i7":0.03,"i8":0.009986421298979297} at (67, 633), unused sockets hidden
- #8 `group` “Smooth” = template `smooth` {"i1":0,"i2":0.2} at (-137, 688), collapsed
- #9 `group` “Smooth” = template `smooth` {"i1":0,"i2":0.2} at (-137, 624), collapsed
- #10 `number` {"value":2} at (-425, 663)
- #11 `env` {"gate":0,"attack":0.004162216941932363,"decay":0.10068196686033039,"sustain":0.6,"release":0.255829602432604} at (-48, 1007)
- #12 `number` {"value":0,"dec":3} at (222, 1007)
- #13 `group` “Map Range” = template `maprange` {"i1":0.5,"i2":0,"i3":1,"i4":0.2,"i5":1.7} at (561, 1248)
- Links: #1.m→#5.i1, #5.o10→#2.m, #4.x→#5.i2, #1.rnd→#6.fac, #6.color→#2.color, #2.color→#3.color, #7.o9→#1.where, #4.y→#8.i1, #8.o3→#7.i3, #4.x→#9.i1, #9.o3→#7.i2, #10.value→#8.i2, #10.value→#9.i2, #4.y→#5.i3, #4.down→#11.gate, #11.value→#12.value, #12.value→#13.i1, #13.o6→#5.i7

### `words` — Touch the Words
"Words made of thousands of dots. Sweep the mouse through them and they scatter, then find their way back."

- Shown as background: #11
- #1 `text` {"size":0.16,"font":"sans"}
- #2 `mouse`
- #3 `pstart` {"count":16000} pair #4
- #4 `pend` {"size":0.006,"max":2} pair #3
- #5 `pfollow` “Back to where it spawned” {"str":2,"speed":0.9,"ease":0.05}
- #6 `pfollow` “Away from the mouse” {"speed":-1.6,"str":0.7,"reach":0.16,"swirl":0.5}
- #7 `pwander` {"str":0.05}
- #8 `math` {"op":"multiply","b":0.5}
- #9 `math` {"op":"add","b":0.5}
- #10 `combcol` {"mode":"hsv","g":0.55,"b":0.5}
- #11 `imgout`
- Links: #1.color→#3.where, #3.m→#5.m, #3.hx→#5.x, #3.hy→#5.y, #5.m→#6.m, #2.x→#6.x, #2.y→#6.y, #6.m→#7.m, #7.m→#4.m, #3.hx→#8.a, #8.value→#9.a, #9.value→#10.r, #10.color→#4.color, #4.color→#11.color

### `cloth` — Cloth
"A sheet of tied dots hanging in the wind. Hold the mouse button to grab it and fling it around."

- Shown as background: #11
- #1 `mouse`
- #2 `pstart` {"count":2400,"layout":"grid","cols":60,"by":0.55,"spread":0.62} pair #3
- #3 `pend` {"look":"surface","max":4,"drag":0.5} pair #2
- #4 `psprings` {"str":0.85,"shape":0.15,"damp":0.35}
- #5 `ppush` “Gravity” {"y":-0.9}
- #6 `pwander` “Wind” {"str":0.25,"scale":2,"rate":0.5}
- #7 `math` {"op":"multiply","b":1.6}
- #8 `pfollow` “Grab while the button is down” {"speed":1.4,"reach":0.14,"ease":0.12}
- #9 `math` “Top row stays” {"op":"less than","b":0.01}
- #10 `group` “Checker Texture” = template `checker` {"i1":12,"i2":"#ff7a45","i3":"#ffd9a0"}
- #11 `imgout`
- #27 `reroute`
- #28 `reroute`
- #29 `reroute`
- Links: #2.m→#4.m, #4.m→#5.m, #5.m→#6.m, #6.m→#8.m, #8.m→#3.m, #1.x→#8.x, #27.out→#8.y, #1.down→#7.a, #28.out→#8.str, #2.row→#9.a, #29.out→#3.hold, #10.o4→#3.pic, #3.color→#11.color, #1.y→#27.in, #7.value→#28.in, #9.value→#29.in

### `talk` — Talking Piano
"A piano that speaks. Sound to Notes finds the loudest pitches in a recording of a voice, and the piano plays them."

- #1 `sfile` (sound `asknot`)
- #2 `filter` {"type":"highshelf","cutoff":1500,"gain":24}
- #3 `group` “Sound to Notes” = template `notes`
- #4 `keyboard` “Visualize” {"oct":2,"span":6}, 620 px wide
- #5 `group` “Piano” = template `piano` {"i4":1,"i6":0.06,"i8":0,"i11":0.15,"i10":0}
- #6 `output` {"vol":0.3}
- #7 `text` {"size":0.11}
- #8 `imgout` “What it says”
- Links: #1.out→#2.in, #2.out→#3.i1, #3.o5→#4.freq, #3.o6→#4.gate, #3.o7→#4.vel, #4.freq→#5.i1, #4.gate→#5.i2, #4.vel→#5.i3, #5.o9→#6.in, #7.color→#8.color

## E. Shared tables

### MATH (Math operations as GLSL)
```js
const MATH={add:'A+B',subtract:'A-B',multiply:'A*B',divide:'A/(abs(B)<1e-6?1e-6:B)',power:'(A==0.?(B==0.?1.:0.):pow(abs(A),B))',minimum:'min(A,B)',maximum:'max(A,B)',modulo:'mod(A,B)','less than':'(A<B?1.:0.)','greater than':'(A>B?1.:0.)',absolute:'abs(A)','square root':'sqrt(max(A,0.))',distance:'length(vec2(A,B))',floor:'floor(A)',fraction:'fract(A)',sine:'sin(A)',cosine:'cos(A)',arctan2:'atan(A,B)',logarithm:'log(max(A,1e-6))','hyperbolic tangent':'th(A)',round:'floor(A+.5)',ceiling:'ceil(A)',sign:'sign(A)',exponent:'exp(min(A,80.))',tangent:'tan(A)','clamp 0 to 1':'clamp(A,0.,1.)',smoothstep:'smoothstep(0.,1.,A)','ping-pong':'(abs(B)<1e-6?0.:abs(B)-abs(mod(A,2.*abs(B))-abs(B)))',mix:'B',difference:'abs(A-B)',screen:'1.-(1.-A)*(1.-B)',overlay:'(A<.5?2.*A*B:1.-2.*(1.-A)*(1.-B))','soft light':'(1.-2.*B)*A*A+2.*B*A','color dodge':'min(A/max(1.-B,1e-4),1.)','color burn':'1.-min((1.-A)/max(B,1e-4),1.)'};
```

### MOPS (the same operations for sound, in JS)
```js
const MOPS={'add':(a,b)=>a+b,'subtract':(a,b)=>a-b,'multiply':(a,b)=>a*b,'divide':(a,b)=>a/(Math.abs(b)<1e-6?1e-6:b),'power':(a,b)=>Math.pow(Math.abs(a),b),'minimum':(a,b)=>Math.min(a,b),'maximum':(a,b)=>Math.max(a,b),'modulo':(a,b)=>b?a-b*Math.floor(a/b):0,'less than':(a,b)=>a<b?1:0,'greater than':(a,b)=>a>b?1:0,'absolute':a=>Math.abs(a),'square root':a=>Math.sqrt(Math.max(a,0)),distance:(a,b)=>Math.hypot(a,b),'floor':a=>Math.floor(a),'fraction':a=>a-Math.floor(a),'sine':a=>Math.sin(a),'cosine':a=>Math.cos(a),'arctan2':(a,b)=>Math.atan2(a,b),'logarithm':a=>Math.log(Math.max(a,1e-6)),'hyperbolic tangent':a=>Math.tanh(a),round:a=>Math.floor(a+.5),ceiling:a=>Math.ceil(a),sign:a=>Math.sign(a),exponent:a=>Math.exp(Math.min(a,80)),tangent:a=>Math.tan(a),'clamp 0 to 1':a=>Math.min(1,Math.max(0,a)),smoothstep:a=>{const t=Math.min(1,Math.max(0,a));return t*t*(3-2*t)},'ping-pong':(a,b)=>{const p=Math.abs(b);return p<1e-6?0:p-Math.abs(a-2*p*Math.floor(a/(2*p))-p)},mix:(a,b)=>b,difference:(a,b)=>Math.abs(a-b),screen:(a,b)=>1-(1-a)*(1-b),overlay:(a,b)=>a<.5?2*a*b:1-2*(1-a)*(1-b),'soft light':(a,b)=>(1-2*b)*a*a+2*b*a,'color dodge':(a,b)=>Math.min(a/Math.max(1-b,1e-4),1),'color burn':(a,b)=>1-Math.min((1-a)/Math.max(b,1e-4),1)};
```

### SCALES (Quantize scales, in semitones)
```js
{
 "major": [0,2,4,5,7,9,11],
 "minor": [0,2,3,5,7,8,10],
 "pentatonic": [0,2,4,7,9],
 "minor pentatonic": [0,3,5,7,10],
 "blues": [0,3,5,6,7,10],
 "dorian": [0,2,3,5,7,9,10],
 "chromatic": [0,1,2,3,4,5,6,7,8,9,10,11]
}
```
### KEYMAP (computer keyboard → semitone)
```js
{
 "a": 0,
 "w": 1,
 "s": 2,
 "e": 3,
 "d": 4,
 "f": 5,
 "t": 6,
 "g": 7,
 "y": 8,
 "h": 9,
 "u": 10,
 "j": 11,
 "k": 12,
 "o": 13,
 "l": 14,
 "p": 15,
 ";": 16,
 "'": 17
}
```
### LIB (GLSL every image shader starts with)
```glsl
precision highp float;varying vec2 vUV;uniform float uTime;uniform float uDt;uniform float uAT;uniform vec3 uMouse;
float h3(vec3 p){p=fract(p*.3183099+.1);p*=17.;return fract(p.x*p.y*p.z*(p.x+p.y+p.z));}
float vn(vec3 x){vec3 i=floor(x),f=fract(x);f=f*f*(3.-2.*f);return mix(mix(mix(h3(i),h3(i+vec3(1,0,0)),f.x),mix(h3(i+vec3(0,1,0)),h3(i+vec3(1,1,0)),f.x),f.y),mix(mix(h3(i+vec3(0,0,1)),h3(i+vec3(1,0,1)),f.x),mix(h3(i+vec3(0,1,1)),h3(i+vec3(1,1,1)),f.x),f.y),f.z);}
float fbm(vec3 p,float oct,float r){float a=.5,s=0.,t=0.;for(int i=0;i<8;i++){if(float(i)>=oct)break;s+=a*vn(p);t+=a;a*=r;p=p*2.03+vec3(1.7,9.2,3.1);}return s/t;}
vec3 h33(vec3 p){return vec3(h3(p),h3(p+19.1),h3(p+47.7));}
vec4 vor(vec3 p){vec3 i=floor(p),f=fract(p);float d=9.;vec3 id=vec3(0.);for(int x=-1;x<=1;x++)for(int y=-1;y<=1;y++)for(int z=-1;z<=1;z++){vec3 g=vec3(float(x),float(y),float(z));float e=length(g+h33(i+g)-f);if(e<d){d=e;id=i+g;}}return vec4(d,h33(id+3.3));}
vec3 rgb2hsv(vec3 c){vec4 K=vec4(0.,-1./3.,2./3.,-1.);vec4 p=mix(vec4(c.bg,K.wz),vec4(c.gb,K.xy),step(c.b,c.g));vec4 q=mix(vec4(p.xyw,c.r),vec4(c.r,p.yzx),step(p.x,c.r));float d=q.x-min(q.w,q.y);return vec3(abs(q.z+(q.w-q.y)/(6.*d+1e-10)),d/(q.x+1e-10),q.x);}
vec3 hsv2rgb(vec3 c){vec3 p=abs(fract(c.xxx+vec3(1.,2./3.,1./3.))*6.-3.);return c.z*mix(vec3(1.),clamp(p-1.,0.,1.),c.y);}
float lum(vec3 c){return dot(c,vec3(.2126,.7152,.0722));}
void keep(inout vec4 a,inout vec4 b,float x){float s;if(x>=b.w)return;b.w=x;if(b.w<b.z){s=b.z;b.z=b.w;b.w=s;}if(b.z<b.y){s=b.y;b.y=b.z;b.z=s;}if(b.y<b.x){s=b.x;b.x=b.y;b.y=s;}if(b.x<a.w){s=a.w;a.w=b.x;b.x=s;}if(a.w<a.z){s=a.z;a.z=a.w;a.w=s;}if(a.z<a.y){s=a.y;a.y=a.z;a.z=s;}if(a.y<a.x){s=a.x;a.x=a.y;a.y=s;}}
float th(float x){x=clamp(x,-15.,15.);float e=exp(2.*x);return (e-1.)/(e+1.);}
/* one frame out of Delay's sheet: a = columns, rows, newest frame, how many; s = half a pixel of a frame */
vec3 past(sampler2D t,vec4 a,float s,vec2 p,float i){i=mod(a.z-i+a.w,a.w);return texture2D(t,(vec2(mod(i,a.x),floor(i/a.x))+clamp(p,s,1.-s))/a.xy).rgb;}
vec4 packF(float v){float s=v<0.?1.:0.;v=abs(v);if(v<1e-30)return vec4(0.);float e=floor(log2(v)),m=v/exp2(e);if(m>=2.){m*=.5;e+=1.;}if(m<1.){m*=2.;e-=1.;}m-=1.;e=clamp(e+127.,1.,254.);float a=floor(m*256.),r=m*256.-a,b=floor(r*256.),c=floor((r*256.-b)*128.);return vec4(e,a,b,c*2.+s)/255.;}

```
### SPECSRC (spectrogram AudioWorklet processors, loaded in front of MATHSRC)
```js
(()=>{/* sound <-> picture column. ROWS pitches from F0 to F1, evenly spaced in octaves; brightness = amplitude^GAM */
const ROWS=1024,F0=40,F1=16000,GAM=.5,FN=4096,HOP=1024,OCT=Math.log2(F1/F0);
class FFT{constructor(n){this.n=n;this.c=new Float32Array(n/2);this.s=new Float32Array(n/2);for(let i=0;i<n/2;i++){this.c[i]=Math.cos(2*Math.PI*i/n);this.s[i]=Math.sin(2*Math.PI*i/n)}this.r=new Uint32Array(n);const b=Math.log2(n);for(let i=0;i<n;i++){let x=i,y=0;for(let k=0;k<b;k++){y=y<<1|x&1;x>>=1}this.r[i]=y}}
 run(re,im,inv){const n=this.n,R=this.r;for(let i=0;i<n;i++){const j=R[i];if(j>i){let t=re[i];re[i]=re[j];re[j]=t;t=im[i];im[i]=im[j];im[j]=t}}
  for(let m=2;m<=n;m<<=1){const h=m>>1,st=n/m;for(let k=0;k<h;k++){const c=this.c[k*st],s=inv?this.s[k*st]:-this.s[k*st];for(let i=k;i<n;i+=m){const j=i+h,a=re[j]*c-im[j]*s,b=re[j]*s+im[j]*c;re[j]=re[i]-a;im[j]=im[i]-b;re[i]+=a;im[i]+=b}}}}}
const WIN=Float32Array.from({length:FN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/FN)),rowF=r=>F0*2**(OCT*(r+.5)/ROWS);
class Ear{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.buf=new Float32Array(FN);this.p=0;this.c=0;this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.m=new Float32Array(FN/2+1);
  this.lo=new Float32Array(ROWS);this.hi=new Float32Array(ROWS);for(let r=0;r<ROWS;r++){this.lo[r]=rowF(r-.5)*FN/sr;this.hi[r]=rowF(r+.5)*FN/sr}}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%FN;return++this.c>=HOP?(this.c=0,true):false}
 column(){const{re,im,m,buf,p}=this;for(let i=0;i<FN;i++){re[i]=buf[(p+i)%FN]*WIN[i];im[i]=0}this.f.run(re,im);for(let i=0;i<=FN/2;i++)m[i]=Math.hypot(re[i],im[i])*4/FN;
  const o=new Float32Array(ROWS),at=b=>{const i=Math.floor(b),t=b-i,a=m[i-1]||0,c=m[i]||0,d=m[i+1]||0,e=m[i+2]||0;/* smooth curve through the four nearest */return Math.max(0,c+.5*t*(d-a+t*(2*a-5*c+4*d-e+t*(3*(c-d)+e-a))))};
  for(let r=0;r<ROWS;r++){const l=this.lo[r],h=this.hi[r];let v=at((l+h)/2);for(let i=Math.ceil(l);i<=h;i++)v=Math.max(v,m[i]||0);o[r]=Math.pow(v,GAM)}return o}}
class Voice{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.ph=new Float32Array(FN/2+1);this.np=new Float32Array(FN/2+1);this.a=new Float32Array(FN/2+1);this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.out=new Float32Array(FN);this.o=0;this.left=0;this.col=null;
  this.pos=new Float32Array(FN/2+1);this.comp=new Float32Array(FN/2+1);this.was=new Float32Array(FN/2+1);this.age=new Float32Array(FN/2+1);this.sum=new Float64Array(FN/2+2);this.nz=new Float32Array(FN/2+1);for(let i=0;i<=FN/2;i++){const f=i*sr/FN;this.pos[i]=f>0?Math.log2(f/F0)/OCT*ROWS-.5:-9;const w=f*(2**(OCT/ROWS)-1)*FN/sr;this.comp[i]=1/(1+0*w)}}
 frame(){const{re,im,a,ph,np,pos,comp,col}=this,N=FN/2;let any=0;for(let i=0;i<=N;i++){const q=pos[i],r=Math.floor(q);let v=0;if(col&&r>=-1&&r<ROWS){const t=q-r;v=(col[r]||0)*(1-t)+(col[r+1]||0)*t}a[i]=v>.012?Math.pow(Math.min(v,1.5),1/GAM)*comp[i]:0;any+=a[i];np[i]=9e9}
  if(any>1e-7){const w=2*Math.PI*HOP/FN;
   const{was,age,sum,nz}=this,cum=new Float32Array(N+1);for(let i=0;i<=N;i++){sum[i+1]=sum[i]+a[i];nz[i]=1}
   for(let i=2;i<N-1;i++){const y=a[i];if(!(y>0&&y>a[i-1]&&y>=a[i+1]))continue;const den=a[i-1]-2*y+a[i+1],d=den?.5*(a[i-1]-a[i+1])/den:0,p=(ph[i]+w*(i+d))%(2*Math.PI),W=16,lo=Math.max(1,i-W),hi=Math.min(N,i+W),k0=Math.max(lo,i-3),k1=Math.min(hi,i+3),bg=(sum[hi+1]-sum[k1+1]+sum[k0]-sum[lo])/Math.max(1,hi-k1+k0-lo),out=y/(bg+1e-9);
     let old=0;for(let k=i-1;k<=i+1;k++)if(age[k]&&Math.abs(was[k]-i-d)<.25+i*.0015)old=Math.max(old,age[k]);cum[i]=old+1;was[i]=i+d;const tone=Math.max(0,Math.min(1,Math.max((out-3)/2,(old-4)/4)));
     let l=i,h=i;while(l>1&&a[l-1]<=a[l]&&i-l<3+i*.006)l--;while(h<N-1&&a[h+1]<=a[h]&&h-i<3+i*.006)h++;for(let k=l;k<=h;k++){np[k]=p;nz[k]=1-tone}}
   age.set(cum);
   for(let i=0;i<=N;i++){const z=nz[i];ph[i]=np[i]<9e8?np[i]+(z>0?(Math.random()-.5)*6.2832*z:0):Math.random()*6.2832;if(z>0)a[i]*=1+((1.9/(1+Math.max(0,i-170)*.0007))-1)*z}}
  re.fill(0);im.fill(0);for(let i=1;i<N;i++){const s=i&1?-1:1,x=a[i]*Math.cos(ph[i])*s,y=a[i]*Math.sin(ph[i])*s;re[i]=x;im[i]=y;re[FN-i]=x;im[FN-i]=-y}
  if(any>1e-7)this.f.run(re,im,1);let e=0;for(let i=0;i<FN;i++)e+=re[i]*re[i];e=Math.sqrt(e/FN)*.25;/* never louder than a loud tone, whatever the picture */const g=.25/1.5*Math.min(1,.24/(e+1e-9));for(let i=0;i<FN;i++)this.out[(this.o+i)%FN]+=re[i]*WIN[i]*g}
 next(){if(!this.left){this.frame();this.left=HOP}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%FN;return v}}

registerProcessor('ps-ear',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.e=new Ear(sampleRate);this.port.onmessage=()=>this.on=false}
process(i){const a=i[0]?.[0];for(let k=0;k<128;k++)if(this.e.push(a?a[k]:0)){const c=this.e.column();this.port.postMessage(c,[c.buffer])}return this.on}});
registerProcessor('ps-voice',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.v=new Voice(sampleRate);this.t=0;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else{this.v.col=e.data;this.t=currentTime}}}
process(i,o){if(this.v.col&&currentTime-this.t>1.5)this.v.col=null;const a=o[0][0];for(let k=0;k<128;k++){const x=this.v.next();a[k]=x>1.5?1.5:x<-1.5?-1.5:x}return this.on}});
/* keeps a sound going as it was: its last moments split into pitches, and every pitch carries on. Steady tones keep their phase and exact pitch, the rest is redrawn at random like real noise */
const SN=8192,SH=2048,SW=Float32Array.from({length:SN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/SN));
class Sustain{constructor(){this.f=new FFT(SN);this.H=SN+2*SH;this.buf=new Float32Array(this.H);this.p=0;this.mag=new Float32Array(SN/2+1);this.ph=new Float32Array(SN/2+1);this.adv=new Float32Array(SN/2+1);this.tone=new Float32Array(SN/2+1);this.re=new Float32Array(SN);this.im=new Float32Array(SN);this.out=new Float32Array(SN);this.o=0;this.left=0;this.on=false}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%this.H}
 spec(at){const{re,im,buf,p,H}=this;for(let i=0;i<SN;i++){re[i]=buf[(p+at+i)%H]*SW[i];im[i]=0}this.f.run(re,im);const a=new Float32Array(SN/2+1),q=new Float32Array(SN/2+1);for(let i=0;i<=SN/2;i++){a[i]=Math.hypot(re[i],im[i]);q[i]=Math.atan2(im[i],re[i])}return[a,q]}
 /* a few steps, one per block, so no block takes too long; the sound plays on meanwhile */
 *grab(){const N=SN/2,T=2*Math.PI,wr=x=>x-T*Math.round(x/T),at=this.p,go=n=>(at+n+this.H-this.p)%this.H,[,qa]=this.spec(0);yield;const[,qb]=this.spec(go(SH));yield;const[a,q]=this.spec(go(2*SH));yield;const{mag,ph,adv,tone}=this;mag.set(a);ph.set(q);tone.fill(0);adv.fill(0);
  const sum=new Float64Array(N+2);for(let i=0;i<=N;i++)sum[i+1]=sum[i]+a[i];
  for(let i=1;i<N;i++){if(!(a[i]>1e-7&&a[i]>a[i-1]&&a[i]>=a[i+1]))continue;const w=T*SH*i/SN,d1=wr(qb[i]-qa[i]-w),d2=wr(q[i]-qb[i]-w),lo=Math.max(1,i-16),hi=Math.min(N,i+16),k0=Math.max(lo,i-2),k1=Math.min(hi,i+2),rest=(sum[hi+1]-sum[lo]-(sum[k1+1]-sum[k0]))/Math.max(1,hi-lo-(k1-k0)),out=a[i]/(rest+1e-9),same=Math.abs(wr(d2-d1));
   const t=same<.35&&out>2.2?1:Math.max(0,Math.min(1,(out-5)/3));
   let l=i,h=i;while(l>1&&a[l-1]<=a[l])l--;while(h<N-1&&a[h+1]<=a[h])h++;for(let k=l;k<=h;k++){adv[k]=w+d2;tone[k]=t}}
  this.out.fill(0);this.o=0;this.left=0;/* start where the sound will be once the last step has run */const late=((this.p-at+this.H)%this.H+3*128)/SH;for(let i=0;i<=N;i++)ph[i]+=adv[i]*late;for(let k=1;k<4;k++){this.frame(SN-k*SH);yield}this.on=true}
 frame(skip){const{re,im,mag,ph,adv,tone,out}=this,N=SN/2,T=2*Math.PI;re.fill(0);im.fill(0);
  for(let i=1;i<N;i++){ph[i]=(ph[i]+adv[i])%T;const z=1-tone[i],q=ph[i]+(z>0?Math.random()*T*z:0),g=mag[i]*(1+.95*z),x=g*Math.cos(q),y=g*Math.sin(q);re[i]=x;im[i]=y;re[SN-i]=x;im[SN-i]=-y}
  this.f.run(re,im,1);const g=1/(1.5*SN);for(let i=skip;i<SN;i++)out[(this.o+i-skip)%SN]+=re[i]*SW[i]*g}
 next(){if(!this.left){this.frame(0);this.left=SH}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%SN;return v}}
{/* a dry run while loading, so the first real one is quick */const s=new Sustain();for(let i=0;i<s.H;i++)s.buf[i]=Math.random()-.5;for(let i=0;i<8;i++){for(const _ of s.grab());for(let k=0;k<SH*2;k++)s.next()}}
registerProcessor('ps-sustain',class extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'gate',defaultValue:0}]}
constructor(){super();this.v=[new Sustain(),new Sustain()];this.live=true;this.next=false;this.g=0;this.wait=-1;this.m=0;this.held=false;this.port.onmessage=e=>{if(e.data==='__stop')this.live=false;else{this.next=e.data==='until next';this.held=false;this.wait=-1;this.g=0}}}
process(i,o,p){const I=i[0]||[],O=o[0],G=p.gate,n=O[0].length,st=1/(.015*sampleRate);let on=0;for(let k=0;k<G.length;k++)if(G[k]>.5)on=1;
 if(on&&!this.g)this.wait=this.next?Math.round(.12*sampleRate):0;if(!on&&!this.next){this.held=false;this.wait=-1}if(on&&!this.g&&this.next)this.held=false;this.g=on;
 if(this.wait===0&&this.m===0){this.wait=-1;for(const v of this.v)v.job=v.grab();this.busy=true}else if(this.wait>0)this.wait=Math.max(0,this.wait-n);
 let m=this.m;for(let c=0;c<O.length;c++){const x=I[c]||(I.length===1?I[0]:null),v=this.v[Math.min(c,this.v.length-1)],y=O[c];m=this.m;
  for(let k=0;k<n;k++){const a=x?x[k]:0;v.push(a);m=this.held?Math.min(1,m+st):Math.max(0,m-st);y[k]=m>0?a*(1-m)+v.next()*m:a}}
 this.m=m;
 if(this.busy){let done=true;for(const v of this.v)if(v.job){if(v.job.next().done)v.job=null;else done=false}if(done){this.busy=false;if(this.g||this.next)this.held=true}}
 return this.live}});
})();
```

### MATHSRC (AudioWorklet processors)
```js
(()=>{/* sound <-> picture column. ROWS pitches from F0 to F1, evenly spaced in octaves; brightness = amplitude^GAM */
const ROWS=1024,F0=40,F1=16000,GAM=.5,FN=4096,HOP=1024,OCT=Math.log2(F1/F0);
class FFT{constructor(n){this.n=n;this.c=new Float32Array(n/2);this.s=new Float32Array(n/2);for(let i=0;i<n/2;i++){this.c[i]=Math.cos(2*Math.PI*i/n);this.s[i]=Math.sin(2*Math.PI*i/n)}this.r=new Uint32Array(n);const b=Math.log2(n);for(let i=0;i<n;i++){let x=i,y=0;for(let k=0;k<b;k++){y=y<<1|x&1;x>>=1}this.r[i]=y}}
 run(re,im,inv){const n=this.n,R=this.r;for(let i=0;i<n;i++){const j=R[i];if(j>i){let t=re[i];re[i]=re[j];re[j]=t;t=im[i];im[i]=im[j];im[j]=t}}
  for(let m=2;m<=n;m<<=1){const h=m>>1,st=n/m;for(let k=0;k<h;k++){const c=this.c[k*st],s=inv?this.s[k*st]:-this.s[k*st];for(let i=k;i<n;i+=m){const j=i+h,a=re[j]*c-im[j]*s,b=re[j]*s+im[j]*c;re[j]=re[i]-a;im[j]=im[i]-b;re[i]+=a;im[i]+=b}}}}}
const WIN=Float32Array.from({length:FN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/FN)),rowF=r=>F0*2**(OCT*(r+.5)/ROWS);
class Ear{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.buf=new Float32Array(FN);this.p=0;this.c=0;this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.m=new Float32Array(FN/2+1);
  this.lo=new Float32Array(ROWS);this.hi=new Float32Array(ROWS);for(let r=0;r<ROWS;r++){this.lo[r]=rowF(r-.5)*FN/sr;this.hi[r]=rowF(r+.5)*FN/sr}}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%FN;return++this.c>=HOP?(this.c=0,true):false}
 column(){const{re,im,m,buf,p}=this;for(let i=0;i<FN;i++){re[i]=buf[(p+i)%FN]*WIN[i];im[i]=0}this.f.run(re,im);for(let i=0;i<=FN/2;i++)m[i]=Math.hypot(re[i],im[i])*4/FN;
  const o=new Float32Array(ROWS),at=b=>{const i=Math.floor(b),t=b-i,a=m[i-1]||0,c=m[i]||0,d=m[i+1]||0,e=m[i+2]||0;/* smooth curve through the four nearest */return Math.max(0,c+.5*t*(d-a+t*(2*a-5*c+4*d-e+t*(3*(c-d)+e-a))))};
  for(let r=0;r<ROWS;r++){const l=this.lo[r],h=this.hi[r];let v=at((l+h)/2);for(let i=Math.ceil(l);i<=h;i++)v=Math.max(v,m[i]||0);o[r]=Math.pow(v,GAM)}return o}}
class Voice{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.ph=new Float32Array(FN/2+1);this.np=new Float32Array(FN/2+1);this.a=new Float32Array(FN/2+1);this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.out=new Float32Array(FN);this.o=0;this.left=0;this.col=null;
  this.pos=new Float32Array(FN/2+1);this.comp=new Float32Array(FN/2+1);this.was=new Float32Array(FN/2+1);this.age=new Float32Array(FN/2+1);this.sum=new Float64Array(FN/2+2);this.nz=new Float32Array(FN/2+1);for(let i=0;i<=FN/2;i++){const f=i*sr/FN;this.pos[i]=f>0?Math.log2(f/F0)/OCT*ROWS-.5:-9;const w=f*(2**(OCT/ROWS)-1)*FN/sr;this.comp[i]=1/(1+0*w)}}
 frame(){const{re,im,a,ph,np,pos,comp,col}=this,N=FN/2;let any=0;for(let i=0;i<=N;i++){const q=pos[i],r=Math.floor(q);let v=0;if(col&&r>=-1&&r<ROWS){const t=q-r;v=(col[r]||0)*(1-t)+(col[r+1]||0)*t}a[i]=v>.012?Math.pow(Math.min(v,1.5),1/GAM)*comp[i]:0;any+=a[i];np[i]=9e9}
  if(any>1e-7){const w=2*Math.PI*HOP/FN;
   const{was,age,sum,nz}=this,cum=new Float32Array(N+1);for(let i=0;i<=N;i++){sum[i+1]=sum[i]+a[i];nz[i]=1}
   for(let i=2;i<N-1;i++){const y=a[i];if(!(y>0&&y>a[i-1]&&y>=a[i+1]))continue;const den=a[i-1]-2*y+a[i+1],d=den?.5*(a[i-1]-a[i+1])/den:0,p=(ph[i]+w*(i+d))%(2*Math.PI),W=16,lo=Math.max(1,i-W),hi=Math.min(N,i+W),k0=Math.max(lo,i-3),k1=Math.min(hi,i+3),bg=(sum[hi+1]-sum[k1+1]+sum[k0]-sum[lo])/Math.max(1,hi-k1+k0-lo),out=y/(bg+1e-9);
     let old=0;for(let k=i-1;k<=i+1;k++)if(age[k]&&Math.abs(was[k]-i-d)<.25+i*.0015)old=Math.max(old,age[k]);cum[i]=old+1;was[i]=i+d;const tone=Math.max(0,Math.min(1,Math.max((out-3)/2,(old-4)/4)));
     let l=i,h=i;while(l>1&&a[l-1]<=a[l]&&i-l<3+i*.006)l--;while(h<N-1&&a[h+1]<=a[h]&&h-i<3+i*.006)h++;for(let k=l;k<=h;k++){np[k]=p;nz[k]=1-tone}}
   age.set(cum);
   for(let i=0;i<=N;i++){const z=nz[i];ph[i]=np[i]<9e8?np[i]+(z>0?(Math.random()-.5)*6.2832*z:0):Math.random()*6.2832;if(z>0)a[i]*=1+((1.9/(1+Math.max(0,i-170)*.0007))-1)*z}}
  re.fill(0);im.fill(0);for(let i=1;i<N;i++){const s=i&1?-1:1,x=a[i]*Math.cos(ph[i])*s,y=a[i]*Math.sin(ph[i])*s;re[i]=x;im[i]=y;re[FN-i]=x;im[FN-i]=-y}
  if(any>1e-7)this.f.run(re,im,1);let e=0;for(let i=0;i<FN;i++)e+=re[i]*re[i];e=Math.sqrt(e/FN)*.25;/* never louder than a loud tone, whatever the picture */const g=.25/1.5*Math.min(1,.24/(e+1e-9));for(let i=0;i<FN;i++)this.out[(this.o+i)%FN]+=re[i]*WIN[i]*g}
 next(){if(!this.left){this.frame();this.left=HOP}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%FN;return v}}

registerProcessor('ps-ear',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.e=new Ear(sampleRate);this.port.onmessage=()=>this.on=false}
process(i){const a=i[0]?.[0];for(let k=0;k<128;k++)if(this.e.push(a?a[k]:0)){const c=this.e.column();this.port.postMessage(c,[c.buffer])}return this.on}});
registerProcessor('ps-voice',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.v=new Voice(sampleRate);this.t=0;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else{this.v.col=e.data;this.t=currentTime}}}
process(i,o){if(this.v.col&&currentTime-this.t>1.5)this.v.col=null;const a=o[0][0];for(let k=0;k<128;k++){const x=this.v.next();a[k]=x>1.5?1.5:x<-1.5?-1.5:x}return this.on}});
/* keeps a sound going as it was: its last moments split into pitches, and every pitch carries on. Steady tones keep their phase and exact pitch, the rest is redrawn at random like real noise */
const SN=8192,SH=2048,SW=Float32Array.from({length:SN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/SN));
class Sustain{constructor(){this.f=new FFT(SN);this.H=SN+2*SH;this.buf=new Float32Array(this.H);this.p=0;this.mag=new Float32Array(SN/2+1);this.ph=new Float32Array(SN/2+1);this.adv=new Float32Array(SN/2+1);this.tone=new Float32Array(SN/2+1);this.re=new Float32Array(SN);this.im=new Float32Array(SN);this.out=new Float32Array(SN);this.o=0;this.left=0;this.on=false}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%this.H}
 spec(at){const{re,im,buf,p,H}=this;for(let i=0;i<SN;i++){re[i]=buf[(p+at+i)%H]*SW[i];im[i]=0}this.f.run(re,im);const a=new Float32Array(SN/2+1),q=new Float32Array(SN/2+1);for(let i=0;i<=SN/2;i++){a[i]=Math.hypot(re[i],im[i]);q[i]=Math.atan2(im[i],re[i])}return[a,q]}
 /* a few steps, one per block, so no block takes too long; the sound plays on meanwhile */
 *grab(){const N=SN/2,T=2*Math.PI,wr=x=>x-T*Math.round(x/T),at=this.p,go=n=>(at+n+this.H-this.p)%this.H,[,qa]=this.spec(0);yield;const[,qb]=this.spec(go(SH));yield;const[a,q]=this.spec(go(2*SH));yield;const{mag,ph,adv,tone}=this;mag.set(a);ph.set(q);tone.fill(0);adv.fill(0);
  const sum=new Float64Array(N+2);for(let i=0;i<=N;i++)sum[i+1]=sum[i]+a[i];
  for(let i=1;i<N;i++){if(!(a[i]>1e-7&&a[i]>a[i-1]&&a[i]>=a[i+1]))continue;const w=T*SH*i/SN,d1=wr(qb[i]-qa[i]-w),d2=wr(q[i]-qb[i]-w),lo=Math.max(1,i-16),hi=Math.min(N,i+16),k0=Math.max(lo,i-2),k1=Math.min(hi,i+2),rest=(sum[hi+1]-sum[lo]-(sum[k1+1]-sum[k0]))/Math.max(1,hi-lo-(k1-k0)),out=a[i]/(rest+1e-9),same=Math.abs(wr(d2-d1));
   const t=same<.35&&out>2.2?1:Math.max(0,Math.min(1,(out-5)/3));
   let l=i,h=i;while(l>1&&a[l-1]<=a[l])l--;while(h<N-1&&a[h+1]<=a[h])h++;for(let k=l;k<=h;k++){adv[k]=w+d2;tone[k]=t}}
  this.out.fill(0);this.o=0;this.left=0;/* start where the sound will be once the last step has run */const late=((this.p-at+this.H)%this.H+3*128)/SH;for(let i=0;i<=N;i++)ph[i]+=adv[i]*late;for(let k=1;k<4;k++){this.frame(SN-k*SH);yield}this.on=true}
 frame(skip){const{re,im,mag,ph,adv,tone,out}=this,N=SN/2,T=2*Math.PI;re.fill(0);im.fill(0);
  for(let i=1;i<N;i++){ph[i]=(ph[i]+adv[i])%T;const z=1-tone[i],q=ph[i]+(z>0?Math.random()*T*z:0),g=mag[i]*(1+.95*z),x=g*Math.cos(q),y=g*Math.sin(q);re[i]=x;im[i]=y;re[SN-i]=x;im[SN-i]=-y}
  this.f.run(re,im,1);const g=1/(1.5*SN);for(let i=skip;i<SN;i++)out[(this.o+i-skip)%SN]+=re[i]*SW[i]*g}
 next(){if(!this.left){this.frame(0);this.left=SH}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%SN;return v}}
{/* a dry run while loading, so the first real one is quick */const s=new Sustain();for(let i=0;i<s.H;i++)s.buf[i]=Math.random()-.5;for(let i=0;i<8;i++){for(const _ of s.grab());for(let k=0;k<SH*2;k++)s.next()}}
registerProcessor('ps-sustain',class extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'gate',defaultValue:0}]}
constructor(){super();this.v=[new Sustain(),new Sustain()];this.live=true;this.next=false;this.g=0;this.wait=-1;this.m=0;this.held=false;this.port.onmessage=e=>{if(e.data==='__stop')this.live=false;else{this.next=e.data==='until next';this.held=false;this.wait=-1;this.g=0}}}
process(i,o,p){const I=i[0]||[],O=o[0],G=p.gate,n=O[0].length,st=1/(.015*sampleRate);let on=0;for(let k=0;k<G.length;k++)if(G[k]>.5)on=1;
 if(on&&!this.g)this.wait=this.next?Math.round(.12*sampleRate):0;if(!on&&!this.next){this.held=false;this.wait=-1}if(on&&!this.g&&this.next)this.held=false;this.g=on;
 if(this.wait===0&&this.m===0){this.wait=-1;for(const v of this.v)v.job=v.grab();this.busy=true}else if(this.wait>0)this.wait=Math.max(0,this.wait-n);
 let m=this.m;for(let c=0;c<O.length;c++){const x=I[c]||(I.length===1?I[0]:null),v=this.v[Math.min(c,this.v.length-1)],y=O[c];m=this.m;
  for(let k=0;k<n;k++){const a=x?x[k]:0;v.push(a);m=this.held?Math.min(1,m+st):Math.max(0,m-st);y[k]=m>0?a*(1-m)+v.next()*m:a}}
 this.m=m;
 if(this.busy){let done=true;for(const v of this.v)if(v.job){if(v.job.next().done)v.job=null;else done=false}if(done){this.busy=false;if(this.g||this.next)this.held=true}}
 return this.live}});
})();
const O={'add':(a,b)=>a+b,'subtract':(a,b)=>a-b,'multiply':(a,b)=>a*b,'divide':(a,b)=>a/(Math.abs(b)<1e-6?1e-6:b),'power':(a,b)=>Math.pow(Math.abs(a),b),'minimum':(a,b)=>Math.min(a,b),'maximum':(a,b)=>Math.max(a,b),'modulo':(a,b)=>b?a-b*Math.floor(a/b):0,'less than':(a,b)=>a<b?1:0,'greater than':(a,b)=>a>b?1:0,'absolute':a=>Math.abs(a),'square root':a=>Math.sqrt(Math.max(a,0)),distance:(a,b)=>Math.hypot(a,b),'floor':a=>Math.floor(a),'fraction':a=>a-Math.floor(a),'sine':a=>Math.sin(a),'cosine':a=>Math.cos(a),'arctan2':(a,b)=>Math.atan2(a,b),'logarithm':a=>Math.log(Math.max(a,1e-6)),'hyperbolic tangent':a=>Math.tanh(a),'round':a=>Math.floor(a+.5),'ceiling':a=>Math.ceil(a),'sign':a=>Math.sign(a),'exponent':a=>Math.exp(Math.min(a,80)),'tangent':a=>Math.tan(a),'clamp 0 to 1':a=>Math.min(1,Math.max(0,a)),'smoothstep':a=>{const t=Math.min(1,Math.max(0,a));return t*t*(3-2*t)},'ping-pong':(a,b)=>{const p=Math.abs(b);return p<1e-6?0:p-Math.abs(a-2*p*Math.floor(a/(2*p))-p)},'mix':(a,b)=>b,'difference':(a,b)=>Math.abs(a-b),'screen':(a,b)=>1-(1-a)*(1-b),'overlay':(a,b)=>a<.5?2*a*b:1-2*(1-a)*(1-b),'soft light':(a,b)=>(1-2*b)*a*a+2*b*a,'color dodge':(a,b)=>Math.min(a/Math.max(1-b,1e-4),1),'color burn':(a,b)=>1-Math.min((1-a)/Math.max(b,1e-4),1)};
const NIL=Math.fround(-1e-30); // also needed on the main thread, for Repeat End and Keyboard
const NO=new Float32Array(128).fill(NIL),Z0=new Float32Array(128);
class P extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'a',defaultValue:0},{name:'b',defaultValue:0},{name:'fac',defaultValue:1}]}
constructor(){super();this.f=O.add;this.t=false;this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else{this.f=O[e.data.op]||O.add;this.t=e.data.fac}}}
/* sounds come in through the inputs, left and right apart; numbers through a and b */
process(i,o,p){const A=p.a,B=p.b,F=p.fac,f=this.f,t=this.t,a1=A.length>1,b1=B.length>1,f1=F.length>1,X=i[0]||[],Y=i[1]||[],U=i[2]||[],many=o[0].length>2,at=(X,c)=>many&&X.length>2?X[c]||NO:many?X[0]:X[c]||X[0];
for(let c=0;c<o[0].length;c++){const out=o[0][c],x=at(X,c),y=at(Y,c),u=at(U,c);if(!many&&c&&!X[c]&&!Y[c]){out.set(o[0][0]);continue}
for(let k=0;k<out.length;k++){if(many&&(x&&x[k]===NIL||y&&y[k]===NIL)){out[k]=NIL;continue}const a=(a1?A[k]:A[0])+(x?x[k]:0);const b=(b1?B[k]:B[0])+(y?y[k]:0);let v=f(a,b);if(t)v=a+(v-a)*((f1?F[k]:F[0])+(u?u[k]:0));out[k]=v===v&&v!==Infinity&&v!==-Infinity?v:0}}return this.on}}
registerProcessor('ps-math',P);
/* all values of a diamond worked into one. Each input is one wire: a single value or sound (0), or several side by side (how many) */
class Fold extends AudioWorkletProcessor{constructor(o){super();const p=o.processorOptions;this.f=O[p.op];this.w=p.w;this.none=p.op==='multiply'?1:0;this.on=true;this.port.onmessage=()=>{this.on=false}}
process(i,o){const{f,w}=this,Y=o[0];for(let c=0;c<Y.length;c++){const y=Y[c];if(c&&!i.some((X,j)=>!w[j]&&X.length>1)){y.set(Y[0]);continue}
const L=[];i.forEach((X,j)=>{if(!w[j])L.push(X[c]||X[0]||Z0);else for(let h=1;h<=w[j];h++)if(X[h])L.push(X[h])});
for(let k=0;k<y.length;k++){let v=0,any=false;for(const x of L){const q=x[k];if(q===NIL)continue;v=any?f(v,q):q;any=true}if(!any)v=this.none;y[k]=v-v===0?v:0}}return this.on}}
registerProcessor('ps-fold',Fold);
/* random numbers. Everything that comes out of one node changes at the same moment, so its clock (RC) is shared. Each output has a key, and key + step always give the same number, so nothing jumps when a wire is added */
const RC=new Map(),RY=new Map(),rnum=(a,b)=>{let x=a^Math.imul(b,0x9E3779B1);x=Math.imul(x^x>>>16,0x85EBCA6B);x=Math.imul(x^x>>>13,0xC2B2AE35);return((x^x>>>16)>>>0)/4294967296};
class Rnd extends AudioWorkletProcessor{constructor(o){super();const p=o.processorOptions;this.id=p.id;this.w=p.w;this.raw=p.raw;let h=5381;for(const c of p.key)h=Math.imul(h,33)^c.charCodeAt(0);this.h=h;const k=p.id+'.'+p.key;this.y=RY.get(k)||[];RY.set(k,this.y);this.on=true;this.port.onmessage=()=>{this.on=false}}
clock(R,w){let C=RC.get(this.id);if(!C)RC.set(this.id,C={t:-1,s:Math.random()*1e9|0,L:[]});if(C.t!==currentFrame){C.t=currentFrame;C.done=0}
for(;C.done<=w;C.done++){const c=C.done,q=C.L[c]??={p:0,n:0,P:new Float32Array(128),N:new Int32Array(128)},x=R.length>2?R[c||w]||NO:R[0]||Z0;for(let k=0;k<128;k++){const v=x[k];q.p+=v>0?Math.min(v,sampleRate)/sampleRate:0;if(q.p>=1){q.p-=1;q.n++}q.P[k]=q.p;q.N[k]=q.n}}return C}
process(i,o){const w=this.w,Y=o[0],C=this.clock(i[0],w),at=(X,c)=>X.length>2?X[c]||NO:X[0]||Z0;
for(let c=0;c<(this.raw?1:Y.length);c++){const d=c||w,q=C.L[d],lo=at(i[1],c),hi=at(i[2],c),g=at(i[3],c),y=Y[c],h=this.h+Math.imul(d,7919);let v=this.y[d];
for(let k=0;k<y.length;k++){const G=g[k],t=rnum(h,C.s+q.N[k]);v=v===undefined||!(G>.001)?t:v+(t-v)*(1-Math.exp(-3/(G*sampleRate)));
if(this.raw){y[k]=v;const R=at(i[0],0)[k]*G;Y[1][k]=q.N[k]%1024+(R>.001?Math.min(.999,(1-Math.exp(-3*q.P[k]/R))/(1-Math.exp(-3/R))):.999)}else y[k]=lo[k]===NIL||hi[k]===NIL?NIL:lo[k]+(hi[k]-lo[k])*v}this.y[d]=v}return this.on}}
registerProcessor('ps-random',Rnd);
/* the Math of every repeat of a Repeat Zone, all in one go. A step is [operation, A, B, factor, output], and A, B or the factor is a plain number (n), an input (i) or an earlier step (s). Plain numbers glide over one block when they change */
const L={'add':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a+b;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'subtract':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a-b;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'multiply':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a*b;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'divide':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a/(Math.abs(b)<1e-6?1e-6:b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'power':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.pow(Math.abs(a),b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'minimum':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.min(a,b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'maximum':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.max(a,b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'modulo':(y,x,z,a,da,b,db)=>{const f=(a,b)=>b?a-b*Math.floor(a/b):0;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'less than':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a<b?1:0;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'greater than':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a>b?1:0;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'absolute':(y,x,z,a,da,b,db)=>{const f=a=>Math.abs(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'square root':(y,x,z,a,da,b,db)=>{const f=a=>Math.sqrt(Math.max(a,0));for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},distance:(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.hypot(a,b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'floor':(y,x,z,a,da,b,db)=>{const f=a=>Math.floor(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'fraction':(y,x,z,a,da,b,db)=>{const f=a=>a-Math.floor(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'sine':(y,x,z,a,da,b,db)=>{const f=a=>Math.sin(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'cosine':(y,x,z,a,da,b,db)=>{const f=a=>Math.cos(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'arctan2':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.atan2(a,b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'logarithm':(y,x,z,a,da,b,db)=>{const f=a=>Math.log(Math.max(a,1e-6));for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'hyperbolic tangent':(y,x,z,a,da,b,db)=>{const f=a=>Math.tanh(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'round':(y,x,z,a,da,b,db)=>{const f=a=>Math.floor(a+.5);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'ceiling':(y,x,z,a,da,b,db)=>{const f=a=>Math.ceil(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'sign':(y,x,z,a,da,b,db)=>{const f=a=>Math.sign(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'exponent':(y,x,z,a,da,b,db)=>{const f=a=>Math.exp(Math.min(a,80));for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'tangent':(y,x,z,a,da,b,db)=>{const f=a=>Math.tan(a);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'clamp 0 to 1':(y,x,z,a,da,b,db)=>{const f=a=>Math.min(1,Math.max(0,a));for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'smoothstep':(y,x,z,a,da,b,db)=>{const f=a=>{const t=Math.min(1,Math.max(0,a));return t*t*(3-2*t)};for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'ping-pong':(y,x,z,a,da,b,db)=>{const f=(a,b)=>{const p=Math.abs(b);return p<1e-6?0:p-Math.abs(a-2*p*Math.floor(a/(2*p))-p)};for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'mix':(y,x,z,a,da,b,db)=>{const f=(a,b)=>b;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'difference':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.abs(a-b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'screen':(y,x,z,a,da,b,db)=>{const f=(a,b)=>1-(1-a)*(1-b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'overlay':(y,x,z,a,da,b,db)=>{const f=(a,b)=>a<.5?2*a*b:1-2*(1-a)*(1-b);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'soft light':(y,x,z,a,da,b,db)=>{const f=(a,b)=>(1-2*b)*a*a+2*b*a;for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'color dodge':(y,x,z,a,da,b,db)=>{const f=(a,b)=>Math.min(a/Math.max(1-b,1e-4),1);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}},'color burn':(y,x,z,a,da,b,db)=>{const f=(a,b)=>1-Math.min((1-a)/Math.max(b,1e-4),1);for(let j=0;j<128;j++){const r=f(x?x[j]:a+da*j,z?z[j]:b+db*j);y[j]=r-r===0?r:0}}};

class M extends AudioWorkletProcessor{constructor(o){super();const p=o.processorOptions;this.S=p.steps;this.v=Float64Array.from(p.nums);this.w=Float64Array.from(p.nums);this.b=this.S.map(()=>[new Float32Array(128),new Float32Array(128)]);this.c=new Uint8Array(this.S.length);this.on=true;
this.port.onmessage=e=>{const m=e.data;if(m==='__stop')this.on=false;else if(m.op)for(const k of m.steps){this.S[k].op=m.op;this.S[k].t=m.t}else{this.w[m.i]=m.v;if(m.now)this.v[m.i]=m.v}}}
process(i,o){const{S,v,w,b,c}=this;for(let k=0;k<S.length;k++){const q=S[k],A=q.a,B=q.b,X=A.i!=null?i[A.i]:A.s!=null?b[A.s]:null,Y=B.i!=null?i[B.i]:B.s!=null?b[B.s]:null,na=X?A.i!=null?X.length:c[A.s]:1,nb=Y?B.i!=null?Y.length:c[B.s]:1,n=c[k]=q.snd&&(na>1||nb>1)?2:1,f=L[q.op]||L.add;
for(let h=0;h<n;h++){const y=b[k][h],x=X?(h<na?X[h]:X[0])||Z0:null,z=Y?(h<nb?Y[h]:Y[0])||Z0:null,a=x?0:v[A.n],d=x?0:(w[A.n]-a)/128,e=z?0:v[B.n],g=z?0:(w[B.n]-e)/128;f(y,x,z,a,d,e,g);
if(q.t){const J=q.f,U=J.i!=null?i[J.i][0]||Z0:J.s!=null?b[J.s][0]:null,t=U?0:v[J.n],u=U?0:(w[J.n]-t)/128;for(let j=0;j<128;j++){const p=x?x[j]:a+d*j;y[j]=p+(y[j]-p)*(U?U[j]:t+u*j)}}}
if(q.o!=null){const O=o[q.o];for(let h=0;h<O.length;h++)O[h].set(b[k][h<n?h:0])}}v.set(w);return this.on}}
registerProcessor('ps-maths',M);
const envRun=function envRun(st,G,A,D,S,R,out,sr){const ia=1/(Math.max(A,5e-4)*sr),cd=Math.exp(-4/(Math.max(D,5e-4)*sr)),cr=Math.exp(-4/(Math.max(R,5e-4)*sr)),sus=Math.min(1,Math.max(0,S)),g1=G.length>1;
  for(let k=0;k<out.length;k++){const g=(g1?G[k]:G[0])>=0.5;if(g&&!st.g)st.s=1;else if(!g&&st.g)st.s=3;st.g=g;
    if(st.s===1){st.v+=ia;if(st.v>=1){st.v=1;st.s=2}}else if(st.s===2)st.v=sus+(st.v-sus)*cd;else if(st.s===3)st.v*=cr;out[k]=st.v}};
class E extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'gate',defaultValue:0},{name:'attack',defaultValue:.01},{name:'decay',defaultValue:.2},{name:'sustain',defaultValue:.6},{name:'release',defaultValue:.4}]}
constructor(){super();this.st={v:0,s:0,g:false};this.V=Array.from({length:32},()=>({v:0,s:0,g:false}));this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false}}
/* with several gates, every channel has its own envelope */
process(i,o,p){const out=o[0][0],g=i[0];if(!out)return this.on;if(g){for(let c=0;c<o[0].length;c++)envRun(this.V[c],(g.length>2?g[c]:g[0])||Z0,p.attack[0],p.decay[0],p.sustain[0],p.release[0],o[0][c],sampleRate);return this.on}envRun(this.st,p.gate,p.attack[0],p.decay[0],p.sustain[0],p.release[0],out,sampleRate);for(let c=1;c<o[0].length;c++)o[0][c].set(out);return this.on}}
registerProcessor('ps-env',E);
const qcalc=function qcalc(sc,root,oct,rng,v){const L=sc.length,R=Math.max(1,Math.round(rng)),N=L*R+1,i=Math.min(N-1,Math.floor(Math.max(0,Math.min(1,v||0))*N)),o=Math.floor(i/L);return 12*(Math.round(oct)+1)+root+sc[i-o*L]+12*o};
class Q extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'value',defaultValue:.5},{name:'oct',defaultValue:3},{name:'range',defaultValue:2}]}
constructor(){super();this.sc=[0,2,4,7,9];this.root=9;this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else{this.sc=e.data.sc;this.root=e.data.root}}}
process(i,o,p){const F=o[0]&&o[0][0],M=o[1]&&o[1][0];if(!F)return this.on;const V=p.value,Oc=p.oct,Rg=p.range;
for(let k=0;k<F.length;k++){if((V.length>1?V[k]:V[0])===NIL){F[k]=NIL;if(M)M[k]=NIL;continue}const m=qcalc(this.sc,this.root,Oc.length>1?Oc[k]:Oc[0],Rg.length>1?Rg[k]:Rg[0],V.length>1?V[k]:V[0]);F[k]=440*Math.pow(2,(m-69)/12);if(M)M[k]=m}return this.on}}
registerProcessor('ps-quant',Q);
const stringCore=function stringCore(sr){
  const V=[],TAU=2*Math.PI,at=(m,X,Y)=>{let i=0;while(i<X.length-2&&m>X[i+1])i++;const t=Math.min(1.3,Math.max(-0.7,(m-X[i])/(X[i+1]-X[i])));return Math.exp(Math.log(Y[i])*(1-t)+Math.log(Y[i+1])*t)};
  const rnd=(a,b)=>{const x=Math.sin(a*12.9898+b*78.233)*43758.5453;return x-Math.floor(x)},G=new Uint8Array(33);
  /* guitar strings, one entry each from low E to high E: open note, pull (N), stiffness, loss at all pitches, extra loss at high pitches. Stiffness is worked out from their thickness, length and pull */
  const GTR={steel:{L:0.628,N:[40,45,50,55,59,64],T:[115,130,135,135,104,103],B:[9.3e-5,5.9e-5,3.8e-5,2.9e-5,6.4e-5,2.1e-5],a:[0.8,0.85,0.9,1,1.1,1.3],b:[1.4e-8,1.3e-8,1.1e-8,1e-8,6e-9,5e-9]},
    nylon:{L:0.65,N:[40,45,50,55,59,64],T:[70,73,69,55,52,70],B:[1e-5,1e-5,1.2e-5,1.1e-4,5e-5,2.1e-5],a:[1.2,1.3,1.5,2,2,2.2],b:[3e-8,3e-8,3e-8,6e-8,5e-8,4.5e-8]}};
  const turn=v=>{for(let k=0;k<v.n;k++){const s=v.sg[k]+(v.damp?6.9/v.rel*(0.7+Math.min(2,v.w[k]/6000)):0),e=Math.exp(-s/sr);v.cr[k]=Math.cos(v.w[k]/sr)*e;v.ci[k]=Math.sin(v.w[k]/sr)*e}};
  const strike=(o)=>{const f=Math.min(sr*0.4,Math.max(16,o.freq)),m=69+12*Math.log2(f/440),g=GTR[o.wire],q=g?Math.max(0,g.N.filter(x=>x<=m+0.5).length-1):0,fo=g?440*2**((g.N[q]-69)/12):1,B=(g?g.B[q]*(f/fo)**2:at(m,[21,36,60,96],[3e-4,9e-5,3.8e-4,8.6e-3]))*Math.max(0,o.stiff),M=g?g.T[q]/(4*g.L*fo*f):at(m,[36,60,96],[35e-3,3.93e-3,0.467e-3]),LN=g?g.L*fo/f:0.62*261.63/f,a=Math.min(0.5,Math.max(0.01,o.pos)),dec=Math.max(0.01,o.decay);
    const T=Math.min(20,11*2**((60-m)/13)),top=Math.min(sr*0.45,13000),vel=Math.min(1,Math.max(0,o.vel)),hard=Math.min(1,Math.max(0,o.hard));if(vel<=0)return;
    let N=0;while(N<(g?100:64)&&f*(N+1)*Math.sqrt((1+B*(N+1)**2)/(1+B))<top)N++;N=Math.max(1,N);const Z=2*N,v={n:N,N,t:0,on:true,ch:o.ch,damp:false,rel:0.2,hit:true,quiet:0,lvl:1};for(const k of['w','sg','cr','ci','re','im','ow','S','c','sr4','si4'])v[k]=new Float64Array(Z);
    for(let k=0;k<N;k++){const n=k+1,w=TAU*f*n*Math.sqrt((1+B*n*n)/(1+B));v.w[k]=w;const near=(c,b)=>1/(1+((w/TAU-c)/b)**2);v.sg[k]=(g?g.a[q]*Math.sqrt(f/fo)+g.b[q]*w*w+1.5*near(103,7)+2.5*near(196,14):6.9/T+6.25e-9*w*w)*(0.75+0.5*rnd(n,Math.round(m)))/dec;v.S[k]=Math.sin(n*Math.PI*a);v.c[k]=2*v.S[k]/(M*w);v.ow[k]=(n&1?1:-1)*n*4*Math.PI*M*f*f*(g?(o.wire==='nylon'?0.44:0.26)*at(m,[40,55,64,71,76,88],[1,0.95,1.3,1.3,0.75,0.9]):0.022*at(m,[21,36,60,84,96,108],[1.7,1.7,2.1,1.6,2.8,3.6]));
      const e=Math.exp(-v.sg[k]/sr/4);v.sr4[k]=Math.cos(w/sr/4)*e;v.si4[k]=Math.sin(w/sr/4)*e}
    v.det=o.det;v.m=m;
    v.mix=g?0.3:0.12;
    /* pluck: pulled aside with a set force by a finger or pick of some width, held still, then let go. It starts from rest, so the steady pull itself is taken out */
    if(o.how==='pluck'){const wide=0.001+0.014*(1-hard)**1.5,h=0.0035*vel**1.2*(g?1:0.5)*a*(1-a)/0.1476*Math.sqrt(g?fo/f:1);v.dc=0;for(let k=0;k<N;k++){const n=k+1;v.im[k]=2*h/(n*n*Math.PI**2*a*(1-a))*v.S[k]*Math.exp(-0.5*(n*Math.PI*wide/LN)**2);v.dc-=v.ow[k]*v.im[k]}split(v)}
    else{v.mh=at(m,[36,60,84],[4.9e-3,2.97e-3,2.2e-3]);v.p=at(m,[36,60,84],[2.3,2.5,3]);v.K=at(m,[36,60,84],[4e8,4.5e9,1e12])*10**((hard-0.5)*2.4);v.yh=0;v.vh=0.35+5.2*vel**1.6;v.free=0}
    turn(v);V.push(v);while(V.length>o.room){let q=0;for(let i=1;i<V.length-1;i++)if(V[i].lvl<V[q].lvl)q=i;V.splice(q,1)}};
  /* the two or three strings of a key: most of the sound fades fast, a little of it, slightly out of tune, fades slowly */
  const split=v=>{const N=v.n;v.hit=false;let j=N;for(let k=0;k<N;k++){if(k>=20)break;const q=v.mix+0.2*rnd(k+7,Math.round(v.m)+3);v.w[j]=v.w[k]*2**(v.det*(0.5+rnd(k,5))/1200);v.sg[j]=v.sg[k]*0.28;v.ow[j]=v.ow[k];v.re[j]=v.re[k]*q;v.im[j]=v.im[k]*q;v.re[k]*=1-q;v.im[k]*=1-q;j++}v.n=j;turn(v)};
  const contact=(v,out,i)=>{const N=v.n,dt=1/(sr*4);let s=0;for(let u=0;u<4;u++){let y=0;for(let k=0;k<N;k++)y+=v.S[k]*v.im[k];const d=v.yh-y,F=d>0?v.K*Math.pow(d,v.p):0;v.vh-=F/v.mh*dt;v.yh+=v.vh*dt;v.free=F>0?0:v.free+dt;
      for(let k=0;k<N;k++){const r=v.re[k]+v.c[k]*F*dt,m=v.im[k];v.re[k]=r*v.sr4[k]-m*v.si4[k];v.im[k]=r*v.si4[k]+m*v.sr4[k]}}
    for(let k=0;k<N;k++)s+=v.ow[k]*v.im[k];out[i]+=s;v.t+=1/sr;if((v.free>0.002&&v.t>0.001)||v.t>0.02)split(v)};
  const run=(v,out,a,b)=>{let i=a;while(i<b&&v.hit)contact(v,out,i++);if(i>=b)return;let top=0;if(v.dc){const e=Math.exp(-1/(0.008*sr));for(let j=i;j<b;j++){out[j]+=v.dc;v.dc*=e}if(Math.abs(v.dc)<1e-6)v.dc=0}for(let k=0;k<v.n;k++){let r=v.re[k],m=v.im[k];const c=v.cr[k],s=v.ci[k],o=v.ow[k];for(let j=i;j<b;j++){const q=r*c-m*s;m=r*s+m*c;r=q;out[j]+=o*m}
      const A=Math.abs(o)*Math.hypot(r,m);if(A<2e-6){const l=--v.n;for(const x of['w','sg','cr','ci','re','im','ow'])v[x][k]=v[x][l];k--;continue}v.re[k]=r;v.im[k]=m;top+=A}v.lvl=top};
  return{render(out,P,how,wire){const n=out.length,at0=(k,i)=>P[k].length>1?P[k][i]:P[k][0];out.fill(0);const ped=P.pedal[0]>=0.5,set=()=>{for(const v of V)if(!v.damp&&!v.on&&!ped){v.damp=true;v.rel=Math.max(0.01,P.release[0]);if(!v.hit)turn(v)}else if(v.damp&&v.hit===false&&!v.dt){v.dt=1;turn(v)}};set();
      /* a keyboard sends channel 0 for its newest key and one more channel per held key; anything else sends one */
      let a=0;const go=b=>{if(b>a)for(const v of V)run(v,out,a,b);a=b},Fs=P.freqs||[P.freq],Gs=P.gates||[P.gate],w=P.w||{},N=Math.max(0,...Object.values(w)),of=(X,n,c)=>n?c<=n?X[c]:null:X[0],ev=[];
      for(let c=0;c<33;c++){const on=N?c>0&&c<=N:c===0,g=on?of(Gs,w.gate,c):null,f=on?of(Fs,w.freq,c):null;if(!g||!f){if(G[c]){G[c]=0;ev.push([0,c,0])}continue}
        for(let i=0;i<g.length;i++){const x=g[i]>=0.5&&(!w.freq||f[f.length>1?i:0]>0)?1:0;if(x!==G[c]){G[c]=x;ev.push([i,c,x])}}}
      ev.sort((p,q)=>p[0]-q[0]);
      for(const[i,c,x]of ev){go(i);if(x){const f=of(Fs,w.freq,c),o={how,wire,ch:c,freq:f[f.length>1?i:0]},W=P.vels;for(const k of['vel','hard','pos','decay','stiff','det'])o[k]=at0(k,i);if(W){const v=of(W,w.vel,c)||W[0];o.vel=v[v.length>1?i:0]}for(const k in P.more)if(c<=w[k])o[k]=P.more[k][c][i];o.room=N>12?64:16;strike(o)}else{for(const v of V)if(v.ch===c)v.on=false;set()}}
      go(n);for(let i=V.length-1;i>=0;i--)if(!V[i].hit&&!V[i].n)V.splice(i,1);return V.length},voices:V}};
class W extends AudioWorkletProcessor{static get parameterDescriptors(){return['freq','gate','vel','hard','pos','decay','stiff','det','release','pedal'].map(name=>({name,defaultValue:0}))}
constructor(o){super();this.w=o.processorOptions.w;this.c=stringCore(sampleRate);this.how='hammer';this.wire='piano';this.on=true;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else if(e.data)Object.assign(this,e.data)}}
process(i,o,p){const out=o[0][0];if(!out)return this.on;const f=i[0]||[],g=i[1]||[],w=i[2]||[],/* a setting is 0 while something is wired into it, so anything else means its own slider is in charge */own=(c,q)=>!c.length||c.length===1&&(q.length>1||q[0])?null:c,P={freqs:own(f,p.freq)||[p.freq],gates:own(g,p.gate)||[p.gate],vels:own(w,p.vel),more:{},w:this.w};for(const k in p)P[k]=p[k];['hard','pos','decay','stiff','det'].forEach((k,j)=>{const c=own(i[3+j]||[],p[k]);if(c){P[k]=c[0];if(this.w[k])P.more[k]=c}});this.c.render(out,P,this.how,this.wire);return this.on}}
registerProcessor('ps-string',W);
class T extends AudioWorkletProcessor{static get parameterDescriptors(){return['gate','speed'].map(name=>({name,defaultValue:0}))}
constructor(){super();this.d=null;this.on=true;this.loop=true;this.n=0;this.V=[];this.port.onmessage=e=>{const m=e.data;if(m==='__stop')this.on=false;else if('loop'in m)this.loop=m.loop;else{this.d=m.d;this.V=[]}}}
/* with several gates or speeds, every channel plays the sound on its own */
process(i,o,p){const D=this.d,O=o[0];if(!D)return this.on;if(i.length){const at=(X,c,q)=>X.length>2?X[c]||Z0:X.length&&(X.length>1||!q[0])?X[0]:q;for(let c=0;c<O.length;c++)this.voice(c,at(i[0],c,p.gate),at(i[1],c,p.speed),[O[c]],D)}else this.voice(0,p.gate,p.speed,O,null);
 const v=this.V[0];if(!(this.n=(this.n+1)%8))this.port.postMessage(v.run?v.pos/D[0].length:-1);return this.on}
voice(q,G,S,O,mix){const D=this.d,N=D[0].length,v=this.V[q]||(this.V[q]={pos:0,run:false,re:false,was:false,lv:0});
 for(let k=0;k<128;k++){const g=(G.length>1?G[k]:G[0])>.5;if(g&&!v.was)v.re=true;v.was=g;const off=v.re||!v.run||this.loop&&!g;
  v.lv=off?Math.max(0,v.lv-1/128):Math.min(1,v.lv+1/128);if(!v.lv){if(v.re){v.re=false;v.run=true;v.pos=0}else if(off)v.run=false}
  if(!v.run)continue;const f=Math.floor(v.pos),t=v.pos-f,w=j=>j<N?j<0?0:j:this.loop?j-N:N-1,L=mix?D.length:O.length;
  for(let c=0;c<L;c++){const x=D[c]||D[0],a=x[w(f-1)],b=x[w(f)],d=x[w(f+1)],e=x[w(f+2)],y=v.lv*(b+.5*t*(d-a+t*(2*a-5*b+4*d-e+t*(3*(b-d)+e-a))));if(mix)O[0][k]+=y/L;else O[c][k]=y}
  v.pos+=Math.max(.001,S.length>1?S[k]:S[0]);if(v.pos>=N){if(this.loop)v.pos-=N;else{v.run=false;v.lv=0}}}}}
registerProcessor('ps-sample',T);
/* when nobody listens to Gate, a note that is over leaves its place unused, which an Oscillator plays as silence */
const hush=(F,G)=>{for(let c=1;c<F.length;c++)for(let k=0;k<128;k++)if(G[c][k]<.5)F[c][k]=NIL};
/* a Keyboard with notes wired in: passes them on, adds the keys you play yourself, and tells which keys sound */
class K extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'glide',defaultValue:0,automationRate:'k-rate'}]}
constructor(o){super();const p=o.processorOptions;this.w=p.wired;this.hush=p.hush;this.slide=p.slide;this.vel=p.vel;this.on=true;this.own=[];this.rest=new Uint8Array(32);this.lf=new Float32Array(32);this.cur=0;this.lv=new Float32Array(128);this.n=0;this.last='';
 this.port.onmessage=e=>{const m=e.data;if(m==='__stop')this.on=false;else if(m.vel!=null)this.vel=m.vel;else if(m.on!=null)this.own.push({m:m.on,f:440*2**((m.on-69)/12),h:this.cur,c:0,t:2});else{for(const v of this.own)if((m.off==='all'||v.m===m.off)&&v.c)this.rest[v.c]=2;this.own=m.off==='all'?[]:this.own.filter(v=>v.m!==m.off)}}}
process(i,o,p){const[F,G,W]=i,[oF,oG,oV,oN]=o,many=F.length>2&&G.length>2,src=c=>many?c<F.length&&c<G.length?c:-1:c<2?0:-1,has=c=>src(c)>=0&&(this.w.gate?!!G[src(c)]&&G[src(c)][127]>=.5:!!F[src(c)]&&F[src(c)][127]>0);
 for(const v of this.own)if(!v.c){const used=c=>this.own.some(x=>x!==v&&x.c===c);let c=31;while(c>0&&(used(c)||has(c)))c--;if(!c){c=31;while(c>1&&used(c))c--}v.c=c}
 for(let c=31;c>=0;c--){const top=this.own[this.own.length-1],v=c?this.own.find(x=>x.c===c):top,f=oF[c],g=oG[c],w=oV[c],k=src(c);
  if(v){const gl=p.glide[0],go=x=>x&&gl>.001?v.f+(x-v.f)*Math.exp(-384/(sampleRate*gl)):v.f;if(c){v.h=this.slide?go(v.h):v.f;this.lf[c]=v.h}else this.cur=go(this.cur);f.fill(c?v.h:this.cur);g.fill(v.t>0?0:1);w.fill(this.vel)}
  else if(this.rest[c]||k<0){if(this.rest[c])this.rest[c]--;f.fill(this.lf[c]||NIL);g.fill(0);w.fill(0)}
  else{const a=F[k],b=G[k],d=W.length>2?W[k]:W[0];if(this.w.freq&&a)f.set(a);else f.fill(261.6256);if(!this.w.gate)for(let q=0;q<128;q++)g[q]=f[q]>0?1:0;else if(b)g.set(b);else g.fill(0);if(!this.w.vel)w.fill(this.vel);else if(d)w.set(d);else w.fill(0);this.lf[c]=f[127]}
  if(c)for(let q=15;q<128;q+=16)if(g[q]>=.5){const m=Math.round(69+12*Math.log2(f[q]/440));if(m>=0&&m<128&&w[q]>this.lv[m])this.lv[m]=w[q]}}
 for(const v of this.own)if(v.t)v.t--;
 if(this.hush)hush(oF,oG);
 for(let q=0;q<128;q++)oN[0][q]=oF[0][q]>0?69+12*Math.log2(oF[0][q]/440):0;
 if(!(this.n=(this.n+1)%6)){const L=[];for(let m=0;m<128;m++)if(this.lv[m]>0)L.push(m,Math.round(this.lv[m]*100)/100);this.lv.fill(0);const k=L.join();if(k!==this.last){this.last=k;this.port.postMessage(L)}}
 return this.on}}
registerProcessor('ps-keys',K);
/* a Feedback Zone's way back: what one side writes in a block, the other side reads in the next block, whichever of the two runs first */
const LOOPS=new Map();
class F extends AudioWorkletProcessor{constructor(o){super();const p=o.processorOptions;this.w=p.write;this.k=p.key;this.n=p.many||2;this.on=true;if(!LOOPS.has(this.k))LOOPS.set(this.k,[0,1].map(()=>({t:-1,c:Array.from({length:this.n},()=>new Float32Array(128))})));this.b=LOOPS.get(this.k);this.port.onmessage=()=>{this.on=false;LOOPS.delete(this.k)}}
process(i,o){const q=Math.round(currentFrame/128),B=this.b,last=()=>B[0].t>B[1].t?B[0]:B[1];
 /* the browser sometimes skips a node for one block. Then the last block is used again, or a held number would turn into 0 for good */
 if(this.w){const a=i[0]||[],b=B[q&1],L=last(),now=B.r===q,miss=this.after&&!now||!a.length;this.after=now||this.after&&miss;
  for(let c=0;c<this.n;c++){const s=this.n>2&&a.length>2?a[c]:a[c]||a[0];if(miss)b!==L&&b.c[c].set(L.c[c]);else if(s)b.c[c].set(s);else b.c[c].fill(0)}b.t=q}
 else{B.r=q;const b=B[(q+1)&1].t===q-1?B[(q+1)&1]:B[0].t<q&&B[1].t<q?last():null;if(b&&b.t>=0)for(let c=0;c<o[0].length;c++)o[0][c].set(b.c[c])}return this.on}}
registerProcessor('ps-loop',F);
```

## F. Core engine source

The engine code the nodes run on, as it is in the app. The interface code (dragging, menus, rendering node boxes) is described in Part 1 instead.

### Sound helpers: envelope, quantizer, limiter, units, slider mapping, noise, reverb impulse, pointer, clock
```js
function envRun(st,G,A,D,S,R,out,sr){const ia=1/(Math.max(A,5e-4)*sr),cd=Math.exp(-4/(Math.max(D,5e-4)*sr)),cr=Math.exp(-4/(Math.max(R,5e-4)*sr)),sus=Math.min(1,Math.max(0,S)),g1=G.length>1;
  for(let k=0;k<out.length;k++){const g=(g1?G[k]:G[0])>=0.5;if(g&&!st.g)st.s=1;else if(!g&&st.g)st.s=3;st.g=g;
    if(st.s===1){st.v+=ia;if(st.v>=1){st.v=1;st.s=2}}else if(st.s===2)st.v=sus+(st.v-sus)*cd;else if(st.s===3)st.v*=cr;out[k]=st.v}}
function qcalc(sc,root,oct,rng,v){const L=sc.length,R=Math.max(1,Math.round(rng)),N=L*R+1,i=Math.min(N-1,Math.floor(Math.max(0,Math.min(1,v||0))*N)),o=Math.floor(i/L);return 12*(Math.round(oct)+1)+root+sc[i-o*L]+12*o}

let MATHOK=false;
const MATHP=Promise.race([(async()=>{if(!ctx.audioWorklet)return false;
  for(const url of [URL.createObjectURL(new Blob([MATHSRC],{type:'application/javascript'})),'data:application/javascript;charset=utf-8,'+encodeURIComponent(MATHSRC)])
    try{await ctx.audioWorklet.addModule(url);return true}catch(e){}
  return false})(),new Promise(r=>setTimeout(()=>r(false),3000))]).then(ok=>MATHOK=ok);
let loopKey=0;const quiet=ctx.createGain();quiet.gain.value=0;quiet.connect(ctx.destination); /* keeps nodes running that make no sound */
const master=ctx.createGain();
const lim=ctx.createDynamicsCompressor();
lim.threshold.value=-4;lim.knee.value=0;lim.ratio.value=20;lim.attack.value=0.002;lim.release.value=0.12;
master.connect(lim);lim.connect(ctx.destination);

const now=()=>ctx.currentTime;
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const mtof=m=>440*Math.pow(2,(m-69)/12);
const NN=['C','C#','D','D#','E','F','F#','G','G#','A','A#','B'];
const nname=m=>NN[((m%12)+12)%12]+(Math.floor(m/12)-1);
const smooth=(p,v)=>{p.cancelScheduledValues(now());p.setTargetAtTime(v,now(),0.012)};
const fire=(o,on,t)=>o.L.forEach(f=>f(on,t));
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

const fmt=(v,u)=>{const a=Math.abs(v);
  if(u==='Hz')return a>=1000?(v/1000).toFixed(2)+' kHz':(a<10?v.toFixed(2):v.toFixed(a<100?1:0))+' Hz';
  if(u==='s')return!a?'0 s':a<1?(v*1000).toFixed(a<0.01?1:0)+' ms':v.toFixed(2)+' s';
  if(u==='dB')return v.toFixed(1)+' dB';
  if(u==='%')return Math.round(v*100)+'%';
  if(u==='note')return nname(Math.round(v));
  if(u==='ct')return Math.round(v)+' ct';
  if(u==='°')return(+v.toFixed(1))+'°';
  if(u==='st')return(v>0?'+':'')+Math.round(v)+' st';
  if(u==='bpm')return Math.round(v)+' bpm';
  if(u==='x')return '×'+(+v.toFixed(2));
  if(u==='int')return String(Math.round(v));
  if(u==='bit')return Math.round(v)+' bit';
  return a>=1000?v.toFixed(0):a>=100?v.toFixed(1):a>0&&a<0.1?String(+v.toPrecision(2)):v.toFixed(2);
};
const toV=(p,t)=>{t=clamp(t,0,1);let v;
  if(p.log)v=p.min*Math.pow(p.max/p.min,t);
  else if(p.sym){const u=2*t-1;v=Math.sign(u)*Math.pow(Math.abs(u),p.curve||1)*p.max}
  else v=p.min+(p.max-p.min)*Math.pow(t,p.curve||1);
  return p.int?Math.round(v):v};
const toT=(p,v)=>{
  if(p.log)return clamp(Math.log(Math.max(v,p.min)/p.min)/Math.log(p.max/p.min),0,1);
  if(p.sym){const u=Math.sign(v)*Math.pow(Math.min(Math.abs(v)/p.max,1),1/(p.curve||1));return(u+1)/2}
  return Math.pow(clamp((v-p.min)/(p.max-p.min),0,1),1/(p.curve||1))};

const P=(id,label,min,max,v,o={})=>({id,label,min,max,v,...o});
const S=(id,label,opts,v)=>({id,label,opts,v,sel:true});
const LBL={on:'On',off:'Off',last:'Last',all:'All',linear:'Linear',ease:'Ease',constant:'Constant',guitar:'Guitar body',piano:'Piano wire',value:'Value',color:'Color',rgb:'RGB',hsv:'HSV',sine:'Sine',square:'Square',sawtooth:'Saw',triangle:'Triangle',white:'White',pink:'Pink',brown:'Brown',lowpass:'Lowpass',highpass:'Highpass',bandpass:'Bandpass',notch:'Notch',peaking:'Peaking EQ',lowshelf:'Low shelf',highshelf:'High shelf',allpass:'Allpass',soft:'Soft clip',hard:'Hard clip',fold:'Wavefold',tube:'Tube',waveform:'Waveform',spectrum:'Spectrum',motion:'Motion',brightness:'Brightness',gaussian:'Gaussian',box:'Box',screen:'Screen','256':'256 px','512':'512 px','1024':'1024 px',repeat:'Repeat',extend:'Extend',clip:'Clip',unit:'0 to 1',signed:'-1 to 1',byte:'0 to 255',imagenet:'ImageNet',stretch:'Stretch',right:'Right',left:'Left',up:'Up',down:'Down'};

/* ---------- helpers for sound ---------- */
const noiseBufs={};
function noiseBuf(type){
  if(noiseBufs[type])return noiseBufs[type];
  const L=ctx.sampleRate*3,b=ctx.createBuffer(1,L,ctx.sampleRate),d=b.getChannelData(0);
  let b0=0,b1=0,b2=0,b3=0,b4=0,b5=0,b6=0,last=0;
  for(let i=0;i<L;i++){const w=Math.random()*2-1;
    if(type==='white')d[i]=w*0.8;
    else if(type==='pink'){b0=.99886*b0+w*.0555179;b1=.99332*b1+w*.0750759;b2=.969*b2+w*.153852;b3=.8665*b3+w*.3104856;b4=.55*b4+w*.5329522;b5=-.7616*b5-w*.016898;d[i]=(b0+b1+b2+b3+b4+b5+b6+w*.5362)*.11;b6=w*.115926}
    else{last=(last+.02*w)/1.02;d[i]=last*3.5}}
  return noiseBufs[type]=b}
/* how a wooden instrument body answers a tap, a little different in each ear. Soundboard: a crowd of resonances from 55 Hz up, the high ones fading sooner.
   Guitar body: the measured resonances of a Gibson Hummingbird (D. Russell, modal analysis), then a crowd above them. Each is [Hz, strength, seconds to fade] */
const GBODY=[[59,.05,.4],[103,1,.4],[188,.75,.3],[202,1,.28],[223,.3,.26],[231,.6,.25],[262,.35,.22],[315,.45,.2],[385,.35,.17],[481,.35,.15],[749,.4,.11]];
function bodyIR(sec,kind){const sr=ctx.sampleRate,L=Math.max(64,Math.floor(sr*Math.min(sec*1.3,3))),b=ctx.createBuffer(2,L,sr),D=[b.getChannelData(0),b.getChannelData(1)];let s=7;const rn=()=>(s=(s*16807)%2147483647)/2147483647;
  const ring=(f,A,T,g,flip)=>{const w=2*Math.PI*f/sr,e=Math.exp(-6.9/(T*sr)),c=2*e*Math.cos(w),q=e*e,p=[A*g*(0.6+0.8*rn()),A*g*(0.6+0.8*rn())*(rn()<flip?-1:1)];let y=0,z=e*Math.sin(w);for(let i=0;i<L;i++){D[0][i]+=p[0]*y;D[1][i]+=p[1]*y;const x=c*z-q*y;y=z;z=x}};
  if(kind==='guitar'){const k=sec/0.5;for(const[f,A,T]of GBODY)ring(f,A*(f<150?11:16),T*k,1,0);for(let f=560;f<9000;f*=1.02+0.05*rn())ring(f,30*Math.pow(f/560,0.45)/(1+Math.pow(f/5000,3)),k*0.13*Math.pow(560/f,0.75),rn()<0.5?-1:1,0.3)}
  else for(let f=55;f<7000;f*=1.012+0.03*rn())ring(f,Math.sqrt(f)*Math.min(1,f/140)/(1+Math.pow(f/1800,2)),sec*Math.pow(200/Math.max(f,120),0.55),rn()<0.5?-1:1,0.25);
  return b}
function impulse(sec,kind){if(kind&&kind!=='room')return bodyIR(sec,kind);const L=Math.max(64,Math.floor(ctx.sampleRate*sec)),b=ctx.createBuffer(2,L,ctx.sampleRate);
  for(let ch=0;ch<2;ch++){const d=b.getChannelData(ch);for(let i=0;i<L;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/L,3.2)}return b}
const dryWet=(R,mix)=>{const i=R.gain(1),d=R.gain(1-mix),w=R.gain(mix),o=R.gain(1);i.connect(d);d.connect(o);w.connect(o);return{i,d,w,o}};

/* ---------- pointer and audio clock ---------- */
const MOUSE={x:0.5,y:0.5,d:0,L:new Set()};
const mouseUV=(cx,cy)=>{const r=ed.getBoundingClientRect(),sd=Math.max(r.width,r.height)||1;return[(cx-r.left-(r.width-sd)/2)/sd,1-(cy-r.top-(r.height-sd)/2)/sd]};
const mouseSet=(e,d)=>{if(e&&e.clientX!=null){const[x,y]=mouseUV(e.clientX,e.clientY);MOUSE.x=x;MOUSE.y=y}if(d!=null)MOUSE.d=d;MOUSE.L.forEach(f=>f())};
addEventListener('pointermove',e=>mouseSet(e),{passive:true});
addEventListener('pointerdown',e=>mouseSet(e,1),true);
addEventListener('pointerup',e=>mouseSet(e,0),true);addEventListener('pointercancel',()=>mouseSet(null,0),true);
let ATv=0,ATp=performance.now(),paused=false,VT=0;
function AT(){const p=performance.now();
  if(ctx.state==='running'){let t=ctx.currentTime;const ts=ctx.getOutputTimestamp?.();if(ts&&ts.contextTime>0&&ts.performanceTime>0)t=ts.contextTime+(p-ts.performanceTime)/1000;
    if(!(t<ATv&&ATv-t<0.05))ATv=t}else if(!paused)ATv+=(p-ATp)/1000;
  ATp=p;return ATv}
```

### String model
```js
/* a real string: up to 64 vibration modes, set going by a felt hammer pressed against them step by step, or by a pluck.
   Hammer and string figures are measurements of grand pianos by key (Chaigne & Askenfelt; Bank et al. 2003), blended between keys */
function stringCore(sr){
  const V=[],TAU=2*Math.PI,at=(m,X,Y)=>{let i=0;while(i<X.length-2&&m>X[i+1])i++;const t=Math.min(1.3,Math.max(-0.7,(m-X[i])/(X[i+1]-X[i])));return Math.exp(Math.log(Y[i])*(1-t)+Math.log(Y[i+1])*t)};
  const rnd=(a,b)=>{const x=Math.sin(a*12.9898+b*78.233)*43758.5453;return x-Math.floor(x)},G=new Uint8Array(33);
  /* guitar strings, one entry each from low E to high E: open note, pull (N), stiffness, loss at all pitches, extra loss at high pitches. Stiffness is worked out from their thickness, length and pull */
  const GTR={steel:{L:0.628,N:[40,45,50,55,59,64],T:[115,130,135,135,104,103],B:[9.3e-5,5.9e-5,3.8e-5,2.9e-5,6.4e-5,2.1e-5],a:[0.8,0.85,0.9,1,1.1,1.3],b:[1.4e-8,1.3e-8,1.1e-8,1e-8,6e-9,5e-9]},
    nylon:{L:0.65,N:[40,45,50,55,59,64],T:[70,73,69,55,52,70],B:[1e-5,1e-5,1.2e-5,1.1e-4,5e-5,2.1e-5],a:[1.2,1.3,1.5,2,2,2.2],b:[3e-8,3e-8,3e-8,6e-8,5e-8,4.5e-8]}};
  const turn=v=>{for(let k=0;k<v.n;k++){const s=v.sg[k]+(v.damp?6.9/v.rel*(0.7+Math.min(2,v.w[k]/6000)):0),e=Math.exp(-s/sr);v.cr[k]=Math.cos(v.w[k]/sr)*e;v.ci[k]=Math.sin(v.w[k]/sr)*e}};
  const strike=(o)=>{const f=Math.min(sr*0.4,Math.max(16,o.freq)),m=69+12*Math.log2(f/440),g=GTR[o.wire],q=g?Math.max(0,g.N.filter(x=>x<=m+0.5).length-1):0,fo=g?440*2**((g.N[q]-69)/12):1,B=(g?g.B[q]*(f/fo)**2:at(m,[21,36,60,96],[3e-4,9e-5,3.8e-4,8.6e-3]))*Math.max(0,o.stiff),M=g?g.T[q]/(4*g.L*fo*f):at(m,[36,60,96],[35e-3,3.93e-3,0.467e-3]),LN=g?g.L*fo/f:0.62*261.63/f,a=Math.min(0.5,Math.max(0.01,o.pos)),dec=Math.max(0.01,o.decay);
    const T=Math.min(20,11*2**((60-m)/13)),top=Math.min(sr*0.45,13000),vel=Math.min(1,Math.max(0,o.vel)),hard=Math.min(1,Math.max(0,o.hard));if(vel<=0)return;
    let N=0;while(N<(g?100:64)&&f*(N+1)*Math.sqrt((1+B*(N+1)**2)/(1+B))<top)N++;N=Math.max(1,N);const Z=2*N,v={n:N,N,t:0,on:true,ch:o.ch,damp:false,rel:0.2,hit:true,quiet:0,lvl:1};for(const k of['w','sg','cr','ci','re','im','ow','S','c','sr4','si4'])v[k]=new Float64Array(Z);
    for(let k=0;k<N;k++){const n=k+1,w=TAU*f*n*Math.sqrt((1+B*n*n)/(1+B));v.w[k]=w;const near=(c,b)=>1/(1+((w/TAU-c)/b)**2);v.sg[k]=(g?g.a[q]*Math.sqrt(f/fo)+g.b[q]*w*w+1.5*near(103,7)+2.5*near(196,14):6.9/T+6.25e-9*w*w)*(0.75+0.5*rnd(n,Math.round(m)))/dec;v.S[k]=Math.sin(n*Math.PI*a);v.c[k]=2*v.S[k]/(M*w);v.ow[k]=(n&1?1:-1)*n*4*Math.PI*M*f*f*(g?(o.wire==='nylon'?0.44:0.26)*at(m,[40,55,64,71,76,88],[1,0.95,1.3,1.3,0.75,0.9]):0.022*at(m,[21,36,60,84,96,108],[1.7,1.7,2.1,1.6,2.8,3.6]));
      const e=Math.exp(-v.sg[k]/sr/4);v.sr4[k]=Math.cos(w/sr/4)*e;v.si4[k]=Math.sin(w/sr/4)*e}
    v.det=o.det;v.m=m;
    v.mix=g?0.3:0.12;
    /* pluck: pulled aside with a set force by a finger or pick of some width, held still, then let go. It starts from rest, so the steady pull itself is taken out */
    if(o.how==='pluck'){const wide=0.001+0.014*(1-hard)**1.5,h=0.0035*vel**1.2*(g?1:0.5)*a*(1-a)/0.1476*Math.sqrt(g?fo/f:1);v.dc=0;for(let k=0;k<N;k++){const n=k+1;v.im[k]=2*h/(n*n*Math.PI**2*a*(1-a))*v.S[k]*Math.exp(-0.5*(n*Math.PI*wide/LN)**2);v.dc-=v.ow[k]*v.im[k]}split(v)}
    else{v.mh=at(m,[36,60,84],[4.9e-3,2.97e-3,2.2e-3]);v.p=at(m,[36,60,84],[2.3,2.5,3]);v.K=at(m,[36,60,84],[4e8,4.5e9,1e12])*10**((hard-0.5)*2.4);v.yh=0;v.vh=0.35+5.2*vel**1.6;v.free=0}
    turn(v);V.push(v);while(V.length>o.room){let q=0;for(let i=1;i<V.length-1;i++)if(V[i].lvl<V[q].lvl)q=i;V.splice(q,1)}};
  /* the two or three strings of a key: most of the sound fades fast, a little of it, slightly out of tune, fades slowly */
  const split=v=>{const N=v.n;v.hit=false;let j=N;for(let k=0;k<N;k++){if(k>=20)break;const q=v.mix+0.2*rnd(k+7,Math.round(v.m)+3);v.w[j]=v.w[k]*2**(v.det*(0.5+rnd(k,5))/1200);v.sg[j]=v.sg[k]*0.28;v.ow[j]=v.ow[k];v.re[j]=v.re[k]*q;v.im[j]=v.im[k]*q;v.re[k]*=1-q;v.im[k]*=1-q;j++}v.n=j;turn(v)};
  const contact=(v,out,i)=>{const N=v.n,dt=1/(sr*4);let s=0;for(let u=0;u<4;u++){let y=0;for(let k=0;k<N;k++)y+=v.S[k]*v.im[k];const d=v.yh-y,F=d>0?v.K*Math.pow(d,v.p):0;v.vh-=F/v.mh*dt;v.yh+=v.vh*dt;v.free=F>0?0:v.free+dt;
      for(let k=0;k<N;k++){const r=v.re[k]+v.c[k]*F*dt,m=v.im[k];v.re[k]=r*v.sr4[k]-m*v.si4[k];v.im[k]=r*v.si4[k]+m*v.sr4[k]}}
    for(let k=0;k<N;k++)s+=v.ow[k]*v.im[k];out[i]+=s;v.t+=1/sr;if((v.free>0.002&&v.t>0.001)||v.t>0.02)split(v)};
  const run=(v,out,a,b)=>{let i=a;while(i<b&&v.hit)contact(v,out,i++);if(i>=b)return;let top=0;if(v.dc){const e=Math.exp(-1/(0.008*sr));for(let j=i;j<b;j++){out[j]+=v.dc;v.dc*=e}if(Math.abs(v.dc)<1e-6)v.dc=0}for(let k=0;k<v.n;k++){let r=v.re[k],m=v.im[k];const c=v.cr[k],s=v.ci[k],o=v.ow[k];for(let j=i;j<b;j++){const q=r*c-m*s;m=r*s+m*c;r=q;out[j]+=o*m}
      const A=Math.abs(o)*Math.hypot(r,m);if(A<2e-6){const l=--v.n;for(const x of['w','sg','cr','ci','re','im','ow'])v[x][k]=v[x][l];k--;continue}v.re[k]=r;v.im[k]=m;top+=A}v.lvl=top};
  return{render(out,P,how,wire){const n=out.length,at0=(k,i)=>P[k].length>1?P[k][i]:P[k][0];out.fill(0);const ped=P.pedal[0]>=0.5,set=()=>{for(const v of V)if(!v.damp&&!v.on&&!ped){v.damp=true;v.rel=Math.max(0.01,P.release[0]);if(!v.hit)turn(v)}else if(v.damp&&v.hit===false&&!v.dt){v.dt=1;turn(v)}};set();
      /* a keyboard sends channel 0 for its newest key and one more channel per held key; anything else sends one */
      let a=0;const go=b=>{if(b>a)for(const v of V)run(v,out,a,b);a=b},Fs=P.freqs||[P.freq],Gs=P.gates||[P.gate],w=P.w||{},N=Math.max(0,...Object.values(w)),of=(X,n,c)=>n?c<=n?X[c]:null:X[0],ev=[];
      for(let c=0;c<33;c++){const on=N?c>0&&c<=N:c===0,g=on?of(Gs,w.gate,c):null,f=on?of(Fs,w.freq,c):null;if(!g||!f){if(G[c]){G[c]=0;ev.push([0,c,0])}continue}
        for(let i=0;i<g.length;i++){const x=g[i]>=0.5&&(!w.freq||f[f.length>1?i:0]>0)?1:0;if(x!==G[c]){G[c]=x;ev.push([i,c,x])}}}
      ev.sort((p,q)=>p[0]-q[0]);
      for(const[i,c,x]of ev){go(i);if(x){const f=of(Fs,w.freq,c),o={how,wire,ch:c,freq:f[f.length>1?i:0]},W=P.vels;for(const k of['vel','hard','pos','decay','stiff','det'])o[k]=at0(k,i);if(W){const v=of(W,w.vel,c)||W[0];o.vel=v[v.length>1?i:0]}for(const k in P.more)if(c<=w[k])o[k]=P.more[k][c][i];o.room=N>12?64:16;strike(o)}else{for(const v of V)if(v.ch===c)v.on=false;set()}}
      go(n);for(let i=V.length-1;i>=0;i--)if(!V[i].hit&&!V[i].n)V.splice(i,1);return V.length},voices:V}}
```

### Sound files
```js
/* John F. Kennedy, 20 January 1961, public domain, from commons.wikimedia.org/wiki/File:JFK_inaugural_address.ogg */
const SNDS=new Map([['asknot','data:audio/mpeg;base64,…']]),SBUF=new Map();
const readSnd=async k=>{const u=SNDS.get(k);if(!u)return null;if(!SBUF.has(k))try{const b=atob(u.slice(u.indexOf(',')+1)),a=new Uint8Array(b.length);for(let i=0;i<b.length;i++)a[i]=b.charCodeAt(i);SBUF.set(k,await ctx.decodeAudioData(a.buffer))}catch(e){return null}return SBUF.get(k)};
function loadSndFile(n,file,noUndo){const r=new FileReader();r.onload=async()=>{const u=r.result;let h=2166136261;for(let i=0;i<u.length;i+=1+(u.length>>16))h=Math.imul(h^u.charCodeAt(i),16777619);const k=(h>>>0).toString(36)+u.length.toString(36);SNDS.set(k,u);
    if(!await readSnd(k)){SNDS.delete(k);return toast('That file could not be opened as a sound')}const m=node(n.id);if(!m)return;if(!noUndo)pushUndo();m.snd=k;unlink(m);rebuildNode(m);refresh();commit()};r.readAsDataURL(file)}
/* the shape of a sound, green up to where it is playing */
function waveView(cv,I,B){const g=cv.getContext('2d');
    let was='',top=null,W=0;const peaks=()=>{W=cv.width;top=new Float32Array(W);if(!B)return;const x=B.getChannelData(0),s=x.length/W;let m=1e-6;for(let i=0;i<W;i++){let v=0;const e=Math.min(x.length,(i+1)*s);for(let j=Math.floor(i*s);j<e;j+=1+(s>>9))v=Math.max(v,Math.abs(x[j]));top[i]=v;m=Math.max(m,v)}for(let i=0;i<W;i++)top[i]/=m};
    I.draw=()=>{if(!cv.clientWidth)return;if(cv.width!==Math.round(cv.clientWidth*dpr)){cv.width=Math.round(cv.clientWidth*dpr);cv.height=Math.round(cv.clientHeight*dpr)}const at=Math.round((I.at<0?-1:I.at)*cv.width),k=at+'|'+cv.width+'|'+cv.height;if(k===was)return;was=k;if(!top||W!==cv.width)peaks();
      const H=cv.height,p=Math.max(2,Math.round(2*dpr));g.clearRect(0,0,W,H);for(let i=0;i<W;i+=p+1){let v=0;for(let j=i;j<i+p&&j<W;j++)v=Math.max(v,top[j]);const h=Math.max(1,v*H*.86);g.fillStyle=i<=at?'#6fd3a8':'#4b515b';g.fillRect(i,(H-h)/2,p,h)}}}
/* plays a sound with Gate, Speed and Play */
function playSnd(n,R,W,B){if(!MATHOK)return{};
  const w=R.add(new AudioWorkletNode(ctx,'ps-sample',{numberOfInputs:W?2:0,numberOfOutputs:1,outputChannelCount:[W?W+1:Math.min(2,B?.numberOfChannels||1)]})),ins={};if(W)['gate','speed'].forEach((k,i)=>{(ins[k]=R.gain(1)).connect(w,0,i)});const I={at:-1,ins,ap:{gate:w.parameters.get('gate'),speed:w.parameters.get('speed')},outs:{out:w},set(id,v){if(id==='play')w.port.postMessage({loop:v!=='once'})},kill(){w.port.postMessage('__stop')}};
    if(B)w.port.postMessage({d:Array.from({length:Math.min(2,B.numberOfChannels)},(_,c)=>B.getChannelData(c))});w.port.onmessage=e=>{I.at=e.data};return I}
```

### Spectrogram worklets
```js
const SPECSRC=String.raw`(()=>{/* sound <-> picture column. ROWS pitches from F0 to F1, evenly spaced in octaves; brightness = amplitude^GAM */
const ROWS=1024,F0=40,F1=16000,GAM=.5,FN=4096,HOP=1024,OCT=Math.log2(F1/F0);
class FFT{constructor(n){this.n=n;this.c=new Float32Array(n/2);this.s=new Float32Array(n/2);for(let i=0;i<n/2;i++){this.c[i]=Math.cos(2*Math.PI*i/n);this.s[i]=Math.sin(2*Math.PI*i/n)}this.r=new Uint32Array(n);const b=Math.log2(n);for(let i=0;i<n;i++){let x=i,y=0;for(let k=0;k<b;k++){y=y<<1|x&1;x>>=1}this.r[i]=y}}
 run(re,im,inv){const n=this.n,R=this.r;for(let i=0;i<n;i++){const j=R[i];if(j>i){let t=re[i];re[i]=re[j];re[j]=t;t=im[i];im[i]=im[j];im[j]=t}}
  for(let m=2;m<=n;m<<=1){const h=m>>1,st=n/m;for(let k=0;k<h;k++){const c=this.c[k*st],s=inv?this.s[k*st]:-this.s[k*st];for(let i=k;i<n;i+=m){const j=i+h,a=re[j]*c-im[j]*s,b=re[j]*s+im[j]*c;re[j]=re[i]-a;im[j]=im[i]-b;re[i]+=a;im[i]+=b}}}}}
const WIN=Float32Array.from({length:FN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/FN)),rowF=r=>F0*2**(OCT*(r+.5)/ROWS);
class Ear{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.buf=new Float32Array(FN);this.p=0;this.c=0;this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.m=new Float32Array(FN/2+1);
  this.lo=new Float32Array(ROWS);this.hi=new Float32Array(ROWS);for(let r=0;r<ROWS;r++){this.lo[r]=rowF(r-.5)*FN/sr;this.hi[r]=rowF(r+.5)*FN/sr}}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%FN;return++this.c>=HOP?(this.c=0,true):false}
 column(){const{re,im,m,buf,p}=this;for(let i=0;i<FN;i++){re[i]=buf[(p+i)%FN]*WIN[i];im[i]=0}this.f.run(re,im);for(let i=0;i<=FN/2;i++)m[i]=Math.hypot(re[i],im[i])*4/FN;
  const o=new Float32Array(ROWS),at=b=>{const i=Math.floor(b),t=b-i,a=m[i-1]||0,c=m[i]||0,d=m[i+1]||0,e=m[i+2]||0;/* smooth curve through the four nearest */return Math.max(0,c+.5*t*(d-a+t*(2*a-5*c+4*d-e+t*(3*(c-d)+e-a))))};
  for(let r=0;r<ROWS;r++){const l=this.lo[r],h=this.hi[r];let v=at((l+h)/2);for(let i=Math.ceil(l);i<=h;i++)v=Math.max(v,m[i]||0);o[r]=Math.pow(v,GAM)}return o}}
class Voice{constructor(sr){this.sr=sr;this.f=new FFT(FN);this.ph=new Float32Array(FN/2+1);this.np=new Float32Array(FN/2+1);this.a=new Float32Array(FN/2+1);this.re=new Float32Array(FN);this.im=new Float32Array(FN);this.out=new Float32Array(FN);this.o=0;this.left=0;this.col=null;
  this.pos=new Float32Array(FN/2+1);this.comp=new Float32Array(FN/2+1);this.was=new Float32Array(FN/2+1);this.age=new Float32Array(FN/2+1);this.sum=new Float64Array(FN/2+2);this.nz=new Float32Array(FN/2+1);for(let i=0;i<=FN/2;i++){const f=i*sr/FN;this.pos[i]=f>0?Math.log2(f/F0)/OCT*ROWS-.5:-9;const w=f*(2**(OCT/ROWS)-1)*FN/sr;this.comp[i]=1/(1+0*w)}}
 frame(){const{re,im,a,ph,np,pos,comp,col}=this,N=FN/2;let any=0;for(let i=0;i<=N;i++){const q=pos[i],r=Math.floor(q);let v=0;if(col&&r>=-1&&r<ROWS){const t=q-r;v=(col[r]||0)*(1-t)+(col[r+1]||0)*t}a[i]=v>.012?Math.pow(Math.min(v,1.5),1/GAM)*comp[i]:0;any+=a[i];np[i]=9e9}
  if(any>1e-7){const w=2*Math.PI*HOP/FN;
   const{was,age,sum,nz}=this,cum=new Float32Array(N+1);for(let i=0;i<=N;i++){sum[i+1]=sum[i]+a[i];nz[i]=1}
   for(let i=2;i<N-1;i++){const y=a[i];if(!(y>0&&y>a[i-1]&&y>=a[i+1]))continue;const den=a[i-1]-2*y+a[i+1],d=den?.5*(a[i-1]-a[i+1])/den:0,p=(ph[i]+w*(i+d))%(2*Math.PI),W=16,lo=Math.max(1,i-W),hi=Math.min(N,i+W),k0=Math.max(lo,i-3),k1=Math.min(hi,i+3),bg=(sum[hi+1]-sum[k1+1]+sum[k0]-sum[lo])/Math.max(1,hi-k1+k0-lo),out=y/(bg+1e-9);
     let old=0;for(let k=i-1;k<=i+1;k++)if(age[k]&&Math.abs(was[k]-i-d)<.25+i*.0015)old=Math.max(old,age[k]);cum[i]=old+1;was[i]=i+d;const tone=Math.max(0,Math.min(1,Math.max((out-3)/2,(old-4)/4)));
     let l=i,h=i;while(l>1&&a[l-1]<=a[l]&&i-l<3+i*.006)l--;while(h<N-1&&a[h+1]<=a[h]&&h-i<3+i*.006)h++;for(let k=l;k<=h;k++){np[k]=p;nz[k]=1-tone}}
   age.set(cum);
   for(let i=0;i<=N;i++){const z=nz[i];ph[i]=np[i]<9e8?np[i]+(z>0?(Math.random()-.5)*6.2832*z:0):Math.random()*6.2832;if(z>0)a[i]*=1+((1.9/(1+Math.max(0,i-170)*.0007))-1)*z}}
  re.fill(0);im.fill(0);for(let i=1;i<N;i++){const s=i&1?-1:1,x=a[i]*Math.cos(ph[i])*s,y=a[i]*Math.sin(ph[i])*s;re[i]=x;im[i]=y;re[FN-i]=x;im[FN-i]=-y}
  if(any>1e-7)this.f.run(re,im,1);let e=0;for(let i=0;i<FN;i++)e+=re[i]*re[i];e=Math.sqrt(e/FN)*.25;/* never louder than a loud tone, whatever the picture */const g=.25/1.5*Math.min(1,.24/(e+1e-9));for(let i=0;i<FN;i++)this.out[(this.o+i)%FN]+=re[i]*WIN[i]*g}
 next(){if(!this.left){this.frame();this.left=HOP}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%FN;return v}}

registerProcessor('ps-ear',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.e=new Ear(sampleRate);this.port.onmessage=()=>this.on=false}
process(i){const a=i[0]?.[0];for(let k=0;k<128;k++)if(this.e.push(a?a[k]:0)){const c=this.e.column();this.port.postMessage(c,[c.buffer])}return this.on}});
registerProcessor('ps-voice',class extends AudioWorkletProcessor{constructor(){super();this.on=true;this.v=new Voice(sampleRate);this.t=0;this.port.onmessage=e=>{if(e.data==='__stop')this.on=false;else{this.v.col=e.data;this.t=currentTime}}}
process(i,o){if(this.v.col&&currentTime-this.t>1.5)this.v.col=null;const a=o[0][0];for(let k=0;k<128;k++){const x=this.v.next();a[k]=x>1.5?1.5:x<-1.5?-1.5:x}return this.on}});
/* keeps a sound going as it was: its last moments split into pitches, and every pitch carries on. Steady tones keep their phase and exact pitch, the rest is redrawn at random like real noise */
const SN=8192,SH=2048,SW=Float32Array.from({length:SN},(_,i)=>.5-.5*Math.cos(2*Math.PI*i/SN));
class Sustain{constructor(){this.f=new FFT(SN);this.H=SN+2*SH;this.buf=new Float32Array(this.H);this.p=0;this.mag=new Float32Array(SN/2+1);this.ph=new Float32Array(SN/2+1);this.adv=new Float32Array(SN/2+1);this.tone=new Float32Array(SN/2+1);this.re=new Float32Array(SN);this.im=new Float32Array(SN);this.out=new Float32Array(SN);this.o=0;this.left=0;this.on=false}
 push(x){this.buf[this.p]=x;this.p=(this.p+1)%this.H}
 spec(at){const{re,im,buf,p,H}=this;for(let i=0;i<SN;i++){re[i]=buf[(p+at+i)%H]*SW[i];im[i]=0}this.f.run(re,im);const a=new Float32Array(SN/2+1),q=new Float32Array(SN/2+1);for(let i=0;i<=SN/2;i++){a[i]=Math.hypot(re[i],im[i]);q[i]=Math.atan2(im[i],re[i])}return[a,q]}
 /* a few steps, one per block, so no block takes too long; the sound plays on meanwhile */
 *grab(){const N=SN/2,T=2*Math.PI,wr=x=>x-T*Math.round(x/T),at=this.p,go=n=>(at+n+this.H-this.p)%this.H,[,qa]=this.spec(0);yield;const[,qb]=this.spec(go(SH));yield;const[a,q]=this.spec(go(2*SH));yield;const{mag,ph,adv,tone}=this;mag.set(a);ph.set(q);tone.fill(0);adv.fill(0);
  const sum=new Float64Array(N+2);for(let i=0;i<=N;i++)sum[i+1]=sum[i]+a[i];
  for(let i=1;i<N;i++){if(!(a[i]>1e-7&&a[i]>a[i-1]&&a[i]>=a[i+1]))continue;const w=T*SH*i/SN,d1=wr(qb[i]-qa[i]-w),d2=wr(q[i]-qb[i]-w),lo=Math.max(1,i-16),hi=Math.min(N,i+16),k0=Math.max(lo,i-2),k1=Math.min(hi,i+2),rest=(sum[hi+1]-sum[lo]-(sum[k1+1]-sum[k0]))/Math.max(1,hi-lo-(k1-k0)),out=a[i]/(rest+1e-9),same=Math.abs(wr(d2-d1));
   const t=same<.35&&out>2.2?1:Math.max(0,Math.min(1,(out-5)/3));
   let l=i,h=i;while(l>1&&a[l-1]<=a[l])l--;while(h<N-1&&a[h+1]<=a[h])h++;for(let k=l;k<=h;k++){adv[k]=w+d2;tone[k]=t}}
  this.out.fill(0);this.o=0;this.left=0;/* start where the sound will be once the last step has run */const late=((this.p-at+this.H)%this.H+3*128)/SH;for(let i=0;i<=N;i++)ph[i]+=adv[i]*late;for(let k=1;k<4;k++){this.frame(SN-k*SH);yield}this.on=true}
 frame(skip){const{re,im,mag,ph,adv,tone,out}=this,N=SN/2,T=2*Math.PI;re.fill(0);im.fill(0);
  for(let i=1;i<N;i++){ph[i]=(ph[i]+adv[i])%T;const z=1-tone[i],q=ph[i]+(z>0?Math.random()*T*z:0),g=mag[i]*(1+.95*z),x=g*Math.cos(q),y=g*Math.sin(q);re[i]=x;im[i]=y;re[SN-i]=x;im[SN-i]=-y}
  this.f.run(re,im,1);const g=1/(1.5*SN);for(let i=skip;i<SN;i++)out[(this.o+i-skip)%SN]+=re[i]*SW[i]*g}
 next(){if(!this.left){this.frame(0);this.left=SH}this.left--;const v=this.out[this.o];this.out[this.o]=0;this.o=(this.o+1)%SN;return v}}
{/* a dry run while loading, so the first real one is quick */const s=new Sustain();for(let i=0;i<s.H;i++)s.buf[i]=Math.random()-.5;for(let i=0;i<8;i++){for(const _ of s.grab());for(let k=0;k<SH*2;k++)s.next()}}
registerProcessor('ps-sustain',class extends AudioWorkletProcessor{static get parameterDescriptors(){return[{name:'gate',defaultValue:0}]}
constructor(){super();this.v=[new Sustain(),new Sustain()];this.live=true;this.next=false;this.g=0;this.wait=-1;this.m=0;this.held=false;this.port.onmessage=e=>{if(e.data==='__stop')this.live=false;else{this.next=e.data==='until next';this.held=false;this.wait=-1;this.g=0}}}
process(i,o,p){const I=i[0]||[],O=o[0],G=p.gate,n=O[0].length,st=1/(.015*sampleRate);let on=0;for(let k=0;k<G.length;k++)if(G[k]>.5)on=1;
 if(on&&!this.g)this.wait=this.next?Math.round(.12*sampleRate):0;if(!on&&!this.next){this.held=false;this.wait=-1}if(on&&!this.g&&this.next)this.held=false;this.g=on;
 if(this.wait===0&&this.m===0){this.wait=-1;for(const v of this.v)v.job=v.grab();this.busy=true}else if(this.wait>0)this.wait=Math.max(0,this.wait-n);
 let m=this.m;for(let c=0;c<O.length;c++){const x=I[c]||(I.length===1?I[0]:null),v=this.v[Math.min(c,this.v.length-1)],y=O[c];m=this.m;
  for(let k=0;k<n;k++){const a=x?x[k]:0;v.push(a);m=this.held?Math.min(1,m+st):Math.max(0,m-st);y[k]=m>0?a*(1-m)+v.next()*m:a}}
 this.m=m;
 if(this.busy){let done=true;for(const v of this.v)if(v.job){if(v.job.next().done)v.job=null;else done=false}if(done){this.busy=false;if(this.g||this.next)this.held=true}}
 return this.live}});
})();`;
```

### Perception: atlas, pins, Number, Time
```js
/* perception: nodes that analyse a rendered picture on the CPU */
const PERC=new Map();
function percPut(id,v){const E=PERC.get(id);if(!E)return;Object.assign(E.vals,v);const I=inst.get(id);if(I)for(const k in v){const o=I.outs[k];if(o?.offset){o.offset.cancelScheduledValues(now());o.offset.setTargetAtTime(v[k],now(),0.03)}}}
const PFB=new Map();
function percTarget(sz){let t=PFB.get(sz);if(!t){t=target(sz,gl.UNSIGNED_BYTE);t.buf=new Uint8Array(sz*sz*4);PFB.set(sz,t)}return t}
function buildPerc(){aiSweep();const zs=[];for(const n of G.nodes){const d=DEFS[n.type];if(!d?.percept||(d.pon&&!d.pon(n)))continue;if(n.type==='number'&&!numOn(n)||RESTS.has(n.id)){PERC.delete(n.id);continue}let E=PERC.get(n.id);if(!E||(E.type&&E.type!==n.type))E={st:{},vals:{x:0.5,y:0.5}};E.type=n.type;E.Ps=null;PERC.set(n.id,E);
    if(!d.pins){const l=G.links.find(l=>l.to.n===n.id&&l.to.s==='image');if(!l||!DEFS[node(l.from.n)?.type]?.glsl)continue}
    const Ps={};for(const[sk,k]of Object.entries((typeof d.pins==='function'?d.pins(n):d.pins)||{image:'img'})){const[s,ln]=sk.split('/'),P=build(null,null,null,{inp:[n.id,s],k,ln:+ln||0});if(!P)continue;Ps[sk]={P,k};zs.push(...P.zones,...ensC(P))}E.Ps=Ps}
  for(const[id,E]of[...PERC])if(!node(id)||(E.type&&node(id).type!==E.type))PERC.delete(id);return zs}
const unpackF=b=>{let v=0;if(b[0]){v=(1+b[1]/256+b[2]/65536+(b[3]>>1)/8388608)*2**(b[0]-127);if(b[3]&1)v=-v}return v};
const AW=512;
function runPerc(){const tn=performance.now(),jobs=[],put=n=>v=>percPut(n.id,v);
  for(const n of G.nodes){const d=DEFS[n.type];if(!d?.percept||n.mute)continue;const E=PERC.get(n.id);if(!E?.Ps)continue;if(d.own){d.percept(n,E,tn);continue}
    if(tn-(E.last||0)<(d.every??33))continue;const dt=E.last?Math.min(0.25,(tn-E.last)/1000):DT;E.last=tn;
    jobs.push({n,d,E,dt,pins:Object.entries(E.Ps).map(([sk,{P,k}])=>({sk,P,k,sz:k==='img'?(d.psize||64):1}))})}
  if(!jobs.length)return;const A=percTarget(AW);let x=0,y=0,rh=0;
  for(const j of jobs)for(const p of j.pins){if(x+p.sz>AW){x=0;y+=rh;rh=0}p.x=x;p.y=y;x+=p.sz;rh=Math.max(rh,p.sz)}
  const H=Math.min(AW,y+rh);
  for(const j of jobs)for(const p of j.pins){if(p.y+p.sz>AW)continue;const P=p.P;prepC(P,p.sz,'out');paint(P,'out',A.fb,p.sz,p.x,p.y)}
  gl.bindFramebuffer(gl.FRAMEBUFFER,A.fb);gl.readPixels(0,0,AW,H,gl.RGBA,gl.UNSIGNED_BYTE,A.buf);gl.bindFramebuffer(gl.FRAMEBUFFER,null);
  for(const{n,d,E,dt,pins}of jobs){const R={img:{},val:{},c1:{},dt};E.bufs=E.bufs||{};
    for(const p of pins){if(p.y+p.sz>AW)continue;const o=(p.y*AW+p.x)*4;
      if(p.k==='img'){const L=p.sz*p.sz*4,b=E.bufs[p.sk]&&E.bufs[p.sk].length===L?E.bufs[p.sk]:(E.bufs[p.sk]=new Uint8Array(L));for(let r=0;r<p.sz;r++){const s0=((p.y+r)*AW+p.x)*4;b.set(A.buf.subarray(s0,s0+p.sz*4),r*p.sz*4)}R.img[p.sk]=b}
      else if(p.k==='val')R.val[p.sk]=unpackF(A.buf.subarray(o,o+4));else R.c1[p.sk]=[A.buf[o]/255,A.buf[o+1]/255,A.buf[o+2]/255]}
    try{d.percept(n,R.img.image,d.psize||64,E.st,put(n),R)}catch(e){console.warn(e)}}}

const numHue=k=>`hsl(${(204+k*137.5)%360} 85% 76%)`;
function numRun(n,buf,sz,st,put,R){const el=els.get(n.id),t=el?.querySelector('.numv'),cv=el?.querySelector('.numg');if(!t)return;const W=numWide(n);
  const P=(n.picks||[]).map(k=>k-1),list=W>0||P.length>0;const V=(W?Array.from({length:W},(_,k)=>sampled(n.id,'value',k+1)):[R.val.value||0]).map(v=>v<0&&v>-1e-20?null:v);
  const h=st.h||(st.h=[]);if(st.w!==W){st.w=W;h.length=0}if(st.g!==PGEN+'.'+W){st.g=PGEN+'.'+W;st.k=0}if(!W||st.k++>2)h.push(V); /* the first readings come before the values do */if(h.length>120)h.shift();
  /* a value that is not in use (a key that is up, a repeat that did not run) stays, faded, with the last number it had, until its line has left the graph. Nothing moves while the mouse is down on the list */
  const last=V.map((v,k)=>v??h.findLast(r=>r[k]!=null)?.[k]??null),on=st.on=st.on&&t.matches(':active')?st.on:[...new Set([...last.flatMap((v,k)=>v===null?[]:[k]),...P])].sort((a,b)=>a-b),d=clamp(Math.round(+n.p.dec||0),0,6),sig=list?on.join()+'|'+P:'';
  const show=v=>{const a=Math.abs(v);return!isFinite(v)?String(v):a>=1e6||(a>0&&a<Math.pow(10,-d))?v.toExponential(2):v.toFixed(d)};
  const redo=t.dataset.sig!==sig;if(redo){t.dataset.sig=sig;t.classList.toggle('list',list);t.classList.toggle('two',on.length>4);t.innerHTML=list?on.map(k=>`<button type="button" data-v="${k+1}" class="${P.includes(k)?'on':''}" aria-pressed="${P.includes(k)}" title="${P.includes(k)?'Remove its output':'Give it an output'}" style="color:${numHue(k)}"><i>${k}</i><b></b></button>`).join('')||'–':''}
  if(!list)t.textContent=show(V[0]);else t.querySelectorAll('b').forEach((b,i)=>{const k=on[i];b.textContent=last[k]==null?'–':show(last[k]);b.parentElement.classList.toggle('off',V[k]==null)});if(redo)drawWires();
  const cw=Math.round(cv.clientWidth*dpr),ch=Math.round(cv.clientHeight*dpr);if(!cw||!ch)return;if(cv.width!==cw||cv.height!==ch){cv.width=cw;cv.height=ch}
  const g=cv.getContext('2d'),H=ch;let lo=Infinity,hi=-Infinity;for(const r of h)for(const v of r)if(v!==null&&isFinite(v)){lo=Math.min(lo,v);hi=Math.max(hi,v)}if(!(hi-lo>=1e-6)){lo=isFinite(lo)?lo-.5:0;hi=lo+1}g.clearRect(0,0,cw,H);
  if(lo<0&&hi>0){const z=H-(0-lo)/(hi-lo)*(H-4)-2;g.fillStyle='#ffffff22';g.fillRect(0,Math.round(z),cw,1)}
  g.lineWidth=1.5*dpr;V.forEach((_,k)=>{g.strokeStyle=W?numHue(k):'#8fd3ff';g.beginPath();let pen=false;h.forEach((r,i)=>{const v=r[k];if(v===null||!isFinite(v)){pen=false;return}const X=(i+120-h.length)/119*cw,Y=H-(v-lo)/(hi-lo)*(H-4)-2;pen?g.lineTo(X,Y):g.moveTo(X,Y);pen=true});g.stroke()})}
function sampleRun(n,buf,sz,st,put,R){const b=R.img.color;if(!b)return;let r=0,g=0,bb=0;for(let i=0;i<b.length;i+=4){r+=b[i];g+=b[i+1];bb+=b[i+2]}const N=b.length/4*255;put({r:r/N,g:g/N,b:bb/N})}
function timeRun(n,buf,sz,st,put,R){const I=inst.get(n.id);if(!I?.at)return;if(st.t==null)st.t=I.at(now());st.t+=(R.val.speed||0)*R.dt;put({t:st.t})}
```

### Group sockets shared between levels
```js
const SH=new Map(),sh=(gid,s,id)=>{const k=gid+s+id;let g=SH.get(k);if(!g){g=ctx.createGain();SH.set(k,g)}return g};
/* a group input with `as` uses another input while nothing is wired in. For sound the two are joined here */
const asOf=(n,s)=>{const as=n.type==='group'&&n.io?.ins.find(i=>'i'+i.id===s)?.as;return as?'i'+as:null};
const ASW=new Map();function asWires(){const on=new Set();for(const n of G.nodes)if(n.type==='group')for(const i of n.io?.ins||[])if(i.as&&i.k==='sig'&&!isDriven(n.id,'i'+i.id)){const k=n.id+'.'+i.id;on.add(k);if(!ASW.has(k)){const a=sh(n.id,'i',i.as),b=sh(n.id,'i',i.id);a.connect(b);ASW.set(k,()=>a.disconnect(b))}}for(const[k,f]of ASW)if(!on.has(k)){f();ASW.delete(k)}}
const GBUSY=new Set();function lazy(o,id,key,k,f){Object.defineProperty(o,key,{enumerable:true,get(){const g=id+':'+key;if(GBUSY.has(g))return{e:Z0(k),k};GBUSY.add(g);try{return{e:f(),k}}finally{GBUSY.delete(g)}}})}

const itemP=(d,it)=>it.k==='col'&&!it.any?C(d+it.id,it.name,'#000000'):F(d+it.id,it.name,-10,10,0,{sym:1,curve:2,k:it.k==='col'?'col':'flt'});
const Z0=k=>k==='col'?'vec3(0.)':'0.',KK=k=>k==='col'||k==='vec'?'col':'flt';
```

### Graph: node instances, mute, settings, wires, loop check
```js
const G={nodes:[],links:[],nid:1,lid:1,view:{x:40,y:40,z:1}};
const V=()=>G.view;
const inst=new Map(),els=new Map(),SEL=new Set();let selL=null;
const node=id=>G.nodes.find(n=>n.id===id);
const NOIO={ins:[],outs:[]};
const rrKind=(n,d=0)=>{const l=G.links.find(l=>l.to.n===n.id&&l.to.s==='in'),s=l&&node(l.from.n);if(!s||d>30)return'any';if(s.type==='reroute')return rrKind(s,d+1);const k=sockList(s,'out').find(x=>x.id===l.from.s)?.k||'sig';return k==='ctl'?'flt':k};
const itemsOf=n=>n.type==='menusw'?(n.items||(n.items=[{id:1,name:'A'},{id:2,name:'B'}])):n.type==='idxsw'?(n.items||(n.items=[{id:1,name:'1'},{id:2,name:'2'}])):(n.type==='rstart'||n.type==='fstart'||isWeb(n)||n.type==='join'||n.type==='number'||n.type==='timeline')?(n.items||[]):(n.type==='rend'||n.type==='fend')?(node(n.pair)?.items||[]):n.type==='group'?(n.io||NOIO):(n.type==='gin'||n.type==='gout')?(node(n.g)?.io||NOIO):[];
const dynOf=n=>DEFS[n.type].dyn?.(itemsOf(n),n);
const insOf=n=>dynOf(n)?.ins||DEFS[n.type].ins||[];
let cur=null;const vis=n=>!!n&&n.type!=='join'&&(n.g??null)===cur;
const paramsOf=n=>dynOf(n)?.params||DEFS[n.type].params;
/* a setting with `when` shows only while it has an effect, or while something is still wired into it */
const shown=(n,p,L=G.links)=>!p.when||L.some(l=>l.to.n===n.id&&l.to.s===p.id)||!!p.when(id=>n.p?.[id]??(DEFS[n.type].dyn?paramsOf(n):DEFS[n.type].params).find(q=>q.id===id)?.v,id=>L.some(l=>l.to.n===n.id&&l.to.s===id),n);
function paintShown(n){const el=els.get(n.id);if(el&&n.type==='number')el.querySelector('.ui').hidden=!numOn(n);if(el)for(const p of paramsOf(n))if(p.when)el.querySelector(`[data-row="${p.id}"]`)?.classList.toggle('gone',!shown(n,p))}
const outsOf=n=>dynOf(n)?.outs||DEFS[n.type].outs;
const ser=()=>JSON.stringify({nodes:G.nodes,links:G.links,nid:G.nid,lid:G.lid,bg:G.bg});
const KEY='procstudio.patch.v1';
let saveT,fullSaid=false;
const sndsOf=N=>{const o={};for(const n of N)if(n.snd&&SNDS.has(n.snd))o[n.snd]=SNDS.get(n.snd);return Object.keys(o).length?{sounds:o}:{}};
const save=()=>{if(VARY)return;try{localStorage.setItem(KEY,JSON.stringify({...JSON.parse(ser()),...sndsOf(G.nodes),view:cur==null?G.view:(G.rootVw||G.view)}));fullSaid=false}catch(e){if(!fullSaid){fullSaid=true;toast('Autosave is full. Save the project to a file to keep it.')}}};
const commit=()=>{clearTimeout(saveT);saveT=setTimeout(save,250)};
let U=[],RD=[];
let DIRTY=false;const pushUndo=()=>{U.push(ser());if(U.length>150)U.shift();RD=[];setDirty(true)};
const setDirty=on=>{DIRTY=on;document.title=(on?'• ':'')+(PROJ.name?PROJ.name+' · ':'')+'Procedural Studio'};
document.getElementById('fab').addEventListener('click',e=>{const b=e.target.closest('[data-fab]');if(!b)return;const a=b.dataset.fab;
  if(a==='help'){helpShow(!$('#hint').classList.contains('show'));return}
  if(a==='undo')undo();else if(a==='redo')redo();else{if(!menu.hidden){closeMenu();return}openMenu()}});
const MAC=/Mac|iPhone|iPad/.test(navigator.platform||navigator.userAgent),MOD=MAC?'⌘':'Ctrl';
const helpShow=on=>{$('#hint').classList.toggle('show',on);$('[data-fab=help]').setAttribute('aria-expanded',on)};
{const K=s=>s.split(/ ([/,]) /).map((x,i)=>i%2?`<i>${x==='/'?'or':''}</i>`:x.split(' ').map(k=>`<kbd>${k}</kbd>`).join('')).join(''),T=[
  ['Nodes',[['Shift A / Right-click','Add'],['X','Delete'],['Shift X','Delete, keep wires'],['M','Mute'],[MOD+' D / Shift D','Duplicate'],[`${MOD} C , ${MOD} X , ${MOD} V`,'Copy, cut, paste'],['F2 / Double-click','Rename'],[MOD+' G','Group'],[MOD+' Shift Click','Show a node\'s output'],['Tab / Double-click','Open or close a group']]],
  ['Layout',[['L','Tidy'],['H','Collapse'],['Shift H / Ctrl H','Hide unused sockets'],['Drag down, then sideways','Change several values'],['Home','Fit view'],['Double-click','Zoom into a Timeline or Piano Roll, and back'],['Shift Drag','Box select'],['Ctrl Drag','Cut wires'],[(MAC?'Option':'Alt')+' Drag','Add reroutes'],[MOD+' A','Select all']]],
  ['Play',[['Space','Pause or play'],['R','Reset'],['V','Variations'],['V on a wire','Try nodes there'],['A … K','Piano keys, once the Keyboard node is clicked'],['Z , X','Piano octave down, up']]],
  ['Project',[[MOD+' Z','Undo'],[MOD+' Shift Z','Redo'],[MOD+' S','Save'],[MOD+' Shift S','Save as'],[MOD+' O','Open']]]];
  $('#hint').innerHTML=T.map(([h,L])=>`<section><h4>${h}</h4>${L.map(([k,t])=>`<div><span>${t}</span><b>${K(k)}</b></div>`).join('')}</section>`).join('');
  document.querySelectorAll('#fab [title]').forEach(b=>b.title=b.title.replace('Ctrl',MOD));
  addEventListener('pointerdown',e=>{if(!e.target.closest('#hint,[data-fab=help]'))helpShow(false)},true)}
function undo(){if(!U.length)return toast('Nothing to undo');RD.push(ser());load(JSON.parse(U.pop()),true);setDirty(true);commit()}
function redo(){if(!RD.length)return toast('Nothing to redo');U.push(ser());load(JSON.parse(RD.pop()),true);setDirty(true);commit()}

function fillDefaults(n){const def=DEFS[n.type];n.p=n.p||{};if(n.type==='math'){if(n.p.type!=='color'){for(const s of['a','b'])if(/^#[0-9a-f]{6}$/i.test(n.p[s]))n.p[s]=+lumHex(n.p[s]).toFixed(3);if(TINT.includes(n.p.op))n.p.op='mix'}n.p.fac??=facDef(n.p.op)}for(const p of paramsOf(n)){const v=n.p[p.id];if(v===undefined||v===null||(p.col?!/^#[0-9a-f]{6}$/i.test(v):p.sel?n.type!=='group'&&!p.opts.includes(v):!isFinite(v)))n.p[p.id]=p.v}if(def.data&&!n.d)n.d=def.data();
  if(n.type==='ramp'){const S=(Array.isArray(n.stops)?n.stops:[]).filter(s=>s&&isFinite(s.p)&&/^#[0-9a-f]{6}$/i.test(s.c)).slice(0,32).map(s=>({p:clamp(+s.p,0,1),c:s.c})).sort((a,b)=>a.p-b.p);n.stops=S.length?S:[{p:0,c:'#000000'},{p:1,c:'#ffffff'}]}}
let AUD=()=>true;const SPEC=new Map();
function audioSet(){const S=new Set(G.nodes.filter(n=>{const d=DEFS[n.type];return(!d.glsl&&!d.percept)||(typeof d.sink==='function'?d.sink(n):d.sink)}).map(n=>n.id));let ch=true;
  const add=id=>{if(id!=null&&!S.has(id)){S.add(id);ch=true}};
  const eyes=id=>{const d=DEFS[node(id)?.type];return d?.glsl&&!d.build&&!zoned(node(id))};
  while(ch){ch=false;for(const l of G.links)if(S.has(l.to.n)&&!eyes(l.to.n))add(l.from.n);
    for(const n of G.nodes){if(!S.has(n.id))continue;if(n.type==='group')for(const x of G.nodes)if(x.g===n.id&&x.type==='gout')add(x.id);
      if(n.type==='gin')add(n.g);if(n.type==='fstart'||n.type==='rstart')add(n.pair)}}
  return id=>S.has(id)}
const OWNMUTE=new Set(['output','imgout','scope']);
const canMute=n=>{const d=DEFS[n.type];return!!d&&!d.frame&&!OWNMUTE.has(n.type)};
function passSock(n,o){if((n.type==='fstart'&&o.id==='dt')||(n.type==='rstart'&&o.id==='i'))return null;
  if(n.type==='i2s')return G.links.some(l=>l.to.n===n.id&&l.to.s==='color')?sockList(n,'in').find(x=>x.id==='color'):null;
  const ins=sockList(n,'in').filter(x=>x.k!=='menu'&&G.links.some(l=>l.to.n===n.id&&l.to.s===x.id)).sort((p,q)=>n.type==='math'?(q.id==='a')-(p.id==='a'):0),num=k=>k==='sig'||k==='flt'||k==='ctl',ok=x=>x.k===o.k||(num(x.k)&&num(o.k)),dg=o.id.replace(/\D/g,''),same=dg&&ins.find(x=>x.id.replace(/\D/g,'')===dg&&ok(x));
  return same||ins.find(x=>x.id===o.id&&ok(x))||ins.find(x=>x.k===o.k)||ins.find(x=>num(x.k)&&num(o.k))||(o.k==='col'?ins.find(x=>num(x.k)):null)||null}
/* a real sound that reaches this output through nothing but muted nodes, even where the wires between them are picture wires */
function soundThrough(id,s,k=0){const n=node(id);if(!n||k>60)return false;const o=sockList(n,'out').find(x=>x.id===s);if(!o)return false;if(!(n.mute&&canMute(n)))return KK(o.k)!=='col'&&isSound(id,s);const i=passSock(n,o),l=i&&srcOf(id,i.id);return!!l&&soundThrough(l.from.n,l.from.s,k+1)}
function bypassInst(n,R){const I={ins:{},ap:{},outs:{},on(){},off(){},all(){},bind(){}},made={};
  for(const o of sockList(n,'out')){const src=passSock(n,o);if(!src||(KK(src.k)==='col'||KK(o.k)==='col')&&!soundThrough(n.id,o.id)){I.outs[o.id]=R.cs(0);continue}
    if(!made[src.id]){const g=R.gain(1);I.ins[src.id]=g;made[src.id]=g}I.outs[o.id]=made[src.id]}
  I.msig=muteSig(n);return I}
const muteSig=n=>sockList(n,'out').map(o=>(passSock(n,o)?.id||'')+(soundThrough(n.id,o.id)?'~':'')).join(',');
function toggleMute(){const ns=[...new Set([...SEL].flatMap(id=>{const n=node(id);return n?(['fstart','fend','rstart','rend','pstart','pend','cstart','cend'].includes(n.type)&&node(n.pair)?[n,node(n.pair)]:[n]):[]}))];if(!ns.length)return;pushUndo();const on=ns.some(n=>!n.mute);
  ns.forEach(n=>{if(on)n.mute=1;else delete n.mute;els.get(n.id)?.classList.toggle('mute',on);rebuildNode(n)});imgDirty=true;refresh();commit()}
/* ---------- several values in one wire ----------
   A chord from a Keyboard, or all results of a Repeat Zone, travel as channels: 1 and up are one value each, 0 is the newest. A node that is given several values does its job once for each.
   WD says how many an output carries (0 for one). A node that can only use one sound gets them mixed, and one that can only use one number gets the newest */
let WD=new Map(),INZ=new Set();const wdAll=(id,s)=>WD.get(id+'.'+s)||0;
/* a click on a diamond output of a Keyboard or Piano Roll makes it a circle: it carries only the newest note, until it is clicked again */
const isOne=(id,d,s)=>{const n=node(id);return(n?.type==='keyboard'||n?.type==='roll')&&!!n.one?.includes(d+s)},wd=(id,s)=>isOne(id,'o',s)?0:wdAll(id,s),lw=l=>endless(l.from.n)?wdAll(l.from.n,'value_'+l.id):wd(l.from.n,l.from.s);
/* An input either does the job of the node once for each value, or joins all of them into one result. On most inputs only one of the two makes sense. Where both do, `alt` lists the ones that were switched: Math's A works on each at first, and the sound of Distortion and Level is joined */
const TOGETHER={add:(a,b)=>`(${a}+${b})`,subtract:(a,b)=>`(${a}-${b})`,multiply:(a,b)=>`(${a}*${b})`,minimum:(a,b)=>`min(${a},${b})`,maximum:(a,b)=>`max(${a},${b})`};
const alt=(n,s)=>!!n.alt?.includes(s),setAlt=(n,s,on)=>{n.alt=(n.alt||[]).filter(x=>x!==s);if(on)n.alt.push(s);if(!n.alt.length)delete n.alt};
const mixIn=(g,it)=>!!it.mix&&!alt(g,'i'+it.id);
/* Math that works all values of A into one number. B then only counts when it is wired */
const canFold=(n,s)=>n?.type==='math'&&s==='a'&&!!TOGETHER[n.p?.op];
const folds=n=>{if(!canFold(n,'a')||!alt(n,'a')||n.mute)return false;if(node(n.id)!==n)return true;const l=linkTo(n.id,'a');return!!l&&(node(l.from.n)?.type==='join'||lwp(l)>0)};
/* several wires are worked into one where they meet, each as it is: a stereo sound, a color, or a number that differs for every pixel */
const foldsTo=J=>{const l=G.links.find(l=>l.from.n===J.id),t=l&&node(l.to.n);return t&&canFold(t,l.to.s)&&folds(t)?t.p.op:null};
function foldInst(R,op,L,snd){const ins={};if(!MATHOK){const out=R.gain(1);(op==='add'?L:L.slice(-1)).forEach(([id])=>out.connect&&(ins[id]=R.gain(1)).connect(out));L.forEach(([id])=>ins[id]??=R.gain(1));return{ins,out,kill(){}}}
  const w=R.add(new AudioWorkletNode(ctx,'ps-fold',{numberOfInputs:L.length,numberOfOutputs:1,outputChannelCount:[snd?2:1],processorOptions:{op,w:L.map(l=>l[1])}}));L.forEach(([id],i)=>(ins[id]=R.gain(1)).connect(w,0,i));return{ins,out:w,kill(){w.port.postMessage('__stop')}}}
/* the same in a picture. A place that is not in use must not change the result */
function foldGl(c,op,L,k){const nil={multiply:1,minimum:1e30,maximum:-1e30}[op]??0,E=L.flatMap(([id,w])=>w?Array.from({length:w},(_,i)=>()=>c.ch(id,i+1,nil,k)):[()=>c.in(id,k)]),sub=op==='subtract';
  const{e,part}=c.stage(E.length,(a,b)=>E.slice(a,b).map(f=>f()).reduce(TOGETHER[sub&&a?'add':op]),TOGETHER[op],k);if(part||k==='col'||Math.abs(nil)<2)return e;const v=c.v(k,e).e;return`(abs(${v})>9e29?0.:${v})`}
/* does this input join everything it gets into one result? See shapeOf. `all` marks the ones of a group that works on each value and mixes the results into one sound */
function whole(id,s,seen=new Set()){const n=node(id),key=id+'.'+s;if(!n||seen.has(key))return false;seen.add(key);const d=s.slice(1),next=(m,o)=>{const L=G.links.filter(l=>l.from.n===m&&(o==null||l.from.s===o));return L.length>0&&L.every(l=>node(l.to.n)?.type==='join'?next(l.to.n):whole(l.to.n,l.to.s,seen))};
  if(n.mute&&canMute(n))return false;if(n.type==='math')return s==='a'&&folds(n);if(n.type==='imgout')return true;if(isAi(n))return aiMany(n,s);
  if(n.type==='group'){const it=n.io?.ins.find(i=>'i'+i.id===s),g=G.nodes.find(x=>x.type==='gin'&&x.g===id);return!!it&&(it.mix?mixIn(n,it):it.all?!n.io.ins.some(i=>i.mix&&!mixIn(n,i)):!!g&&next(g.id,s))}if(n.type==='gout')return next(n.g,s);if(n.type==='reroute')return next(id);if(n.type==='menusw')return/^i\d/.test(s)&&next(id);
  if(n.type==='string')return!['release','pedal'].includes(s);if(n.type==='pan'&&s==='pan')return true;
  if(EACH.has(n.type)||['number','keyboard','pan','fstart','fend','rstart','rend'].includes(n.type))return false;return s==='in'&&sdesc(id,s,'i')?.k==='sig'}
const EACH=new Set(['osc','noise','filter','delayline','env','math','quant','sfile','idxsw','random','timeline']),THRU=new Set(['reroute','gin','gout','menusw','number','keyboard','fstart','fend']);
/* what the numbers of an Index Switch stand for: one per wire, or one per value where a wire carries several (c is its channel) */
const slotsOf=n=>{const see=(WD.size||PD.size)&&node(n.id)===n;return itemsOf(n).flatMap(it=>{const w=see?wIn(n.id,'i'+it.id):0;return w?Array.from({length:w},(_,c)=>({it,c:c+1})):[{it,c:0}]})},packed=n=>n.type==='idxsw'&&slotsOf(n).some(s=>s.c),
  opens=(n,s)=>!n.mute&&(n.type==='join'&&!!foldsTo(n)||n.type==='math'&&s==='a'&&folds(n)||n.type==='idxsw'&&/^i\d/.test(s)||isAi(n)&&aiMany(n,s)),lastOf=n=>'i'+itemsOf(n).at(-1)?.id;
const linkTo=(id,s)=>G.links.find(l=>l.to.n===id&&l.to.s===s),wdIn=(id,s)=>{const l=linkTo(id,s);return l?lw(l):0};
/* does it matter that this input gets several values? Dots, groups and zones pass them on, so there it depends on what follows. With `deep` a node that works on each value only counts when something after it uses the results, and a sound input counts too, since it plays them all. That is what decides whether an input is offered as a diamond */
function uses(id,s,deep,seen=new Set()){const n=node(id),key=id+'.'+s;if(!n||seen.has(key))return false;seen.add(key);const d=s.slice(1);
  const next=(m,o)=>{const L=G.links.filter(l=>l.from.n===m&&(o==null||l.from.s===o));if(!L.length)return!deep||sockList(node(m),'out').some(x=>(o==null||x.id===o)&&x.k!=='col'&&!isPicture(m,x.id));return L.some(l=>uses(l.to.n,l.to.s,deep,seen)||deep&&sdesc(l.to.n,l.to.s,'i').k==='sig'&&tone(l.from.n,l.from.s))};
  if(opens(n,s))return true;if(INZ.has('n'+id)||n.type==='data')return false;if(n.type==='join')return next(id);
  if(n.mute&&canMute(n))return sockList(n,'out').some(o=>passSock(n,o)?.id===s&&next(id,o.id));
  if(n.type==='group'){const it=n.io?.ins.find(i=>'i'+i.id===s),g=G.nodes.find(x=>x.type==='gin'&&x.g===id);return!!it&&!mixIn(n,it)&&!!g&&next(g.id,s)}
  if(n.type==='gout')return next(n.g,s);if(n.type==='reroute')return next(id);if(n.type==='menusw')return/^i\d/.test(s)&&n.p.type!=='color'&&next(id);
  if(n.type==='fstart'||n.type==='fend')return/^[in]\d/.test(s)&&(next(id,'v'+d)||next(n.pair,'v'+d));
  if(n.type==='number')return s!=='dec';if(n.type==='string')return!['release','pedal'].includes(s);if(n.type==='pan')return s==='pan';if(n.type==='keyboard')return['freq','gate','vel'].includes(s);
  return EACH.has(n.type)&&!(n.type==='math'&&n.p.type==='color')&&(!deep||next(id))}
/* a sound, and not an on-off made from one */
const tone=(id,s)=>{const n=node(id);return!!n&&!(n.type==='math'&&/ than$/.test(n.p.op))&&isSound(id,s)};
function widths(){WD=new Map();PD=new Map();INZ=new Set();const q=G.nodes.filter(n=>n.type==='keyboard'||n.type==='roll'||n.type==='join'||n.type==='number'&&n.items?.length||n.type==='data'||n.type==='ai'||n.type==='rend'&&zoned(n)&&sendsAll(n)),R=G.links.filter(l=>endless(l.from.n));if(!q.length)return;
  for(const S of ZON.keys())if(node(S))for(const k of zoneVary(node(S),()=>true))INZ.add(k);
  const most=(n,L)=>Math.max(0,...L.map(s=>wdIn(n.id,s))),ins=n=>sockList(n,'in').map(i=>i.id);
  const calc=(n,o)=>{if(o.k==='col'||o.k==='menu'||INZ.has('n'+n.id))return 0;const s=o.id,d=s.slice(1);
    if(n.mute&&canMute(n)){const i=passSock(n,o);return i?wdIn(n.id,i.id):0}
    if(n.type==='keyboard')return s==='note'?0:isDriven(n.id,'freq')||isDriven(n.id,'gate')?31:s==='vel'?wdIn(n.id,'vel'):10;
    if(n.type==='roll')return n.items.length;if(n.type==='data'||n.type==='ai')return webWide(n,s);
    if(n.type==='rend')return zoned(n)&&allOf(n,s)?(v=>isFinite(v)?clamp(Math.round(v),1,31):31)(fixedNum(node(n.pair),'iters')):0;
    if(n.type==='join'){const l=G.links.find(l=>l.from.n===n.id);return l&&!foldsTo(n)&&uses(l.to.n,l.to.s)?Math.min(31,itemsOf(n).reduce((t,i)=>t+Math.max(1,wdIn(n.id,'i'+i.id)),0)):0}
    if(n.type==='fstart')return s==='dt'?0:Math.max(wdIn(n.id,'i'+d),wdIn(n.pair,'n'+d));
    if(n.type==='fend')return Math.max(wdIn(n.id,'n'+d),wd(n.pair,s));
    if(n.type==='group'){const g=goutOf(n);return g&&!g.mute?wdIn(g.id,s):0}
    if(n.type==='gin'){const it=node(n.g)?.io?.ins.find(i=>'i'+i.id===s);return!it||mixIn(node(n.g),it)?0:wdIn(n.g,s)}
    if(n.type==='number')return s!=='value'?0:n.items?.length?Math.min(31,numIds(n).reduce((t,i)=>t+Math.max(1,wdIn(n.id,i)),0)):wdIn(n.id,'value');if(n.type==='reroute')return most(n,ins(n));if(n.type==='menusw')return wdIn(n.id,pickedIn(n));
    if(!EACH.has(n.type)||n.type==='math'&&n.p.type==='color')return 0;
    if(packed(n))return 0;if(n.type==='math'&&folds(n))return isDriven(n.id,'b')?most(n,ins(n).filter(s=>s!=='a')):0;
    /* one sound joined with many: the many are mixed first, or the one would be heard once for each of them */
    if(n.type==='math'&&['add','subtract','mix'].includes(n.p.op)&&!most(n,['fac'])){const A=['a','b'].map(s=>linkTo(n.id,s)).filter(Boolean);if(A.some(l=>lw(l))&&A.some(l=>!lw(l))&&A.every(l=>tone(l.from.n,l.from.s)))return 0}
    return most(n,ins(n))};
  /* an endless diamond gives each wire as many numbers as the node at the other end has values from elsewhere. Dots, groups and nodes that hand on what they get ask for what comes after them */
  const ask=(id,s,seen=new Set())=>{const n=node(id),key=id+'.'+s;if(!n||seen.has(key)||INZ.has('n'+id)||n.mute)return 0;seen.add(key);const far=(m,o)=>Math.max(0,...G.links.filter(l=>l.from.n===m&&(o==null||l.from.s===o)).map(l=>ask(l.to.n,l.to.s,seen)));
    const near=ok=>Math.max(0,...ins(n).filter(i=>i!==s&&(!ok||ok(i))).map(i=>linkTo(id,i)).filter(l=>l&&!endless(l.from.n)).map(lw));
    if(n.type==='reroute')return far(id);if(n.type==='menusw')return n.p.type==='color'||s==='menu'?0:Math.max(near(),far(id));if(n.type==='gout')return far(n.g,s);if(n.type==='group'){const g=G.nodes.find(x=>x.type==='gin'&&x.g===id),it=n.io?.ins.find(i=>'i'+i.id===s);return!g||!it||mixIn(n,it)?0:far(g.id,s)}
    if(n.type==='string')return['release','pedal'].includes(s)?0:near(i=>!['release','pedal'].includes(i));if(n.type==='keyboard')return near(i=>['freq','gate','vel'].includes(i));
    if(!EACH.has(n.type)||n.type==='idxsw'||n.type==='math'&&(n.p.type==='color'||folds(n)))return 0;return Math.max(near(),sockList(n,'out').some(o=>isSound(id,o.id))||endless(id)?0:far(id))};
  const run=()=>{for(let k=0;q.length&&k<20000;k++){const n=q.shift();let ch=false;for(const o of sockList(n,'out')){const w=calc(n,o),key=n.id+'.'+o.id;if(w!==wdAll(n.id,o.id)){w?WD.set(key,w):WD.delete(key);ch=true}}if(!ch)continue;
    for(const l of G.links){if(l.from.n!==n.id)continue;const t=node(l.to.n);if(!t)continue;q.push(t);if(t.type==='group'){const i=G.nodes.find(x=>x.type==='gin'&&x.g===t.id);if(i)q.push(i)}else if(t.type==='gout'){const g=node(t.g);if(g)q.push(g)}else if(t.type==='fend'&&node(t.pair))q.push(node(t.pair))}
    if((n.type==='fstart'||n.type==='fend')&&node(n.pair))q.push(node(n.pair))}};
  run();for(let k=0;k<20;k++){for(const l of R){const w=Math.max(wdAll(l.from.n,'value'),ask(l.to.n,l.to.s)),key=l.from.n+'.value_'+l.id;if(w!==(WD.get(key)||0)){w?WD.set(key,w):WD.delete(key);const t=node(l.to.n);q.push(t);if(t.type==='group'){const i=G.nodes.find(x=>x.type==='gin'&&x.g===t.id);if(i)q.push(i)}else if(t.type==='gout'&&node(t.g))q.push(node(t.g))}}if(!q.length)break;run()}}
/* ---------- several pictures in one wire ----------
   PD says how many pictures (or numbers read by a picture) an output carries. A picture node given a diamond does its job once for each value: its code is worked out once per `lane`, 1 and up for one value each and 0 for the newest. Particles, Feedback Zones and nodes that measure a picture take the newest */
let PD=new Map();const inPic=l=>{const m=node(l.from.n);return!!m&&!!DEFS[m.type].glsl&&!(m.type==='rend'&&zoned(m))},pwo=(id,s)=>isOne(id,'o',s)?0:PD.get(id+'.'+s)||0;
const pw=l=>endless(l.from.n)?0:inPic(l)?pwo(l.from.n,l.from.s):lw(l),pwIn=(id,s)=>{const l=linkTo(id,s);return l?pw(l):0},single=n=>['fstart','fend','pstart','pend','cstart','s2i','camera','time'].includes(n.type)||n.type!=='number'&&!!DEFS[n.type].percept&&(!DEFS[n.type].pon||DEFS[n.type].pon(n)),sumP=(n,ids)=>Math.min(31,ids.reduce((t,i)=>t+Math.max(1,pwIn(n.id,i)),0));
const laned=i=>!['sig','menu','trig','vec'].includes(i.k),wIn=(id,s)=>Math.max(wdIn(id,s),pwIn(id,s)),lwp=l=>Math.max(lw(l),pw(l));
function picWidths(){PD=new Map();if(!WD.size&&!G.nodes.some(n=>n.type==='join'||n.type==='number'&&n.items?.length))return;const q=G.nodes.filter(n=>DEFS[n.type].glsl),IN=new Map();
  for(const l of G.links)IN.set(l.to.n+'.'+l.to.s,l);const w=(id,s)=>{const l=IN.get(id+'.'+s);return l?pw(l):0},most=(n,no)=>Math.max(0,...sockList(n,'in').filter(i=>laned(i)&&i.id!==no).map(i=>w(n.id,i.id)));
  const calc=(n,o)=>{if(!laned(o)||INZ.has('n'+n.id)||single(n)||zoned(n))return 0;const s=o.id,d=s.slice(1);
    if(n.mute&&canMute(n)){const i=passSock(n,o);return i?w(n.id,i.id):0}
    if(n.type==='join')return foldsTo(n)?0:sumP(n,itemsOf(n).map(i=>'i'+i.id));if(n.type==='number')return s!=='value'?0:n.items?.length?sumP(n,numIds(n)):w(n.id,'value');
    if(n.type==='group'){const g=goutOf(n);return g&&!g.mute?w(g.id,s):0}if(n.type==='gin')return w(n.g,s);
    if(n.type==='rstart')return s==='i'?0:Math.max(w(n.id,s.replace('v','i')),w(n.pair,s.replace('v','n')));if(n.type==='rend')return Math.max(w(n.id,'n'+d),w(n.pair,'i'+d),w(n.pair,'iters'));
    if(n.type==='cend')return Math.max(most(n),...['from','to','pts'].map(x=>w(n.pair,x)));if(packed(n))return 0;if(n.type==='math'&&folds(n))return isDriven(n.id,'b')?most(n,'a'):0;return n.type==='menusw'?w(n.id,pickedIn(n)):most(n)};
  for(let k=0;q.length&&k<20000;k++){const n=q.shift();let ch=false;for(const o of sockList(n,'out')){const v=calc(n,o),key=n.id+'.'+o.id;if(v!==(PD.get(key)||0)){v?PD.set(key,v):PD.delete(key);ch=true}}if(!ch)continue;
    const add=m=>{if(m&&DEFS[m.type].glsl&&!q.includes(m))q.push(m)};for(const l of G.links)if(l.from.n===n.id){const t=node(l.to.n);add(t);if(t?.type==='group')add(G.nodes.find(x=>x.type==='gin'&&x.g===t.id));else if(t?.type==='gout')add(node(t.g));else if(t?.pair!=null)add(node(t.pair))}}}
/* can a picture input use several values? Then a second wire joins the first */
function usesPic(id,s,seen=new Set(),top=node(id)?.g??null){const n=node(id),key=id+'.'+s,i=n&&sockList(n,'in').find(x=>x.id===s);if(!i||seen.has(key)||!laned(i)||INZ.has('n'+id)||n.mute&&canMute(n))return false;seen.add(key);
  const next=(m,o)=>G.links.some(l=>l.from.n===m&&(o==null||l.from.s===o)&&usesPic(l.to.n,l.to.s,seen,top));if(n.type==='imgout')return true;if(!DEFS[n.type].glsl||single(n)||zoned(n))return false;
  if(n.type==='group'){const g=G.nodes.find(x=>x.type==='gin'&&x.g===id);return!!g&&next(g.id,s)}if(n.type==='gout')return(node(n.g)?.g??null)===top||next(n.g,s);if(['reroute','join','menusw'].includes(n.type))return s!=='menu'&&next(id);if(n.type==='number')return s!=='dec';if(n.type==='idxsw')return s!=='index';
  /* inside a group it depends on what follows, up to the outputs of the group */
  return(n.g??null)===top&&sockList(n,'out').some(o=>o.k==='col'||isPicture(id,o.id))||next(id)}
/* the sound side values that one picture of a diamond is made from. When one of them is a place that is not in use, like a key that is up, that picture is left out */
function readsOf(l,k,seen=new Set()){const w=pw(l),key=l.id+'/'+k;if(!w||!k||k>w||seen.has(key))return[];seen.add(key);if(!inPic(l))return[[l.from.n,l.from.s,k]];const n=node(l.from.n),s=l.from.s,at=(id,i,c=k)=>{const m=linkTo(id,i);return m?readsOf(m,c,seen):[]};
  if(n.type==='join'||n.type==='number'){let c=0;for(const i of n.type==='join'?itemsOf(n).map(i=>'i'+i.id):numIds(n)){const x=pwIn(n.id,i);if(k<=c+(x||1))return x?at(n.id,i,k-c):[];c+=x||1}return[]}
  if(n.type==='group'){const g=goutOf(n);return g?at(g.id,s):[]}if(n.type==='gin')return at(n.g,s);return[n.id,...(n.pair!=null?[n.pair]:[])].flatMap(id=>sockList(node(id),'in').filter(i=>laned(i)&&!(n.type==='math'&&i.id==='a'&&folds(n))).flatMap(i=>at(id,i.id)))}
/* how many times a node does its job */
const times=n=>INZ.has('n'+n.id)||n.mute&&canMute(n)||n.type==='data'?0:n.type==='pan'?wdIn(n.id,'pan'):EACH.has(n.type)?Math.max(0,...sockList(n,'out').map(o=>wdAll(n.id,o.id))):0;
const takes=l=>{const n=node(l.to.n);if(n&&opens(n,l.to.s))return true;if(n?.type==='join')return wdAll(n.id,'out')>0;if(!n||INZ.has('n'+n.id))return false;if(n.type==='group'){const it=n.io?.ins.find(i=>'i'+i.id===l.to.s);return!!it&&!mixIn(n,it)}
  if(n.type==='string')return!['release','pedal'].includes(l.to.s);if(n.mute&&canMute(n))return true;return(THRU.has(n.type)||times(n)>0)&&!['glide','steps','index','vary','wait','length','speed','dec'].includes(l.to.s)||times(n)>0};
/* what goes into this wire: everything ('all'), the sounds mixed together ('mix'), or only the newest value ('one') */
const mixes=l=>lw(l)>0&&!takes(l)&&tone(l.from.n,l.from.s),via=l=>endless(l.from.n)?'tap'+lw(l):!wdAll(l.from.n,l.from.s)?'all':!lw(l)?'one':takes(l)?'all':mixes(l)?'mix':'one';
const cutOut=(I,s,v)=>v==='mix'?mixOut(I,s):v==='one'?oneOut(I,s):I.outs[s];
function oneOut(I,s){const F=I.single??={};if(!F[s]){const sp=ctx.createChannelSplitter(32),g=ctx.createGain();sp.connect(g,0);I.outs[s].connect(sp);I.list.push(sp,g);F[s]=g}return F[s]}
function mixOut(I,s){const F=I.flat??={};if(!F[s]){const sp=ctx.createChannelSplitter(32),g=ctx.createGain();for(let c=1;c<32;c++)sp.connect(g,c);I.outs[s].connect(sp);I.list.push(sp,g);F[s]=g}return F[s]}
/* a node is built again when what its wires carry changes */
const manySig=n=>n.type==='join'?(op=>op?op+AUD(n.id)+isSound(n.id,'out'):'')(foldsTo(n))+wdAll(n.id,'out')+':'+itemsOf(n).map(i=>{const l=linkTo(n.id,'i'+i.id);return i.id+'.'+(l?lw(l)+(tone(l.from.n,l.from.s)?'t':''):'')}):n.type==='gin'?itemsOf(n).ins.map(i=>i.num?wdIn(n.g,'i'+i.id):'').join(''):['group','gout','reroute','menusw','keyboard'].includes(n.type)?'':(n.type==='number'?wdAll(n.id,'value')+'.'+(n.picks||'')+';':n.type==='math'&&folds(n)?n.p.op+isDriven(n.id,'b')+isSound(n.id,'value')+';':'')+G.links.filter(l=>l.to.n===n.id&&lw(l)).map(l=>l.to.s+lw(l)+(mixes(l)?'m':'')).join()+(n.type==='idxsw'?itemsOf(n).map(i=>pwIn(n.id,'i'+i.id))+';':'')+(n.type==='fstart'||n.type==='fend'?itemsOf(n).map(i=>wdAll(n.id,'v'+i.id)).filter(Boolean).join('/'):times(n)?'x'+times(n)+G.links.filter(l=>l.to.n===n.id).map(l=>l.to.s):'');
/* a number socket that has a sound going through it is green, like the sockets that only take sound. Inputs only on nodes that pass on what they get */
const PASSON=new Set(['math','number','reroute','menusw','idxsw','fstart','fend','rstart','rend','gout']);
/* the outputs with a sound in them, worked out once per refresh. Only nodes that a sound can reach are looked at */
let SOUNDY=new Set();
function soundOuts(){const next=new Map(),R=new Set(),q=G.nodes.filter(n=>sockList(n,'out').some(o=>o.k==='sig')),gin=new Map(G.nodes.filter(n=>n.type==='gin').map(n=>[n.g,n]));SOUNDY=new Set();
  for(const l of G.links){const L=next.get(l.from.n);L?L.push(l.to.n):next.set(l.from.n,[l.to.n])}
  while(q.length){const n=q.pop();if(!n||R.has(n.id))continue;R.add(n.id);for(const t of next.get(n.id)||[])q.push(node(t));if(n.type==='group')q.push(gin.get(n.id));if(n.type==='gout')q.push(node(n.g));if(n.pair!=null)q.push(node(n.pair))}
  for(const id of R)for(const o of sockList(node(id),'out'))if(!['col','menu','trig','vec'].includes(o.k)&&tone(id,o.id))SOUNDY.add(id+'.'+o.id)}
const hasSnd=(n,d,s,e)=>{if(!['flt','ctl','any'].includes(kindEl(e)))return false;const l=d==='i'&&PASSON.has(n.type)&&linkTo(n.id,s);return SOUNDY.has(d==='o'?n.id+'.'+s:l?l.from.n+'.'+l.from.s:'')};
/* The shape of a socket: a circle for one value, a diamond for several, on inputs and outputs alike, and a tall bar for an input that joins all it gets into one result. Settings start as a circle; sound and picture inputs that always join show the bar from the start */
const several=l=>{const n=node(l.to.n);return lw(l)>0&&takes(l)||pw(l)>0&&(usesPic(n.id,l.to.s)||!single(n)&&!zoned(n)&&laned(sdesc(n.id,l.to.s,'i')||{})&&sockList(n,'out').some(o=>pwo(n.id,o.id)>0))},gets=l=>lwp(l)>0||node(l.from.n)?.type==='join';
/* several values go into a group and one comes out: follows them inside to see if they are joined on the way or only the newest is used */
function inside(g,s){const seen=new Set(),q=G.links.filter(l=>g===l.from.n&&s===l.from.s);let k='';while(q.length){const l=q.pop(),n=node(l.to.n),key=l.to.n+'.'+l.to.s;if(!n||seen.has(key)||!gets(l))continue;seen.add(key);if(whole(n.id,l.to.s)||mixes(l)){k='bar';continue}if(!several(l))continue;
    if(n.type==='gout'){for(const x of G.links)if(x.from.n===n.g&&x.from.s===l.to.s)q.push(x);continue}if(packed(n))return'many';
    const m=n.type==='group'?G.nodes.find(x=>x.type==='gin'&&x.g===n.id):n;for(const x of G.links)if(m&&(x.from.n===m.id&&(m===n||x.from.s===l.to.s)||n.pair!=null&&x.from.n===n.pair)&&lwp(x)>0)q.push(x)}return k}
function shapeOf(n,d,s){if(d==='o')return endless(n.id)?'inf':wd(n.id,s)>0||pwo(n.id,s)>0?'many':'';if(s==='__new')return'';const l=linkTo(n.id,s);if(n.type==='reroute')return l&&lwp(l)>0?'many':'';
  if(whole(n.id,s)&&(l&&gets(l)||n.type==='imgout'||isAi(n)||sdesc(n.id,s,'i')?.k==='sig')||l&&mixes(l))return'bar';if(!l||!several(l))return'';if(n.type!=='group'||n.mute||sockList(n,'out').some(o=>wd(n.id,o.id)>0||pwo(n.id,o.id)>0))return'many';const g=G.nodes.find(x=>x.type==='gin'&&x.g===n.id);return g?inside(g.id,s):'many'}
const SHAPES={inf:'Gives every wire its own value',many:'Several values',bar:'Joins everything into one result'};
function paintMany(n){els.get(n.id)?.querySelectorAll('.sock[data-d]').forEach(e=>{const{s,d}=e.dataset,k=shapeOf(n,d,s),l=d==='i'&&linkTo(n.id,s),t=SHAPES[k]||(l&&lwp(l)>0?mixes(l)?'':'Uses only the newest value':'');e.classList.toggle('snd',hasSnd(n,d,s,e));for(const c in SHAPES)e.classList.toggle(c,c===k);e.classList.toggle('can',canOne(n.id,d,s)&&(d==='i'?k!=='bar':!k));if(t!==(e._t||'')){e._t=t;t?e.title=t:e.removeAttribute('title')}})}
/* one running copy of a node per value, side by side in one wire. The ones that can do it in one go have their own `many` */
function eachInst(n,R,W){const d=DEFS[n.type];if(d.many){const I=d.many(n,R,W);if(I)return I}
  const L=Array.from({length:W+1},()=>makeInst(n,true)),ins={},outs={},P=paramsOf(n);
  for(const{id}of sockList(n,'in')){const k=wdIn(n.id,id),g=ins[id]=R.gain(1);let sp=null;if(k&&isDriven(n.id,id))g.connect(sp=R.add(ctx.createChannelSplitter(32)));
    L.forEach((I,c)=>{const t=I.ins[id]||I.ap[id];if(!t||!isDriven(n.id,id))return;if(I.ap[id])I.ap[id].value=0;if(!sp)g.connect(t);else if(c<=k)sp.connect(t,c)})}
  /* a pitch that is not above zero is a note that is over */
  const tap=L.map(()=>null);if(n.type==='osc'&&wdIn(n.id,'freq')){const sp=R.add(ctx.createChannelSplitter(32)),cv=Float32Array.from({length:2049},(_,i)=>i>1024?1:0);ins.freq.connect(sp);L.forEach((_,c)=>{const ws=R.add(ctx.createWaveShaper()),lp=R.add(ctx.createBiquadFilter()),g=tap[c]=R.gain(0);ws.curve=cv;lp.type='lowpass';lp.frequency.value=90;lp.Q.value=-3;sp.connect(ws,c);ws.connect(lp);lp.connect(g.gain)})}
  for(const{id}of sockList(n,'out')){if(n.type==='pan'){const g=outs[id]=R.gain(1);L.slice(1).forEach(I=>I.outs[id].connect(g));continue}const m=outs[id]=R.add(ctx.createChannelMerger(W+1));L.forEach((I,c)=>{let o=I.outs[id];if(tap[c]){o.connect(tap[c]);o=tap[c]}o?.connect(m,0,c)})}
  return{t0:L[0].t0,ins,outs,set(id,v,init){const p=P.find(p=>p.id===id);if(p&&!init)L.forEach(I=>setC(n,I,p,v))},kill(){L.forEach(killInst)}}}
function makeInst(n,copy){const def=DEFS[n.type],list=[];
  const R={copy,osc(t,delay=0){const o=ctx.createOscillator();o.type=t;o.start(now()+delay);list.push(o);return o},
    gain(v){const g=ctx.createGain();g.gain.value=v;list.push(g);return g},
    cs(v){const c=ctx.createConstantSource();c.offset.value=v;c.start();list.push(c);return c},
    add(x){list.push(x);return x}};
  const zn=zoned(n),byp=!zn&&n.mute&&canMute(n),silent=!byp&&n.type==='math'&&!AUD(n.id),W=copy||zn||byp||silent?0:times(n),I=zn?zoneInst(n,R):byp?bypassInst(n,R):W&&!(['filter','delayline'].includes(n.type)&&!paramsOf(n).some(p=>wdIn(n.id,p.id)))?eachInst(n,R,W):(!silent&&def.build||(()=>({})))(n,R);if(!copy)I.wsig=manySig(n);if(!byp&&!zn&&(silent||!def.build)&&def.glsl){I.outs={};for(const[id]of outsOf(n))I.outs[id]=R.cs(0)}I.silent=silent;if(n.mute){if(n.type==='output')try{I.ins.in.disconnect()}catch(e){}if(n.type==='scope')try{I.ins.in.disconnect(I.an)}catch(e){}}I.list=list;I.ap=I.ap||{};I.ins=I.ins||{};I.outs=I.outs||{};
  for(const p of paramsOf(n))(copy?setC:setP)(n,I,p,n.p[p.id],true);
  return I}
function killInst(I){if(I.used)zoneSoon();for(const x of I.list){try{x.stop&&x.stop()}catch(e){}try{x.disconnect()}catch(e){}}I.kill?.();I.panic?.()}
const paramOf=(nid,s)=>{const n=node(nid);return n&&paramsOf(n).find(p=>p.id===s&&p.mod)};
const isDriven=(nid,pid)=>G.links.some(l=>l.to.n===nid&&l.to.s===pid);
const lumHex=h=>{const[a,b,c]=hex(h);return .2126*a+.7152*b+.0722*c};
/* the same setting on a copy of a node inside a Repeat Zone */
function setC(n,I,p,v,init){const a=I.ap[p.id];if(a&&!(p.mod&&isDriven(n.id,p.id))){const val=p.col?lumHex(v):p.map?p.map(v):v;if(init){a.cancelScheduledValues(0);a.value=val}else smooth(a,val)}I.set?.(p.id,v,init)}
function setP(n,I,p,v,init){const was=n.p[p.id];n.p[p.id]=v;if(n.type==='ramp'&&p.sel)RAMPS.get(n.id)?.();if(p.sel)retitle(n);const a=I.ap[p.id];
  if(a&&!(p.mod&&isDriven(n.id,p.id))){const val=p.col?lumHex(v):p.map?p.map(v):v;if(init){a.cancelScheduledValues(0);a.value=val}else smooth(a,val)}
  if(p.sel){imgDirty=true;paintShown(n);if(n.type==='pstart'&&node(n.pair))paintShown(node(n.pair));if(!init)queueMicrotask(()=>{const el=els.get(n.id);if(el){colRows(el,!!n.col);drawWires()}})}
  I?.set?.(p.id,v,init);if(ZC)zoneSet(n,p,v,init);
  /* under 20 Hz a wave is a number, above it a sound */
  if(!init&&(was<20)!==(v<20)&&(n.type==='number'||n.type==='osc'&&p.id==='freq'||n.type==='filter'&&p.id==='cutoff'))queueMicrotask(refresh);
  if(n.type==='math'&&p.id==='op'&&!init&&was!==v&&n.alt)queueMicrotask(()=>{rebuildNode(n);refresh()});
  if(n.type==='math'&&!init&&was!==v&&(p.id==='op'||p.id==='type')){if(p.id==='op'&&n.p.fac===facDef(was)&&facDef(v)!==facDef(was)){const f=paramsOf(n).find(q=>q.id==='fac');setP(n,I,f,facDef(v));showP(n,f)}if(mathPicks(n)&&p.id==='op')queueMicrotask(()=>{rebuildNode(n);refresh()})}
  if(p.sel&&!init){if(DEFS[n.type].rr===p.id)queueMicrotask(()=>{rebuildNode(n);refresh()});else if(n.type==='menusw')queueMicrotask(refresh);else if(n.type==='group')queueMicrotask(()=>{if(n.io?.outs.some(o=>o.when))rebuildNode(n);applyMenus();refresh()})}}
const VIA=new WeakMap();
function wire(l,on){const A=inst.get(l.from.n),B=inst.get(l.to.n);if(!A||!B)return;let o=A.outs[l.from.s];const i=B.ins[l.to.s]||B.ap[l.to.s];if(!o||!i)return;if(!o.L){if(on){const v=via(l);o=endless(l.from.n)?A.outs[tapOf(l)]:cutOut(A,l.from.s,v);VIA.set(l,{o,v})}else o=VIA.get(l)?.o||o}
  if(o.L){if(i.trig)on?o.L.add(i.trig):o.L.delete(i.trig);return}
  try{on?o.connect(i):o.disconnect(i)}catch(e){}
  const p=paramOf(l.to.n,l.to.s),a=B.ap[l.to.s];
  if(p&&a){if(on){a.cancelScheduledValues(0);a.value=0}else{const n=node(l.to.n);setP(n,B,p,n.p[p.id],true)}}}
/* the wires as they are seen: one that goes into a join ends at the input the join feeds (`at` is where it really ends) */
function flat(){if(!G.nodes.some(n=>n.type==='join'))return G.links;const J=new Map(G.nodes.filter(n=>n.type==='join').map(n=>[n.id,G.links.filter(l=>l.from.n===n.id)]));
  return G.links.flatMap(l=>J.has(l.from.n)?[]:J.has(l.to.n)?J.get(l.to.n).map(o=>({id:l.id,from:l.from,to:o.to,at:l.to})):l)}
const withJoins=S=>G.nodes.filter(n=>n.type==='join'&&G.links.some(l=>l.from.n===n.id&&S.has(l.to.n))).map(n=>n.id);
/* can this wire carry several values? Its source may still be loading */
const SEVERAL=l=>lwp(l)>0||!!srcOf(l.to.n,l.to.s)&&['data','ai','group','rend'].includes(node(srcOf(l.to.n,l.to.s).from.n)?.type);
/* a join that lost its input goes, one with a single wire left becomes that wire, and each input has a join of its own */
function tidyJoins(){for(const n of G.nodes.filter(n=>n.type==='join')){const L=itemsOf(n).map(i=>linkTo(n.id,'i'+i.id)).filter(Boolean),O=G.links.filter(l=>l.from.n===n.id);
    const keep=O.length&&L.length>1,tos=O.map(l=>({...l.to})),from=L.map(l=>({...l.from}));
    if(keep){const t=node(O[0].to.n);n.x=t.x;n.y=t.y;if(t.g==null)delete n.g;else n.g=t.g;if(L.length!==n.items.length){n.items=n.items.filter(i=>linkTo(n.id,'i'+i.id));rebuildNode(n)}O.slice(1).forEach(rmLink)}
    else{[...L,...O].forEach(rmLink);killInst(inst.get(n.id));inst.delete(n.id);els.get(n.id)?.remove();els.delete(n.id);SEL.delete(n.id);G.nodes=G.nodes.filter(m=>m!==n);if(L.length)tos.forEach(t=>addLink(from[0],t));continue}
    for(const t of tos.slice(1)){addLink(from[0],t);from.slice(1).forEach(f=>addTo(f,t))}}}
/* with a single value left there is nothing to put together, and Math shows its B again */
function tidyAlt(){for(const n of G.nodes)if(n.type==='math'&&n.alt){const l=linkTo(n.id,'a');if(!l||node(l.from.n)?.type!=='join'&&!SEVERAL(l))delete n.alt}}
/* one more wire into an input that already has one */
function addTo(from,to){const l=linkTo(to.n,to.s);if(!l)return addLink(from,to);let J=node(to.n).type==='join'?node(to.n):node(l.from.n);
  if(J.type!=='join'){const t=node(to.n),f=l.from;rmLink(l);J=addNode('join',{},t.x,t.y);if(t.g==null)delete J.g;else J.g=t.g;J.items=[{id:1}];rebuildNode(J);addLink(f,{n:J.id,s:'i1'});addLink({n:J.id,s:'out'},to)}
  const id=1+Math.max(0,...J.items.map(i=>i.id));J.items.push({id});rebuildNode(J);return addLink(from,{n:J.id,s:'i'+id})}
/* numbers join where each of them gets used, sounds join in any sound input. Everywhere else a new wire takes the place of the old one */
function joins(from,to){const l=linkTo(to.n,to.s);if(!l)return false;const F=sdesc(from.n,from.s,'o').k,O=sdesc(l.from.n,l.from.s,'o').k,T=sdesc(to.n,to.s,'i').k,no=k=>['col','vec','menu','trig'].includes(k);
  if(canFold(node(to.n),to.s))return![F,O].some(k=>k==='menu'||k==='trig'||k==='vec');if(![F,O,T].some(k=>['menu','trig','vec'].includes(k))&&usesPic(to.n,to.s))return true;if(no(F)||no(O)||no(T))return false;const snd=isSound(from.n,from.s)&&isSound(l.from.n,l.from.s);if(!snd&&(isPicture(from.n,from.s)||isPicture(l.from.n,l.from.s)))return false;return uses(to.n,to.s,true)||T==='sig'&&snd}
function addLink(from,to){if(from.n===to.n)return false;
  if(G.links.some(l=>l.from.n===from.n&&l.from.s===from.s&&l.to.n===to.n&&l.to.s===to.s))return false;
  G.links.filter(l=>l.to.n===to.n&&l.to.s===to.s).forEach(rmLink);
  const l={id:G.lid++,from:{...from},to:{...to}};G.links.push(l);wire(l,true);return true}
/* the type a wire brings, looking through reroute dots */
const srcKind=(nid,s)=>{const l=srcOf(nid,s),n=l&&node(l.from.n);return n&&sockList(n,'out').find(x=>x.id===l.from.s)?.k};
/* a color wired into Math makes it work on colors. Comparing two brightnesses stays a number */
function autoType(from,to){const n=node(to.n);if(!n||n.any||n.type!=='math'||n.p.type==='color'||to.s==='fac'||srcKind(n.id,to.s)!=='col'||/ than$/.test(n.p.op))return;n.p.type='color';mathPicks(n);rebuildNode(n)}
const addTyped=(from,to)=>{const ok=addLink(from,to);if(ok)autoType(from,to);return ok};
/* groups like Hold and Smooth have sockets marked `any`: wired to a color they turn into colors, and so do the marked nodes inside */
/* swaps the inside of a group for another template with the same sockets */
function swapIn(g,key){const ids=new Set(desc(g.id)),ext=G.links.filter(l=>l.from.n===g.id||l.to.n===g.id);ext.forEach(l=>wire(l,false));G.links.filter(l=>ids.has(l.from.n)||ids.has(l.to.n)).forEach(rmLink);
  for(const id of ids){const I=inst.get(id);if(I)killInst(I);inst.delete(id);els.get(id)?.remove();els.delete(id);SEL.delete(id)}G.nodes=G.nodes.filter(n=>!ids.has(n.id));
  const t=JSON.parse(JSON.stringify(TPL[key]())),off=G.nid,at=x=>x===1?g.id:x+off;for(const n of t.nodes){if(n.id===1){g.io=n.io;continue}n.id+=off;n.g=at(n.g);if(n.pair!=null)n.pair+=off;G.nodes.push(n);G.nid=Math.max(G.nid,n.id+1)}
  const N=[g,...G.nodes.filter(n=>n.id>=off&&n!==g)];killInst(inst.get(g.id));els.get(g.id)?.remove();for(const n of N){fillDefaults(n);inst.set(n.id,makeInst(n))}for(const n of N)renderNode(n);
  ext.forEach(l=>wire(l,true));for(const l of t.links)addLink({n:at(l.from.n),s:l.from.s},{n:at(l.to.n),s:l.to.s});paintSel()}
const SWAP={Hold:['hold','holdsnd'],Warp:['warp','warpsnd']},SEQ={},plain=(g,key)=>seqOf(inSeq(G.nodes,g.id))===(SEQ[key]??=seqOf(inSeq(TPL[key]().nodes,1)));
/* a switch works on colors while a color is wired into it, and on numbers otherwise */
function switchType(n){const t=itemsOf(n).some(i=>srcKind(n.id,'i'+i.id)==='col')?'color':'value';if((n.p.type||'value')===t)return false;n.p.type=t;
  if(n.type==='idxsw')for(const{id}of itemsOf(n)){const v=n.p['i'+id];if(v!=null&&(typeof v==='string')!==(t==='color'))n.p['i'+id]=t==='color'?greyHex(v):+lumHex(v).toFixed(3)}rebuildNode(n);return true}
/* the input a Menu Switch passes on */
const pickedIn=n=>{const its=itemsOf(n),v=menuVal(n,'menu');return'i'+(its.find(i=>i.name===v)||its[0])?.id};
/* a node that loads something rests while everything it leads to ends in a Menu Switch that has something else picked: it downloads nothing and its model does not run */
const RESTS=new Set();function restWebs(){RESTS.clear();if(!G.nodes.some(n=>n.type==='menusw'))return;
  const on=(id,s,seen)=>{const L=G.links.filter(l=>l.from.n===id&&(s==null||l.from.s===s));return!L.length||L.some(l=>{const n=node(l.to.n),k=l.to.n+'.'+l.to.s;if(!n||seen.has(k))return false;seen.add(k);if(n.type==='menusw')return l.to.s===pickedIn(n)&&on(n.id,null,seen);if(n.type==='number')return true;
    if(n.type==='gout')return on(n.g,l.to.s,seen);if(n.type==='group'){const g=G.nodes.find(x=>x.type==='gin'&&x.g===n.id);return!g||on(g.id,l.to.s,seen)}return on(n.id,null,seen)})};
  for(const n of G.nodes)if((n.url||isWeb(n))&&!on(n.id,null,new Set()))RESTS.add(n.id)}
/* does a number differ over a picture, or is it one value? */
const picNum=l=>{const o=n=>!!n&&!!DEFS[n.type].glsl&&!DEFS[n.type].build&&!['gin','group','reroute','delaypic','fstart','fend','rstart','rend','menusw','idxsw'].includes(n.type);return o(node(l.from.n))||reach(id=>o(node(id))||null,[l.from.n])};
function delaySnd(n){const l=node(n.id)===n&&srcOf(n.id,'in');return!!l&&isSound(l.from.n,l.from.s)}
function delayType(n){const l=srcOf(n.id,'in'),t=l&&(srcKind(n.id,'in')==='col'||srcKind(n.id,'in')==='flt'&&picNum(l))?'delaypic':'delayline',so=els.get(n.id)?.querySelector('.sock');/* the sockets on screen have to match too */if(n.type===t&&(!so||so.classList.contains(outsOf(n)[0][2])))return false;n.type=t;fillDefaults(n);rebuildNode(n);return true}
function retype(){for(let pass=0;pass<40;pass++){let ch=false;for(const n of G.nodes)if((n.type==='delayline'||n.type==='delaypic')&&delayType(n))ch=true;for(const n of G.nodes)if((n.type==='idxsw'||n.type==='menusw')&&!n.any&&switchType(n))ch=true;for(const g of [...G.nodes]){
    if(g.type==='group'){const i=g.io?.ins.find(i=>i.snd);if(i){const l=srcOf(g.id,'i'+i.id),snd=!!l&&srcKind(g.id,'i'+i.id)!=='col'&&isSound(l.from.n,l.from.s);const[P,Q]=SWAP[g.base]||SWAP.Hold;if(snd!==(i.k==='sig')&&plain(g,snd?P:Q)){swapIn(g,snd?Q:P);ch=true}if(g.io.ins.find(i=>i.snd).k==='sig')continue}}if(g.type!=='group'||!g.io?.ins.some(i=>i.any))continue;
    const k=g.io.ins.some(i=>i.any&&srcKind(g.id,'i'+i.id)==='col')?'col':'flt',L=[...g.io.ins,...g.io.outs].filter(i=>i.any),t=k==='col'?'color':'value';if(L.every(i=>i.k===k))continue;
    ch=true;L.forEach(i=>i.k=k);for(const n of G.nodes.filter(n=>n.g===g.id)){if(n.any){n.p.type=t;rebuildNode(n)}else if(n.type==='fstart'&&n.items?.some(i=>i.any)){n.items.forEach(i=>{if(i.any)i.k=k});rebuildNode(n);if(node(n.pair))rebuildNode(node(n.pair))}}
    rebuildGroup(g.id)}if(!ch)return}}
/* true when `from` already depends on the input `to`, so this wire would close a loop. Followed socket by socket, so a wire can leave a group and come back into another input of it */
function makesLoop(from,to){const seen=new Set(),into=(id,s)=>G.links.filter(l=>l.to.n===id&&(s==null||l.to.s===s));
  const go=(id,s)=>{const k=id+'.'+s;if(seen.has(k))return false;seen.add(k);const n=node(id);if(!n)return false;const d=DEFS[n.type];
    if(n.type==='pend'||(d.percept&&d.pon?.(n)))return false; /* these answer a moment later, so they cannot loop within one step */
    const at=n.type==='group'?[[G.nodes.find(x=>x.type==='gout'&&x.g===id)?.id,s]]:n.type==='gin'?[[n.g,s]]:n.type==='rend'||n.type==='fend'||n.type==='cend'?[[id,null],[n.pair,null]]:[[id,null]];
    for(const[a,so]of at){if(a==null)continue;if(a===to.n&&(so==null||so===to.s))return true;for(const l of into(a,so))if(go(l.from.n,l.from.s))return true}return false};
  return go(from.n,from.s)}
function tryLink(from,to){if(makesLoop(from,to)){toast('Loops need a Feedback Zone');return false}if(!joins(from,to))return addTyped(from,to);
  const l=linkTo(to.n,to.s),J=node(l.from.n),W=(f,s)=>Math.max(1,f===l.from.n&&s===l.from.s?lwp(l):Math.max(wd(f,s),pwo(f,s)));if(from.n===to.n||!endless(from.n)&&flat().some(x=>x.to.n===to.n&&x.to.s===to.s&&x.from.n===from.n&&x.from.s===from.s))return false;
  if((J.type==='join'?itemsOf(J).reduce((t,i)=>t+Math.max(1,wIn(J.id,'i'+i.id)),0):W(l.from.n,l.from.s))+W(from.n,from.s)>31){toast('A diamond holds up to 31 values');return false}
  /* Math takes several wires together, unless it already had a diamond that it works on one by one */
  const t=node(to.n);if(canFold(t,to.s)&&J.type!=='join'&&!lwp(l))setAlt(t,to.s,true);const ok=addTo(from,to);if(ok)autoType(from,to);return ok}
function rmLink(l){G.links=G.links.filter(x=>x!==l);wire(l,false)}
```

### Menus through groups, grouping, loading
```js
/* the real source of an input: reroute dots are looked through */
function srcOf(nid,s){let l=G.links.find(l=>l.to.n===nid&&l.to.s===s);for(let k=0;l&&k<30&&node(l.from.n)?.type==='reroute';k++)l=G.links.find(x=>x.to.n===l.from.n);return l}
function menuVal(n,pid,d=0){const l=srcOf(n.id,pid);if(!l||d>20)return n.p[pid];const src=node(l.from.n);
  if(src?.type==='gin'){const g=node(src.g);if(g)return menuVal(g,l.from.s,d+1)}return n.p[pid]}
function menuOpts(g,id,v){const gi=g&&G.nodes.find(x=>x.type==='gin'&&x.g===g.id),menuEnd=(n,s,k=0)=>{for(const l of G.links){if(l.from.n!==n||l.from.s!==s)continue;if(node(l.to.n)?.type!=='reroute')return l;const m=k<30&&menuEnd(l.to.n,'out',k+1);if(m)return m}},l=gi&&menuEnd(gi.id,'i'+id),t=l&&node(l.to.n),p=t&&paramsOf(t).find(q=>q.id===l.to.s);
  return p?.opts?.length?p.opts:[v??'—']}
let APPLY=false;
function applyMenus(){if(APPLY)return;APPLY=true;try{for(const n of G.nodes)for(const p of paramsOf(n)){if(!p.sel||!isDriven(n.id,p.id))continue;const v=menuVal(n,p.id);
  if(v==null||v===n.p[p.id]||!p.opts.includes(v))continue;setP(n,inst.get(n.id),p,v,true);const se=els.get(n.id)?.querySelector(`select[data-p="${p.id}"]`);if(se)se.value=v}}finally{APPLY=false}}
function menuRenamed(n,old,nw){const l=srcOf(n.id,'menu'),gi=l&&node(l.from.n),g=gi?.type==='gin'?node(gi.g):null;if(g){
  if(old!=null&&g.p[l.from.s]===old)g.p[l.from.s]=nw;const it=g.io?.ins.find(i=>'i'+i.id===l.from.s);if(it&&old!=null&&it.v===old)it.v=nw;rerender(g)}}
function rebuildNode(n){const L=G.links.filter(l=>l.from.n===n.id||l.to.n===n.id);L.forEach(l=>wire(l,false));const I=inst.get(n.id);if(I)killInst(I);fillDefaults(n);inst.set(n.id,makeInst(n));
  els.get(n.id)?.remove();renderNode(n);L.forEach(l=>wire(l,true));markNode(n.id);paintSel()}
function rebuildGroup(gid){const T=[node(gid),...G.nodes.filter(x=>x.g===gid&&(x.type==='gin'||x.type==='gout'))].filter(Boolean),ids=new Set(T.map(x=>x.id));
  const L=G.links.filter(l=>ids.has(l.from.n)||ids.has(l.to.n));L.forEach(l=>wire(l,false));
  T.forEach(n=>{const I=inst.get(n.id);if(I)killInst(I);fillDefaults(n);inst.set(n.id,makeInst(n));els.get(n.id)?.remove();renderNode(n)});
  L.forEach(l=>wire(l,true));paintSel()}
function rmGItem(nid,id){const n=node(nid),g=node(n?.g);if(!g)return;pushUndo();const s=(n.type==='gin'?'i':'o')+id;
  G.links.filter(l=>[nid,g.id].some(x=>(l.from.n===x&&l.from.s===s)||(l.to.n===x&&l.to.s===s))).forEach(rmLink);
  if(n.type==='gin')g.io.ins=g.io.ins.filter(i=>i.id!==id);else g.io.outs=g.io.outs.filter(i=>i.id!==id);delete g.p[s];rebuildGroup(g.id);refresh()}
function pasteGraph(sub,dx,dy){const map=new Map(),top=[],made=[];
  for(const o of sub.nodes)map.set(o.id,G.nid++);
  for(const o of sub.nodes){const n=JSON.parse(JSON.stringify(o));n.id=map.get(o.id);n.p=n.p||{};delete n.vw;
    if(o.g!=null&&map.has(o.g))n.g=map.get(o.g);else{delete n.g;if(cur!=null)n.g=cur;n.x=Math.round(o.x+dx);n.y=Math.round(o.y+dy);if(n.type!=='join')top.push(n.id)}
    if(o.pair!=null){if(map.has(o.pair))n.pair=map.get(o.pair);else delete n.pair}
    G.nodes.push(n);made.push(n)}
  for(const n of made){fillDefaults(n);inst.set(n.id,makeInst(n));renderNode(n)}
  for(const l of sub.links||[])if(map.has(l.from.n)&&map.has(l.to.n))addLink({n:map.get(l.from.n),s:l.from.s},{n:map.get(l.to.n),s:l.to.s});
  made.filter(n=>n.type==='group'&&n.io?.ins.some(i=>i.k==='menu')).forEach(rerender);
  paintVis();return top}
function groupSel(){const ids=[...SEL].filter(id=>{const n=node(id);return vis(n)&&n.type!=='gin'&&n.type!=='gout'});
  ids.forEach(id=>{const p=node(id).pair;if(p!=null&&node(p)&&!ids.includes(p))ids.push(p)});ids.push(...withJoins(new Set(ids)).filter(id=>!ids.includes(id)));
  if(!ids.length){toast('Select some nodes first, then press Ctrl G');return}pushUndo();
  const S=new Set(ids),ns=ids.map(node);let x0=1e9,y0=1e9,x1=-1e9,y1=-1e9;
  for(const n of ns){if(n.type==='join')continue;const el=els.get(n.id);x0=Math.min(x0,n.x);y0=Math.min(y0,n.y);x1=Math.max(x1,n.x+el.offsetWidth);y1=Math.max(y1,n.y+el.offsetHeight)}
  const gn={id:G.nid++,type:'group',x:Math.round((x0+x1)/2-100),y:Math.round((y0+y1)/2-40),p:{},io:{ins:[],outs:[]}};if(cur!=null)gn.g=cur;
  const gi={id:G.nid++,type:'gin',g:gn.id,x:Math.round(x0-260),y:Math.round((y0+y1)/2-50),p:{}},go={id:G.nid++,type:'gout',g:gn.id,x:Math.round(x1+80),y:Math.round((y0+y1)/2-50),p:{}};
  let iid=0;const im=new Map(),om=new Map(),nl=[];
  for(const l of [...G.links]){const fi=S.has(l.from.n),ti=S.has(l.to.n);if(fi===ti)continue;
    const key=l.from.n+'.'+l.from.s,k0=sdesc(l.from.n,l.from.s,'o').k,k=k0==='ctl'?'flt':k0;rmLink(l);if(k==='trig')continue;
    if(ti){let it=im.get(key);if(!it){it={id:++iid,name:sockLabel(l.from.n,l.from.s,'o'),k};if(k==='menu')it.v=node(l.to.n).p[l.to.s];else if(k!=='sig'&&paramOf(l.to.n,l.to.s))rng(it,paramOf(l.to.n,l.to.s),node(l.to.n).p[l.to.s]);im.set(key,it);gn.io.ins.push(it);nl.push([{...l.from},{n:gn.id,s:'i'+it.id}])}
      nl.push([{n:gi.id,s:'i'+it.id},{...l.to}])}
    else{let it=om.get(key);if(!it){it={id:++iid,name:sockLabel(l.from.n,l.from.s,'o'),k};om.set(key,it);gn.io.outs.push(it);nl.push([{...l.from},{n:go.id,s:'o'+it.id}])}
      nl.push([{n:gn.id,s:'o'+it.id},{...l.to}])}}
  ns.forEach(n=>n.g=gn.id);
  for(const n of [gn,gi,go])G.nodes.push(n);
  for(const n of [gn,gi,go]){fillDefaults(n);inst.set(n.id,makeInst(n));renderNode(n)}
  nl.forEach(([a,b])=>addLink(a,b));SEL.clear();SEL.add(gn.id);paintVis();paintSel();refresh();toast('Grouped')}

const SLOTN=new Map();
function refresh(){tidyJoins();
  /* a Number that nothing is wired into has no list to pick from */
  for(const n of G.nodes)if(n.type==='number'&&n.picks&&!numOn(n)){const L=n.picks.filter(k=>G.links.some(l=>l.from.n===n.id&&l.from.s==='v'+k));if(L.length!==n.picks.length){n.picks=L;if(!L.length)delete n.picks;rebuildNode(n)}}
  const had=WD.size||ZSEE.size;retype();soundZones();widths();picWidths();tidyAlt();AUD=audioSet();asWires();for(const n of [...G.nodes])if((n.type==='rstart'||n.type==='rend')&&!!inst.get(n.id)?.zn!==zoned(n))rebuildNode(n);for(const n of G.nodes)if(n.mute&&canMute(n)){const I=inst.get(n.id);if(I&&I.msig!==muteSig(n)){rebuildNode(n);imgDirty=true}}for(const n of G.nodes)if(n.type==='keyboard'||n.type==='roll'){const I=inst.get(n.id);if(I?.ksig!=null&&I.ksig!==(n.type==='roll'?quietly(n):kbSig(n)))rebuildNode(n)}for(const n of G.nodes)if(n.type==='math'){const I=inst.get(n.id);if(!I||n.mute)continue;if(I.silent===AUD(n.id)||I.snd!=null&&I.snd!==isSound(n.id,'value'))rebuildNode(n);else I.sync?.()}for(const n of [...G.nodes]){const I=inst.get(n.id);if(I&&!I.zn&&(I.wsig||'')!==manySig(n))rebuildNode(n);}/* rows of random numbers whose wire is gone */
  for(const n of G.nodes)if(n.type==='random'){const I=inst.get(n.id),L=endless(n.id)?new Set(G.links.filter(l=>l.from.n===n.id).map(l=>l.id)):new Set();for(const nm of[...I?.taps?.keys()||[]]){const m=/^value_(\d+)/.exec(nm);if(m&&!L.has(+m[1]))I.untap(nm)}}
  if(had||WD.size||ZSEE.size||G.nodes.some(n=>n.type==='random')){for(const l of G.links){const v=VIA.get(l);if(v&&v.v!==via(l)){wire(l,false);wire(l,true)}}}soundOuts();G.nodes.forEach(paintMany);for(const n of G.nodes)if(n.type==='time')inst.get(n.id)?.sync?.();for(const n of G.nodes)if(n.type==='math')CPS.get(n.id)?.forEach(I=>I.sync?.());zoneSync();
  /* an Index Switch that lost inputs moves its Index back to the last one */
  for(const n of G.nodes)if(n.type==='idxsw'){const N=slotsOf(n).length;if(N<SLOTN.get(n.id)&&n.p.index>N-1){const p=paramsOf(n)[0];setP(n,inst.get(n.id),p,N-1);showP(n,p)}SLOTN.set(n.id,N)}
  /* a group's menu offers the choices of whatever it is wired to inside */
  for(const n of G.nodes)if(n.type==='group')for(const it of n.io?.ins||[]){if(it.k!=='menu')continue;const s=els.get(n.id)?.querySelector(`select[data-p="i${it.id}"]`);if(s&&[...s.options].map(o=>o.value).join('|')!==menuOpts(n,it.id,it.v).join('|')){rerender(n);break}}
  applyMenus();restWebs();paintBg();paintVis();imgDirty=true;markDriven();drawWires();commit();$('#empty').hidden=G.nodes.length>0}

const inSeq=(N,g)=>N.filter(n=>n.g===g&&!['gin','gout','reroute'].includes(n.type));
const seqOf=L=>L.map(n=>n.type+(n.type==='math'?':'+n.p?.op:'')).join(' ');
/* sounds travel inside a patch, a saved group or a copied piece */
function takeSounds(g){for(const k in g?.sounds||{})if(!SNDS.has(k))SNDS.set(k,g.sounds[k]);return g}
function load(g,keepView){closeLook();varyClose(null);takeSounds(g);SLOTN.clear();RAMPS.clear();closePresets();if(!keepView){RSEL.clear();LSEL.clear();LINEX.clear();ZOOMED=null}
  zoneKill();inst.forEach(killInst);inst.clear();els.forEach(e=>e.remove());els.clear();SEL.clear();selL=null;SH.forEach(x=>{try{x.disconnect()}catch(e){}});SH.clear();ASW.clear();
  G.nodes=(g.nodes||[]).filter(n=>n&&DEFS[n.type]&&n.id!=null&&isFinite(n.x)&&isFinite(n.y));const ids=new Set(G.nodes.map(n=>n.id));
  G.links=(g.links||[]).filter(l=>l?.from&&l.to&&ids.has(l.from.n)&&ids.has(l.to.n));if(!keepView)freshState();
  G.nid=g.nid||1+Math.max(0,...G.nodes.map(n=>n.id));G.lid=g.lid||1+Math.max(0,...G.links.map(l=>l.id));
  if(!keepView&&g.view)G.view={...g.view};G.bg=g.bg??null;if(!keepView)cur=null;if(cur!=null&&node(cur)?.type!=='group')cur=null;
  soundZones();widths();picWidths();AUD=audioSet();for(const n of G.nodes){fillDefaults(n);inst.set(n.id,makeInst(n))}
  for(const n of G.nodes)renderNode(n);
  for(const l of G.links)wire(l,true);
  applyView();refresh()}
```

### Sound in a Repeat Zone
```js
/* ---------- sound in a Repeat Zone ----------
   A picture repeats inside its shader. For sound, every node whose result depends on the repeat gets one more running copy per repeat, and the nodes on screen are repeat 0.
   Copies are made backwards from Repeat End, so only what is heard gets built. Groups and reroute dots are looked through, and Math on plain numbers (the pitch of repeat 7, say) is worked out here instead of running as sound.
   A context `x` says which repeat each zone is on: x.m maps a Repeat Start to its repeat number */
/* the outputs of Repeat End that send every repeat (n.all, item ids). The others send the last one */
const allOf=(E,s)=>!!E?.all?.includes(+s.slice(1)),sendsAll=E=>!!E?.all?.length;
let ZON=new Map(),ZSEE=new Set(),ZC=null,ZDUE=false,ZT=0,PEER=null;const CPS=new Map();
const zoned=n=>!!n&&(n.type==='rstart'?ZON.has(n.id):n.type==='rend'&&ZON.has(n.pair));
const peer=n=>PEER?PEER(n.pair):inst.get(n.pair);
const goutOf=g=>G.nodes.find(x=>x.type==='gout'&&x.g===g.id);
/* everything that changes from repeat to repeat, as 'n'+node or, for groups, 'g'+group+'.'+socket. `from` picks which outputs of Repeat Start count */
function zoneVary(S,from){const V=new Set(),add=k=>V.has(k)?false:!!V.add(k);
  for(let ch=true;ch;){ch=false;for(const l of G.links){const a=node(l.from.n),b=node(l.to.n);if(!a||!b||b.id===S.pair)continue;
      if(!(a===S?from(l.from.s):V.has(varyKey(l.from))))continue;
      if(add(b.type==='group'?'g'+b.id+'.'+l.to.s:b.type==='gout'?'g'+b.g+'.'+l.to.s:'n'+b.id))ch=true;
      if(b.type==='group')for(const i of b.io?.ins||[])if('i'+i.as===l.to.s&&!isDriven(b.id,'i'+i.id)&&add('g'+b.id+'.i'+i.id))ch=true;
      if(b.type==='group'&&b.mute)for(const o of sockList(b,'out'))if(passSock(b,o)?.id===l.to.s&&add('g'+b.id+'.'+o.id))ch=true}
    for(const n of G.nodes)if(n!==S&&n.id!==S.pair&&n.pair!=null&&V.has('n'+n.id)&&['fend','rstart','rend'].includes(n.type)&&add('n'+n.pair))ch=true}return V}
const varyKey=({n,s})=>{const a=node(n);return a.type==='gin'?'g'+a.g+'.'+s:a.type==='group'?'g'+n+'.'+s:'n'+n};
/* node ids that lead to Repeat End, looking into groups */
function zoneLead(E){const seen=new Set(),q=G.links.filter(l=>l.to.n===E.id).map(l=>[l.from.n,l.from.s]);while(q.length){const[id,s]=q.pop(),n=node(id),k=id+'.'+(n?.type==='group'||n?.type==='gin'?s:'');if(!n||seen.has(k)||id===E.pair)continue;seen.add(k);seen.add(id);
    const into=(i,so)=>G.links.forEach(l=>{if(l.to.n===i&&(so==null||l.to.s===so))q.push([l.from.n,l.from.s])});
    if(n.type==='group'){const o=goutOf(n);if(o)into(o.id,s)}else if(n.type==='gin')into(n.g,s);else into(id);if((n.type==='fstart'||n.type==='rend')&&node(n.pair))into(n.pair)}return seen}
/* a zone runs as sound when something that makes sound listens to it, and sound goes through it or it sends all its results */
function soundZones(){const Z=G.nodes.flatMap(E=>{const S=E.type==='rend'&&node(E.pair);return S?.type==='rstart'?[[S,E]]:[]});ZON=new Map();ZSEE=new Set();if(!Z.length)return;
  const snd=Z.map(([S,E])=>{const V=zoneVary(S,()=>true),L=zoneLead(E);return itemsOf(S).some(i=>isSound(E.id,'v'+i.id))||[...L].some(id=>V.has('n'+id)&&!DEFS[node(id)?.type]?.glsl&&!['gin','gout','group','frame'].includes(node(id)?.type))});
  for(let ch=true;ch;){ch=false;const heard=audibles();Z.forEach(([S,E],i)=>{if(ZON.has(S.id))return;const on=G.links.some(l=>l.from.n===E.id&&l.to.n!==S.id&&heard(l.to.n));if(on||snd[i])ZSEE.add(E.id);if(on&&(snd[i]||sendsAll(E))){ZON.set(S.id,E.id);ch=true}})}}
function zoneInst(n,R){const I={zn:true,ins:{},ap:{},outs:{},msig:muteSig(n)};
  if(n.type==='rstart')I.outs.i=R.cs(0);
  for(const it of itemsOf(n)){const v='v'+it.id;if(it.k==='col'){I.outs[v]=R.cs(0);continue}const g=I.outs[v]=R.gain(1);if(n.type==='rstart'){const c=R.cs(0);c.connect(g);I.ins['i'+it.id]=g;I.ap['i'+it.id]=c.offset}else(I.flat??={})[v]=R.gain(1)}return I}
function zoneCount(S,E,v){return S.mute||E.mute?0:clamp(Math.round(v??(+S.p.iters||1)),1,sendsAll(E)?31:256)}
const zoneKill=()=>{if(!ZC)return;const Z=ZC;ZC=null;clearTimeout(ZT);Z.cut.forEach(f=>{try{f()}catch(e){}});CPS.forEach(L=>L.forEach(killInst));CPS.clear();Z.parts.forEach(x=>{try{x.port?.postMessage('__stop');x.stop?.()}catch(e){}try{x.disconnect()}catch(e){}})};
const zoneSoon=()=>{if(ZDUE||!ZC)return;ZDUE=true;queueMicrotask(()=>{if(ZDUE&&ZC)zoneSync()})};
/* only a change that matters to the copies builds them again */
const zoneSig=Z=>JSON.stringify([[...ZON].map(([a,b])=>[a,b,node(b)?.all?.join(),!!node(a)?.mute,itemsOf(node(a)).map(i=>i.id+(i.k||''))]),Z.counts(),[...Z.seen].map(id=>{const n=node(id);return n?[id,n.type,n.mute?1:0,n.io?.ins.length,n.alt?n.alt+n.p.op:n.each||n.picks?.join()||0]:id}),G.links.filter(l=>Z.seen.has(l.to.n)).map(l=>[l.from.n,l.from.s,l.to.n,l.to.s])]);
function zoneSync(){if(!ZON.size){ZDUE=false;zoneKill();return}if(ZC&&!ZDUE&&zoneSig(ZC)===ZC.sig)return;zoneKill();ZDUE=false;zoneBuild()}
/* a setting changed: pass it on to the copies and work out the plain numbers again */
function zoneSet(n,p,v,init){CPS.get(n.id)?.forEach(I=>setC(n,I,p,v,init));if(ZC.due)return;const Z=ZC;Z.due=true;queueMicrotask(()=>{Z.due=false;if(ZC!==Z)return;Z.fold();if(Z.counts()+''!==Z.was){clearTimeout(ZT);ZT=setTimeout(()=>{if(ZC===Z)refresh()},120)}})}
function zoneBuild(){const Z=ZC={cut:[],parts:[],seen:new Set()},VY=new Map(),CY=new Map(),INS=new Map(),MIX=new Map(),BANK=new Map(),FOLD=[],COUNT=new Map();let num=new Map();const wires=new Map();
  for(const S of ZON.keys()){const Sn=node(S),carried=new Set(itemsOf(Sn).filter(i=>{const l=srcOf(Sn.pair,'n'+i.id);return l&&!(l.from.n===S&&l.from.s==='v'+i.id)}).map(i=>'v'+i.id));VY.set(S,zoneVary(Sn,()=>true));
    /* a value that is only looked back at (the repeat before) is not a loop. A loop is a value that is worked out from itself */
    const uses=new Map([...carried].map(v=>{const l=srcOf(Sn.pair,'n'+v.slice(1));return[v,[...carried].filter(w=>l.from.n===S?l.from.s===w:zoneVary(Sn,s=>s===w).has(varyKey(l.from)))]})),loops=v=>{const T=new Set(),q=[...uses.get(v)];while(q.length){const w=q.pop();if(w===v)return true;if(!T.has(w)){T.add(w);q.push(...uses.get(w))}}return false},L=new Set([...carried].filter(loops));CY.set(S,zoneVary(Sn,s=>L.has(s)))}
  const X=m=>({m,k:[...m].map(e=>e.join(':')).join(',')}),X0=X(new Map()),put=(x,S,k)=>{const m=new Map(x.m);m.delete(S);if(k!=null)m.set(S,k);return X(m)};
  const part=x=>{Z.parts.push(x);return x},cst=v=>{const c=part(ctx.createConstantSource());c.offset.value=v;c.start();return c};
  const src=(id,s)=>{const l=srcOf(id,s);Z.seen.add(id);for(let d=G.links.find(l=>l.to.n===id&&l.to.s===s),k=0;d&&k<30;k++){Z.seen.add(d.from.n);if(node(d.from.n)?.type!=='reroute')break;d=G.links.find(q=>q.to.n===d.from.n)}return l};
  /* the number something always has in this context, or null when it moves by itself */
  const inNum=(n,s,x)=>{const l=src(n.id,s);if(l)return numOf(l.from.n,l.from.s,x);const p=paramsOf(n).find(p=>p.id===s);const as=!p&&asOf(n,s);if(as)return inNum(n,as,x);if(!p||p.sel)return p?null:0;const v=n.p[s];return p.col?lumHex(v):p.map?p.map(+v):+v};
  const numOf=(id,s,x)=>{const key=id+'.'+s+'|'+x.k;if(num.has(key))return num.get(key);num.set(key,null);const n=node(id);let v=null;Z.seen.add(id);if(!n)v=0;
    else if(zoned(n))v=zoneNum(n,s,x);
    else if(n.mute&&canMute(n)){const o=sockList(n,'out').find(o=>o.id===s),i=o&&passSock(n,o);v=i?inNum(n,i.id,x):0}
    else if(n.type==='group'){const o=goutOf(n);v=!o||o.mute?0:inNum0(o,s,x)}
    else if(n.type==='gin')v=inNum(node(n.g),s,x);
    else if(n.type==='number'&&!(s==='value'&&wdAll(id,s))){const q=s==='value'?[numIds(n).at(-1),0]:numSlot(n,+s.slice(1));v=!q?0:q[1]?null:inNum(n,q[0],x)}
    else if(n.type==='join'&&foldsTo(n)){const V=itemsOf(n).map(i=>wdIn(id,'i'+i.id)?null:inNum(n,'i'+i.id,x));v=V.includes(null)?null:V.reduce(MOPS[foldsTo(n)])}
    else if(n.type==='join'&&!wdAll(id,s)&&!isSound(id,s))v=inNum(n,lastOf(n),x);
    else if(n.type==='math'&&folds(n)&&(wdIn(id,'a')||!isDriven(id,'b')))v=wdIn(id,'a')?null:inNum(n,'a',x);
    else if(n.type==='math'&&n.p.type!=='color'){const a=inNum(n,'a',x),b=a===null||UNARY.has(n.p.op)?0:inNum(n,'b',x),f=a===null||b===null?null:facOn(n)?inNum(n,'fac',x):1;if(f!==null&&a!==null&&b!==null){v=MOPS[n.p.op](a,b);if(facOn(n))v=a+(v-a)*f;if(!isFinite(v))v=0}}
    num.set(key,v);return v};
  const inNum0=(n,s,x)=>{const l=src(n.id,s);return l?numOf(l.from.n,l.from.s,x):0};
  const count=(S,x)=>zoneCount(S,node(S.pair),inNum(S,'iters',x)),every=(S,x)=>{const y=put(x,S.id),N=count(S,y);COUNT.set(S.id+'|'+y.k,[S.id,y]);return[N,y]};
  const zoneNum=(n,s,x)=>{const S=n.type==='rstart'?n:node(n.pair),E=node(S.pair),d=s.slice(1),y=put(x,S.id);if(n===S){const k=x.m.get(S.id)||0;return s==='i'?k:k?inNum(E,'n'+d,put(x,S.id,k-1)):inNum(S,'i'+d,y)}
    const[N]=every(S,x);if(allOf(E,s)&&N)return null;for(let k=0;k<N;k++)inNum(E,'n'+d,put(x,S.id,k));return N?inNum(E,'n'+d,put(x,S.id,N-1)):inNum(S,'i'+d,y)};
  /* where a sound comes from in this context: an output to connect */
  const join=(o,t)=>{if(!o||!t)return;if(o.L){if(t.trig){o.L.add(t.trig);Z.cut.push(()=>o.L.delete(t.trig))}return}
    if(t.B){const q=t.B.steps[t.k];if(o.B===t.B){q[t.s]={s:o.k};return}let i=t.B.from.indexOf(o);if(i<0){i=t.B.from.push(o)-1;if(o.B)o.B.to.push({o,t})}q[t.s]={i};return}
    if(o.B){o.B.to.push({o,t});return}t.w?plug(o,0,t.w,t.i):plug(o,0,t,0)};
  const plug=(a,i,t,j)=>{const A=t instanceof AudioParam?[t,i]:[t,i,j];try{a.connect(...A);Z.cut.push(()=>a.disconnect(...A))}catch(e){}};
  const inLive=(n,s,x,all)=>{const l=src(n.id,s);if(l){const v=numOf(l.from.n,l.from.s,x);if(v===null)return live(l.from.n,l.from.s,x,all,l)}const as=asOf(n,s);return as?inLive(n,as,x,all):steady(n,s,x)};
  const steady=(n,s,x)=>{const c=cst(inNum(n,s,x)||0);FOLD.push({v:c.offset.value,get:()=>inNum(n,s,x),put:v=>smooth(c.offset,v)});return c};
  const live=(id,s,x,all,l)=>{const n=node(id);if(!n)return null;
    /* every repeat gets a random number of its own. A dot has one, for everything after it */
    if(l&&endless(id)){const I=copy(n,x),nm=I.tap(node(l.to.n).type==='reroute'?'d'+l.id:l.id+'z'+x.k,0);Z.cut.push(()=>I.untap(nm));return I.outs[nm]}
    if(zoned(n))return zoneLive(n,s,x);
    if(n.mute&&canMute(n)){const o=sockList(n,'out').find(o=>o.id===s),i=o&&passSock(n,o);return i?inLive(n,i.id,x,all):null}
    if(n.type==='group'){const o=goutOf(n),l=o&&!o.mute&&src(o.id,s);return l?live(l.from.n,l.from.s,x,all,l):null}
    if(n.type==='gin'){const g=node(n.g),it=g?.io?.ins.find(i=>'i'+i.id===s);if(!it?.num)return inLive(g,s,x,all);const key=id+'.'+s+'|'+x.k;let c=MIX.get(key);if(!c){c=cst(0);c.offset.automationRate='k-rate';MIX.set(key,c);join(inLive(g,s,x),c.offset)}return c}
    const I=copy(n,x);return I?.outs[s]?!I.rep&&wdAll(id,s)?isOne(id,'o',s)?oneOut(I,s):!all&&tone(id,s)?mixOut(I,s):I.outs[s]:I.outs[s]:null};
  const zoneLive=(n,s,x)=>{const S=n.type==='rstart'?n:node(n.pair),E=node(S.pair),d=s.slice(1),y=put(x,S.id);if(n===S){const k=x.m.get(S.id)||0;return s==='i'?null:k?inLive(E,'n'+d,put(x,S.id,k-1)):inLive(S,'i'+d,y)}
    const key=mine('n'+E.id,y);if(!key){const I=inst.get(E.id);return I?(wdAll(E.id,s)&&tone(E.id,s)?mixOut(I,s):I.outs[s])||null:null}const k='z'+key+s;let g=MIX.get(k);if(!g){g=part(ctx.createGain());MIX.set(k,g);finish(S,E,d,x,g)}return g};
  /* the zone's result: the last repeat, or all of them. They travel side by side in one wire, like the notes of a chord, with the last one also in front for inputs that take a single value. Sounds are also mixed in `flat`, in stereo, for whatever takes one sound */
  const finish=(S,E,d,x,out,flat)=>{const[N,y]=every(S,x);if(!N)return join(inLive(S,'i'+d,y),out);
    if(!allOf(E,'v'+d)){for(let k=0;k<N;k++){const l=src(E.id,'n'+d),z=put(y,S.id,k);if(l&&numOf(l.from.n,l.from.s,z)===null)live(l.from.n,l.from.s,z,false,l)}return join(inLive(E,'n'+d,put(y,S.id,N-1)),out)}
    const all=Array.from({length:N},(_,k)=>inLive(E,'n'+d,put(y,S.id,k)));const snd=isTone(E.id,'v'+d)||tone(E.id,'v'+d);if(snd){all.forEach(o=>join(o,flat||out));if(!flat)return}
    const m=part(ctx.createChannelMerger(32));all.forEach((o,k)=>join(o,{w:m,i:k+1}));join(all[N-1],{w:m,i:0});if(!snd&&N<31){const z=cst(NIL);for(let k=N+1;k<32;k++)join(z,{w:m,i:k})}join(m,out)};
  /* which copy of a node this context means. Empty for the one on screen */
  const mine=(v,x)=>{const L=[...x.m].filter(([S])=>VY.get(S)?.has(v));return L.some(e=>e[1])?v+'|'+L.map(e=>e.join(':')).join(','):''};
  const copy=(n,x)=>{const key=mine('n'+n.id,x),d=DEFS[n.type];if(!key||n.type==='i2s'){const I=inst.get(n.id);if(I)I.used=true;return I}let I=INS.get(key);if(I)return I;
    const was=PEER;PEER=id=>{const k=mine('n'+id,x);return k?INS.get(k):inst.get(id)};I=n.type==='math'?slot(n,x)||makeInst(n,true):makeInst(n,true);PEER=was;I.rep=x.m;INS.set(key,I);if(!CPS.has(n.id))CPS.set(n.id,[]);CPS.get(n.id).push(I);
    for(const s of sockList(n,'in')){const t=I.ins[s.id]||I.ap[s.id],a=I.ap[s.id],l=src(n.id,s.id);if(!l||!(t||n.type==='time'))continue;const v=numOf(l.from.n,l.from.s,x),get=()=>numOf(l.from.n,l.from.s,x);
      if(n.type==='time'){if(v!==null){I.drv=false;I.from(0,v);FOLD.push({v,get,put:v=>I.from(I.at(now()),v)})}}
      else if(v===null){if(a)a.value=0;join(live(l.from.n,l.from.s,x,opens(n,s.id),l),t)}else if(a){a.value=v;FOLD.push({v,get,put:v=>smooth(a,v)})}else{const c=cst(v);join(c,t);FOLD.push({v,get,put:v=>smooth(c.offset,v)})}}
    if((n.type==='fstart'||n.type==='fend')&&node(n.pair))copy(node(n.pair),x);return I};
  /* Math that no repeat hands on to the next is not copied. All repeats of it are worked out by one processor, together with the Math around it. Steps that have to wait for something else in between (Math, then a Filter, then Math) go to the next processor, or the wires would run in a circle */
  const frames=(n,x)=>[...x.m].filter(([S])=>VY.get(S)?.has('n'+n.id)),zonesIn=n=>[...VY].filter(([,V])=>V.has('n'+n.id)).map(e=>e[0]).join();
  const inZone=n=>{for(const[S,V]of CY)if(V.has('n'+n.id))return S;return null},bankable=n=>MATHOK&&n.type==='math'&&!n.mute&&!folds(n)&&n.p.type!=='color'&&zonesIn(n)!==''&&inZone(n)===null;
  /* the real nodes behind an output, whatever the repeat */
  const roots=(id,s,seen=new Set())=>{const k=id+'.'+s,n=node(id);if(!n||seen.has(k))return[];seen.add(k);const into=(m,so)=>{const l=srcOf(m,so);return l?roots(l.from.n,l.from.s,seen):[]};
    if(zoned(n)){const S=n.type==='rstart'?n:node(n.pair),d=s.slice(1);return s==='i'?[]:[...into(S.id,'i'+d),...into(S.pair,'n'+d)]}if(n.type==='group'){const o=goutOf(n);return n.mute?sockList(n,'in').flatMap(i=>into(id,i.id)):o?into(o.id,s):[]}if(n.type==='gin')return into(n.g,s);return n.mute&&canMute(n)?sockList(n,'in').flatMap(i=>into(id,i.id)):[n]};
  const STG=new Map(),feeds=n=>sockList(n,'in').flatMap(i=>{const l=srcOf(n.id,i.id);return l?roots(l.from.n,l.from.s):[]});
  const stage=n=>{const c=inZone(n),key=c===null?'n'+n.id:'z'+c;if(STG.has(key))return STG.get(key);STG.set(key,0);if(n.type==='fstart')return 0;let v=0;
    const L=c===null?[n]:G.nodes.filter(m=>CY.get(c).has('n'+m.id));for(const m of L)for(const r of feeds(m)){if(c!==null&&CY.get(c).has('n'+r.id))continue;v=Math.max(v,stage(r)+(c===null&&bankable(m)&&bankable(r)&&zonesIn(m)===zonesIn(r)?0:1))}STG.set(key,v);return v};
  const slot=(n,x)=>{if(!bankable(n))return null;const L=frames(n,x),key=stage(n)+'|'+L.map(e=>e[0]).join()+'|'+L.slice(0,-1).map(e=>e.join(':')).join(',');let B=BANK.get(key);if(!B){B={steps:[],nums:[],from:[],to:[],w:null,ops:new Map()};BANK.set(key,B)}
    const k=B.steps.length,q={op:n.p.op,t:!!facOn(n),snd:isSound(n.id,'value')};B.steps.push(q);if(!B.ops.has(n.id))B.ops.set(n.id,{was:q.op+q.t,steps:[]});B.ops.get(n.id).steps.push(k);
    const num=v=>{const i=B.nums.push(v)-1,go=now=>v=>{if(B.w)B.w.port.postMessage({i,v,now});else B.nums[i]=v};return{i,set value(v){go(true)(v)},cancelScheduledValues(){},setTargetAtTime:go(false)}},ap={a:num(0),b:num(0),fac:num(1)};q.a={n:ap.a.i};q.b={n:ap.b.i};q.f={n:ap.fac.i};
    const I={list:[],ins:{a:{B,k,s:'a'},b:{B,k,s:'b'},fac:{B,k,s:'f'}},ap,outs:{value:{B,k,n}},set(id){if(id==='op')I.sync()},sync(){const M=B.ops.get(n.id),t=!!facOn(n),w=n.p.op+t;if(w!==M.was&&B.w){M.was=w;B.w.port.postMessage({op:n.p.op,t,steps:M.steps})}}};for(const p of paramsOf(n))setC(n,I,p,n.p[p.id],true);return I};
  /* one channel is enough unless something upstream is in stereo */
  const wide=(n,seen=new Set())=>{if(seen.has(n.id))return false;seen.add(n.id);if(n.type==='sfile')return(sndOf(n)?.numberOfChannels||1)>1;if(['osc','string','noise'].includes(n.type))return false;if(['math','filter','delayline','reroute','join','number'].includes(n.type))return feeds(n).some(r=>wide(r,seen));return sockList(n,'out').some(o=>o.k==='sig')};
  const seal=()=>{for(const B of BANK.values()){const done=new Map(),L=[],go=k=>{if(done.has(k))return;done.set(k,-1);for(const s of['a','b','f'])if(B.steps[k][s].s!=null)go(B.steps[k][s].s);done.set(k,L.push(B.steps[k])-1)};B.steps.forEach((_,k)=>go(k));
      for(const q of B.steps)for(const s of['a','b','f'])if(q[s].s!=null)q[s]={s:done.get(q[s].s)};for(const M of B.ops.values())M.steps=M.steps.map(k=>done.get(k));
      const outs=[...new Set(B.to.map(t=>t.o.k))];outs.forEach((k,i)=>B.steps[k].o=i);const N=outs.length;if(!N)continue;
      B.w=part(new AudioWorkletNode(ctx,'ps-maths',{numberOfInputs:Math.max(1,B.from.length),numberOfOutputs:N,outputChannelCount:outs.map(k=>B.steps[k].snd&&wide(B.to.find(t=>t.o.k===k).o.n)?2:1),channelCount:2,channelCountMode:'clamped-max',processorOptions:{steps:L,nums:B.nums}}))}
    for(const B of BANK.values())if(B.w){B.from.forEach((o,i)=>{if(!o.B)plug(o,0,B.w,i)});B.to.forEach(({o,t})=>{const i=B.steps[o.k].o;if(t.B){const j=t.B.from.indexOf(o);if(j>=0&&t.B.w&&!o.did?.has(t.B)){(o.did??=new Set()).add(t.B);plug(B.w,i,t.B.w,j)}}else if(t.w)plug(B.w,i,t.w,t.i);else plug(B.w,i,t,0)})}};
  for(const[S,E]of ZON)for(const it of itemsOf(node(S)))if(it.k!=='col'&&G.links.some(l=>l.from.n===E&&l.from.s==='v'+it.id)){const I=inst.get(E);I.used=true;finish(node(S),node(E),''+it.id,X0,I.outs['v'+it.id],I.flat?.['v'+it.id])}
  seal();
  Z.counts=()=>{num=new Map();return[...COUNT.values()].map(([S,x])=>node(S)&&node(node(S).pair)?count(node(S),x):0)};Z.was=Z.counts()+'';
  Z.fold=()=>{num=new Map();for(const f of FOLD){const v=f.get();if(v!==null&&v!==f.v){f.v=v;f.put(v)}}};Z.sig=zoneSig(Z);imgDirty=true}
```

### Delete and keep wires, Tidy
```js
function dissolve(ids){ids=ids.filter(id=>{const t=node(id)?.type;return t&&t!=='gin'&&t!=='gout'});if(!ids.length)return;const S=new Set(ids);
  const source=(nid,to,seen=new Set())=>{if(seen.has(nid))return null;seen.add(nid);const n=node(nid),od=sdesc(to.n,to.s,'i'),ins=sockList(n,'in');
    const wired=ins.map(i=>({i,l:G.links.find(l=>l.to.n===nid&&l.to.s===i.id)})).filter(x=>x.l);
    wired.sort((a,b)=>(b.i.k===od.k)-(a.i.k===od.k));
    for(const{l}of wired){if(S.has(l.from.n)){const r=source(l.from.n,to,seen);if(r)return r;continue}
      if(canLink(sdesc(l.from.n,l.from.s,'o'),od))return{...l.from}}return null};
  const re=[];for(const l of G.links)if(S.has(l.from.n)&&!S.has(l.to.n)){const f=source(l.from.n,l.to);if(f)re.push([node(f.n).type==='join'?G.links.filter(x=>x.to.n===f.n).map(x=>({...x.from})):[f],{...l.to}])}
  delNodes(ids);re.forEach(([F,t])=>F.forEach((f,i)=>i?addTo(f,t):addLink(f,t)));refresh()}

/* arranges the selected nodes, or everything on this level */
const liveSize=n=>{const el=els.get(n.id),z={w:el.offsetWidth,h:el.offsetHeight,o:{},i:{}};if(n.type==='reroute')return{w:22,h:16,o:{out:8},i:{in:8}};
  el.querySelectorAll('.sock').forEach(s=>{const w=s.closest('.row');if(w.offsetHeight)z[s.dataset.d][s.dataset.s]=1+w.offsetTop+w.offsetHeight/2});return z};
function tidyNow(){const plain=n=>n&&vis(n)&&!DEFS[n.type].frame,some=[...SEL].map(node).filter(plain),all=some.length<2;let N=all?G.nodes.filter(plain):some;if(N.length<2)return;pushUndo();
  const box=n=>{const e=els.get(n.id);return[n.x,n.y,n.x+e.offsetWidth,n.y+e.offsetHeight]},span=L=>L.map(box).reduce((a,b)=>[Math.min(a[0],b[0]),Math.min(a[1],b[1]),Math.max(a[2],b[2]),Math.max(a[3],b[3])]),at=span(N);
  /* a node belongs to the smallest frame around it. A frame that is only partly selected stays as it is */
  const inside=(n,f)=>{const b=box(n),F=box(f);return n!==f&&b[0]>=F[0]&&b[1]>=F[1]&&b[2]<=F[2]&&b[3]<=F[3]},area=n=>{const b=box(n);return(b[2]-b[0])*(b[3]-b[1])},pick=new Set(N);
  const FR=G.nodes.filter(f=>vis(f)&&DEFS[f.type].frame&&G.nodes.filter(n=>plain(n)&&inside(n,f)).every(n=>pick.has(n))).sort((a,b)=>area(a)-area(b)),par=new Map();
  for(const n of[...N,...FR]){const f=FR.find(f=>inside(n,f)&&(!DEFS[n.type].frame||area(f)>area(n)));if(f)par.set(n.id,f.id)}
  dissolve(N.filter(n=>n.type==='reroute').map(n=>n.id));N=N.filter(n=>node(n.id));
  const{pos,dots,box:fb}=arrangeIn(N,flat(),liveSize,par),P=[...pos.values(),...fb.values()],dx=at[0]-Math.min(...P.map(p=>p.x)),dy=at[1]-Math.min(...P.map(p=>p.y));
  for(const n of N){const p=pos.get(n.id);n.x=p.x+dx;n.y=p.y+dy;place(n)}
  for(const q of dots){const n=addNode('reroute',{},q.x+dx,q.y+dy);q.id=n.id;if(!all)SEL.add(n.id);addLink(q.via==null?q.from:{n:dots[q.via].id,s:'out'},{n:n.id,s:'in'});for(const l of q.links)addLink({n:n.id,s:'out'},l.at||l.to)}
  for(const[id,b]of fb){const f=node(id);f.x=b.x+dx;f.y=b.y+dy;f.fw=b.w;f.fh=b.h-30;rerender(f)}
  paintSel();refresh();if(all)fit()}
```

### Group template helpers
```js
const T=(label,io,list,links,at)=>{const nodes=[{id:1,type:'group',x:0,y:0,label,p:{},io},{id:2,type:'gin',g:1,x:at[0],y:at[1],p:{}},{id:3,type:'gout',g:1,x:at[2],y:at[3],p:{}}];
  list.forEach((o,i)=>nodes.push({...o,id:i+4,g:1,p:{...(o.p||{})}}));const ref=x=>x==='I'?2:x==='O'?3:x+4;
  return{nodes,links:links.map(([a,s,b,t])=>({from:{n:ref(a),s},to:{n:ref(b),s:t}}))}};
const TN=(label,io,list,links,at,subs)=>{const g=T(label,io,list,links,at);for(const[id,key,p]of subs){const open=key.startsWith('F:');nestTpl(g,id,open?key.slice(2):key,{},{});if(p)Object.assign(g.nodes.find(n=>n.id===id).p,p);if(open)openUp(g,id)}return g};
const fi=(id,name,v)=>({id,name,k:'flt',v}),ci=(id,name,v)=>({id,name,k:'col',v}),fo=(id,name)=>({id,name,k:'flt'}),co_=(id,name)=>({id,name,k:'col'});
const MN=(x,y,op,p={},label)=>({type:'math',x,y,p:{op,...p},...(label?{label}:{})});
const AN=(...a)=>({...MN(...a),any:1});
const fr=(id,name,v,min,max,o={})=>({id,name,k:'flt',v,min,max,...o});
function nestTpl(g,id,key,inm,outm){const old=g.nodes.find(n=>n.id===id),t=TPL[key](),off=Math.max(...g.nodes.map(n=>n.id))+1;
  for(const n of t.nodes){if(n.id===1){n.id=id;n.x=old.x;n.y=old.y;if(old.g!=null)n.g=old.g;else delete n.g;n.p={};for(const k in inm)if(old.p?.[k]!==undefined)n.p[inm[k]]=old.p[k];if(old.label)n.label=old.label}
    else{n.id+=off;n.g=n.g===1?id:n.g+off;if(n.pair!=null)n.pair+=off}}
  for(const l of t.links)for(const e of[l.from,l.to])e.n=e.n===1?id:e.n+off;
  g.nodes.splice(g.nodes.indexOf(old),1,...t.nodes);
  for(const l of g.links){if(l.from.n===id)l.from.s=outm[l.from.s]??l.from.s;if(l.to.n===id)l.to.s=inm[l.to.s]??l.to.s}
  g.links.push(...t.links);return g}
/* takes the nodes out of a group and puts a frame around them. FIN: node → its frame, for the layout. A setting that one node uses goes onto that node, one that several use becomes a Value or Color node in the frame */
const FIN=new WeakMap();
function openUp(g,id){const old=g.nodes.find(n=>n.id===id),gi=g.nodes.find(n=>n.type==='gin'&&n.g===id),go=g.nodes.find(n=>n.type==='gout'&&n.g===id),F={id,type:'frame',x:0,y:0,p:{},label:old.label||old.base,...(old.g!=null?{g:old.g}:{})},gone=new Set([old,gi,go]);
  for(const d of g.nodes)if(d.type==='reroute'&&d.g===id){const l=g.links.find(l=>l.to.n===d.id);for(const m of g.links)if(m.from.n===d.id)m.from={...l.from};g.links.splice(g.links.indexOf(l),1);gone.add(d)}
  let nid=Math.max(...g.nodes.map(n=>n.id))+1;
  for(const i of old.io.ins){const L=g.links.filter(l=>l.from.n===gi.id&&l.from.s==='i'+i.id),ext=g.links.find(l=>l.to.n===id&&l.to.s==='i'+i.id);if(!L.length)continue;
    if(ext){for(const l of L)l.from={...ext.from};continue}
    const v=old.p['i'+i.id]??i.v,holds=l=>{const n=g.nodes.find(n=>n.id===l.to.n);if(n.type==='math')return l.to.s==='fac'||(n.p.type==='color')===(i.k==='col');if(n.type==='group')return n.io.ins.some(x=>'i'+x.id===l.to.s&&x.k===i.k);if(n.type==='menusw')return l.to.s==='menu';const p=(DEFS[n.type].params||[]).find(p=>p.id===l.to.s);return!!p&&!!p.col===(i.k==='col')};
    if(i.k==='menu'||L.length===1&&holds(L[0])){for(const l of L){g.nodes.find(n=>n.id===l.to.n).p[l.to.s]=v;g.links.splice(g.links.indexOf(l),1)}continue}
    if(i.k!=='flt'&&i.k!=='col')throw Error('nothing wired to '+F.label+' '+i.name);
    const c=i.k==='col',n={id:nid++,type:c?'icolor':'number',x:0,y:0,p:c?{color:v}:{value:v},label:i.name,g:id};g.nodes.push(n);for(const l of L)l.from={n:n.id,s:c?'color':'value'}}
  for(const l of g.links)if(l.from.n===id){const o=g.links.find(m=>m.to.n===go.id&&m.to.s===l.from.s);l.from={...o.from}}
  g.links=g.links.filter(l=>l.to.n!==id&&l.to.n!==go.id);
  for(const n of g.nodes)if(n.g===id&&!gone.has(n)){if(old.g!=null)n.g=old.g;else delete n.g;if(!FIN.has(n))FIN.set(n,F)}
  g.nodes=g.nodes.filter(n=>!gone.has(n));g.nodes.push(F);return g}
const relink=g=>{g.links.forEach((l,i)=>l.id=i+1);g.lid=g.links.length+1;g.nid=Math.max(...g.nodes.map(n=>n.id))+1;return g};
const mi=(id,name,v)=>({id,name,k:'menu',v}),si=(id,name)=>({id,name,k:'sig'}),/* takes a chord mixed into one sound, the way a pedal does */mx=(id,name,mix=1)=>({id,name,k:'sig',mix});
const MSW=(x,y,names,p={})=>({type:'menusw',x,y,p:{type:'value',menu:names[0],...p},items:names.map((name,i)=>({id:i+1,name}))});
const byName=(nodes,links)=>{const ks=Object.keys(nodes),at=x=>x==='I'||x==='O'?x:ks.indexOf(x);return[ks.map(k=>{const n=nodes[k];return n.pair?{...n,pair:at(n.pair)}:n}),links.trim().split(/\s+/).map(s=>{const[a,b]=s.split('>').map(e=>e.split('.'));if(at(a[0])<0||at(b[0])<0)throw Error('no node '+s);return[at(a[0]),a[1],at(b[0]),b[1]]}),at]};
/* several wires in one input of a template or an example */
function joinUp(g){let nid=Math.max(g.nid||0,...g.nodes.map(n=>n.id+1)),lid=Math.max(g.lid||0,...g.links.map(l=>(l.id||0)+1));
  const by=new Map();for(const l of g.links){const k=l.to.n+'.'+l.to.s;by.has(k)?by.get(k).push(l):by.set(k,[l])}
  for(const L of by.values()){if(L.length<2)continue;const t=g.nodes.find(n=>n.id===L[0].to.n),j={id:nid++,type:'join',x:t.x,y:t.y,...(t.g!=null?{g:t.g}:{}),p:{},items:L.map((_,i)=>({id:i+1}))};g.nodes.push(j);g.links.push({id:lid++,from:{n:j.id,s:'out'},to:{...L[0].to}});L.forEach((l,i)=>l.to={n:j.id,s:'i'+(i+1)})}
  if(g.nid)g.nid=nid;if(g.lid)g.lid=lid;return g}
const TB=(label,io,nodes,links,subs=[])=>{const[list,L,at]=byName(nodes,links);return joinUp(TN(label,io,list.map(n=>n.pair!=null?{...n,pair:n.pair+4}:n),L,[0,0,0,0],subs.map(([k,...x])=>[at(k)+4,...x])))};
const zi=(...L)=>L.map(([name,k='flt'],i)=>({id:i+1,name,k})),op=(o,p,label)=>MN(0,0,o,p,label);
```

### Automatic layout
```js
/* ---------- automatic layout ----------
   Left to right in columns, no overlaps, as few crossings as it can find, and reroute dots only where a wire would otherwise run behind a node. */
const UIH={camera:242,imgout:282,keyboard:74,mic:48,motion:48,output:86,scope:86,text:72,aisd:154,ramp:116,sfile:158,timeline:246};
function rowsY(n,t){const d=DEFS[n.type]||{},grp=id=>t.nodes.find(x=>x.id===id),its=n.type==='gin'||n.type==='gout'?grp(n.g)?.io||NOIO:n.type==='group'?n.io||NOIO:n.type==='rend'||n.type==='fend'?n.items||grp(n.pair)?.items||[]:n.items||[];
  let r={};if(d.dyn)try{r=d.dyn(its,n)||{}}catch(e){}

  const o={},i={};let y=35;const add=(m,id,h)=>{if(m)m[id]=y+h/2;y+=h};
  for(const x of r.outs||d.outs||[])add(o,x[0],28);if(d.virt===1||d.virt==='o')add(null,0,28);
  if(d.ui)add(null,0,n.type==='imgtex'?n.url?305:n.img?288:86:isWeb(n)?webKey(n)&&n.type!=='aipic'&&(n.type==='data'||n.items?.length)?(n.type==='data'?259:221):n.type==='data'?103:65:n.type==='number'?t.links.some(l=>l.to.n===n.id)?n.picks?96+24*(n.picks.length>4?Math.ceil(n.picks.length/2):n.picks.length):83:0:n.type==='roll'?74+20*(n.items?.length||8):UIH[n.type]||0);
  for(const x of r.ins||d.ins||[])add(i,x[0],28);for(const p of r.params||d.params||[])if(shown(n,p,t.links))add(i,p.id,p.sel?30:28);
  if(n.type==='fstart')add(null,0,42);if(d.virt===1||d.virt==='i')add(null,0,28);
  return{o,i,h:y+9}}
const sizeOf=(n,t)=>{const d=DEFS[n.type]||{};return d.dot?{w:22,h:16,o:{out:8},i:{in:8}}:{w:n.nw||d.w||200,...rowsY(n,t)}};
/* N: nodes, links: their wires, size(n) → {w,h,o:{socket:y},i:{socket:y}}. Returns positions, plus the dots to add and which wires go through them */
function arrange(N,links,size){
  const by=new Map(N.map((n,k)=>[n.id,{n,k,...size(n)}])),E=[];
  for(const l of links)if(by.has(l.from.n)&&by.has(l.to.n)&&l.from.n!==l.to.n)E.push({a:l.from.n,b:l.to.n,s:l.from.s,t:l.to.s,l});
  const P=N.filter(n=>(n.type==='fstart'||n.type==='rstart'||n.type==='pstart'||n.type==='cstart')&&by.has(n.pair)).map(n=>({a:n.id,b:n.pair})),find=(m,x)=>{while(m.get(x)!==x)x=m.get(x);return x};
  /* separate pieces are laid out on their own and stacked */
  const uf=new Map(N.map(n=>[n.id,n.id])),io=N.filter(n=>n.type==='gin'||n.type==='gout');for(const e of[...E,...P])uf.set(find(uf,e.a),find(uf,e.b));if(io.length===2)uf.set(find(uf,io[0].id),find(uf,io[1].id));
  const parts=new Map();for(const n of N){const r=find(uf,n.id);if(!parts.has(r))parts.set(r,[]);parts.get(r).push(n)}
  const pos=new Map(),dots=[];let top=0;
  for(const ns of[...parts.values()].sort((a,b)=>Math.min(...a.map(n=>n.y||0))-Math.min(...b.map(n=>n.y||0))||by.get(a[0].id).k-by.get(b[0].id).k)){
    const ids=new Set(ns.map(n=>n.id)),R=lay(ns,E.filter(e=>ids.has(e.a)),P.filter(e=>ids.has(e.a)),by);let y0=Infinity,y1=-Infinity;
    for(const n of ns){const p=R.pos.get(n.id);y0=Math.min(y0,p.y);y1=Math.max(y1,p.y+by.get(n.id).h)}for(const d of R.dots){y0=Math.min(y0,d.y);y1=Math.max(y1,d.y+16)}
    for(const[id,p]of R.pos)pos.set(id,{x:Math.round(p.x),y:Math.round(p.y-y0+top)});for(const d of R.dots)dots.push({...d,x:Math.round(d.x),y:Math.round(d.y-y0+top)});top+=y1-y0+90}
  return{pos,dots}}
/* the same with frames: what is in a frame is laid out on its own, then the frame takes part as one block. Wires that enter or leave get a row on its edge. par: node or frame id → the frame it is in */
function arrangeIn(N,links,size,par){
  const ALL='all',IN='in',OUT='out',up=x=>par.get(x)??ALL,frames=new Set(),kids=new Map([[ALL,[]]]),LV=new Map(),box=new Map();
  for(const n of N)for(let f=par.get(n.id);f!=null&&!frames.has(f);f=par.get(f))frames.add(f);if(!frames.size)return{...arrange(N,links,size),box};
  for(const f of frames)kids.set(f,[]);for(const n of N)kids.get(up(n.id)).push(n);for(const f of frames)kids.get(up(f)).push({id:f,type:'frame'});
  const own=new Set(N.map(n=>n.id)),LK=links.filter(l=>own.has(l.from.n)&&own.has(l.to.n)&&l.from.n!==l.to.n),rep=(U,id)=>{for(let x=id;x!==ALL;x=up(x))if(up(x)===U)return x;return null},K=l=>l.from.n+'|'+l.from.s;
  const ends=(U,l)=>{const a=rep(U,l.from.n),b=rep(U,l.to.n);return a===b?null:[a===null?[IN,K(l)]:frames.has(a)?[a,K(l)]:[a,l.from.s],b===null?[OUT,K(l)]:frames.has(b)?[b,K(l)]:[b,l.to.s]]},key=([a,b])=>a.join('|')+'>'+b.join('|');
  const solve=U=>{for(const k of kids.get(U))if(frames.has(k.id))solve(k.id);const M=new Map(),rows={[IN]:{},[OUT]:{}},n={[IN]:0,[OUT]:0};
    for(const l of LK){const e=ends(U,l);if(!e)continue;const k=key(e);if(M.has(k))continue;M.set(k,{from:{n:e[0][0],s:e[0][1]},to:{n:e[1][0],s:e[1][1]}});for(const[a,s]of e)if(rows[a]&&!(s in rows[a]))rows[a][s]=8+24*n[a]++}
    const L=[...kids.get(U)];if(n[IN])L.unshift({id:IN,type:'gin'});if(n[OUT])L.push({id:OUT,type:'gout'});
    const R=arrange(L,[...M.values()],x=>rows[x.id]?{w:1,h:24*n[x.id],o:rows[x.id],i:rows[x.id]}:LV.has(x.id)?LV.get(x.id).z:size(x));
    let x0=Infinity,y0=Infinity,x1=-Infinity,y1=-Infinity;for(const k of kids.get(U)){const p=R.pos.get(k.id),z=LV.get(k.id)?.z||size(k);x0=Math.min(x0,p.x);y0=Math.min(y0,p.y);x1=Math.max(x1,p.x+z.w);y1=Math.max(y1,p.y+z.h)}
    for(const d of R.dots){x0=Math.min(x0,d.x);y0=Math.min(y0,d.y);x1=Math.max(x1,d.x+22);y1=Math.max(y1,d.y+16)}
    const z={w:x1-x0+60,h:y1-y0+90,i:{},o:{}},edge=(id,to)=>{const p=R.pos.get(id);if(p)for(const k in rows[id])to[k]=Math.max(40,Math.min(z.h-12,p.y+rows[id][k]-y0+60))};edge(IN,z.i);edge(OUT,z.o);
    const D=R.dots.map(d=>({d,U,links:[]}));R.dots.forEach((d,i)=>d.links.forEach(u=>u.dot=D[i]));LV.set(U,{M,R,D,z,x0,y0})};
  solve(ALL);
  const pos=new Map(),put=(U,ox,oy)=>{const{R,D,x0,y0}=LV.get(U);if(U!==ALL){ox+=30-x0;oy+=60-y0}for(const k of kids.get(U)){const p=R.pos.get(k.id),x=p.x+ox,y=p.y+oy;if(frames.has(k.id)){const{w,h}=LV.get(k.id).z;box.set(k.id,{x,y,w,h});put(k.id,x,y)}else pos.set(k.id,{x,y})}for(const q of D){q.x=q.d.x+ox;q.y=q.d.y+oy}};put(ALL,0,0);
  /* where a wire comes from: a dot on this level or outside or inside the frame, else the node itself */
  const to=(U,n,s)=>[...LV.get(U).M.values()].find(u=>u.to.n===n&&u.to.s===s),from=(U,f)=>f.n===IN?src(up(U),to(up(U),U,f.s)):frames.has(f.n)?src(f.n,to(f.n,OUT,f.s)):{f},src=(U,u)=>u.dot?{q:u.dot}:from(U,u.from);
  const Q=[...LV.values()].flatMap(L=>L.D);for(const q of Q)q.src=q.d.via!=null?{q:LV.get(q.U).D[q.d.via]}:from(q.U,q.d.from);
  for(const l of LK){const U=up(l.to.n),o=src(U,LV.get(U).M.get(key(ends(U,l))));if(o.q)o.q.links.push(l)}
  const deep=q=>q.src.q?deep(q.src.q)+1:0;Q.sort((a,b)=>deep(a)-deep(b));
  return{pos,box,dots:Q.map(q=>({x:q.x,y:q.y,from:q.src.f,via:q.src.q?Q.indexOf(q.src.q):null,links:q.links}))}}
function lay(ns,E,P,by){
  /* columns */
  const all=[...E,...P],col=new Map(),st=new Map(),drop=new Set();const inE=new Map(ns.map(n=>[n.id,[]])),outE=new Map(ns.map(n=>[n.id,[]]));for(const e of all){outE.get(e.a).push(e);inE.get(e.b).push(e)}
  const dfs=id=>{st.set(id,1);for(const e of outE.get(id))if(st.get(e.b)===1)drop.add(e);else if(!st.has(e.b))dfs(e.b);st.set(id,2)};ns.forEach(n=>{if(!inE.get(n.id).length&&!st.has(n.id))dfs(n.id)});ns.forEach(n=>{if(!st.has(n.id))dfs(n.id)});
  const pre=id=>inE.get(id).filter(e=>!drop.has(e)),suc=id=>outE.get(id).filter(e=>!drop.has(e)),depth=id=>{if(!col.has(id))col.set(id,Math.max(0,...pre(id).map(e=>depth(e.a)+1)));return col.get(id)};ns.forEach(n=>depth(n.id));
  const gin=ns.find(n=>n.type==='gin'),gout=ns.find(n=>n.type==='gout'),order=[...ns].sort((a,b)=>col.get(b.id)-col.get(a.id));
  for(let k=0;k<4;k++)for(const n of order)if(n!==gin&&!pre(n.id).length&&suc(n.id).length)col.set(n.id,Math.max(gin?1:0,Math.min(...suc(n.id).map(e=>col.get(e.b)))-1));
  if(gin&&ns.some(n=>n!==gin&&col.get(n.id)<1))ns.forEach(n=>{if(n!==gin&&col.get(n.id)<1)col.set(n.id,0)});
  /* a source moved right may now sit level with what it feeds */
  for(let ch=true,g=0;ch&&g<99;g++){ch=false;for(const e of all)if(!drop.has(e)&&col.get(e.b)<=col.get(e.a)){col.set(e.b,col.get(e.a)+1);ch=true}}
  if(gout)col.set(gout.id,Math.max(...ns.filter(n=>n!==gout).map(n=>col.get(n.id)))+1);
  const used=[...new Set(col.values())].sort((a,b)=>a-b);for(const[id,c]of col)col.set(id,used.indexOf(c));
  /* wires that span columns get a place in every column they pass, shared by all wires from one socket */
  const V=new Map(ns.map(n=>[n.id,{id:n.id,c:col.get(n.id),b:by.get(n.id),h:by.get(n.id).h}])),S=[],chain=new Map();
  for(const e of E){if(drop.has(e))continue;const k=e.a+'|'+e.s;if(!chain.has(k))chain.set(k,{a:e.a,s:e.s,d:[],es:[]});chain.get(k).es.push(e)}
  for(const[k,ch]of chain){const ca=col.get(ch.a),far=Math.max(...ch.es.map(e=>col.get(e.b)));let prev=[ch.a,ch.s];
    for(let c=ca+1;c<far;c++){const v={id:k+'@'+c,c,h:16,dot:1};V.set(v.id,v);ch.d.push(v);S.push({a:prev[0],s:prev[1],b:v.id,t:null,w:prev[1]===null?6:2});prev=[v.id,null]}
    for(const e of ch.es){const j=col.get(e.b)-ca-1,f=j>0?[ch.d[j-1].id,null]:[ch.a,ch.s];S.push({a:f[0],s:f[1],b:e.b,t:e.t,w:f[1]===null?2:1})}}
  const so=(id,s,d)=>{const v=V.get(id);return v.dot?8:(v.b[d][s]??v.h/2)},up=new Map([...V.keys()].map(k=>[k,[]])),dn=new Map([...V.keys()].map(k=>[k,[]]));for(const s of S){s.ya=so(s.a,s.s,'o');s.yb=so(s.b,s.t,'i');dn.get(s.a).push(s);up.get(s.b).push(s)}
  /* order inside each column */
  const cols=[];for(const v of V.values())(cols[v.c]=cols[v.c]||[]).push(v);const rk=new Map(),num=()=>cols.forEach(c=>c.forEach((v,i)=>rk.set(v.id,i))),fr=(id,y)=>rk.get(id)+y/(V.get(id).h+1);
  const cross=c=>{const L=cols[c].flatMap(v=>dn.get(v.id)).map(s=>[fr(s.a,s.ya),fr(s.b,s.yb)]);let n=0;for(let i=0;i<L.length;i++)for(let j=i+1;j<L.length;j++)if((L[i][0]-L[j][0])*(L[i][1]-L[j][1])<0)n++;return n},total=()=>{let n=0;for(let c=0;c<cols.length-1;c++)n+=cross(c);return n};
  num();let best=total(),keep=cols.map(c=>[...c]);
  for(let it=0;it<24&&best;it++){const down=it%2===0,seq=cols.map((_,i)=>i);if(!down)seq.reverse();
    for(const c of seq){const m=new Map(cols[c].map(v=>{const L=(down?up:dn).get(v.id);return[v.id,L.length?L.reduce((a,s)=>a+(down?fr(s.a,s.ya):fr(s.b,s.yb)),0)/L.length:rk.get(v.id)]}));cols[c].sort((a,b)=>m.get(a.id)-m.get(b.id)||rk.get(a.id)-rk.get(b.id));cols[c].forEach((v,i)=>rk.set(v.id,i))}
    if(V.size<160)for(let c=0;c<cols.length;c++)for(let i=0;i<cols[c].length-1;i++){const n=()=>(c?cross(c-1):0)+(c<cols.length-1?cross(c):0),q=n(),A=cols[c],sw=()=>{[A[i],A[i+1]]=[A[i+1],A[i]];rk.set(A[i].id,i);rk.set(A[i+1].id,i+1)};if(!q)break;sw();if(n()>=q)sw()}
    const t=total();if(t<best){best=t;keep=cols.map(c=>[...c])}}
  keep.forEach((c,i)=>cols[i]=c);num();
  /* heights: every node is pulled towards lining up with its wires, and columns keep their order and gaps (least squares) */
  const gap=(a,b)=>a.dot&&b.dot?12:a.dot||b.dot?24:32;for(const c of cols){let y=0;c.forEach((v,i)=>{if(i)y+=gap(c[i-1],v);v.y=y;y+=v.h});const m=y/2;c.forEach(v=>v.y-=m)}
  for(let it=0;it<26;it++){const mode=it>19?2:it%2,seq=cols.map((_,i)=>i);if(it%2)seq.reverse();
    for(const c of seq){const A=cols[c],bl=[];let off=0;
      A.forEach((v,i)=>{if(i)off+=A[i-1].h+gap(A[i-1],v);let w=0,s=0;if(mode!==1)for(const e of up.get(v.id)){w+=e.w;s+=e.w*(V.get(e.a).y+e.ya-e.yb)}if(mode!==0)for(const e of dn.get(v.id)){w+=e.w;s+=e.w*(V.get(e.b).y+e.yb-e.ya)}
        if(!w){w=0.05;s=v.y*w}v.o=off;let b={w,s:s-off*w,v:[v]};while(bl.length&&bl[bl.length-1].s/bl[bl.length-1].w>=b.s/b.w){const p=bl.pop();b={w:p.w+b.w,s:p.s+b.s,v:[...p.v,...b.v]}}bl.push(b)});
      for(const b of bl)for(const v of b.v)v.y=b.s/b.w+v.o}}
  /* column positions: wider gaps where more wires pass */
  let x=0;cols.forEach((c,i)=>{const w=Math.max(...c.map(v=>v.dot?22:v.b.w)),wires=new Set(c.flatMap(v=>dn.get(v.id)).map(s=>s.a+'|'+s.s)).size;for(const v of c){v.x=x+(w-(v.dot?22:v.b.w))/2;v.xs=[v.x,x+w-22,x]}x+=w+70+Math.min(50,wires*6)});
  /* keep a dot only where the straight wire would run behind a node */
  const real=[...V.values()].filter(v=>!v.dot),behind=(p,q,skip)=>{let n=0;const k=Math.max(40,Math.abs(q[0]-p[0])*0.5);for(let i=1;i<40;i++){const t=i/40,u=1-t,X=u*u*u*p[0]+3*u*u*t*(p[0]+k)+3*u*t*t*(q[0]-k)+t*t*t*q[0],Y=(u*u*u+3*u*u*t)*p[1]+(3*u*t*t+t*t*t)*q[1];for(const v of real)if(!skip.has(v.id)&&X>v.x-4&&X<v.x+v.b.w+4&&Y>v.y-4&&Y<v.y+v.h+4)n++}return n},hits=(p,q,skip)=>behind(p,q,skip)>0;
  const dots=[];for(const ch of chain.values()){if(!ch.d.length)continue;const A=V.get(ch.a),ca=col.get(ch.a);let from={pt:[A.x+A.b.w,A.y+so(ch.a,ch.s,'o')],j:-1,ref:null};const skip0=new Set([ch.a]);
    let left=ch.es.map(e=>{const B=V.get(e.b);return{e,j:col.get(e.b)-ca-2,pt:[B.x,B.y+so(e.b,e.t,'i')],skip:new Set([ch.a,e.b])}}).sort((a,b)=>a.j-b.j);
    while(left.length){left=left.filter(t=>{if(t.j>from.j&&hits(from.pt,t.pt,t.skip))return true;if(from.ref!=null)dots[from.ref].links.push(t.e.l);return false});if(!left.length)break;
      const jm=left[0].j;let j=jm;for(;j>from.j+1;j--){const v=ch.d[j];if(!hits(from.pt,[v.x+11,v.y+8],skip0))break}
      const v=ch.d[j],nx=ch.d[j+1],cost=X=>behind(from.pt,[X+11,v.y+8],skip0)+left.reduce((a,t)=>a+(t.j===j?behind([X+11,v.y+8],t.pt,t.skip):0),0)+(nx&&left.some(t=>t.j>j)?behind([X+11,v.y+8],[nx.x+11,nx.y+8],skip0):0);
      v.x=v.xs.reduce((a,X)=>{const c=cost(X);return c<a[1]?[X,c]:a},[v.x,Infinity])[0];dots.push({x:v.x,y:v.y,from:{n:ch.a,s:ch.s},via:from.ref,links:[]});from={pt:[v.x+11,v.y+8],j,ref:dots.length-1}}}
  return{pos:new Map(real.map(v=>[v.id,{x:v.x,y:v.y}])),dots}}
/* group templates and examples: g is the group whose inside is laid out (undefined for the top level) */
function layoutInside(t,g){const here=t.nodes.filter(n=>(n.g??null)===(g??null)),N=here.filter(n=>!DEFS[n.type]?.frame);if(N.length<2)return;
  const{pos,dots,box}=arrangeIn(N,t.links,n=>sizeOf(n,t),new Map(here.filter(n=>FIN.has(n)).map(n=>[n.id,FIN.get(n).id])));for(const n of N)Object.assign(n,pos.get(n.id));for(const[id,b]of box)Object.assign(t.nodes.find(n=>n.id===id),{x:b.x,y:b.y,fw:b.w,fh:b.h-30});let id=Math.max(...t.nodes.map(n=>n.id))+1;
  for(const d of dots){const n={id:id++,type:'reroute',x:d.x,y:d.y,p:{},...(g!=null?{g}:{})};d.id=n.id;t.nodes.push(n);t.links.push({from:d.via==null?{...d.from}:{n:dots[d.via].id,s:'out'},to:{n:n.id,s:'in'}});for(const l of d.links)l.from={n:n.id,s:'out'}}}
const LAID=new WeakSet();function tidyTop(t){layoutInside(t);return relink(t)}
function tidy(t){for(const g of t.nodes)if(g.type==='group'&&g.label&&!g.base)g.base=g.label;for(const g of t.nodes.filter(n=>n.type==='group'&&!LAID.has(n))){layoutInside(t,g.id);LAID.add(g)}return t}
for(const k of Object.keys(TPL)){const f=TPL[k];TPL[k]=(...a)=>tidy(f(...a))}
```

### Shader compiler
```js
/* for particles: a dot's place in the grid, and the pull of a spring to another dot. uG = columns, dots, texture side; uR = rows; uH = distance between dots */
const PLIB=`uniform sampler2D uSt,uSd,uField,uGrid;uniform vec3 uGc;uniform float uNew,uNorm,uR,uH;uniform vec3 uG;
vec2 tie(vec2 p,vec2 v,float c,float r,float len,float base,float k,float q){float j=r*uG.x+c;if(c<0.||c>uG.x-.5||r<0.||j>uG.y-.5)return vec2(0.);float y=floor((j+.5)/uG.z);vec4 n=texture2D(uSt,vec2(j-y*uG.z+.5,y+.5)/uG.z);if(n.x>5.)return vec2(0.);vec2 d=n.xy-p;float l=length(d)+1e-6;d/=l;/* a shortened tie draws in gently, or a sudden change would fold the body through itself */if(len<base)len=max(len,min(base,l*.9));return d*((l-len)*k+dot(n.zw-v,d)*q);}
vec2 spot(vec2 p,float c,float r){float j=r*uG.x+c;if(c<-.5||c>uG.x-.5||r<-.5||j>uG.y-.5)return p;float y=floor((j+.5)/uG.z);vec4 n=texture2D(uSt,vec2(j-y*uG.z+.5,y+.5)/uG.z);return n.x>5.?p:n.xy;}`;
/* is a Curve Zone the same curve for every pixel? Not when its X or Y also depend on where the pixel is */
const CVS=512;let CVB=false;
function curveSteady(E){const F=cfmt();if(CVB||F.type===gl.UNSIGNED_BYTE||!F.lin)return false;CVB=true;
  try{const seen=new Set(),vary=(st,cc)=>{const by=new Set();if(readsUv(compileImg(null,null,st,cc).body,by))return true;return[...by].some(k=>{if(seen.has(k))return false;seen.add(k);const[z,i]=k.split('_').map(Number),S=node(z),E=S&&node(S.pair),it=E&&itemsOf(S).find(x=>x.id===i);return!!it&&vary({E,id:i,col:it.k==='col'})})};return!vary(null,{cv:E.id,probe:1})}finally{CVB=false}}
/* a Feedback Zone that uses something from Particles Start, on its own or inside a group, keeps its values for each dot instead of for each pixel */
function onDots(P,...at){return reach(id=>id===P||null,...at)}
/* follows the wires back from some inputs, into groups and out of them, until `hit` says yes. null means keep going */
function reach(hit,...at){const seen=new Set(),into=(id,s)=>G.links.some(l=>l.to.n===id&&(s==null||l.to.s===s)&&from(l.from.n,l.from.s)),from=(id,s)=>{const h=hit(id,s);if(h!=null)return h;const n=node(id),key=id+'.'+s;if(!n||seen.has(key))return false;seen.add(key);const d=DEFS[n.type];
    if(n.type==='pstart'||n.type==='pend'||(d.percept&&n.type!=='sampleat'&&n.type!=='number'&&(!d.pon||d.pon(n))))return false;if(n.type==='gin')return into(n.g,s);if(n.type==='group'){const o=G.nodes.find(x=>x.type==='gout'&&x.g===id);return!!o&&into(o.id,s)}return into(id)||(n.pair!=null&&into(n.pair))};
  return at.some(a=>into(...a))}
/* a Repeat Zone runs as one loop for each pixel, unless its nodes look at a carried value in another place (Sample, Blur and the like). Then every pass is drawn as a picture, so the next one can see all of the last */
let PASSES=new Map();
function passes(S){if(PASSES.has(S.id))return PASSES.get(S.id);PASSES.set(S.id,false);const E=node(S.pair);if(!E||S.mute||E.mute||zoned(S)||!zfmt().full)return false;
  const seen=new Set(),val=(id,s)=>id===S.id?s[0]==='v':null;reach(id=>{if(id===S.id)return false;seen.add(id);return null},[E.id]);
  const r=[...seen].map(node).some(n=>!n.mute&&(n.type==='rend'?passes(node(n.pair))&&reach(id=>id===S.id||null,[n.id],[n.pair]):(n.type==='sampleat'&&n.p.mode!=='average'||['blur','sharpen','sort'].includes(n.type))&&reach(val,n.type==='sort'?[n.id]:[n.id,'color'])));PASSES.set(S.id,r);return r}
/* a Repeat Zone whose result only depends on settings that stay put is drawn once and kept, until one of them changes. A few repeats are quicker to just do again */
let RKB=false;
function repeatSteady(E,S,s){if(RKB||!zfmt().full||!(fixedNum(S,'iters')>=12))return false;RKB=true;try{const c=compileImg(null,null,null,{n:E.id,s,rz:1});return!c.smp.length&&!c.zones.length&&!c.uni.some(([,x])=>x.samp||x.alive)&&!/\bu(Time|Dt|AT|Mouse|Px)\b/.test(c.body.join('\n'))}finally{RKB=false}}
/* a picture that a Blur or Sharpen already keeps a copy of is read from there, or everything before it would be drawn twice */
const NOCOPY=new Set(['delaypic','fstart','fend','blur','sharpen','sort','imgtex','camera','text','icolor','reroute','gin','group']),copied=l=>!NOCOPY.has(node(l.from.n)?.type)&&G.links.some(m=>m.from.n===l.from.n&&m.from.s===l.from.s&&m.to.s==='color'&&['blur','sharpen'].includes(node(m.to.n)?.type)&&!node(m.to.n).mute);
const TY={col:'vec3',flt:'float',v2:'vec2',v3:'vec3',v4:'vec4'};
function compileImg(out,val,st,cc){const smp=new Map(),zones=new Set(),lines=[],uni=new Map(),memo=new Map(),busy=new Set(),loops=new Map(),walls=new Map();let deep=(cc?.many||1)-1,lane=cc?.ln||0,k=0,bsize=null,moved=0,sharp=cc?.part!=null?1:0;
  /* a copy only fits where each pixel looks at its own place */
  const inPlace=()=>!loops.size&&!moved&&!sharp&&cc?.part==null&&cc?.cv==null&&cc?.snd==null;
  const mk=id=>lane&&!loops.has(id)?id+'@'+lane:id,at=(v,f)=>{const was=lane;lane=v;try{return f()}finally{lane=was}},RS=cc?.R?.length?'R'+cc.R.join('_'):'',sfx=()=>(lane?'L'+lane:'')+RS,laneOf=l=>lane&&pw(l)?lane:0;
  const conv=(e,from,to)=>from===to?e:to==='col'?`vec3(${e})`:`lum(${e})`;
  const U=(n,pid)=>{const p=paramsOf(n).find(p=>p.id===pid),u=`u${n.id}_${pid}`;uni.set(u,{n,p});return u};
  const inp=(n,pid,to)=>{const l=G.links.find(l=>l.to.n===n.id&&l.to.s===pid);
    if(l){const src=node(l.from.n);if(endless(src.id))return conv(rnd(src,l),'flt',to);if(lane){const w=pw(l);if(!w)return at(0,()=>inp(n,pid,to));if(lane>w)return conv('0.','flt',to);if(!inPic(l)){const u=`s${src.id}_${l.from.s}_${lane}`;uni.set(u,{samp:[src.id,l.from.s,lane]});return conv(u,'flt',to)}}if(to==='col'&&DEFS[src.type].glsl&&!(cc&&cc.n===src.id&&cc.s===l.from.s)&&!RKB&&!CVB&&inPlace()&&!memo.has(mk(src.id))&&cfmt().type!==gl.UNSIGNED_BYTE&&srcKind(n.id,pid)==='col'&&copied(l))return`texture2D(${cacheRead(n,pid)},uv).rgb`;
      if(DEFS[src.type].glsl&&!(src.type==='rend'&&zoned(src))){const o=emit(src)?.[l.from.s];if(o)return conv(o.e,o.k,to)}
      else{const u=`s${src.id}_${l.from.s}`;uni.set(u,{samp:[src.id,l.from.s]});return conv(u,'flt',to)}}
    const p=paramsOf(n).find(p=>p.id===pid);if(!p){/* a group input with `as` uses another input while nothing is wired in */const as=asOf(n,pid);return as?inp(n,as,to):conv('0.','flt',to)}return conv(U(n,pid),p.col?'col':'flt',to)};
  /* a Random: Min to Max by a number that is read from the sound side. In a loop each repeat works out its own from the step */
  const rnd=(n,l)=>{const mn=inp(n,'min','flt'),mx=inp(n,'max','flt'),nm=tapOf(l||{id:0,from:{n:n.id,s:'value'}},true),u=i=>{const x=`s${n.id}_${nm}_${i}`;uni.set(x,{samp:[n.id,nm,i]});return x};let v=u(0);
    if(l&&endless(n.id)){const t=l.to,b=node(t.n),key=b.type==='gout'?'g'+b.g+'.'+t.s:b.type==='group'?'g'+t.n+'.'+t.s:'n'+t.n,L=[...loops].filter(([z,o])=>o.i&&(node(z)?.pair===t.n||zoneVary(node(z),()=>true).has(key))).map(([,o],i)=>`${o.i.e}*${(1+i*41.3).toFixed(1)}`);if(lane)L.push(`${lane*17}.3`);
      if(L.length){const w=u(1),h=d=>`h3(vec3(mod(floor(${w})${d},1024.)*.731+.37,${L.join('+')}+.5,${(l.id*1.37%97).toFixed(2)}))`;v=`mix(${h('-1.')},${h('')},fract(${w})/.999)`}}
    return`(${mn}+(${mx}-${mn})*${v})`};
  const emit=n=>{if(memo.has(mk(n.id)))return memo.get(mk(n.id));if(busy.has(n.id)||!DEFS[n.type].glsl)return null;busy.add(n.id);
    const goM=n.type==='group'&&!n.mute&&G.nodes.some(x=>x.type==='gout'&&x.g===n.id&&x.mute);
    const o=goM?Object.fromEntries(sockList(n,'out').map(s=>{const c=KK(s.k);return[s.id,{e:c==='col'?'vec3(0.)':'0.',k:c}]})):n.mute&&canMute(n)&&n.type!=='rend'&&n.type!=='cend'?Object.fromEntries(sockList(n,'out').map(s=>{const c=KK(s.k),src=n.type==='s2i'?null:passSock(n,s);return[s.id,{e:src?inp(n,src.id,c):(c==='col'?'vec3(0.)':'0.'),k:c}]})):n.type==='rend'?repeat(n):n.type==='rstart'&&cc?.R?.includes(n.id)?passS(n):n.type==='cend'?curve(n):n.type==='fstart'?fzS(n):n.type==='fend'?fzE(n):n.type==='sampleat'?sampleAt(n):n.type==='blur'?blur(n):n.type==='sharpen'?sharpen(n):n.type==='sort'?sort(n):n.type==='delaypic'?past(n):DEFS[n.type].glsl({n,p:n.p,t:nid=>{const nm='uImg'+nid;smp.set(nm,{kind:'img',nid});return nm},rep:()=>{const nm='uRep'+n.id;smp.set(nm,{kind:'rep',nid:n.id});return nm},rnd:()=>rnd(n),spec:()=>{const a='uSp'+n.id,h='uSh'+n.id;smp.set(a,{kind:'spec',nid:n.id});smp.set(h,{kind:'spech',nid:n.id});return[a,h]},mdl:i=>{const nm='uMd'+n.id+'_'+i;smp.set(nm,{kind:'mdl',nid:n.id,i});return nm},cam:nid=>{const nm='uCam'+nid;smp.set(nm,{kind:'cam',nid});return nm},pv:k=>{const nm='uP'+n.id+'_'+k;smp.set(nm,{kind:'val',nid:n.id,k});return nm},in:(pid,to)=>inp(n,pid,to),ch:(pid,i,nil,to='flt')=>{const l=G.links.find(l=>l.to.n===n.id&&l.to.s===pid);if(inPic(l)&&!endless(l.from.n)){const e=at(i,()=>inp(n,pid,to)),D=nil==null?[]:readsOf(l,i);if(!D.length)return e;const a=`ua${n.id}_${pid}_${i}`,z=Math.abs(nil)>9?String(nil).replace('+',''):nil+'.';uni.set(a,{alive:D});return`(${a}>.5?${e}:${to==='col'?`vec3(${z})`:z})`}const q=tapOf(l),u=`s${l.from.n}_${q}_${i}${nil?(nil>0?'_h':'_l')+(nil===1?1:''):''}`;uni.set(u,{samp:[l.from.n,q,i],nil});return conv(u,'flt',to)},stage:(N,f,join,to)=>{/* one step can read 16 pictures at most, so many of them are worked out a few at a time, each group into a copy */if(cc?.fd&&cc.n===n.id)return{e:f(...cc.fd),part:1};
      const keep=[smp,uni,memo].map(m=>[m,[...m]]),nl=lines.length,e=f(0,N);if(N<7||smp.size<14||!inPlace()||cfmt().type===gl.UNSIGNED_BYTE)return{e};
      keep.forEach(([m,L])=>{m.clear();L.forEach(([a,b])=>m.set(a,b))});lines.length=nl;const s=outsOf(n)[0][0],T=[];for(let a=0;a<N;a+=6){const key='fd'+n.id+'_'+a+sfx();smp.set('uC'+key,{kind:'cache',key,src:{n:n.id,s,fd:[a,Math.min(N,a+6)],ln:lane}});T.push(`texture2D(uC${key},uv).${to==='col'?'rgb':'r'}`)}return{e:T.reduce(join)}},pick:(ids,to)=>{if(!lane)return inp(n,ids.at(-1),to);let c=0;for(const i of ids){const w=pwIn(n.id,i);if(lane<=c+(w||1))return at(w?lane-c:0,()=>inp(n,i,to));c+=w||1}return conv('0.','flt',to)},from:(m,pid,to)=>inp(m,pid,to),u:pid=>U(n,pid),stop:(i,ln)=>{const nm='uRs'+n.id+'_'+(ln?ln+'_':'')+i;smp.set(nm,{kind:'stop',nid:n.id,i,ln});return nm},dot:cc?.part??null,sharp,wall(){walls.set(n.id,this)},touch(){return touch(this)},/* how bright Picture is at a point; there is nothing outside the frame */solid(q){const v='q'+(k++);lines.push(`vec2 ${v}=${q};`);return`(${v}==clamp(${v},0.,1.)?${this.at('pic',v+'.x',v+'.y')}:0.)`},at:(pid,x,y,kd='flt')=>{const sv='q'+(k++),o='q'+(k++),b=new Map(memo);lines.push(`vec2 ${sv}=uv;uv=vec2(${x},${y});`);memo.clear();loops.forEach((v,key)=>memo.set(key,v));sharp++;lines.push(`${TY[kd]} ${o}=${inp(n,pid,kd)};uv=${sv};`);sharp--;memo.clear();b.forEach((v,key)=>memo.set(key,v));return o},nb:(pid,x,y)=>{const q='q'+(k++),b=new Map(memo),at0=lines.length;lines.push(`vec4 ${q}s=st,${q}d=sd;float ${q}c=gc,${q}r=gr,${q}j=(gr+${y}.)*uG.x+gc+${x}.;if(gc+${x}.>-.5&&gc+${x}.<uG.x-.5&&gr+${y}.>-.5&&${q}j<uG.y-.5){vec2 ${q}p=vec2(${q}j-floor((${q}j+.5)/uG.z)*uG.z+.5,floor((${q}j+.5)/uG.z)+.5)/uG.z;me=${q}p;st=texture2D(uSt,${q}p);sd=texture2D(uSd,${q}p);gc+=${x}.;gr+=${y}.;}uv=st.xy;`);memo.clear();loops.forEach((v,key)=>memo.set(key,v));const os=pid.map(p=>{const o='q'+(k++),e=inp(n,p,'flt');lines.push(`${o}=${e};`);return o});lines.splice(at0,0,`float ${os.join(',')};`);lines.push(`st=${q}s;sd=${q}d;gc=${q}c;gr=${q}r;me=vUV;uv=st.xy;`);memo.clear();b.forEach((v,key)=>memo.set(key,v));return os},k:kind=>{const nm='uK'+n.id+'_'+kind;smp.set(nm,{kind,nid:n.id});return nm},phase:f=>{if(!/^[us]\d+_\w+$/.test(f))return null;const nm='uH'+n.id+sfx();smp.set(nm,{kind:'phase',nid:n.id,src:uni.get(f)});return nm},v:(t,e)=>{const nm='v'+(k++);lines.push(`${TY[t]} ${nm}=${e};`);return{e:nm,k:t}}});
    busy.delete(n.id);memo.set(mk(n.id),o);return o};
  function sampleAt(n){if(n.p.mode==='average'){/* the average over one dot is its own value */if(cc?.part!=null&&onDots(cc.part,[n.id,'color']))return{color:co(inp(n,'color','col'))};const P=k=>{const nm='uP'+n.id+'_'+k;smp.set(nm,{kind:'val',nid:n.id,k});return nm};return{color:co(`vec3(${P('r')},${P('g')},${P('b')})`)}}const X=inp(n,'x','flt'),Y=inp(n,'y','flt'),sv='q'+(k++),r='q'+(k++),before=new Map(memo);
    lines.push(`vec2 ${sv}=uv;uv=vec2(${X},${Y});`);memo.clear();loops.forEach((v,key)=>memo.set(key,v));
    moved++;const c=inp(n,'color','col');moved--;lines.push(`vec3 ${r}=${c};uv=${sv};`);
    memo.clear();before.forEach((v,key)=>memo.set(key,v));return{color:co(r)}}
  function cacheRead(n,pid){const l=G.links.find(l=>l.to.n===n.id&&l.to.s===pid);if(!l)return null;const ln=laneOf(l),key=l.from.n+'_'+l.from.s+(ln?'L'+ln:'')+RS,nm='uC'+key;smp.set(nm,{kind:'cache',key,src:{n:l.from.n,s:l.from.s,ln}});return nm}
  function bspec(n){return n.type==='sharpen'?{h:12,g:true}:{h:64,g:n.p.kind!=='box'}}
  function blurPass(n,tex,dir){const R=inp(n,n.type==='blur'&&dir==='vec2(0.,1.)'?'sizey':'size','flt'),{h,g}=bspec(n);bsize=n.type==='blur'?[inp(n,'size','flt'),inp(n,'sizey','flt')].map(e=>uni.get(e)||null):[uni.get(R)||null];const acc='q'+(k++),ws='q'+(k++),a='q'+(k++),w='q'+(k++);
    lines.push(`vec3 ${acc}=texture2D(${tex},uv).rgb;float ${ws}=1.;float ${w}n=clamp(ceil(abs(${R})/uPx),1.,${h}.);for(int ${a}=1;${a}<=${h};${a}++){if(float(${a})>${w}n)break;float ${w}o=float(${a})/${w}n;float ${w}=${g?`exp(-${w}o*${w}o*2.)`:'1.'};vec2 ${w}d=${dir}*${w}o*${R};${acc}+=(texture2D(${tex},uv+${w}d).rgb+texture2D(${tex},uv-${w}d).rgb)*${w};${ws}+=2.*${w};}${acc}/=${ws};`);return acc}
  function hpass(n){const key='bh'+n.id+sfx(),nm='uC'+key;smp.set(nm,{kind:'cache',key,src:{bh:n.id,ln:lane}});return nm}
  function vpass(n){const key='bv'+n.id+sfx(),nm='uC'+key;smp.set(nm,{kind:'cache',key,src:{bv:n.id,ln:lane}});return nm}
  function blur(n){if(!G.links.some(l=>l.to.n===n.id&&l.to.s==='color'))return{color:co(inp(n,'color','col'))};return{color:co(`texture2D(${vpass(n)},uv).rgb`)}}
  function sort(n){if(!G.links.some(l=>l.to.n===n.id&&l.to.s==='color'))return{color:co(inp(n,'color','col'))};const key='ps'+n.id+sfx(),nm='uC'+key;smp.set(nm,{kind:'cache',key,src:{ps:n.id,ln:lane}});return{color:co(`texture2D(${nm},uv).rgb`)}}
  /* Delay: every pixel looks up its own moment, between the two frames nearest to it */
  function past(n){const l=G.links.find(l=>l.to.n===n.id&&l.to.s==='in');if(!l)return{out:co(inp(n,'in','col'))};const ln=laneOf(l),key='dl'+n.id+(ln?'L'+ln:'')+RS,nm='uC'+key,f='q'+(k++);smp.set(nm,{kind:'cache',key,src:{dl:n.id,ln}});for(const q of['a','s','r'])smp.set(nm+q,{kind:'dl'+q,key});
    lines.push(`float ${f}=clamp(${inp(n,'time','flt')}*${nm}r,0.,${nm}a.w-2.);`);const at=i=>`past(${nm},${nm}a,${nm}s,uv,floor(${f})+${i})`;const e=`mix(${at('0.')},${at('1.')},fract(${f}))`;return{out:outsOf(n)[0][2]==='flt'?fl(`(${e}).r`):co(e)}}
  function sharpen(n){const C=cacheRead(n,'color');if(!C)return{color:co(inp(n,'color','col'))};const b=`texture2D(${vpass(n)},uv).rgb`,A=inp(n,'amount','flt'),o='q'+(k++),r='q'+(k++);
    lines.push(`vec3 ${o}=texture2D(${C},uv).rgb;vec3 ${r}=clamp(${o}+(${o}-${b})*${A},0.,1.);`);return{color:co(r)}}
  const zs=(S,id,role)=>{const key=S.id+'_'+id,nm='uZ'+key+role;smp.set(nm,{key,role,kind:'tex'});return nm};
  const own=new Map(),mine=S=>{if(cc?.part==null||S.mute||node(S.pair)?.mute)return false;if(!own.has(S.id))own.set(S.id,onDots(cc.part,[S.id],[S.pair]));return own.get(S.id)},memTex=(S,it)=>{const key=S.id+'_'+it.id,nm='uM'+key;smp.set(nm,{kind:'mem',key});return`texture2D(${nm},me)${it.k==='col'?'.rgb':'.r'}`};
  function fzS(S){if(mine(S)){const o={dt:fl('uDt')};for(const it of itemsOf(S)){const kk=it.k==='col'?'col':'flt';Object.defineProperty(o,'v'+it.id,{enumerable:true,get:()=>({e:cc.pass==='mem'?`(nu?${inp(S,'i'+it.id,kk)}:${memTex(S,it)})`:memTex(S,it),k:kk})})}return o}if(S.mute||node(S.pair)?.mute){const o={dt:fl('0.')};for(const it of itemsOf(S)){const kk=it.k==='col'?'col':'flt';o['v'+it.id]={e:inp(S,'i'+it.id,kk),k:kk}}return o}zones.add(S.id);const o={dt:fl('uDt')};for(const it of itemsOf(S)){const kk=it.k==='col'?'col':'flt',key=S.id+'_'+it.id,fi='uZI'+key;
      /* only the values that are used are read, so one that varies over the picture does not drag the others along */
      Object.defineProperty(o,'v'+it.id,{enumerable:true,get(){smp.set(fi,{key,role:'S',kind:'init'});const at=lines.length,before=new Map(memo),e=inp(S,'i'+it.id,kk),L=lines.splice(at),t=`texture2D(${zs(S,it.id,'S')},uv)${kk==='col'?'.rgb':'.r'}`;
        /* working out the first value can be a lot, so it is only done on the first frame */
        if(L.length){memo.clear();before.forEach((v,key)=>memo.set(key,v));const v='q'+(k++);lines.push(`${kk==='col'?'vec3':'float'} ${v};if(${fi}>0.5){`,...L,`${v}=${e};}else ${v}=${t};`);return{e:v,k:kk}}
        return{e:`(${fi}>0.5?${e}:${t})`,k:kk}}})}return o}
  function fzE(E){const S=node(E.pair);if(!S)return{};if(mine(S))return Object.fromEntries(itemsOf(S).map(it=>['v'+it.id,{e:memTex(S,it),k:it.k==='col'?'col':'flt'}]));if(S.mute){const o={};for(const it of itemsOf(S)){const kk=it.k==='col'?'col':'flt';o['v'+it.id]={e:inp(E,'n'+it.id,kk),k:kk}}return o}zones.add(S.id);const o={};for(const it of itemsOf(S)){const kk=it.k==='col'?'col':'flt';o['v'+it.id]={e:`texture2D(${zs(S,it.id,'E')},uv)${kk==='col'?'.rgb':'.r'}`,k:kk}}return o}
  function curve(E){const S=G.nodes.find(x=>x.id===E.pair&&x.type==='cstart'),none={fac:fl('0.'),dist:fl('1.'),t:fl('0.')};if(!S||S.mute||E.mute||!G.links.some(l=>l.to.n===E.id&&(l.to.s==='x'||l.to.s==='y')))return none;
    const V=(t,e)=>{const v='c'+(k++);lines.push(`${t==='vec2'?'highp ':''}${t} ${v}=${e};`);return v},draw=E.p.draw,fill=draw==='filled';
    const from=V('float',inp(S,'from','flt')),to=V('float',inp(S,'to','flt')),N=V('float',`clamp(floor(${inp(S,'pts','flt')}+.5),2.,512.)`),soft=V('float',`max(2.*${inp(E,'soft','flt')},${cc?.probe?'1e-4':'max(uPx,1e-4)'})`);
    const near=!RS&&!loops.size&&cc?.part==null&&cc?.cv==null&&curveSteady(E),nm='uCcv'+E.id+sfx();if(near)smp.set(nm,{kind:'cache',key:'cv'+E.id+sfx(),src:{cv:E.id,ln:lane}});
    /* Climb looks at many places per dot, so there the small copy is enough */
    if(near&&sharp){const o=V('vec2',`texture2D(${nm},uv).xy`);return{fac:fl(V('float',`clamp(.5-${o}.x/${soft},0.,1.)`)),dist:fl(o+'.x'),t:fl(o+'.y')}}
    if(memo.has(S.id)){memo.clear();loops.forEach((v,key)=>memo.set(key,v))}
    /* what does not depend on T is worked out once, before the loop */
    const raw=cc?.cv!=null,probe=raw&&cc.probe,body=new Set(zoneBody(S,E));for(const l of G.links)if((body.has(l.to.n)||l.to.n===E.id)&&!body.has(l.from.n)&&l.from.n!==S.id&&DEFS[node(l.from.n).type].glsl)emit(node(l.from.n));
    const D=V('float','1e3'),bt=V('float',from),side=V('float','0.'),a=V('vec3','vec3(0.)'),a0=V('vec3','vec3(0.)'),ta=V('float',from),iv='i'+(k++),t='c'+(k++),b='c'+(k++),before=new Map(memo),so={t:fl(t)};
    /* a small copy of the distances says which pixels are far from the curve; only the others go through every point, and so do the seams where T jumps */
    if(near){const o='c'+(k++),q=(x,y)=>`texture2D(${nm},uv+vec2(${x},${y})/${CVS}.).y`,seam=G.links.some(l=>l.from.n===E.id&&l.from.s==='t')?`vec4 ${o}q=vec4(${q('1.','1.')},${q('-1.','1.')},${q('1.','-1.')},${q('-1.','-1.')});float ${o}s=max(max(${o}q.x,${o}q.y),max(${o}q.z,${o}q.w))-min(min(${o}q.x,${o}q.y),min(${o}q.z,${o}q.w));`:'';lines.push(`vec2 ${o}=texture2D(${nm},uv).xy;${seam}if(uv==clamp(uv,0.,1.)&&abs(${o}.x)>${soft}*.5+${(.8/CVS).toFixed(6)}${seam?`&&${o}s<abs(${to}-${from})*.04`:''}){${D}=${o}.x;${bt}=${o}.y;}else{`)}
    /* one straight piece: its nearest spot, and whether a line to the right of this pixel crosses it.
       Filled counts how many times the curve goes around the pixel (side); anything but 0 is inside, so extra laps do not cancel out. The way out of n laps is past n lines, so the nearest ones are kept, apart for lines with the pixel on their left (l) and on their right (r). The same count at 8 places around it (n) tells an edge from a line inside the shape */
    const f=fill&&!probe?{l1:V('vec4','vec4(1e3)'),l2:V('vec4','vec4(1e3)'),r1:V('vec4','vec4(1e3)'),r2:V('vec4','vec4(1e3)'),h:V('float','0.'),h0:V('float','-1.'),g:V('float',`${soft}*.5+${(1.6/CVS).toFixed(6)}`),n1:V('vec4','vec4(0.)'),n2:V('vec4','vec4(0.)')}:null,near1=(c,d)=>`if(${c}>0.)keep(${f.l1},${f.l2},${d});else keep(${f.r1},${f.r2},${d});`;
    const ring=(e,p,q)=>f?[['n1','vec4(1.,.7071,0.,-.7071)','vec4(0.,.7071,1.,.7071)'],['n2','vec4(-1.,-.7071,0.,.7071)','vec4(0.,-.7071,-1.,-.7071)']].map(([n,x,y],i)=>`vec4 ${e}y${i}=uv.y+${y}*${f.g};${f[n]}+=(step(${e}y${i},vec4(${q}.y))-step(${e}y${i},vec4(${p}.y)))*step(uv.x+${x}*${f.g}-${p}.x,(${e}y${i}-${p}.y)*(${e}b.x/(abs(${e}b.y)>1e-9?${e}b.y:1.)));`).join(''):'';
    const piece=(p,q,tp,tq)=>{if(probe)return'';const e='c'+(k++);return`vec2 ${e}b=${q}.xy-${p}.xy,${e}u=uv-${p}.xy;float ${e}h=clamp(dot(${e}u,${e}b)/max(dot(${e}b,${e}b),1e-12),0.,1.),${e}d=length(${e}u-${e}b*${e}h)-mix(${p}.z,${q}.z,${e}h);if(${e}d<${D}){${D}=${e}d;${bt}=mix(${tp},${tq},${e}h);}`+(fill?`if((${p}.y>uv.y)!=(${q}.y>uv.y)&&uv.x<${e}b.x*${e}u.y/${e}b.y+${p}.x)${side}+=${q}.y>${p}.y?1.:-1.;${ring(e,p,q)}if(dot(${e}b,${e}b)>1e-12){float ${e}c=${e}b.x*${e}u.y-${e}b.y*${e}u.x;if(${e}h<1.&&(${e}h>0.||${f.h}>=1.)){${near1(e+'c',e+'d')}}if(${f.h0}<0.)${f.h0}=${e}h;${f.h}=${e}h;}`:'')};
    memo.set(S.id,so);loops.set(S.id,so);
    lines.push(`for(int ${iv}=0;${iv}<=512;${iv}++){if(float(${iv})>${N})break;float ${t}=mix(${from},${to},float(${iv})/${N});`);
    const x=inp(E,'x','flt'),y=inp(E,'y','flt'),th=fill?'0.':`max(${inp(E,'th','flt')},0.)*.5`;
    lines.push(`vec3 ${b}=vec3(${x},${y},${th});if(${iv}==0)${a0}=${b};else{${piece(a,b,ta,t)}}${a}=${b};${ta}=${t};}`);
    loops.delete(S.id);memo.clear();before.forEach((v,key)=>memo.set(key,v));
    if(draw!=='line')lines.push(`{${piece(a,a0,to,from)}}`);
    if(f){const w=V('float',`abs(${side})`),m=V('vec4',`${side}>0.?${f.l1}:${f.r1}`),m2=V('vec4',`${side}>0.?${f.l2}:${f.r2}`);
      lines.push(`if(${f.h}>=1.&&${f.h0}<=0.){${near1(side,`length(uv-${a0}.xy)`)}${m}=${side}>0.?${f.l1}:${f.r1};${m2}=${side}>0.?${f.l2}:${f.r2};}if(${w}>.5){${D}=${w}<1.5?${m}.x:${w}<2.5?${m}.y:${w}<3.5?${m}.z:${w}<4.5?${m}.w:${w}<5.5?${m2}.x:${w}<6.5?${m2}.y:${w}<7.5?${m2}.z:${m2}.w;${D}=-(${D}>99.?0.:${D});if(all(greaterThan(abs(${f.n1}),vec4(.5)))&&all(greaterThan(abs(${f.n2}),vec4(.5))))${D}=min(${D},-${f.g});}`)}if(near)lines.push('}');if(raw)return{d:D,t:bt};
    return{fac:fl(V('float',`clamp(.5-${D}/${soft},0.,1.)`)),dist:fl(D),t:fl(bt)}}
  /* inside a pass: what the last pass drew, and which pass this is */
  function passS(S){const nm='uRi'+S.id,own=cc.pn!=null&&cc.R.at(-1)===S.id,D=own?deep:0,got={},o={get i(){smp.set(nm,{kind:'pi',sid:S.id});return fl(D?`(${nm}+${D}.)`:nm)}};for(const it of itemsOf(S)){const kk=KK(it.k),t='uR'+S.id+'_'+it.id;Object.defineProperty(o,'v'+it.id,{enumerable:true,get(){if(D){if(got[it.id])return got[it.id];/* several repeats in one pass: the one before is worked out here, at the place being looked at */const was=new Map(memo),on=[...busy],v='q'+(k++);memo.clear();busy.clear();deep=D-1;const e=inp(node(S.pair),'n'+it.id,kk);deep=D;lines.push(`${TY[kk]} ${v}=${e};`);memo.clear();was.forEach((x,key)=>memo.set(key,x));on.forEach(x=>busy.add(x));return got[it.id]={e:v,k:kk}}smp.set(t,{kind:'pv',sid:S.id,item:it.id});return{e:`texture2D(${t},uv)${kk==='col'?'.rgb':'.r'}`,k:kk}}})}return o}
  function repeat(E){const S=G.nodes.find(x=>x.id===E.pair&&x.type==='rstart');if(!S)return{};const R=itemsOf(S).map(i=>i.id),kd=itemsOf(S).map(i=>KK(i.k)),val=(e,j)=>({e,k:kd[j]});if(S.mute||E.mute)return Object.fromEntries(R.map((i,j)=>['v'+i,val(inp(S,'i'+i,kd[j]),j)]));
    if(passes(S)&&[...loops.keys()].every(z=>!reach(id=>id===z||null,[E.id],[S.id])))return Object.fromEntries(R.map((i,j)=>['v'+i,{k:kd[j],get e(){const key='rp'+E.id+sfx(),nm='uC'+key+'_'+i;smp.set(nm,{kind:'cache',key,item:i,src:{rp:E.id,ln:lane}});return`texture2D(${nm},uv)${kd[j]==='col'?'.rgb':'.r'}`}}]));
    if(!cc?.rz&&inPlace()&&repeatSteady(E,S,'v'+R[0]))return Object.fromEntries(R.map((i,j)=>['v'+i,{k:kd[j],get e(){const key='rz'+E.id+'_v'+i+sfx(),nm='uC'+key;smp.set(nm,{kind:'cache',key,src:{n:E.id,s:'v'+i,rz:1,ln:lane}});return`texture2D(${nm},uv)${kd[j]==='col'?'.rgb':'.r'}`}}]));
    const st=R.map((i,j)=>{const nm='r'+(k++);lines.push(`${TY[kd[j]]} ${nm}=${inp(S,'i'+i,kd[j])};`);return nm});
    /* math that comes out the same every time around is worked out once, before the loop */
    if(!lane&&!(cc?.many>1)){const ids=new Set();reach(id=>{const n=node(id);if(!n||PICT.has(n.type))return false;ids.add(id);return null},[E.id]);
      for(const id of ids){const n=node(id);if(n.type==='math'&&!n.mute&&!reach(z=>['rstart','cstart'].includes(node(z)?.type)||endless(z)||null,[id]))emit(n)}}
    const it=inp(S,'iters','flt'),iv='i'+(k++),before=new Map(memo);
    const so={i:fl(`float(${iv})`)};R.forEach((id,j)=>so['v'+id]=val(st[j],j));memo.set(S.id,so);loops.set(S.id,so);
    lines.push(`for(int ${iv}=0;${iv}<256;${iv}++){if(float(${iv})>=${it})break;`);
    const nx=R.map((i,j)=>{const nm='t'+(k++);lines.push(`${TY[kd[j]]} ${nm}=${inp(E,'n'+i,kd[j])};`);return nm});
    nx.forEach((t,i)=>lines.push(`${st[i]}=${t};`));lines.push('}');loops.delete(S.id);
    memo.clear();before.forEach((v,key)=>memo.set(key,v));
    const eo={};R.forEach((id,j)=>eo['v'+id]=val(st[j],j));return eo}
  /* Collide. A dot is a disc as wide as its Size. V makes a variable, ring looks at the middle of the disc (z) and at 8 places on its edge: n counts how many are solid, xy is which way they are */
  const V=(t,e)=>{const v='w'+(k++);lines.push(`${t} ${v}=${e};`);return v},turn=(i,d)=>`${d}=vec2(cos(float(${i})*.7854),sin(float(${i})*.7854));`,rim=()=>Number.isFinite(fixedNum(node(node(cc.part).pair),'size'))?0:1;
  function ring(c,T,q,w){const o=V('vec4','vec4(0.)'),d=V('vec2','vec2(0.)'),i='i'+(k++);lines.push(`for(int ${i}=0;${i}<9;${i}++){if(${i}>0){if(${w}<=0.)break;${turn(i,d)}}`);lines.push(`if(${c.solid(`${q}+${d}*${w}`)}>${T}){${o}+=vec4(${d},${i}==0?1.:0.,1.);}}`);return o}
  /* the dots around this one. uGrid is a table of squares that says which dot is where: x and y are its place in uSt, z is its Size. b runs for each of them, with o its place and speed, w half its Size and e the way from it to q */
  function around(q,b){const s=rim(),x='i'+(k++),y='i'+(k++),g=V('vec2',`floor((st.xy+.5)/uGc.x)*${s?4:1}.`),[a,z]=s?[-4,7]:[-2,2];
    lines.push(`for(int ${y}=${a};${y}<=${z};${y}++)for(int ${x}=${a};${x}<=${z};${x}++){vec4 o=texture2D(uGrid,(${g}+vec2(float(${x}),float(${y}))+.5)/uGc.y);if(o.w<.5||all(lessThan(abs(o.xy-me),vec2(.25/uG.z))))continue;float w=o.z*.5;o=texture2D(uSt,o.xy);vec2 e=${q};${b}}`)}
  /* Hit. Size may itself depend on Hit; then the dot counts as a point here */
  function touch(c){const E=node(node(cc.part).pair),h=V('float','0.'),z=V('float',reach(id=>id===c.n.id||null,[E.id,'size'])?'0.':`clamp(${inp(E,'size','flt')},0.,1.)*.5`),m=V('float','.002+length(st.zw)*min(uDt,.05)');
    if(c.p.with!=='dots'){const o=ring(c,V('float',c.in('thr','flt')),'st.xy',V('float',`${z}+.002+${m}`));lines.push(`if(${o}.w>0.)${h}=1.;`)}
    if(c.p.with!=='picture')around('st.xy-o.xy',`if(length(e)<(${z}+w)*1.02+length(st.zw-o.zw)*min(uDt,.05))${h}=1.;`);if(E.p.edge==='bounce')lines.push(`vec2 ${h}b=min(st.xy,1.-st.xy);if(min(${h}b.x,${h}b.y)<${z}+${m})${h}=1.;`);return h}
  /* p is where the dot wants to go. It is followed there in short steps, so fast dots do not skip thin walls. A dot already inside, because the wall moved, is pushed out the shortest way */
  function hitPic(c){const T=V('float',c.in('thr','flt')),B=V('float',`clamp(${c.in('bounce','flt')},0.,1.)`),R=V('float',`max(${c.in('rub','flt')},0.)`),a=V('vec2','st.xy'),m=V('vec2',`p-${a}`),l=V('float',`length(${m})`),n=V('vec2','vec2(0.)'),i='i'+(k++),ang=V('float','0.'),d=V('vec2','vec2(0.)'),A=ring(c,T,a,'gz');
    lines.push(`if(${A}.z>0.){`);const f=V('float','0.');lines.push(`for(int ${i}=0;${i}<48;${i}++){float ${f}r=floor(float(${i})/8.);if(${f}>0.&&mod(float(${i}),8.)<.5)break;${ang}=float(${i})*.7854+${f}r*.39;${d}=vec2(cos(${ang}),sin(${ang}));${f}r=.004*pow(2.,${f}r);`);
    lines.push(`if(${c.solid(`${a}+${d}*${f}r`)}<=${T}){${f}=${f}r;${n}+=${d};}}`,`if(${f}>0.){${n}=length(${n})>.01?normalize(${n}):${d};${f}=min(${f},.05);p=${a}+${n}*${f};v+=${n}*max(min(${f}/max(dt,1e-3)*.5,2.)-dot(v,${n}),0.);}else{p=${a};v=vec2(0.);}}`);
    /* only the edge is inside: a small push */
    lines.push(`else if(${A}.w>0.){${n}=length(${A}.xy)>.01?-normalize(${A}.xy):vec2(0.);v-=${n}*min(dot(v,${n}),0.);p=${a}+${n}*(gz*.25+.0005)+v*dt;}else if(${l}>1e-7){`);
    const N=V('float',`clamp(ceil(${l}/.008),1.,24.)`),q=V('vec2',a),z=V('vec2',a),h=V('float','0.'),H=V('vec4','vec4(0.)');
    lines.push(`for(int ${i}=1;${i}<=24;${i}++){if(float(${i})>${N})break;${z}=${a}+${m}*float(${i})/${N};`);let o=ring(c,T,z,'gz');lines.push(`if(${o}.w>0.){${h}=1.;${H}=${o};break;}${q}=${z};}`,`if(${h}>.5){for(int ${i}=0;${i}<4;${i}++){vec2 ${h}m=(${q}+${z})*.5;`);
    o=ring(c,T,h+'m','gz');lines.push(`if(${o}.w>0.){${z}=${h}m;${H}=${o};}else ${q}=${h}m;}`,`vec2 ${h}c=${q}+(length(${H}.xy)>.01?normalize(${H}.xy):${m}/${l})*gz;for(int ${i}=0;${i}<8;${i}++){${turn(i,d)}`);
    lines.push(`${n}-=${d}*${c.solid(`${h}c+${d}*.006`)};}`,`${n}=length(${n})>1e-3&&dot(${n},${m})<0.?normalize(${n}):-${m}/${l};float ${h}n=min(dot(v,${n}),0.);vec2 ${h}t=v-${n}*dot(v,${n});v=${h}t*max(1.+${R}*(1.+${B})*${h}n/(length(${h}t)+1e-6),0.)-${n}*${h}n*${B};p=${q}+${n}*1e-4+v*dt*(1.-min(length(${q}-${a})/${l},1.));`);
    o=ring(c,T,'p','gz');lines.push(`if(${o}.w>0.)p=${q};}}`)}
  /* two dots that overlap both move half of it, and friction holds back sliding along each other. They part slowly, so dots that start in the same spot do not explode */
  function hitDots(c){const B=V('float',`clamp(${c.in('bounce','flt')},0.,1.)`),R=V('float',`max(${c.in('rub','flt')},0.)`),a=V('vec2','vec2(0.)'),b=V('vec2','vec2(0.)'),n=V('float','0.');lines.push('if(gz>0.){');
    around('p-o.xy-o.zw*dt',`float l=length(e),L=gz+w-l;if(L>0.){vec2 q=l>1e-6?e/l:vec2(cos(sd.y*6.28),sin(sd.y*6.28)),m=(v-o.zw)*dt;float u=dot(m,q),h=max(-u,0.),s=clamp(.1*dt-u,0.,L),C=clamp(.4*dt-u,0.,L);vec2 t=m-q*u;t*=min(1.,${R}*L/(length(t)+1e-9));${a}+=q*C-t;${b}+=q*(s+(h>.2*dt?h*${B}:0.))-t;${n}+=1.;}`);
    lines.push(`if(${n}>.5){float w=.75/max(${n},1.5);p+=${a}*w;v+=${b}*w/max(dt,1e-5);}}`)}
  let fin;if(cc?.part!=null){const Z=node(cc.part),E=node(Z.pair),z=(id,k='flt')=>inp(Z,id,k),g=(id,k='flt')=>inp(E,id,k);lines.push('vec2 me=vUV;vec4 st=texture2D(uSt,vUV),sd=texture2D(uSd,vUV);uv=st.xy;',`float lf=${z('life')};lf*=.6+.8*sd.y;float ix=floor(vUV.y*uG.z)*uG.z+floor(vUV.x*uG.z),gr=floor((ix+.5)/uG.x),gc=ix-gr*uG.x;`);const grid=Z.p.layout==='grid',mask=G.links.some(l=>l.to.n===Z.id&&l.to.s==='where');
    if(cc.pass==='look')fin=`gl_FragColor=vec4(clamp(${g('color','col')},0.,1.),clamp(${g('size')},0.,1.));`;
    else{lines.push(`bool nu=uNew>.5||${grid?'':'sd.x<0.||'}(lf>0.&&sd.x>lf)||${g('die')}>.5;vec3 hs=vec3(vUV*vec2(311.7,197.3),fract(uTime*.731)*17.);vec2 bp=vec2(0.);`,...(grid?[`bp=vec2(${z('bx')},${z('by')})+vec2(uG.x>1.5?gc-(uG.x-1.)*.5:0.,(uR-1.)*.5-gr)*uH;`]:[`if(nu){vec2 bc=vec2(${z('bx')},${z('by')});float bs=max(${z('spread')},0.);bp=bc+(vec2(h3(hs),h3(hs+7.7))-.5)*bs;`]));
      /* born where a picture is bright: try some spots and keep a bright one. A dot that finds none stays hidden and tries again next frame; in a grid each place is decided once, at the start */
      if(grid){if(mask){const before=new Map(memo);lines.push('vec2 bq=bp;if(nu){uv=bp;');memo.clear();lines.push(`if(${z('where')}<.5)bq=vec2(9.);uv=st.xy;}if(nu)bp=bq;`);memo.clear();before.forEach((v,key)=>memo.set(key,v))}}
      else if(mask){const before=new Map(memo);lines.push('float bb=-1.;for(int bi=0;bi<24;bi++){vec3 hb=hs+float(bi)*1.37;vec2 cq=bc+(vec2(h3(hb+3.1),h3(hb+5.3))-.5)*bs;uv=cq;');memo.clear();lines.push(`float bw=${z('where')}*(.25+.75*h3(hb+9.1));if(bw>bb){bb=bw;bp=cq;}}uv=st.xy;if(bb<.02)bp=vec2(9.);`);memo.clear();before.forEach((v,key)=>memo.set(key,v))}
      if(!grid)lines.push('}');
      if(cc.pass==='mem'){const[z,i]=cc.mem.split('_').map(Number),S=node(z),kk=itemsOf(S).find(x=>x.id===i)?.k==='col'?'col':'flt',e=inp(node(S.pair),'n'+i,kk),e0=inp(S,'i'+i,kk);fin=`gl_FragColor=vec4(nu?${e0}:${e}${kk==='col'?'':',0.,0.'},1.);`}
      else if(cc.pass==='seed')fin='gl_FragColor=nu?vec4(bp.x>8.?-1.:uNew>.5&&lf>0.?h3(hs+2.2)*lf:0.,h3(hs+11.3),bp):vec4(sd.x+min(uDt,.05),sd.yzw);';
      else{lines.push(`vec3 F=${g('m','col')};float dt=min(uDt,.05);vec2 p=st.xy,v=st.zw+F.xy*dt,al=vec2(0.);${grid?`al=spot(p,gc,gr-1.)-spot(p,gc,gr+1.);al/=length(al)+1e-6;al*=dot(v,al)*clamp(${g('side')},0.,1.);`:''}v=al+(v-al)*exp(-max(${g('drag')},0.)*dt);v*=min(1.,max(${g('max')},0.)/(length(v)+1e-5));p+=v*dt;`);if(walls.size)lines.push(`float gz=clamp(${g('size')},0.,1.)*.5;`);walls.forEach(c=>{if(c.p.with!=='picture')hitDots(c)});walls.forEach(c=>{if(c.p.with!=='dots')hitPic(c)});lines.push(`if(${g('hold')}>.5&&!nu){vec2 hp=${grid?'bp':'sd.zw'};v=vec2(0.);p=hp;}`,...(grid?['bool gone=st.x>5.&&!nu;']:[]));
        const W=E.p.edge==='bounce'&&[...walls.values()][0];if(W){/* with Collide, the edges of the frame are a wall like any other */lines.push(`float eb=clamp(${W.in('bounce','flt')},0.,1.),er=max(${W.in('rub','flt')},0.)*(1.+eb);if(p.x<gz||p.x>1.-gz){float h=(p.x<gz?-1.:1.)*v.x;if(h>0.){v.y*=max(1.-er*h/(abs(v.y)+1e-6),0.);v.x*=-eb;}}if(p.y<gz||p.y>1.-gz){float h=(p.y<gz?-1.:1.)*v.y;if(h>0.){v.x*=max(1.-er*h/(abs(v.x)+1e-6),0.);v.y*=-eb;}}p=clamp(p,gz,1.-gz);`)}else lines.push(E.p.edge==='bounce'?'if(p.x<0.||p.x>1.)v.x=p.x<0.?abs(v.x):-abs(v.x);if(p.y<0.||p.y>1.)v.y=p.y<0.?abs(v.y):-abs(v.y);p=clamp(p,0.,1.);':E.p.edge==='wrap'?'p=fract(p);':'p=clamp(p,-1.,2.);');
        fin=`float an=h3(hs+4.4)*6.2832;gl_FragColor=${grid?'gone?vec4(9.,9.,0.,0.):':''}nu?vec4(bp,vec2(cos(an),sin(an))*(${z('kick')})*(.4+.8*h3(hs+6.6))):vec4(p,v);`}}}
  else if(cc?.cv!=null){const o=curve(node(cc.cv));fin=o.d?`gl_FragColor=vec4(${o.d},${o.t},0.,1.);`:'gl_FragColor=vec4(1.,0.,0.,1.);'}
  else if(cc&&cc.bh!=null){const n=node(cc.bh),C=n&&cacheRead(n,'color');fin=`gl_FragColor=vec4(${C?blurPass(n,C,'vec2(1.,0.)'):'vec3(0.)'},1.);`}else if(cc&&cc.bv!=null){const n=node(cc.bv);fin=n?`gl_FragColor=vec4(${blurPass(n,hpass(n),'vec2(0.,1.)')},1.);`:'gl_FragColor=vec4(0.);'}else if(cc&&cc.dl!=null){const n=node(cc.dl);fin=`gl_FragColor=vec4(${n?inp(n,'in','col'):'vec3(0.)'},1.);`}else if(cc&&cc.ps!=null){/* the picture, and in alpha the value to sort by, or 0 for a pixel that stays */const n=node(cc.ps);if(n){const c='q'+(k++),v='q'+(k++);lines.push(`vec3 ${c}=${inp(n,'color','col')};float ${v}=${isDriven(n.id,'by')?inp(n,'by','flt'):`lum(${c})`};`);fin=`gl_FragColor=vec4(${c},${inp(n,'mask','flt')}<.5?0.:(1.+clamp(${v},0.,1.)*254.)/255.);`}else fin='gl_FragColor=vec4(0.);'}else if(cc&&cc.snd!=null){const n=node(cc.snd);lines.push(`uv=vec2(${inp(n,'pos','flt')},uv.y);`);memo.clear();fin=`gl_FragColor=packF(lum(${inp(n,'color','col')}));`}else if(cc&&cc.pn!=null){const E=node(cc.pn),S=node(E.pair),kk=KK(itemsOf(S).find(i=>i.id===cc.item)?.k);if(!cc.item)fin=`gl_FragColor=packF(${inp(S,cc.step,'flt')});`;else{let e=cc.step==='first'?inp(S,'i'+cc.item,kk):inp(E,'n'+cc.item,kk);if(cc.vary)e=`(${passS(S).i.e}<${inp(S,'iters','flt')}?${e}:${passS(S)['v'+cc.item].e})`;fin=`gl_FragColor=vec4(${e}${kk==='col'?'':',0.,0.'},1.);`}}else if(cc&&cc.inp){const m=node(cc.inp[0]);fin=cc.k==='val'?`gl_FragColor=packF(${inp(m,cc.inp[1],'flt')});`:`gl_FragColor=vec4(clamp(${inp(m,cc.inp[1],'col')},0.,1.),1.);`}else if(cc){const o=emit(node(cc.n))?.[cc.s];fin=`gl_FragColor=vec4(${o?conv(o.e,o.k,'col'):'vec3(0.)'},1.);`}else if(st)fin=st.col?`gl_FragColor=vec4(${inp(st.E,'n'+st.id,'col')},1.);`:`gl_FragColor=vec4(${inp(st.E,'n'+st.id,'flt')},0.,0.,1.);`;else if(val){const o=emit(node(val.n))?.[val.s];fin=`gl_FragColor=packF(${o?conv(o.e,o.k,'flt'):'0.'});`}else fin=out.mute?'gl_FragColor=vec4(0.,0.,0.,1.);':`gl_FragColor=vec4(clamp(${inp(out,'color','col')},0.,1.),1.);`;
  if(cc?.R)for(const x of smp.values())if(x.src&&x.kind==='cache')x.src.R=cc.R;
  return{fs:LIB+[...uni].map(([u,x])=>`uniform ${x.p?.col?'vec3':'float'} ${u};`).join('\n')+[...smp].map(([u,x])=>`\nuniform ${['tex','img','cache','cam','txt','dots','mem','spec','mdl','pv'].includes(x.kind)?'sampler2D':x.kind==='stop'||x.kind==='dla'?'vec4':'float'} ${u};`).join('')+`\nuniform float uPx;${cc?.part!=null?PLIB:''}\nvoid main(){\nvec2 uv=vUV;\n${lines.join('\n')}\n${fin}}`,body:[...lines,fin],uni:[...uni],smp:[...smp],zones:[...zones],bsize}}
```

### Drawing: programs, zones, caches, bridges, frame loop
```js
let glc,gl=null;
function openGl(){const c=document.createElement('canvas');c.width=c.height=512;const g=c.getContext('webgl',{preserveDrawingBuffer:true,antialias:false});if(!g||g.isContextLost())return false;glc=c;gl=g;
  c.addEventListener('webglcontextlost',e=>{e.preventDefault();if(c!==glc)return;GLOST=true;setTimeout(reviveGl,1500)});c.addEventListener('webglcontextrestored',()=>{if(c===glc)freshGl()});return true}
openGl();
let imgDirty=true,vsh=null,progs=new Map();const samps=new Map(),sink=ctx.createGain();sink.gain.value=0;sink.connect(ctx.destination);
const sampled=(nid,s,ch)=>{ch??=wdAll(nid,s)?0:null;const key=nid+'.'+s+(ch==null?'':'/'+ch);let S=samps.get(key);if(!S){const o=inst.get(nid)?.outs[s];if(!o||!o.connect)return 0;const an=ctx.createAnalyser();an.fftSize=32;if(ch!=null){const k=nid+'.'+s+'/',Q=samps.get(k)||{an:ctx.createChannelSplitter(32),o};if(!samps.has(k)){o.connect(Q.an);samps.set(k,Q)}Q.an.connect(an,ch)}else o.connect(an);an.connect(sink);S={an,b:new Float32Array(32)};samps.set(key,S)}
  S.an.getFloatTimeDomainData(S.b);return S.b[31]};
const hex=h=>[1,3,5].map(i=>parseInt(h.slice(i,i+2),16)/255);
function shd(type,src){const x=gl.createShader(type);gl.shaderSource(x,src);gl.compileShader(x);if(!gl.getShaderParameter(x,gl.COMPILE_STATUS)){console.warn(gl.getShaderInfoLog(x));gl.deleteShader(x);return null}return x}
/* shaders are kept by their source, so an edit only builds the ones it changed */
const PC=new Map();let PGEN=0;
function mkProg(fs){let c=PC.get(fs);if(!c){c={p:linkP(fs)};PC.set(fs,c)}c.g=PGEN;return c.p}
function sweepProgs(){if(!VARY)for(const[k,c]of PC)if(c.g<PGEN-12){if(c.p)gl.deleteProgram(c.p);PC.delete(k)}}
const build=(...a)=>{try{const r=compileImg(...a),p=mkProg(r.fs);return p?mkP(p,r):null}catch(e){console.warn(e);return null}};
function linkP(fs,vs){vsh=vsh||shd(gl.VERTEX_SHADER,VS);const f=shd(gl.FRAGMENT_SHADER,fs);if(!f)return null;const p=gl.createProgram();gl.attachShader(p,vs||vsh);gl.attachShader(p,f);gl.linkProgram(p);gl.deleteShader(f);return gl.getProgramParameter(p,gl.LINK_STATUS)?p:null}
/* a texture's filter and edges, a picture to draw into, and drawing one program over a whole picture */
const texSet=(min,mag=min,wrap=gl.CLAMP_TO_EDGE)=>{for(const[a,b]of[[gl.TEXTURE_MIN_FILTER,min],[gl.TEXTURE_MAG_FILTER,mag],[gl.TEXTURE_WRAP_S,wrap],[gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE]])gl.texParameteri(gl.TEXTURE_2D,a,b)};
const target=(size,type,lin)=>{const tex=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,size,size,0,gl.RGBA,type,null);texSet(lin?gl.LINEAR:gl.NEAREST);
  const fb=gl.createFramebuffer();gl.bindFramebuffer(gl.FRAMEBUFFER,fb);gl.framebufferTexture2D(gl.FRAMEBUFFER,gl.COLOR_ATTACHMENT0,gl.TEXTURE_2D,tex,0);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT);return{tex,fb,size}};
const useP=P=>{gl.useProgram(P.prog);gl.bindBuffer(gl.ARRAY_BUFFER,quad);gl.enableVertexAttribArray(P.a);gl.vertexAttribPointer(P.a,2,gl.FLOAT,false,0,0)};
const paint=(P,mode,fb,px,x=0,y=0,w=px,h=px,more)=>{gl.bindFramebuffer(gl.FRAMEBUFFER,fb);gl.viewport(x,y,w,h);PXS=px;useP(P);setUni(P,mode);more?.();gl.drawArrays(gl.TRIANGLE_STRIP,0,4)};
let quad=null,GLOST=false;const mkQuad=()=>{quad=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,quad);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array([-1,-1,1,-1,-1,1,1,1]),gl.STATIC_DRAW)};if(gl)mkQuad();
/* everything drawn so far is gone, so it is all made again */
function freshGl(){[PC,ZST,CT,CACHE,PAST,PFB,IMGT,CAMT,TXT,progs].forEach(m=>m.clear());bridges=[];zprogs=[];ZF=CF=vsh=cpyP=tileP=CP=NP=BLK=null;for(const k in SORTP)delete SORTP[k];PARTS.clear();if(VARY)for(const v of[VARY.was,...VARY.L]){for(const k in v.M)if(k!=='PH')v.M[k].clear();delete v.B}AIM.forEach(M=>M.tex={});PERC.forEach(E=>E.Ps=null);mkQuad();GLOST=false;imgDirty=true}
/* a browser that drops the graphics card does not always give it back. Then a new canvas asks for it again */
let glTry=0;function reviveGl(){if(gl&&!GLOST){glTry=0;return}if(openGl()){freshGl();glTry=0;toast('Pictures are back');return}if(++glTry===3)toast('The browser has stopped drawing pictures. Restart it to get them back.',1e8);setTimeout(reviveGl,3000)}
if(!gl)setTimeout(reviveGl,1500);
let bridges=[],zprogs=[],ZF=null,lastT=performance.now(),DT=1/60,ATF=0,cpyP=null,ZST=new Map();const ZRS=new Map();
const mkP=(prog,r)=>({prog,a:gl.getAttribLocation(prog,'p'),px:gl.getUniformLocation(prog,'uPx'),t:gl.getUniformLocation(prog,'uTime'),dt:gl.getUniformLocation(prog,'uDt'),at:gl.getUniformLocation(prog,'uAT'),ms:gl.getUniformLocation(prog,'uMouse'),
  uni:r.uni.map(([u,x])=>({...x,loc:gl.getUniformLocation(prog,u)})),smp:(r.smp||[]).map(([u,x])=>({...x,loc:gl.getUniformLocation(prog,u)})),zones:r.zones||[],body:r.body,bsize:r.bsize});
let CACHE=new Map(),CT=new Map(),DTDIV=1,PXS=512;
function ensC(P){const zs=[];for(const x of P.smp)if(x.kind==='cache'&&!CACHE.has(x.key)){CACHE.set(x.key,null);const P2=x.src.rp!=null?buildPass(x.src):build(null,null,null,x.src);if(P2){CACHE.set(x.key,P2);zs.push(...P2.zones,...ensC(P2));if(x.src.dl!=null){/* a wired Time is measured, to know how far back to keep */const d=x.src.dl,w=pwIn(d,'time');P2.tm=!isDriven(d,'time')?[]:(w?Array.from({length:w},(_,i)=>i+1):[0]).map(ln=>build(null,null,null,{inp:[d,'time'],k:'val',ln})).filter(Boolean);for(const Q of P2.tm)zs.push(...Q.zones,...ensC(Q))}}}return zs}
/* the programs of a Repeat Zone that is drawn in passes: the first values, one pass, and how many */
function buildPass({rp,ln,R=[]}){const S=node(node(rp).pair),its=itemsOf(S).map(i=>i.id),mk=(step,item,R,vary,many)=>build(null,null,null,{pn:rp,step,item,ln,R,vary,many}),count=mk('iters',null,R),size=isDriven(S.id,'res')?mk('res',null,R):null,by=new Set(),vary=!!count&&(readsUv(count.body.map(L=>L.replace(/\buPx\b/g,'1.')),by)||by.size>0),
  C={S,its,vary,count,size,first:its.map(i=>mk('first',i,R)),next:its.map(i=>mk('next',i,[...R,S.id],vary)),more:[]},L=[count,...(size?[size]:[]),...C.first,...C.next];if(L.includes(null))return null;C.smp=L.flatMap(P=>P.smp.filter(x=>x.kind==='cache'));C.zones=L.flatMap(P=>P.zones);C.all=L;
  /* fewer passes are quicker, so two or three repeats of a short body run in one, unless something in them needs a picture of its own */
  if(!vary&&C.next.every(P=>!P.smp.some(x=>x.kind==='cache')))for(const m of[2,3]){const Q=its.map(i=>mk('next',i,[...R,S.id],false,m));if(Q.includes(null)||Q.some(P=>P.body.join('').length>24000))break;C.more[m]=Q}
  return C}
/* which running zones a copy looks at: it is drawn again on every pass of those, and otherwise once */
function passDeps(C){if(C.deps)return C.deps;const o=new Set();for(const P of C.all||[C])for(const x of P.smp){if(x.sid!=null)o.add(x.sid);else if(x.kind==='cache'){const Q=CACHE.get(x.key);if(Q)passDeps(Q).forEach(i=>o.add(i))}}if(C.S)o.delete(C.S.id);return C.deps=[...o]}
const RUN=new Map();let RSER=0;const passTag=C=>{const D=passDeps(C);return D.length?PASS+':'+D.map(i=>RUN.get(i)?.n).join():PASS};
const passCount=(C,full,mode)=>C.vary?256:Math.max(1,Math.min(256,Math.ceil(passNum(C,C.count,'iters',full,mode)-1e-4)||1)),passSize=(C,full,mode)=>Math.min(full,Math.max(16,Math.round(passNum(C,C.size,'res',full,mode))||16));
function passNum(C,P,id,full,mode){const S=C.S;if(!isDriven(S.id,id))return +(S.p[id]??2048);
  /* a wired number is worked out by the graphics card and read back, again only when something in it changed */
  const still=P.smp.every(x=>x.kind==='pi')&&!/\bu(Time|Dt|AT|Mouse)\b/.test(P.body.join()),sig=still&&[id,full,...P.smp.map(x=>RUN.get(x.sid)?.i)]+':'+P.uni.map(z=>z.samp?sampled(...z.samp):z.n?.p[z.p.id]).join();const M=C.counts??=new Map();if(still&&M.has(sig))return M.get(sig);if(M.size>999)M.clear();
  const t=ctex('rpcount',1,{type:gl.UNSIGNED_BYTE,lin:false}),px=new Uint8Array(4);prepC(P,full,mode,1);paint(P,mode,t.fb,full,0,0,1,1);gl.readPixels(0,0,1,1,gl.RGBA,gl.UNSIGNED_BYTE,px);const n=unpackF(px);if(still)M.set(sig,n);return n}
function runPass(x,C,whole,mode){const full=passSize(C,whole,mode),tx=(i,h)=>ctex(x.key+'~'+i+h,full,zfmt()),hold=tx(C.its[0],'a'),tag=passTag(C);x.size=full;if(hold.pass===tag&&hold.mode===mode){x.cur=hold.out.get(x.item);return}
  const N=passCount(C,full,mode);let A=C.its.map(i=>tx(i,'a')),B=C.its.map(i=>tx(i,'b'));C.first.forEach((P,j)=>{prepC(P,full,mode,1);paint(P,mode,A[j].fb,full)});
  const was=RUN.get(C.S.id),R={};RUN.set(C.S.id,R);for(let i=0,m;i<N;i+=m){m=Math.max(1,Math.min(N-i,C.more.length-1));const Q=C.more[m]||C.next;R.i=i;R.n=++RSER;R.tex=new Map(C.its.map((id,j)=>[id,A[j].tex]));Q.forEach((P,j)=>{prepC(P,full,mode,1);paint(P,mode,B[j].fb,full)});[A,B]=[B,A]}
  if(was)RUN.set(C.S.id,was);else RUN.delete(C.S.id);hold.pass=tag;hold.mode=mode;hold.out=new Map(C.its.map((id,j)=>[id,A[j].tex]));x.cur=hold.out.get(x.item)}
function ctex(key,size,F=cfmt()){const k=key+'@'+size;let t=CT.get(k);if(t){t.used=FRAME;return t}t=target(size,F.type,F.lin&&!key.startsWith('rz'));CT.set(k,t);t.used=FRAME;return t}
/* each copy is drawn once per pass, however many nodes read it: without that, every Sharpen would draw everything before it twice */
let PASS=0,STEP=false;
function prepC(P,full,mode,sub,skip){if(!sub&&!STEP)PASS++;for(const x of P.smp){if(x.kind!=='cache'||x===skip)continue;const C=CACHE.get(x.key);if(!C)continue;x.size=full;if(x.src.rp!=null){runPass(x,C,full,mode);continue}if(x.src.dl!=null){keepPast(x,C,full,mode);continue}
    /* a Blur's result is already a picture of its own */const bl=node(x.src.n)?.type==='blur'&&C.smp.find(y=>y.src?.bv===x.src.n);if(bl){prepC(C,full,mode,1);x.cur=bl.cur;x.size=bl.size;continue}
    if(x.src.rz){/* drawn again only when a setting changed, and small while it is still being dragged */const sig=C.uni.map(z=>z.n.p[z.p.id]).join();if(C.sg!==sig){C.sgAt=C.sg==null?-99:FRAME;C.sg=sig}
      const size=FRAME-C.sgAt<10?Math.min(512,full):full,t=ctex(x.key,size,zfmt());x.cur=t.tex;x.size=size;if(t.sig!==sig||t.by!==C.prog){t.sig=sig;t.by=C.prog;paint(C,mode,t.fb,size)}continue}
    const cv=x.src.cv!=null,wide=x.src.bh!=null||x.src.bv!=null,lv=wide?blurLevel(C,full):0,size=cv?CVS:Math.max(1,full>>lv);
    const t=ctex(x.key,size),so=x.src.ps!=null&&ctex(x.key+'s',size);x.cur=(so||t).tex;x.size=size;const tag=passTag(C);if(t.pass===tag&&t.mode===mode)continue;
    const own=lv&&x.src.bh!=null?loopTex(C,x.src.bh,full,mode):null;prepC(C,cv?CVS:full,mode,1,own);t.pass=tag;t.mode=mode;if(cv&&!C.zones.length){if(t.f===FRAME)continue;t.f=FRAME}
    if(lv&&x.src.bh!=null)shrink(C,x.src.bh,full,lv);
    paint(C,mode,t.fb,size);if(so)sortPic(t.tex,so.fb,size,node(x.src.ps)?.p.dir)}}
/* Delay for pictures. The last frames lie side by side in one large sheet, which goes around: the newest one takes the place of the oldest. It holds as many seconds as Time needs (PASTS), so a short delay keeps every pixel and a long one gets smaller frames. Up to 2 seconds it keeps 60 frames a second, beyond that 30 */
let PAST=new Map(),tileP=null;const PASTS=[.25,.5,1,2,5];
const dropPast=R=>{gl.deleteTexture(R.tex);gl.deleteFramebuffer(R.fb)};
function pastSheet(full,sec){const rate=sec>2?30:60,n=Math.ceil(sec*rate)+2,m=Math.min(VARY&&VARY.L[0].M.PAST!==PAST?3072:8192,gl.getParameter(gl.MAX_TEXTURE_SIZE)),F=cfmt();let s=Math.min(full,m);while(Math.floor(m/s)*Math.floor(m/2/s)<n)s--;
  for(gl.getError();;s=s>>1){const c=Math.min(n,Math.floor(m/s)),r=Math.ceil(n/c),tex=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,c*s,r*s,0,gl.RGBA,F.type,null);texSet(F.lin?gl.LINEAR:gl.NEAREST);
    const fb=gl.createFramebuffer();gl.bindFramebuffer(gl.FRAMEBUFFER,fb);gl.framebufferTexture2D(gl.FRAMEBUFFER,gl.COLOR_ATTACHMENT0,gl.TEXTURE_2D,tex,0);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT);const R={tex,fb,c,r,s,n,rate,sec,full,head:0,acc:0};if(!gl.getError()||s<64)return R;/* not enough memory */dropPast(R)}}
/* draws frame i of a sheet, or a whole picture, into frame j of another */
function tileTo(R,j,tex,A,i){tileP??=(()=>{const p=linkP('precision highp float;varying vec2 vUV;uniform sampler2D t;uniform vec4 a;uniform float s;void main(){gl_FragColor=texture2D(t,(a.zw+clamp(vUV,s,1.-s))/a.xy);}');return p&&{prog:p,a:gl.getAttribLocation(p,'p'),u:['t','a','s'].map(x=>gl.getUniformLocation(p,x))}})();if(!tileP)return;
  useP(tileP);gl.bindFramebuffer(gl.FRAMEBUFFER,R.fb);gl.viewport(j%R.c*R.s,Math.floor(j/R.c)*R.s,R.s,R.s);gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,tex);gl.uniform1i(tileP.u[0],0);if(A)gl.uniform4f(tileP.u[1],A.c,A.r,i%A.c,Math.floor(i/A.c));else gl.uniform4f(tileP.u[1],1,1,0,0);gl.uniform1f(tileP.u[2],A?.5/A.s:0);gl.drawArrays(gl.TRIANGLE_STRIP,0,4)}
/* what one sheet holds goes into another, which may have a different size */
function pastInto(Q,R){for(let j=0;j<Q.n;j++){const i=Math.round(j/Q.rate*R.rate);if(i<R.n)tileTo(Q,(Q.n-j)%Q.n,R.tex,R,(R.head-i+R.n)%R.n)}}
function pastTime(C,n,full,mode){if(!C.tm.length)return+n.p.time||0;const t=percTarget(16);let m=0;for(const P of C.tm){prepC(P,full,mode,1);paint(P,mode,t.fb,16);gl.readPixels(0,0,16,16,gl.RGBA,gl.UNSIGNED_BYTE,t.buf);for(let i=0;i<256;i++){const v=unpackF(t.buf.subarray(i*4,i*4+4));if(v>m)m=v}}return m}
function keepPast(x,C,full,mode){let R=PAST.get(x.key);if(R?.f===FRAME){R.ask=Math.max(R.ask,full);x.cur=R.tex;return}
  const n=node(x.src.dl);if(!n)return;const T=!R||!C.tm.length||FRAME%10===0?Math.max(pastTime(C,n,full,mode),C.tm.length?(R?.T||0)*.97:0):R.T,big=Math.max(full,R?.ask||0),sec=PASTS.find(s=>s>=T-1e-6)||5;
  /* more room at once, less only when it has been too much for a while */
  if(R&&(sec<R.sec||big<R.full))R.idle=(R.idle||0)+1;else if(R)R.idle=0;
  if(!R||sec>R.sec||big>R.full||R.idle>90){const Q=pastSheet(big,sec);if(R){pastInto(Q,R);dropPast(R)}Q.at=R?.at??lastT;R=Q;PAST.set(x.key,R)}
  R.T=T;R.f=FRAME;R.ask=full;x.cur=R.tex;const el=(lastT-R.at)/1000;R.at=lastT;if(paused&&R.on)return;
  /* a frame that comes a little early or late still counts as one */
  R.acc+=R.on?el*R.rate:0;const k=R.acc>.3&&R.acc<1.7?1:Math.max(0,Math.round(R.acc));R.acc-=k;R.on=1;prepC(C,full,mode,1);
  if(k>4){const t=ctex(x.key,full);paint(C,mode,t.fb,full);for(let i=0,m=Math.min(k,R.n);i<m;i++){R.head=(R.head+1)%R.n;tileTo(R,R.head,t.tex)}return}
  for(let i=0;i<Math.max(1,k);i++){if(k)R.head=(R.head+1)%R.n;paint(C,mode,R.fb,R.s,R.head%R.c*R.s,Math.floor(R.head/R.c)*R.s,R.s,R.s)}}
/* Sort. Every pixel gets a number of 32 bits, kept as the four parts of a color: where its stretch begins (10), its value (12) and its own place (10). Sorting a whole row by that number keeps each stretch where it is. It is a bitonic sort, three steps to a pass. A picture larger than 1024 is sorted in blocks of pixels, which keep their detail */
const SORTP={},SORTG=`precision highp float;varying vec2 vUV;uniform sampler2D t;uniform float n;uniform vec2 a,b,c;uniform vec3 d;/* d.z: how large the picture is. Alpha is read at the middle of one of its pixels */vec2 mid(vec2 p){return(floor(p*d.z)+.5)/d.z;}vec2 turn(vec2 p){p=d.x>.5?p.yx:p;if(d.y>.5){if(d.x>.5)p.y=1.-p.y;else p.x=1.-p.x;}return p;}vec4 at(float i){return i>=n?vec4(2.):texture2D(t,vec2((i+.5)/n,vUV.y));}\n`;
function sortPic(src,fb,full,dir){const N=Math.min(1024,full),F={type:gl.UNSIGNED_BYTE,lin:false},T=[ctex('rzsortA',N,F),ctex('rzsortB',N,F)],D=[dir==='up'||dir==='down'?1:0,dir==='left'||dir==='down'?1:0];let k=0;
  const go=(nm,body,tex,to,size,A)=>{let P=SORTP[nm];if(!P){const p=linkP(SORTG+body);if(!p)return;P=SORTP[nm]={prog:p,a:gl.getAttribLocation(p,'p'),u:Object.fromEntries(['t','s','n','a','b','c','d'].map(u=>[u,gl.getUniformLocation(p,u)]))}}
      useP(P);gl.bindFramebuffer(gl.FRAMEBUFFER,to);gl.viewport(0,0,size,size);tex.forEach((x,i)=>{gl.activeTexture(gl.TEXTURE0+i);gl.bindTexture(gl.TEXTURE_2D,x)});gl.uniform1i(P.u.t,0);gl.uniform1i(P.u.s,1);gl.uniform1f(P.u.n,N);gl.uniform3f(P.u.d,...D,full);['a','b','c'].forEach((u,i)=>gl.uniform2f(P.u[u],...(A?.[i]||[0,0])));gl.drawArrays(gl.TRIANGLE_STRIP,0,4)},
    step=(nm,body,A,more=[])=>{go(nm,body,[T[k].tex,...more],T[1-k].fb,N,A);k=1-k};
  /* how many sorted pixels lie in one piece up to here, looking four times as far back in every pass */
  go('mask','void main(){gl_FragColor=vec4(texture2D(t,mid(turn(vUV))).a>.002?1./255.:0.,0.,0.,1.);}',[src],T[0].fb,N);
  for(let w=1;w<N;w*=4)step('run','float at2(float i){if(i<0.)return 0.;vec4 q=texture2D(t,vec2((i+.5)/n,vUV.y))*255.;return floor(q.x+.5)+floor(q.y+.5)*256.;}void main(){float i=floor(vUV.x*n),l=at2(i);for(int j=1;j<4;j++)if(l>float(j)*a.x-.5)l+=at2(i-float(j)*a.x);gl_FragColor=vec4(mod(l,256.),floor(l/256.),0.,255.)/255.;}',[[w,0]]);
  step('key','uniform sampler2D s;void main(){float i=floor(vUV.x*n);vec4 q=floor(texture2D(t,vec2((i+.5)/n,vUV.y))*255.+.5);float m=q.x+q.y*256.,r=i-max(m-1.,0.),l=m<.5?4095.:floor(clamp((texture2D(s,mid(turn(vUV))).a*255.-1.)/254.,0.,1.)*4094.+.5);gl_FragColor=vec4(floor(r/4.),mod(r,4.)*64.+floor(l/64.),mod(l,64.)*4.+floor(i/256.),mod(i,256.))/255.;}',null,[src]);
  const L=[];for(let B=2;B<N*2;B*=2){L.push([1,B/2]);for(let h=B/4;h>=1;h/=2)L.push([0,h])}
  for(let i=0;i<L.length;i+=3)step('sort',`float mate(float i,vec2 s){float w=s.y*2.;return s.x>.5?2.*floor(i/w)*w+w-1.-i:mod(floor(i/s.y),2.)<.5?i+s.y:i-s.y;}
vec4 pick(float i,vec4 x,float j,vec4 y){bool more=dot(sign(x-y),vec4(8.,4.,2.,1.))>0.;return(i<j)==more?y:x;}
vec4 one(float i){float j=mate(i,a);return pick(i,at(i),j,at(j));}vec4 two(float i){if(b.y<.5)return one(i);float j=mate(i,b);return pick(i,one(i),j,one(j));}
/* a pixel that is not sorted stays */
void main(){float i=floor(vUV.x*n);gl_FragColor=at(i);vec4 q=floor(gl_FragColor*255.+.5);if(mod(q.y,64.)>62.5&&q.z>251.5)return;if(c.y<.5)gl_FragColor=two(i);else{float j=mate(i,c);gl_FragColor=pick(i,two(i),j,two(j));}}`,L.slice(i,i+3));
  go('look','uniform sampler2D s;void main(){vec2 p=d.x>.5?vUV.yx:vUV;if(d.y>.5)p.x=1.-p.x;float x=min(floor(p.x*n),n-1.);vec4 q=floor(texture2D(s,vec2((x+.5)/n,p.y))*255.+.5);p.x=(mod(q.z,4.)*256.+q.w+p.x*n-x)/n;gl_FragColor=vec4(texture2D(t,turn(p)).rgb,1.);}',[src,T[k].tex],fb,full)}
/* a wide blur has no fine detail, so it is worked out on a smaller picture: halved until it reaches 6 to 12 pixels. A size that varies over the picture stays at full size */
function blurLevel(C,full){const zs=C.bsize;if(!zs||zs.includes(null)||!cfmt().lin)return 0;let r=Math.min(...zs.map(z=>Math.abs(z.samp?sampled(...z.samp):+z.n.p[z.p.id])))*full,l=0;while(r>=12&&(full>>(l+1))>=32){r/=2;l++}return l}
function copyTo(fb,size,tex){cpyP=cpyP||linkP('precision highp float;varying vec2 vUV;uniform sampler2D t;void main(){gl_FragColor=texture2D(t,vUV);}');if(!cpyP)return;useP({prog:cpyP,a:gl.getAttribLocation(cpyP,'p')});
  gl.activeTexture(gl.TEXTURE0);gl.uniform1i(gl.getUniformLocation(cpyP,'t'),0);gl.viewport(0,0,size,size);gl.bindFramebuffer(gl.FRAMEBUFFER,fb);gl.bindTexture(gl.TEXTURE_2D,tex);gl.drawArrays(gl.TRIANGLE_STRIP,0,4)}
const blurSrc=(C,id)=>{const l=G.links.find(l=>l.to.n===id&&l.to.s==='color');const k=l&&l.from.n+'_'+l.from.s;return l&&C.smp.find(y=>y.key===k||y.key?.startsWith(k+'L')||y.key?.startsWith(k+'R'))};
/* a loop's picture can be halved straight from the loop, without copying it first */
function loopTex(C,id,full,mode){const y=blurSrc(C,id),Q=y&&CACHE.get(y.key),m=Q&&/^gl_FragColor=vec4\((?:\(uZI\w+>0\.5\?.*:)?texture2D\(uZ(\d+_\d+)([SE]),uv\)\.rgb\)?,1\.\);$/.exec(Q.body[Q.body.length-1]),z=m&&ZST.get(m[1]);
  if(!z||z.size!==full||!zfmt().lin||m[2]==='S'&&(zOld(z,m[1],mode)?z.frames===0:z.frames<=1))return null;y.cur=m[2]==='E'||zOld(z,m[1],mode)?z.tex[z.cur]:z.tex[1-z.cur];y.size=full;return y}
function shrink(C,id,full,lv){const src=blurSrc(C,id);if(!src)return;for(let i=1;i<=lv;i++){if(src.size<=full>>i)continue;const t=ctex('dn'+id+'_'+i,full>>i);copyTo(t.fb,full>>i,src.cur);src.cur=t.tex;src.size=full>>i}}
function fmtOk(type){const t=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,t);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,4,4,0,gl.RGBA,type,null);const f=gl.createFramebuffer();gl.bindFramebuffer(gl.FRAMEBUFFER,f);
    gl.framebufferTexture2D(gl.FRAMEBUFFER,gl.COLOR_ATTACHMENT0,gl.TEXTURE_2D,t,0);const ok=gl.checkFramebufferStatus(gl.FRAMEBUFFER)===gl.FRAMEBUFFER_COMPLETE;gl.bindFramebuffer(gl.FRAMEBUFFER,null);gl.deleteFramebuffer(f);gl.deleteTexture(t);return ok}
function zfmt(){if(ZF)return ZF;const f=gl.getExtension('OES_texture_float'),fl_=gl.getExtension('OES_texture_float_linear');gl.getExtension('WEBGL_color_buffer_float');if(f&&fmtOk(gl.FLOAT))return ZF={type:gl.FLOAT,lin:!!fl_,full:1};
  const h=gl.getExtension('OES_texture_half_float'),hl=gl.getExtension('OES_texture_half_float_linear');gl.getExtension('EXT_color_buffer_half_float');if(h&&fmtOk(h.HALF_FLOAT_OES))return ZF={type:h.HALF_FLOAT_OES,lin:!!hl,full:1};
  toast('This browser keeps Feedback Zone values with low precision (0 to 1 only)');return ZF={type:gl.UNSIGNED_BYTE,lin:true,full:0}}
const freeZ=z=>{z.tex.forEach(t=>gl.deleteTexture(t));z.fb.forEach(f=>gl.deleteFramebuffer(f))};
function freeC(k){const t=CT.get(k);if(t){gl.deleteTexture(t.tex);gl.deleteFramebuffer(t.fb);CT.delete(k)}}
function freeUnused(){for(const[k,z]of ZST){const[zid,it]=k.split('_'),S=node(+zid);if(S?.type!=='fstart'||!itemsOf(S).some(i=>i.id===+it)){freeZ(z);ZST.delete(k)}}
  for(const[k,R]of PAST)if(!CACHE.get(k)){dropPast(R);PAST.delete(k)}
  for(const k of[...CT.keys()])if(!CACHE.get(k.slice(0,k.lastIndexOf('@')).replace(/~.*/,'').replace(/^dn(\d+)_\d+$/,'bh$1')))freeC(k);
  for(const[M,...ty]of[[IMGT,'imgtex'],[CAMT,'camera'],[TXT,'text']])for(const[id,e]of M)if(!ty.includes(node(id)?.type)){gl.deleteTexture(e.tex);M.delete(id)}}
/* a different patch starts with empty loops and memories; undo keeps them */
function freshState(){PERC.clear();aiSweep(true);if(gl){PARTS.forEach(freePart);PARTS.clear()}if(gl){for(const[k,z]of ZST){freeZ(z);ZST.delete(k)}PAST.forEach(dropPast);PAST.clear()}}
/* blur copies: half float is twice as fast to read and far finer than the screen; loops keep full precision */
let CF=null;function cfmt(){if(CF)return CF;const h=gl.getExtension('OES_texture_half_float'),l=gl.getExtension('OES_texture_half_float_linear');gl.getExtension('EXT_color_buffer_half_float');return CF=h&&l&&fmtOk(h.HALF_FLOAT_OES)?{type:h.HALF_FLOAT_OES,lin:true}:zfmt()}
function zclear(z){z.fb.forEach(f=>{gl.bindFramebuffer(gl.FRAMEBUFFER,f);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT)});gl.bindFramebuffer(gl.FRAMEBUFFER,null);z.frames=0}
function zstate(key,size){let z=ZST.get(key);if(z&&z.size===size)return z;const old=z,F=zfmt();
  z={size,cur:old?old.cur:0,frames:0,rs:old?old.rs:0,tex:[],fb:[]};for(let i=0;i<2;i++){const t=target(size,F.type,F.lin);z.tex.push(t.tex);z.fb.push(t.fb)}
  zclear(z);
  if(old){for(let i=0;i<2;i++)copyTo(z.fb[i],size,old.tex[i]);if(cpyP)z.frames=old.frames;gl.bindFramebuffer(gl.FRAMEBUFFER,null);
    old.tex.forEach(t=>gl.deleteTexture(t));old.fb.forEach(f=>gl.deleteFramebuffer(f))}
  ZST.set(key,z);return z}
const IMGT=new Map();let defImg=null;
function imgTex(nid){const n=node(nid),src=(n?.url?webOf(n)?.img:n?.img)||null;let e=IMGT.get(nid);if(e&&e.src===src)return e.tex;if(!e){e={tex:gl.createTexture()};IMGT.set(nid,e)}e.src=src;
  const up=im=>{gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,true);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,im);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,false);
    texSet(gl.LINEAR)};
  if(n?.url){up(src||Object.assign(document.createElement('canvas'),{width:1,height:1}));return e.tex}
  if(!defImg){defImg=document.createElement('canvas');defImg.width=defImg.height=256;const x=defImg.getContext('2d');for(let i=0;i<256;i+=8)for(let j=0;j<256;j+=8){x.fillStyle=`hsl(${i*1.4},70%,${30+j/6+((i+j)/8%2)*8}%)`;x.fillRect(i,j,8,8)}}
  up(defImg);if(src){const im=new Image();im.onload=()=>{if(e.src===src){up(im);gl.bindTexture(gl.TEXTURE_2D,null)}};im.src=src}return e.tex}
/* Text: drawn large once, with smaller copies so it stays smooth at any size */
const TXT=new Map(),FONTS={sans:'Inter,system-ui,sans-serif',serif:'Georgia,"Times New Roman",serif',mono:'ui-monospace,Menlo,Consolas,monospace',impact:'Impact,"Arial Black",sans-serif'};
function txtTex(nid){const n=node(nid),p=n?.p||{},w=p.weight==='bold'?700:400,ok=document.fonts?.check?.(`${w} 20px Inter`)??true,key=[wordsOf(n),p.font,w,p.align,ok].join('|');let e=TXT.get(nid);if(e?.key===key)return e;
  const old=e?.tex,c=document.createElement('canvas'),x=c.getContext('2d'),L=(wordsOf(n)).split('\n'),max=Math.min(4096,gl.getParameter(gl.MAX_TEXTURE_SIZE)),face=px=>`${w} ${px}px ${FONTS[p.font]||FONTS.sans}`;x.font=face(100);
  const mw=Math.max(1,...L.map(s=>x.measureText(s).width))/100+0.6,mh=L.length*1.2+0.4,px=Math.min(320,max/mw,max/mh),pot=v=>Math.min(max,2**Math.ceil(Math.log2(Math.max(2,v))));
  c.width=pot(mw*px);c.height=pot(mh*px);x.fillStyle='#000';x.fillRect(0,0,c.width,c.height);x.fillStyle='#fff';x.font=face(px);x.textBaseline='middle';x.textAlign=p.align||'center';
  const X=c.width/2+(p.align==='left'?-1:p.align==='right'?1:0)*(mw-0.6)*px/2;L.forEach((s,i)=>x.fillText(s,X,c.height/2+(i-(L.length-1)/2)*1.2*px));
  e={key,tex:old||gl.createTexture(),w:px/c.width,h:px/c.height};TXT.set(nid,e);gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,true);gl.texImage2D(gl.TEXTURE_2D,0,gl.LUMINANCE,gl.LUMINANCE,gl.UNSIGNED_BYTE,c);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,false);gl.generateMipmap(gl.TEXTURE_2D);
  texSet(gl.LINEAR_MIPMAP_LINEAR,gl.LINEAR);return e}
let FRAME=0;const CAMT=new Map();
function specTex(nid){const e=SPEC.get(nid);if(!e)return blackTex();if(!e.tex||e.gl!==PC){zfmt();e.gl=PC;e.tex=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.LUMINANCE,512,1024,0,gl.LUMINANCE,gl.FLOAT,new Float32Array(512*1024));
    texSet(gl.LINEAR,gl.LINEAR,gl.REPEAT)}
  return e.tex}
/* new columns are added once per frame, before anything reads them */
function specFill(){for(const[id,e]of SPEC){if(node(id)?.type!=='s2i'){if(e.tex)gl.deleteTexture(e.tex);SPEC.delete(id);continue}if(!e.q.length)continue;gl.bindTexture(gl.TEXTURE_2D,specTex(id));for(const c of e.q){gl.texSubImage2D(gl.TEXTURE_2D,0,e.head,0,1,1024,gl.LUMINANCE,gl.FLOAT,c);e.head=(e.head+1)%512}e.q.length=0}}
let VOICES=[],VT_=null;
function buildVoices(){VOICES=[];const zs=[];for(const n of G.nodes)if(n.type==='i2s'&&!n.mute&&isDriven(n.id,'color')){const P=build(null,null,null,{snd:n.id});if(P){VOICES.push({n,P});zs.push(...P.zones,...ensC(P))}}return zs}
function runVoices(){if(!VOICES.length)return;if(!VT_||VT_.g!==PC){VT_=target(4,gl.UNSIGNED_BYTE);VT_.g=PC;gl.bindTexture(gl.TEXTURE_2D,VT_.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,1,1024,0,gl.RGBA,gl.UNSIGNED_BYTE,null);VT_.b=new Uint8Array(4096)}
  for(const{n,P}of VOICES){prepC(P,1024,'out');paint(P,'out',VT_.fb,1024,0,0,1);
    gl.readPixels(0,0,1,1024,gl.RGBA,gl.UNSIGNED_BYTE,VT_.b);const c=new Float32Array(1024),b=VT_.b;for(let i=0;i<1024;i++){const v=unpackF(b.subarray(i*4,i*4+4));c[i]=v>0?Math.min(v,1.5):0}n._c=c;inst.get(n.id)?.col?.(c.slice())}
  gl.bindFramebuffer(gl.FRAMEBUFFER,null)}
function camTex(nid){let e=CAMT.get(nid);if(!e){e={tex:gl.createTexture(),f:-1};CAMT.set(nid,e);gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,1,1,0,gl.RGBA,gl.UNSIGNED_BYTE,new Uint8Array([0,0,0,255]));
    texSet(gl.LINEAR)}
  if(e.f!==FRAME){e.f=FRAME;const C=CAMS.get(nid);if(C?.ok){gl.bindTexture(gl.TEXTURE_2D,e.tex);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,true);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,C.cv);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,false)}}
  return e.tex}
/* where an Oscillator is in its cycle, moved on once per frame by its frequency, so changing the frequency never jumps */
let PH=new Map();
function phaseOf(id,f){const t0=inst.get(id)?.t0||0;let h=PH.get(id);if(!h||h.t0!==t0||ATF<h.at)PH.set(id,h={t0,at:ATF,v:(f*(ATF-t0))%1});else if(h.at!==ATF){h.v=(h.v+f*(ATF-h.at))%1;h.at=ATF}return h.v}
function setUni(P,mode){gl.uniform1f(P.t,VT);if(P.dt)gl.uniform1f(P.dt,DT/DTDIV);if(P.px)gl.uniform1f(P.px,1/PXS);if(P.at)gl.uniform1f(P.at,ATF);if(P.ms)gl.uniform3f(P.ms,MOUSE.x,MOUSE.y,MOUSE.d);
  for(const x of P.uni){if(x.alive){gl.uniform1f(x.loc,x.alive.every(a=>sampled(...a)!==NIL)?1:0);continue}if(x.samp){const v=sampled(...x.samp);gl.uniform1f(x.loc,x.nil&&v===NIL?x.nil:v);continue}const v=x.n.p[x.p.id];if(x.p.col)gl.uniform3f(x.loc,...hex(v));else gl.uniform1f(x.loc,+v)}
  let u=1;for(const x of P.smp||[]){if(x.kind==='txw'||x.kind==='txh'){gl.activeTexture(gl.TEXTURE0+u);const e=txtTex(x.nid);gl.uniform1f(x.loc,x.kind==='txw'?e.w:e.h);continue}
    if(x.kind==='dla'||x.kind==='dls'||x.kind==='dlr'){const R=PAST.get(x.key);if(x.kind==='dla')gl.uniform4f(x.loc,R?.c||1,R?.r||1,R?.head||0,R?.n||2);else gl.uniform1f(x.loc,!R?0:x.kind==='dls'?.5/R.s:R.rate);continue}
    if(x.kind==='spech'){gl.uniform1f(x.loc,((SPEC.get(x.nid)?.head||0)+511.5)%512/512);continue}
    if(x.kind==='mdl'||x.kind==='spec'||x.kind==='img'||x.kind==='cache'||x.kind==='cam'||x.kind==='txt'||x.kind==='dots'||x.kind==='mem'){gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,x.kind==='mdl'?aiTex(x.nid,x.i):x.kind==='spec'?specTex(x.nid):x.kind==='img'?imgTex(x.nid):x.kind==='cam'?camTex(x.nid):x.kind==='txt'?txtTex(x.nid).tex:x.kind==='mem'?MEM?.get(x.key)?.[MEMC].tex||blackTex():x.kind==='dots'?PARTS.get(node(x.nid)?.pair)?.out?.tex||blackTex():x.cur||null);gl.uniform1i(x.loc,u);u++;continue}const z=ZST.get(x.key);
    if(x.kind==='val'){gl.uniform1f(x.loc,PERC.get(x.nid)?.vals[x.k]??0);continue}
    if(x.kind==='stop'){const S=node(x.nid)?.stops,s=S?.[Math.min(x.i,S.length-1)];if(s)gl.uniform4f(x.loc,...hex(s.c),s.p);continue}
    if(x.kind==='pi'){gl.uniform1f(x.loc,RUN.get(x.sid)?.i||0);continue}
    if(x.kind==='pv'){gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,RUN.get(x.sid)?.tex?.get(x.item)||null);gl.uniform1i(x.loc,u);u++;continue}
    if(x.kind==='rep'){gl.uniform1f(x.loc,REP?.get(x.nid)||0);continue}
    if(x.kind==='t0'){gl.uniform1f(x.loc,inst.get(x.nid)?.t0||0);continue}
    if(x.kind==='time'){gl.uniform1f(x.loc,inst.get(x.nid)?.at?.(ATF)??0);continue}
    if(x.kind==='phase'){gl.uniform1f(x.loc,phaseOf(x.nid,x.src.samp?sampled(...x.src.samp):+x.src.n.p[x.src.p.id]));continue}
    if(x.kind==='init'){gl.uniform1f(x.loc,!z||(zOld(z,x.key,mode)?z.frames===0:z.frames<=1)?1:0);continue}
    gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,z?(x.role==='E'||zOld(z,x.key,mode)?z.tex[z.cur]:z.tex[1-z.cur]):null);gl.uniform1i(x.loc,u);u++}
  gl.activeTexture(gl.TEXTURE0)}
function runZones(size){const by=new Map();for(const Z of zprogs){if(!by.has(Z.zid))by.set(Z.zid,[]);by.get(Z.zid).push(Z)}
  /* a reset clears every value first, so none starts from what another one held before */
  for(const Z of zprogs){const z=zstate(Z.key,FLAT.has(Z.key)?1:size),rs=ZRS.get(Z.zid)||0;if(z.rs!==rs){z.rs=rs;zclear(z)}}
  for(const[zid,L]of by){const S=node(zid),steps=Math.max(1,Math.min(32,Math.round(+(S&&S.p.steps)||1)));DTDIV=steps;
    ZRUN=zid;for(let i=0;i<steps;i++){/* the values of one step all look at the same copies */PASS++;STEP=true;for(const Z of L){const sz=FLAT.has(Z.key)?1:size,z=zstate(Z.key,sz),P=Z.P;prepC(P,sz,'state');
        paint(P,'state',z.fb[1-z.cur],sz)}STEP=false;
      for(const Z of L){const z=ZST.get(Z.key);z.cur=1-z.cur;z.frames++;z.ran=FRAME}}}
  ZRUN=null;DTDIV=1;gl.bindFramebuffer(gl.FRAMEBUFFER,null)}
function buildZones(seed){zprogs=[];const q=[...new Set(seed)],seen=new Set();
  while(q.length){const zid=q.shift();if(seen.has(zid))continue;seen.add(zid);const S=node(zid),E=S&&node(S.pair);if(!S||!E)continue;
    for(const it of itemsOf(S)){const ZP=build(null,null,{E,id:it.id,col:it.k==='col'});if(!ZP)continue;zprogs.push({key:zid+'_'+it.id,zid,P:ZP});q.push(...ensC(ZP),...ZP.zones)}}orderZones();flatZones()}
/* a zone that uses another one runs after it, so everything it reads is from this frame */
function orderZones(){const by=new Map(),out=[],seen=new Set(),uses=(P,o=new Set(),c=new Set())=>{P.zones.forEach(z=>o.add(z));for(const x of P.smp)if(x.kind==='cache'&&!c.has(x.key)){c.add(x.key);const C=CACHE.get(x.key);if(C)uses(C,o,c)}return o};
  for(const Z of zprogs)by.set(Z.zid,[...(by.get(Z.zid)||[]),Z]);const go=id=>{if(seen.has(id)||!by.has(id))return;seen.add(id);const L=by.get(id);for(const Z of L)uses(Z.P).forEach(go);out.push(...L)};[...by.keys()].forEach(go);zprogs=out}
/* which copy holds the value a zone started this step with. A zone that has already run this frame has moved on, so its older copy does */
let ZRUN=null;const zOld=(z,key,mode)=>mode==='state'&&(key.slice(0,key.indexOf('_'))===String(ZRUN)||z.ran!==FRAME);
/* does a shader's result change from pixel to pixel? Inside a Sample, uv is one fixed point. Reading a loop value at uv counts only if that value itself varies, so those are listed in `by` */
function readsUv(body,by){let here=true,back=[],on=false;for(let L of body){const m=/^vec2 (q\d+)=uv;uv=(vec2\(.*\);)$/.exec(L);if(m){L=m[2]}else L=L.replace(/;uv=q\d+;$/,';@');
    if(here){L=L.replace(/texture2D\(uZ(\d+_\d+)[SE],uv\)/g,(_,z)=>{by.add(z);return''});if(/\buv\b/.test(L))on=true}if(/\buPx\b/.test(L))on=true;
    if(m){back.push(here);here=false}else if(L.endsWith('@'))here=back.pop()??true}return on}
/* a loop value that is the same all over the picture (a smoothed number, a counter) needs one pixel, not a screenful */
let FLAT=new Set();
function flatZones(){const use=new Map();for(const Z of zprogs){const by=new Set();use.set(Z.key,{on:!readsUv(Z.P.body,by),by})}
  for(let ch=true;ch;){ch=false;for(const u of use.values())if(u.on&&[...u.by].some(z=>!use.get(z)?.on)){u.on=false;ch=true}}
  FLAT.clear();for(const[z,u]of use)if(u.on)FLAT.add(z)}
/* does anything that makes sound listen to this node? */
/* Number reads every repeat of a Repeat Zone that sends them all */
const shows=n=>(n.type==='number'?numIds(n):[]).some(s=>{const l=srcOf(n.id,s),E=l&&node(l.from.n);return!!l&&(wdIn(n.id,s)>0||E?.type==='rend'&&allOf(E,l.from.s))});
function audibles(){const memo=new Map();
  const audible=id=>{if(memo.has(id))return memo.get(id);memo.set(id,false);const n=node(id);if(!n)return false;const d=DEFS[n.type];let r=false;
    if(!d.glsl||(typeof d.hears==='function'?d.hears(n):d.hears)||zoned(n)||packed(n)||shows(n))r=true;
    else if(n.type==='gout')r=n.g!=null&&audible(n.g);
    else if(n.type==='fend'&&audible(n.pair))r=true;
    else if(d.build){if(n.type==='group'){const gi=G.nodes.find(x=>x.type==='gin'&&x.g===n.id);if(gi&&audible(gi.id))r=true}
      if(!r)r=G.links.some(l=>l.from.n===id&&audible(l.to.n))}
    memo.set(id,r);return r};return audible}
function findBridges(){const audible=audibles();
  const seen=new Set(),out=[];
  for(const l of G.links){const S=node(l.from.n);if(!S||DEFS[S.type].build&&!DEFS[S.type].pic||!DEFS[S.type].glsl||zoned(S))continue;const key=l.from.n+'.'+l.from.s,T=inst.get(l.to.n);if(seen.has(key)||!T||!(T.ins[l.to.s]||T.ap[l.to.s])||!audible(l.to.n))continue;seen.add(key);
    const P=build(null,{n:l.from.n,s:l.from.s});if(P)out.push({n:l.from.n,s:l.from.s,...P})}
  return out}
/* ---------- particles ----------
   Each dot is one pixel of two small textures: where it is and how it moves (uSt), and its age, random number and birthplace (uSd). One pass moves them all, one keeps the second texture, one works out color and size, and then they are drawn as points.
   To notice each other they are first drawn, blurry, into a 128 x 128 field of how many are nearby and which way those go, so the cost grows with their number and not with every pair */
let PARTS=new Map(),CP=null,BLK=null,MEM=null,MEMC=0;
const blackTex=()=>{if(BLK)return BLK;BLK=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,BLK);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,1,1,0,gl.RGBA,gl.UNSIGNED_BYTE,new Uint8Array(4));return BLK};
const freeT=t=>{if(t){gl.deleteTexture(t.tex);gl.deleteFramebuffer(t.fb)}},freePart=C=>{[...C.st||[],...C.sd||[],C.look,C.field,C.out,C.cell,...[...C.mem?.values()||[]].flat()].forEach(freeT);C.mem=null;C.cell=null;for(const b of[C.buf,C.back,C.net?.v,C.net?.i])if(b)gl.deleteBuffer(b);C.net=C.back=null;C.st=C.sd=C.look=C.field=C.out=C.buf=null};
function dotProgs(){if(CP)return CP;const vs=body=>shd(gl.VERTEX_SHADER,'attribute vec2 p;uniform sampler2D uSt,uLook;uniform float uS,uMin,uFace;uniform vec3 uIx;varying vec4 vC;varying vec2 vD;void main(){vec4 s=texture2D(uSt,p),l=texture2D(uLook,p);vD=uFace>.5&&length(s.zw)>1e-4?normalize(s.zw):vec2(1.,0.);gl_Position=vec4(s.xy*2.-1.,0.,1.);'+body+'}'),
    dot=vs('float z=l.a*uS*(uFace>-.5?1.42:1.);gl_PointSize=max(z,uMin);vC=vec4(l.rgb,min(1.,z*z/(uMin*uMin)));if(l.a<=0.)gl_Position=vec4(9.,9.,9.,1.);'),fld=vs('gl_PointSize=14.;vC=vec4(s.zw,1.,1.);'),cell=vs('float i=floor(p.y*uIx.x)*uIx.x+floor(p.x*uIx.x),j=mod(floor(i/uIx.y),16.);vec2 g=floor((s.xy+.5)/uS)*uIx.z+(uIx.z>1.5?vec2(mod(j,4.),floor(j*.25)):vec2(0.));gl_PointSize=1.;vC=vec4(p,l.a,1.);gl_Position=l.a>0.?vec4((g+.5)/uMin*2.-1.,0.,1.):vec4(9.);'),H='precision highp float;varying vec4 vC;varying vec2 vD;uniform float uLk;uniform sampler2D uPic;void main(){vec2 c=gl_PointCoord-.5;float d=length(c)*2.;if(d>1.)discard;';
  const mk=(v,b)=>{const g=linkP(H+b+'}',v),o={g};for(const u of['uSt','uLook','uS','uMin','uLk','uFace','uPic','uIx'])o[u]=gl.getUniformLocation(g,u);o.p=gl.getAttribLocation(g,'p');return o};
  return CP={dot:mk(dot,'if(uLk>1.5){vec2 q=vec2(c.x,-c.y)*1.42;q=vec2(dot(q,vD),dot(q,vec2(-vD.y,vD.x)))+.5;if(q!=clamp(q,0.,1.))discard;vec3 t=texture2D(uPic,q).rgb;float a=clamp(max(t.r,max(t.g,t.b)),0.,1.);gl_FragColor=vec4(t*vC.rgb,a)*vC.a;}else{float a=uLk>.5?smoothstep(1.,.8,d):(exp(-d*d*4.)-.018)*.9;gl_FragColor=vec4(vC.rgb*a*vC.a,a*vC.a);}'),fld:mk(fld,'float w=exp(-d*d*3.);gl_FragColor=vec4(vC.rgb*w,w);'),cell:mk(cell,'gl_FragColor=vC;')}}
/* dots in a grid drawn as threads, or as one surface with a picture stretched over it */
let NP=null;
function netProgs(){if(NP)return NP;const mk=(v,f,at,us)=>{const g=linkP('precision highp float;varying vec4 vC;varying vec3 vT;uniform sampler2D uPic;uniform float uHas;void main(){if(vT.z>.001)discard;'+f+'}',shd(gl.VERTEX_SHADER,'uniform sampler2D uSt,uLook;uniform float uS;uniform vec3 uG;uniform float uR;varying vec4 vC;varying vec3 vT;'+v)),o={g};for(const a of at)o[a]=gl.getAttribLocation(g,a);for(const u of us)o[u]=gl.getUniformLocation(g,u);return o},U=['uSt','uLook','uS','uG','uR','uPic','uHas'];
  return NP={lines:mk('attribute vec4 ab;attribute vec2 e;void main(){vec4 a=texture2D(uSt,ab.xy),b=texture2D(uSt,ab.zw),l=texture2D(uLook,e.y<.5?ab.xy:ab.zw);vec2 d=normalize(b.xy-a.xy+vec2(1e-6,0.));float w=max(l.a,1.6/uS);vec2 p=mix(a.xy,b.xy,e.y)+(vec2(-d.y,d.x)*e.x+d*(e.y*2.-1.)*.35)*w*.5;gl_Position=vec4(p*2.-1.,0.,1.);vC=vec4(l.rgb,min(1.,l.a*uS/1.6));vT=vec3(e.x,0.,max(a.x,b.x)>5.?1.:0.);}','float a=smoothstep(1.,.55,abs(vT.x))*vC.a;gl_FragColor=vec4(vC.rgb*a,a);',['ab','e'],U),
    surface:mk('attribute vec2 p;void main(){vec4 s=texture2D(uSt,p),l=texture2D(uLook,p);float i=floor(p.y*uG.z)*uG.z+floor(p.x*uG.z),r=floor((i+.5)/uG.x);gl_Position=vec4(s.xy*2.-1.,0.,1.);vC=vec4(l.rgb,1.);vT=vec3((i-r*uG.x)/max(uG.x-1.,1.),1.-r/max(uR-1.,1.),s.x>5.?1.:0.);}','vec3 t=uHas>.5?texture2D(uPic,vT.xy).rgb:vec3(1.);gl_FragColor=vec4(t*vC.rgb,1.);',['p'],U)}}
function drawNet(C,look,cols,rows,count,size){const S=C.S,threads=G.nodes.some(n=>n.type==='psprings'&&n.p.tie==='threads'&&C.P[0].body.join('').includes('u'+n.id+'_')),key=[look,cols,count,S,threads].join();
  if(C.net?.key!==key){for(const b of[C.net?.v,C.net?.i])if(b)gl.deleteBuffer(b);const at=i=>[(i%S+.5)/S,(Math.floor(i/S)+.5)/S];C.net={key};
    if(look==='surface'){const I=[];for(let i=0;i<count;i++){const c=i%cols;if(c===cols-1||i+cols+1>=count)continue;I.push(i,i+1,i+cols,i+1,i+cols+1,i+cols)}C.net.i=gl.createBuffer();gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,C.net.i);gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,new Uint16Array(I),gl.STATIC_DRAW);C.net.n=I.length}
    else{const D=[];const link=(i,j)=>{const a=at(i),b=at(j);for(const[x,y]of[[-1,0],[1,0],[-1,1],[1,0],[1,1],[-1,1]])D.push(...a,...b,x,y)};for(let i=0;i<count;i++){if(i+cols<count)link(i,i+cols);if(!threads&&i%cols<cols-1&&i+1<count)link(i,i+1)}C.net.v=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,C.net.v);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(D),gl.STATIC_DRAW);C.net.n=D.length/6}}
  const Q=netProgs()[look],bind=(u,t,l)=>{gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,t);gl.uniform1i(l,u)};gl.bindFramebuffer(gl.FRAMEBUFFER,C.out.fb);gl.viewport(0,0,size,size);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT);gl.useProgram(Q.g);
  bind(2,C.pic?C.pic.smp[0].cur:blackTex(),Q.uPic);bind(1,C.look.tex,Q.uLook);bind(0,C.st[C.cur].tex,Q.uSt);gl.uniform1f(Q.uS,size);gl.uniform3f(Q.uG,cols,count,S);gl.uniform1f(Q.uR,rows);gl.uniform1f(Q.uHas,C.pic?1:0);gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);
  if(look==='surface'){gl.bindBuffer(gl.ARRAY_BUFFER,C.buf);gl.enableVertexAttribArray(Q.p);gl.vertexAttribPointer(Q.p,2,gl.FLOAT,false,0,0);gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,C.net.i);gl.drawElements(gl.TRIANGLES,C.net.n,gl.UNSIGNED_SHORT,0)}
  else{gl.bindBuffer(gl.ARRAY_BUFFER,C.net.v);gl.enableVertexAttribArray(Q.ab);gl.vertexAttribPointer(Q.ab,4,gl.FLOAT,false,24,0);gl.enableVertexAttribArray(Q.e);gl.vertexAttribPointer(Q.e,2,gl.FLOAT,false,24,16);gl.drawArrays(gl.TRIANGLES,0,C.net.n);gl.disableVertexAttribArray(Q.ab);gl.disableVertexAttribArray(Q.e)}
  gl.disable(gl.BLEND)}
function buildParts(){const zs=[];for(const n of G.nodes){const E=n.type==='pstart'&&node(n.pair);if(!E||n.mute||E.mute||!G.links.some(l=>l.from.n===E.id))continue;const C=PARTS.get(n.id)||{};PARTS.set(n.id,C);C.P=['move','seed','look'].map(pass=>build(null,null,null,{part:n.id,pass}));C.M=new Map();for(let L=[...C.P];L.length;){const P=L.shift();for(const x of P?.smp||[])if(x.kind==='mem'&&!C.M.has(x.key)){const Q=build(null,null,null,{part:n.id,pass:'mem',mem:x.key});C.M.set(x.key,Q);L.push(Q)}}C.on=C.P.every(Boolean);
    for(const P of[...C.P,...C.M.values()])if(P){zs.push(...P.zones,...ensC(P));P.u={};for(const u of['uSt','uSd','uField','uGrid','uGc','uNew','uNorm','uG','uR','uH'])P.u[u]=gl.getUniformLocation(P.prog,u)}C.sees=[...C.P,...C.M.values()].some(P=>P?.body.join('').includes('uField'));C.steps=C.P[0]?.body.join('').match(/tie\(|uGrid/)?12:1;C.near=C.steps>1&&[...C.P,...C.M.values()].some(P=>P?.body.join('').includes('uGrid'));
    const l=(E.p.look==='picture'||E.p.look==='surface')&&G.links.find(l=>l.to.n===E.id&&l.to.s==='pic');C.pic=l?{smp:[{kind:'cache',key:l.from.n+'_'+l.from.s,src:{n:l.from.n,s:l.from.s}}]}:null;if(C.pic)zs.push(...ensC(C.pic))}
  for(const[id,C]of PARTS){const n=node(id),E=n&&node(n.pair);if(n?.type!=='pstart'){freePart(C);PARTS.delete(id)}else if(!E||n.mute||E.mute||!G.links.some(l=>l.from.n===E.id))C.on=false}return zs}
/* the widest dot. When Size differs from dot to dot, it is looked up twice a second */
function widest(C,E,S){const v=fixedNum(E,'size');if(isFinite(v))return v;if(C.fresh)C.wideAt=0;if(FRAME-(C.wideAt||-99)>=30&&!C.fresh){C.wideAt=FRAME;const a=new Float32Array(S*S*4);gl.bindFramebuffer(gl.FRAMEBUFFER,C.look.fb);gl.readPixels(0,0,S,S,gl.RGBA,gl.FLOAT,a);let m=0;for(let i=3;i<a.length;i+=4)if(a[i]>m)m=a[i];gl.bindFramebuffer(gl.FRAMEBUFFER,null);if(!gl.getError()&&m>0)C.wide=m}return C.wide||.012}
/* the place of every dot in the small textures */
function dotSpots(S){const a=new Float32Array(S*S*2),b=gl.createBuffer();for(let i=0;i<S*S;i++){a[i*2]=(i%S+.5)/S;a[i*2+1]=(Math.floor(i/S)+.5)/S}gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,a,gl.STATIC_DRAW);return b}
function runParts(size){const F=zfmt(),H=cfmt();if(!F.full)return;
  for(const[id,C]of PARTS){const n=node(id),E=n&&node(n.pair);if(!C.on||!E)continue;const fc=fixedNum(n,'count'),count=Math.max(1,Math.min(50000,Math.round(isFinite(fc)?fc:4000))),S=count<=1024?32:count<=4096?64:count<=16384?128:256,rs=ZRS.get('c'+id)||0,grid=n.p.layout==='grid',num=(k,f)=>{const v=fixedNum(n,k);return isFinite(v)?v:f},cols=grid?Math.max(1,Math.min(250,Math.round(num('cols',40)))):S,rows=Math.max(1,Math.ceil(count/cols)),gap=num('spread',1)/Math.max(1,(cols>1?cols:rows)-1),shape=[grid,cols,count].join();
    if(C.shape!==shape){C.shape=shape;if(C.back){gl.deleteBuffer(C.back);C.back=null}C.fresh=true}
    if(!C.st||C.S!==S){freePart(C);C.S=S;C.st=[target(S,F.type),target(S,F.type)];C.sd=[target(S,F.type),target(S,F.type)];C.look=target(S,H.type);C.field=target(128,H.type,true);C.cur=0;C.fresh=true;C.buf=dotSpots(S)}
    C.mem=C.mem||new Map();for(const[k,L]of C.mem)if(!C.M.has(k)){L.forEach(freeT);C.mem.delete(k)}for(const k of C.M.keys())if(!C.mem.has(k))C.mem.set(k,[target(S,F.type),target(S,F.type)]);MEM=C.mem;MEMC=C.mc=C.mc||0;
    if(C.rs!==rs){C.rs=rs;C.fresh=true}if(!C.out||C.out.size!==size){freeT(C.out);C.out=target(size,H.type,true)}
    const bind=(u,t,loc)=>{gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,t);gl.uniform1i(loc,u)},
      pass=(P,to)=>{prepC(P,512,'out');paint(P,'out',to.fb,512,0,0,S,S,()=>{
        bind(13,C.sd[C.cur].tex,P.u.uSd);bind(14,C.st[C.cur].tex,P.u.uSt);bind(15,C.field.tex,P.u.uField);if(P.u.uGrid&&C.cell){bind(12,C.cell.tex,P.u.uGrid);gl.uniform3f(P.u.uGc,cs,cn,wide)}gl.activeTexture(gl.TEXTURE0);gl.uniform1f(P.u.uNew,C.fresh?1:0);gl.uniform1f(P.u.uNorm,128*128/(count*40));gl.uniform3f(P.u.uG,cols,count,S);gl.uniform1f(P.u.uR,rows);gl.uniform1f(P.u.uH,gap)})},
      dots=(Q,to,lk,face)=>{gl.bindFramebuffer(gl.FRAMEBUFFER,to.fb);gl.viewport(0,0,to.size,to.size);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT);gl.useProgram(Q.g);bind(2,lk===2?C.pic.smp[0].cur:blackTex(),Q.uPic);bind(1,C.look.tex,Q.uLook);bind(0,C.st[C.cur].tex,Q.uSt);gl.uniform1f(Q.uS,to.size);gl.uniform1f(Q.uMin,1.5);gl.uniform1f(Q.uLk,lk);gl.uniform1f(Q.uFace,face);
        gl.bindBuffer(gl.ARRAY_BUFFER,C.buf);gl.enableVertexAttribArray(Q.p);gl.vertexAttribPointer(Q.p,2,gl.FLOAT,false,0,0);gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,lk?gl.ONE_MINUS_SRC_ALPHA:gl.ONE);gl.drawArrays(gl.POINTS,0,count);gl.disable(gl.BLEND)},Q=dotProgs(),
      /* the table of which dot is where. With one Size a square holds one dot, and the order turns around every step so each gets seen. With several sizes the squares are wider and hold sixteen; which of them a dot takes changes every step */
      mixed=C.near&&!isFinite(fixedNum(E,'size')),wide=C.near?Math.max(.003,Math.min(.5,widest(C,E,S))):0,cs=wide*(mixed?1:.7),cn=C.near?Math.ceil(2/cs)*(mixed?4:1):0,
      cells=i=>{if(C.cell?.size!==cn){freeT(C.cell);C.cell=target(cn,F.type)}if(!C.back){const a=new Float32Array(S*S*2);for(let j=0;j<count;j++){const q=count-1-j;a[j*2]=(q%S+.5)/S;a[j*2+1]=(Math.floor(q/S)+.5)/S}C.back=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,C.back);gl.bufferData(gl.ARRAY_BUFFER,a,gl.STATIC_DRAW)}
        gl.bindFramebuffer(gl.FRAMEBUFFER,C.cell.fb);gl.viewport(0,0,cn,cn);gl.clearColor(0,0,0,0);gl.clear(gl.COLOR_BUFFER_BIT);gl.useProgram(Q.cell.g);bind(1,C.look.tex,Q.cell.uLook);bind(0,C.st[C.cur].tex,Q.cell.uSt);gl.uniform1f(Q.cell.uS,cs);gl.uniform1f(Q.cell.uMin,cn);gl.uniform3f(Q.cell.uIx,S,16**(i%4),mixed?4:1);gl.bindBuffer(gl.ARRAY_BUFFER,i%2?C.back:C.buf);gl.enableVertexAttribArray(Q.cell.p);gl.vertexAttribPointer(Q.cell.p,2,gl.FLOAT,false,0,0);gl.drawArrays(gl.POINTS,0,count)};
    const reborn=isDriven(id,'life')||n.p.life>0||isDriven(E.id,'die')||E.p.die>.5;if(!paused||C.fresh){if(C.sees&&!C.fresh)dots(Q.fld,C.field,0,-1);DTDIV=C.steps;for(let i=0;i<C.steps;i++){if(C.near)cells(i);pass(C.P[0],C.st[1-C.cur]);pass(C.P[1],C.sd[1-C.cur]);/* memories move on once per frame; only when dots can be reborn they must follow every small step */
      if(C.M.size&&(!i||reborn)){DTDIV=reborn?C.steps:1;for(const[k,P]of C.M)if(P)pass(P,C.mem.get(k)[1-C.mc]);DTDIV=C.steps;C.mc=MEMC=1-C.mc}C.cur=1-C.cur;C.fresh=false}DTDIV=1}
    pass(C.P[2],C.look);if(C.pic)prepC(C.pic,E.p.look==='surface'?1024:256,'out');if(grid&&(E.p.look==='lines'||E.p.look==='surface')){drawNet(C,E.p.look,cols,rows,count,size);continue}const lk=C.pic&&E.p.look==='picture'?2:E.p.look==='solid'?1:0;dots(Q.dot,C.out,lk,lk===2?(E.p.face==='forward'?1:0):-1)}
  gl.bindFramebuffer(gl.FRAMEBUFFER,null)}
let REP=null; /* which repeat the number being read belongs to */
function runBridges(){const L=bridges.flatMap(B=>[inst.get(B.n),...CPS.get(B.n)||[]].filter(I=>I?.outs[B.s]?.offset).map(I=>({B,I}))).slice(0,4096);if(!L.length)return;const T=percTarget(64);
  L.forEach(({B,I},i)=>{REP=I.rep;prepC(B,64,'out');paint(B,'out',T.fb,64,i%64,i>>6,1,1)});REP=null;
  gl.bindFramebuffer(gl.FRAMEBUFFER,T.fb);gl.readPixels(0,0,64,Math.ceil(L.length/64),gl.RGBA,gl.UNSIGNED_BYTE,T.buf);gl.bindFramebuffer(gl.FRAMEBUFFER,null);
  L.forEach(({B,I},i)=>I.outs[B.s].offset.setTargetAtTime(unpackF(T.buf.subarray(i*4,i*4+4)),now(),0.015))}
function drawOut(P,size){if(!P.grid){prepC(P,size,'out');paint(P,'out',null,size);return}
    /* several pictures share the square, in rows from the top left. Places that are not in use are left out */
    const L=P.grid.filter(p=>p.reads.every(a=>sampled(...a)!==NIL)),n=Math.ceil(Math.sqrt(L.length)),c=Math.floor(size/n),g=L.length>1?Math.max(1,Math.round(size/256)):0,top=size-Math.floor((size-Math.ceil(L.length/n)*c)/2);
    gl.bindFramebuffer(gl.FRAMEBUFFER,null);gl.viewport(0,0,size,size);gl.clearColor(0,0,0,1);gl.clear(gl.COLOR_BUFFER_BIT);L.forEach((p,i)=>{prepC(p,c,'out');paint(p,'out',null,c,i%n*c+g,top-(Math.floor(i/n)+1)*c+g,c-2*g,c-2*g)})}
/* makes the shaders of these Image Outputs, and with all of everything else that looks at pictures */
function buildPics(outs,all){
  PGEN++;PASSES.clear();progs.clear();if(all){samps.forEach(S=>{try{S.an.disconnect()}catch(e){}});samps.clear();bridges=findBridges()}
    CACHE.clear();
    for(const o of outs){const l=linkTo(o.id,'color'),W=l&&!o.mute?pw(l):0;if(!W){const P=build(o);if(P)progs.set(o.id,P);continue}
      const L=Array.from({length:W},(_,k)=>{const P=build(null,null,null,{n:l.from.n,s:l.from.s,ln:k+1});if(P)P.reads=readsOf(l,k+1);return P}).filter(Boolean);if(L.length)progs.set(o.id,{...L[0],grid:L})}
    const PL=[...progs.values()].flatMap(P=>P.grid||[P]),B=all?bridges:[],cz=[...PL,...B].flatMap(ensC),pz=[...all?buildPerc():[],...buildParts(),...all?buildVoices():[]];
    buildZones([...PL.flatMap(P=>P.zones),...B.flatMap(B=>B.zones),...cz,...pz]);freeUnused();sweepProgs()}
function renderImages(){if(!gl||GLOST)return;const outs=G.nodes.filter(n=>n.type==='imgout');
  if(imgDirty){imgDirty=false;buildPics(outs,true)}
  FRAME++;/* copies at sizes no longer drawn */for(const[k,t]of CT)if(FRAME-t.used>3)freeC(k);CAMS.forEach(C=>{C.ok=camFrame(C)});const tn=performance.now();DT=Math.min(0.1,Math.max(0.001,(tn-lastT)/1000));lastT=tn;ATF=AT();if(!paused)VT+=DT;
  const bdc=$('#bd'),bgOn=ed.classList.contains('hasbg'),bw=ed.clientWidth,bh=ed.clientHeight;
  const BS=bgOn?Math.min(2048,Math.round(Math.max(bw,bh)*(devicePixelRatio||1))):512,sz=cv=>Math.max(512,Math.min(2048,cv?.width||0)),need=Math.max(BS,VOICES.length?1024:0,...outs.map(o=>sz(inst.get(o.id)?.cv)));
  const step=size=>{if(PARTS.size)runParts(size);if(zprogs.length&&(!paused||zprogs.some(Z=>{const z=ZST.get(Z.key);return z?z.rs!==(ZRS.get(Z.zid)||0):VARY})))runZones(size)},feel=()=>{if(!paused){runPerc();runVoices()}runBridges()};
  specFill();if(glc.width!==need){glc.width=glc.height=need}if(VARY)return varyDraw(need,step,feel);step(need);feel();
  if(bgOn&&(bdc.width!==bw||bdc.height!==bh)){bdc.width=bw;bdc.height=bh}

  const er=ed.getBoundingClientRect();
  for(const o of outs){const P=progs.get(o.id),cv=inst.get(o.id)?.cv;if(!P)continue;
    const el=els.get(o.id),r=el&&vis(o)&&!el.classList.contains('col')?el.getBoundingClientRect():null,seen=cv&&r&&r.right>er.left&&r.left<er.right&&r.bottom>er.top&&r.top<er.bottom;
    if(bgOn&&o.id===G.bg){drawOut(P,BS);const side=Math.max(bw,bh);bdc.getContext('2d').drawImage(glc,0,glc.height-BS,BS,BS,(bw-side)/2,(bh-side)/2,side,side);
      if(seen)cv.getContext('2d').drawImage(glc,0,glc.height-BS,BS,BS,0,0,cv.width,cv.height);continue}
    if(!seen)continue;
    const Z=sz(cv);drawOut(P,Z);cv.getContext('2d').drawImage(glc,0,glc.height-Z,Z,Z,0,0,cv.width,cv.height)}}
/* ---------- trying nodes on a wire ----------
   Variations with a wire selected: the same nine tiles, and each one has another node on that wire. For a picture, every tile is built once: its node is put on the wire, the shaders are made and kept (B), and the node is taken off again before anything is shown. For a sound, the node is on the wire for as long as its tile is heard. TRY: [name, menu entry, settings, inputs that get the wire as well, colors of a ramp] */
const TRYC=(op,b)=>['Math: '+capw(op),'Math',{type:'color',op,b,fac:facDef(op)}],TRYN=(op,b)=>['Math: '+capw(op)+(b==null?'':' '+b),'Math',{op,b:b??.5}],
  TRY={col:[['Blur','Blur',{size:.05,sizey:.05}],['Blur: across','Blur',{size:.12,sizey:0}],['Sharpen','Sharpen',{amount:3,size:.01}],['Sort: Right','Sort',{dir:'right'}],['Sort: Up','Sort',{dir:'up'}],['Pixel Sort','Pixel Sort',{}],['Pixel Sort: Up','Pixel Sort',{i1:'up'}],['Emboss','Emboss',{}],['Tile','Tile',{}],['Tile: across','Tile',{i2:6,i3:1}],['Mirror','Mirror',{}],['Mirror: both ways','Mirror',{i2:1,i3:1}],['Kaleidoscope','Kaleidoscope',{}],['Kaleidoscope: 12','Kaleidoscope',{i2:12,i3:15}],['Transform: closer','Transform',{i5:3,i7:3}],['Transform: turned','Transform',{i4:45}],['Transform: stretched','Transform',{i5:6}],
      ['Warp: Uphill','Warp',{i5:'Uphill',i3:.4},['i2']],['Warp: Around','Warp',{i5:'Around',i3:.4},['i2']],['Warp: By color','Warp',{i3:.3},['i2']],['Hue','Hue / Saturation / Value',{i1:.75}],['Hue: opposite','Hue / Saturation / Value',{i1:0}],['No color','Hue / Saturation / Value',{i2:0}],['More color','Hue / Saturation / Value',{i2:2}],['Color Ramp: Magma','Color Ramp',{},0,'Magma'],['Color Ramp: Rainbow','Color Ramp',{},0,'Rainbow'],['Color Ramp: Viridis','Color Ramp',{},0,'Viridis'],['Color Ramp: Cold to hot','Color Ramp',{},0,'Cold to hot'],['Color Match','Color Match',{i3:.6}],
      TRYC('difference','#ffffff'),TRYC('difference','#3060ff'),TRYC('multiply','#ff8040'),TRYC('color dodge','#808080'),TRYC('color burn','#808080'),TRYC('overlay','#ff2080')],
    flt:[TRYN('multiply',2),TRYN('multiply',4),TRYN('multiply',.5),TRYN('multiply',-1),TRYN('add',.5),TRYN('subtract',.5),TRYN('power',2),TRYN('power',.5),TRYN('modulo',.5),TRYN('greater than',.5),TRYN('minimum',.5),TRYN('maximum',.5),TRYN('sine'),TRYN('fraction'),TRYN('absolute'),['Map Range: turned around','Map Range',{i4:1,i5:0}]],
    num:[TRYN('multiply',.5),TRYN('multiply',.75),TRYN('multiply',1.25),TRYN('multiply',1.5),TRYN('multiply',2),TRYN('multiply',3),TRYN('multiply',4),['Smooth','Smooth',{}],['Smooth: slow','Smooth',{i2:1}],['Delay','Delay',{time:.25}]],
    sig:[['Filter: Lowpass','Filter',{type:'lowpass',cutoff:700,q:2}],['Filter: Highpass','Filter',{type:'highpass',cutoff:1200}],['Filter: Bandpass','Filter',{type:'bandpass',cutoff:900,q:4}],['Filter: Notch','Filter',{type:'notch',cutoff:900,q:1}],['Echo','Echo',{i3:.6,i4:.5}],['Echo: short','Echo',{i2:.03,i3:.8,i4:.5}],['Echo: long','Echo',{i2:.6,i3:.6,i4:.5}],['Reverb','Reverb',{mix:.5}],['Reverb: huge','Reverb',{size:7,mix:.7}],['Chorus','Chorus',{}],['Chorus: deep','Chorus',{i2:3,i3:.008,i4:.6}],['Distortion: Soft clip','Distortion',{i3:8,i5:.5}],['Distortion: Wavefold','Distortion',{i2:'Wavefold',i3:6,i5:.4}],['Distortion: Tube','Distortion',{i2:'Tube',i3:10,i5:.5}],['Compressor','Compressor',{}]],
    vec:[['Follow','Follow',{}],['Follow: swirl','Follow',{swirl:1.5}],['Follow: away','Follow',{speed:-.6}],['Crowd','Crowd',{}],['Crowd: together','Crowd',{avoid:-1,copy:1}],['Wander','Wander',{}],['Wander: wild','Wander',{str:2.5,scale:12}],['Push: down','Push',{y:-1}],['Push: up','Push',{y:.8}],['Push: sideways','Push',{x:1,y:0}],['Collide','Collide',{with:'dots'}]]};
const builtNow=()=>({progs,CACHE,PASSES,FLAT,zprogs}),useBuilt=B=>{({progs,CACHE,PASSES,FLAT,zprogs}=B)};
/* puts one of them on the wire. Gives its id, or null when it doesn't fit there */
function tryPut(c,l){const[,en,p,also,ramp]=c,e=ENTRIES.find(e=>e.l===en),A=node(l.from.n),B=node(l.to.n),x=A.x+els.get(A.id).offsetWidth+ROOM,y=(A.y+B.y)/2;let n;
  if(e.tpl){const g=tplOf(e.tpl),t=g.nodes.find(n=>n.g==null&&n.type==='group');t.p={...t.p,...p};n=node(pasteGraph(g,x,y)[0])}else n=addNode(e.t,{...e.p,...p},x,y);
  if(ramp){n.stops=rampSet(ramp);rebuildNode(n);rerender(n)}
  const q=insertPlan(n.id,l);if(!q)return null;rmLink(l);const ok=addTyped(l.from,{n:n.id,s:q.i});for(const s of also||[])addTyped(l.from,{n:n.id,s});return ok&&addTyped({n:n.id,s:q.o},l.to)?n.id:null}
/* takes it off again: the nodes and wires are the very same as before */
function tryOff(){const K=VARY.keep,had=new Set(K.nodes);for(const l of[...G.links])if(!K.links.includes(l))rmLink(l);for(const n of[...G.nodes])if(!had.has(n)){const I=inst.get(n.id);if(I)killInst(I);inst.delete(n.id);els.get(n.id)?.remove();els.delete(n.id);SEL.delete(n.id)}
  const back=K.links.filter(l=>!G.links.includes(l));G.nodes=[...K.nodes];G.links=[...K.links];back.forEach(l=>wire(l,true));G.nid=K.nid;G.lid=K.lid;
  /* a Math after the wire can have turned to colors */for(const n of G.nodes)if(JSON.stringify(n.p)!==K.p.get(n)){n.p=JSON.parse(K.p.get(n));rebuildNode(n)}refresh()}
function tryBuild(v){const V=VARY,was=builtNow(),live=memsNow(),dirty=imgDirty;let ok=false;try{if(tryPut(v.c,V.wire)!=null){refresh();useBuilt({progs:new Map(),CACHE:new Map(),PASSES:new Map(),FLAT:new Set(),zprogs:[]});useMems(v.M);buildPics([node(V.out)],false);ok=progs.has(V.out);
    if(ok)v.B={...builtNow(),nodes:G.nodes,links:G.links,I:new Map(G.nodes.filter(n=>!V.keep.nodes.includes(n)).map(n=>[n.id,inst.get(n.id)]))}}}finally{useBuilt(was);useMems(live);tryOff();imgDirty=dirty}return ok}
function tryNext(){const V=VARY;if(!V.pile.length){V.pile=[...V.all];for(let i=V.pile.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[V.pile[i],V.pile[j]]=[V.pile[j],V.pile[i]]}}
  /* not twice the same node on the screen, unless there is nothing else */const on=new Set(V.L.map(v=>v.c?.[1])),names=new Set(V.L.map(v=>v.c?.[0])),i=[V.pile.findIndex(c=>!on.has(c[1])),V.pile.findIndex(c=>!names.has(c[0]))].find(i=>i>=0);return i==null?null:V.pile.splice(i,1)[0]}
function trySet(j,c){const V=VARY,cell=V.cells[j],old=V.L[j];if(old)dropMems(old.M);V.L[j]=c?{c,M:newMems(),vals:[],at:0,n:0}:{off:1,M:newMems(),vals:[]};cell.classList.toggle('off',!c);cell.classList.toggle('wait',!V.snd);cell.lastChild.textContent=c?c[0]:'';cell.setAttribute('aria-label',c?c[0]:'');const x=cell.firstChild;x.getContext('2d').clearRect(0,0,x.width,x.height)}
function tryFill(){const V=VARY;varyHear(0);for(let j=1;j<9;j++){if(V.L[j])dropMems(V.L[j].M);V.L[j]=undefined}V.L=V.L.map(v=>v||{M:newMems(),vals:[],off:1});V.tries=0;V.lv=Math.max(0,V.lv-1);V.slow=0;for(let j=1;j<9;j++)trySet(j,tryNext())}
/* after a few frames: a picture that shows nothing, or no difference, makes way for another node */
function tryJudge(j){const V=VARY,v=V.L[j],look=c=>{const g=V.tiny.getContext('2d',{willReadFrequently:true});g.drawImage(c,0,0,32,32);return g.getImageData(0,0,32,32).data},a=look(V.cells[0].firstChild).slice(),b=look(V.cells[j].firstChild);let d=0,flat=0,was=0;for(let i=0;i<a.length;i++){d+=Math.abs(a[i]-b[i]);flat=Math.max(flat,Math.abs(b[i]-b[i%4]));was=Math.max(was,Math.abs(a[i]-a[i%4]))}
  if((d/3072<.8||flat<6&&was>=6)&&V.tries<24){V.tries++;const c=tryNext();if(c)return trySet(j,c)}V.cells[j].classList.remove('wait')}
function tryOpen(l){const S=srcOf(l.to.n,l.to.s)||l,k=sdesc(l.from.n,l.from.s,'o').k,snd0=isSound(S.from.n,S.from.s),pics=G.nodes.filter(n=>n.type==='imgout'&&progs.has(n.id)&&(n.id===l.to.n||reaches(l.to.n,null,'imgout'))),o=pics.find(n=>n.id===l.to.n)||pics.find(n=>n.id===G.bg)||pics.find(vis)||pics[0],snd=snd0||!o&&(l.to.n!=null&&(node(l.to.n).type==='output'||reaches(l.to.n,null,'output'))),
    all=k==='vec'?TRY.vec:snd0?TRY.sig:k==='col'?TRY.col:snd?TRY.num:picNum(S)?[...TRY.flt,...TRY.col]:TRY.flt;
  if(k==='menu'||k==='trig'||!snd&&!o)return toast('Nothing to see or hear after this wire yet');
  const was={vals:[],M:memsNow(),at:0};varyShell({T:[],was,out:snd?null:o.id,snd,wire:l,all,pile:[],tiny:Object.assign(document.createElement('canvas'),{width:32,height:32}),keep:{nodes:G.nodes,links:G.links,nid:G.nid,lid:G.lid}});VARY.keep.nodes=[...G.nodes];VARY.keep.links=[...G.links];VARY.keep.p=new Map(G.nodes.map(n=>[n,JSON.stringify(n.p)]));tryFill()}
function tryPick(j){const V=VARY,v=V.L[j],l=V.wire;if(!j)return tryFill();if(!v?.c)return;varyClose(false);pushUndo();const id=tryPut(v.c,l);if(id==null)return undo();refresh();makeRoom([id],l.from.n,l.to.n);bridgeKinds(id);selL=null;SEL.clear();SEL.add(id);paintSel();drawWires();commit()}
/* a sound: the node of the tile that is heard sits on the wire */
function tryHear(j){const V=VARY;if(!V.snd||V.on===j)return;if(V.on)tryOff();V.on=0;if(j&&V.L[j].c){if(tryPut(V.L[j].c,V.wire)==null)tryOff();else{refresh();V.on=j}}}
/* ---------- Variations ----------
   Nine versions of the patch at once: the patch as it is in the middle, and eight with some of their numbers and colors moved. All nine share the same nodes and shaders. For each one its values are put in, its picture is drawn, and its own memories (loops, particles, delays, copies) are used. L: the versions, the middle one first. T: the settings that may change. hear: the version whose values the sound uses */
let VARY=null;
const memsNow=()=>({ZST,PAST,PARTS,PH,CT}),useMems=M=>{({ZST,PAST,PARTS,PH,CT}=M)},newMems=()=>({ZST:new Map(),PAST:new Map(),PARTS:new Map(),PH:new Map(),CT:new Map()});
function dropMems(M){const was=memsNow();useMems(M);if(gl&&!GLOST){ZST.forEach(freeZ);PAST.forEach(dropPast);PARTS.forEach(freePart);for(const k of[...CT.keys()])freeC(k)}useMems(was)}
/* a new version goes on from what the one in the middle has drawn, so a loop that grew from the mouse isn't empty */
function memsFrom(A,size){for(const[k,a]of A.ZST){const z=zstate(k,FLAT.has(k)?1:Math.min(size,a.size));for(let i=0;i<2;i++)copyTo(z.fb[i],z.size,a.tex[i]);z.cur=a.cur;z.frames=a.frames;z.rs=a.rs;z.ran=a.ran}
  for(const[k,a]of A.PAST){const R=pastSheet(Math.min(size,a.s),a.sec);pastInto(R,a);PAST.set(k,Object.assign(R,{at:a.at,on:a.on,T:a.T,ask:size}))}
  for(const[k,a]of A.PH)PH.set(k,{...a});
  for(const[id,a]of A.PARTS){const D=PARTS.get(id)||{};PARTS.set(id,D);if(!a.st||a.fresh)continue;const F=zfmt(),twin=(L,s=a.S)=>L.map(t=>{const u=target(s,F.type);copyTo(u.fb,s,t.tex);return u});D.S=a.S;D.shape=a.shape;D.rs=a.rs;D.cur=a.cur;D.mc=a.mc;D.wide=a.wide;D.fresh=false;D.st=twin(a.st);D.sd=twin(a.sd);D.look=target(a.S,cfmt().type);copyTo(D.look.fb,a.S,a.look.tex);D.field=target(128,cfmt().type,true);copyTo(D.field.fb,128,a.field.tex);
    D.mem=new Map([...a.mem||[]].map(([k,L])=>[k,twin(L)]));D.buf=dotSpots(a.S)}
  gl.bindFramebuffer(gl.FRAMEBUFFER,null)}
/* the settings that reach this picture as plain numbers or colors, or that the sound comes from. Menus, wires, text, files and how loud the speakers are stay */
function varySlots(out){const T=[],by=new Map(),mine=n=>{if(!SEL.size)return true;for(let m=n;m;m=node(m.g))if(SEL.has(m.id))return true;return false},
    add=(n,p,k)=>{if(!n||!p||p.sel||n.type==='output'||!mine(n))return;const id=n.id+'.'+p.id,t=by.get(id);if(t){t[k]=1;return}const v=n.p[p.id];if(p.col?!/^#/.test(v):!isFinite(v))return;const o={n,p,get:()=>n.p[p.id],set:v=>{n.p[p.id]=v},[k]:1};by.set(id,o);T.push(o)},
    ramp=(id,i)=>{const n=node(id),s=n?.stops?.[i],k=id+'.stop'+i;if(!s||by.has(k)||!mine(n))return;const o={n,ramp:1,p:{id:'stop'+i,label:'Color '+(i+1),col:true},get:()=>n.stops[i].c,set:v=>{n.stops[i].c=v},pic:1};by.set(k,o);T.push(o)};
  const seen=new Set(),q=[...out?.grid||[out]];while(q.length){const P=q.pop();if(!P||seen.has(P))continue;seen.add(P);for(const x of P.uni||[])if(x.p&&!x.samp&&!x.alive)add(x.n,x.p,'pic');
    for(const x of P.smp||[]){if(x.kind==='cache')q.push(CACHE.get(x.key));else if(x.kind==='stop')(node(x.nid)?.stops||[]).forEach((_,i)=>ramp(x.nid,i));else if(x.kind==='phase'&&!x.src.samp)add(x.src.n,x.src.p,'pic');else if(x.kind==='dots'){const C=PARTS.get(node(x.nid)?.pair);if(C)q.push(...C.P,...C.M.values(),C.pic)}}
    for(const z of P.zones||[])for(const Z of zprogs)if(Z.zid===z)q.push(Z.P);q.push(...P.tm||[],...P.first||[],...P.next||[],...(P.more||[]).flat())}
  for(const n of G.nodes)if(DEFS[n.type].build&&!n.mute&&reaches(n.id,null,'output'))for(const p of paramsOf(n))if(!p.sel&&!p.col&&!p.int&&!isDriven(n.id,p.id)&&shown(n,p))add(n,p,'snd');
  return T}
/* moves a value by g (about -2 to 2) times s. A small number moves a little and a large one more, so each stays in the range it was used in */
function nudge(p,v,g,s){if(!s)return v;if(p.col){const[r,b,c]=hex(v),mx=Math.max(r,b,c),mn=Math.min(r,b,c),d=mx-mn,l=(mx+mn)/2,sat=d?d/(1-Math.abs(2*l-1)||1):0;let h=d?(mx===r?((b-c)/d+6)%6:mx===b?(c-r)/d+2:(r-b)/d+4)/6:Math.abs(g*7.3)%1;h=(h+g*s*.35+1)%1;const S=clamp(sat+(sat<.05?.5:.2)*Math.abs(g)*s*(sat>.7?-1:1),0,1),L=clamp(l+(l>.5?-1:1)*Math.abs(g)*s*.12,0,1),
      a=S*Math.min(L,1-L),f=k=>{const j=(k+h*12)%12;return Math.round(255*(L-a*Math.max(-1,Math.min(j-3,9-j,1)))).toString(16).padStart(2,'0')};return'#'+f(0)+f(8)+f(4)}
  v=+v;const inside=v>=p.min&&v<=p.max;let w;if(!inside||p.sym||p.max-p.min>1e3&&!p.log&&!(p.curve>1))w=v*(1+.8*g*s)+(v?0:g*s*.12);else{const t=toT(p,v),z=p.log?0:toT(p,clamp(0,p.min,p.max));w=toV(p,t+g*s*(.05+.6*Math.min(p.log?.3:Math.abs(t-z),.4)))}
  if(inside)w=clamp(w,p.min,p.max);if(p.int){w=Math.round(w);if(w===Math.round(v))w=clamp(v+Math.sign(g),p.min,p.max)}return w}
const gauss=()=>{const r=Math.sqrt(-2*Math.log(1-Math.random()))*Math.cos(2*Math.PI*Math.random());return clamp(Math.abs(r)<.35?Math.sign(r||1)*.35:r,-2,2)};
function varyNew(){const V=VARY,k=new Map();for(const w of['pic','snd']){const I=V.T.map((t,i)=>t[w]?i:-1).filter(i=>i>=0);for(let i=I.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[I[i],I[j]]=[I[j],I[i]]}I.slice(0,clamp(Math.ceil(I.length*.35),2,10)).forEach(i=>k.set(i,gauss()))}return{g:k,vals:null,M:newMems(),at:0}}
function varyMix(){const V=VARY,m=V.L[0].vals;for(const v of V.L.slice(1))v.vals=m.map((x,i)=>v.g.has(i)?nudge(V.T[i].p,x,v.g.get(i),V.s):x);V.L.forEach((v,j)=>{const c=V.cells[j];c.title=j?V.T.map((t,i)=>v.vals[i]===m[i]?'':ttl(t.n)+' '+t.p.label+' '+(t.p.col?v.vals[i]:fmt(v.vals[i],t.p.u))).filter(Boolean).join('\n'):''});varyHear(V.hear)}
const varyPut=v=>VARY.T.forEach((t,i)=>t.set(v.vals[i]));
function varyHear(j){const V=VARY,v=V.L[j];V.hear=V.wire&&!V.snd?0:j;V.cells.forEach((c,i)=>c.classList.toggle('on',i===j));if(V.wire)return tryHear(j);varyPut(v);varySnd(v.vals)}
/* puts values in as if their sliders were dragged there */
const varySnd=vals=>VARY.T.forEach((t,i)=>{const I=t.snd&&inst.get(t.n.id);if(I)setP(t.n,I,t.p,vals[i])});
function varyFill(){const V=VARY;for(const v of V.L.slice(1))dropMems(v.M);V.L.length=1;for(let i=0;i<8;i++)V.L.push(varyNew());V.cells.forEach(c=>{const x=c.firstChild;x.getContext('2d').clearRect(0,0,x.width,x.height)});V.lv=Math.max(0,V.lv-1);V.slow=0;varyMix()}
/* the memories of a version that is left behind go, except the ones the patch came with */
const varyLeave=v=>{if(v.M!==VARY.was.M)dropMems(v.M)};
function varyPick(j){const V=VARY,v=V.L[j];if(V.wire)return tryPick(j);if(j){V.back.push(V.L[0].vals);varyLeave(V.L[0]);V.L[0]=v;V.L[j]={M:newMems()};useMems(v.M);v.M.PAST.forEach(R=>{R.full=0})}V.hear=0;V.hold=true;varyFill();V.cells[0].animate?.([{transform:'scale(.92)'},{transform:'none'}],{duration:160,easing:'ease-out'})}
function varyBack(){const V=VARY;if(!V.back.length)return;const vals=V.back.pop();varyLeave(V.L[0]);V.L[0]=V.back.length?{vals,M:newMems()}:V.was;useMems(V.L[0].M);V.hear=0;varyFill()}
function varyOpen(){if(VARY)return;if(LOOK)closeLook();if(imgDirty)renderImages();const w=selL!=null&&G.links.find(l=>l.id===selL);if(w)return tryOpen(w);const outs=G.nodes.filter(n=>n.type==='imgout'&&progs.has(n.id)),o=outs.find(n=>n.id===G.bg)||outs.find(n=>SEL.has(n.id))||outs.find(vis)||outs[0],T=varySlots(progs.get(o?.id));if(!T.length)return toast('There are no numbers or colors here to change');
  varyShell({T,was:{vals:T.map(t=>t.get()),M:memsNow(),at:0},out:T.some(t=>t.pic)?o.id:null});varyFill()}
function varyShell(more){const el=$('#vary');el.hidden=false;el.classList.toggle('try',!!more.wire);el.setAttribute('aria-label',more.wire?'Try nodes':'Variations');const box=el.querySelector('.vg');box.innerHTML='<button type="button" class="vt"><canvas></canvas><span></span></button>'.repeat(9);const B=[...box.children],cells=[4,0,1,2,3,5,6,7,8].map(i=>B[i]);cells.forEach((c,i)=>{c.dataset.i=i;c.setAttribute('aria-label',i?'Variation '+i:'Current version')});cells[0].classList.add('mid');
  VARY={...more,L:[more.was],cells,s:.5,lv:0,slow:0,next:1,hear:0,back:[],an:null,focus:document.activeElement};if(VARY.out==null){VARY.an=ctx.createAnalyser();VARY.an.fftSize=1024;master.connect(VARY.an)}varyBar();cells[0].focus({preventScroll:true})}
function varyClose(keep){const V=VARY;if(!V)return;if(V.on)tryOff();const v=V.L[0],end=keep?v:V.was,changed=keep&&v!==V.was;V.T.forEach((t,i)=>t.set(V.was.vals[i]));if(changed)pushUndo();
  if(keep!==null){V.T.forEach((t,i)=>t.set(end.vals[i]));varySnd(end.vals)}
  const all=new Set([V.was.M,...V.L.map(v=>v.M)]);all.delete(end.M);useMems(end.M);all.forEach(dropMems);if(V.an)try{master.disconnect(V.an)}catch(e){}
  VARY=null;$('#vary').hidden=true;$('#vary .vg').innerHTML='';imgDirty=true;if(keep===null)return;commit();
  if(changed){for(const t of V.T){if(t.ramp)RAMPS.get(t.n.id)?.();else if(t.p.col){const c=els.get(t.n.id)?.querySelector(`input[data-c="${t.p.id}"]`);if(c)c.value=t.get()}else showP(t.n,t.p)}refresh();commit()}V.focus?.focus?.({preventScroll:true})}
const varyBar=()=>{const f=$('#vary .fld');f.querySelector('b').style.width=VARY.s*100+'%';f.querySelector('em').textContent=Math.round(VARY.s*100)+'%';f.setAttribute('aria-valuenow',Math.round(VARY.s*100))};
/* When nine take too long they get smaller first, and then take turns. The one in the middle and the one that is heard are drawn every time */
const VLV=[[512,8],[384,8],[256,8],[256,4],[256,2]];
function varyDraw(need,step,feel){const V=VARY,P=V.out!=null&&progs.get(V.out),ms=(lastT-(V.t||lastT));V.t=lastT;if(ms>0&&ms<250){V.slow=V.slow*.95+(ms>30?1:0)*.05;if(V.slow>.6&&V.lv<VLV.length-1){V.lv++;V.slow=0}}
  if(!P){feel();const c=V.cells[V.hear].firstChild;varyWave(c);return}
  const[px,n]=VLV[V.lv],css=Math.ceil(V.cells[0].clientWidth*(devicePixelRatio||1)),Z=Math.max(64,Math.min(px,Math.ceil(css/32)*32)),dt0=DT,live=V.L[0].M,todo=new Set([0,V.hear]);for(let i=0;i<n;i++){todo.add(V.next);V.next=V.next%8+1}
  let judge=0;const base=V.wire&&{...builtNow(),nodes:G.nodes,links:G.links};
  for(const i of todo){const v=V.L[i],W=i?v.B:null;if(V.wire&&i&&!W)continue;useMems(v.M);varyPut(v);if(W){useBuilt(W);G.nodes=W.nodes;G.links=W.links;W.I.forEach((I,k)=>inst.set(k,I));if(!v.at)memsFrom(live,px)}else if(i){if(!v.at)memsFrom(live,px);/* the same particle programs, with dots of their own */for(const[id,C]of live.PARTS){const D=PARTS.get(id)||{};PARTS.set(id,D);for(const k of['P','M','on','sees','steps','near','pic'])D[k]=C[k]}for(const[id,D]of PARTS)if(!live.PARTS.has(id)){freePart(D);PARTS.delete(id)}for(const[k,t]of CT)if(FRAME-t.used>30)freeC(k)}
    DT=v.at?Math.min(.1,Math.max(.001,(lastT-v.at)/1000)):dt0;v.at=lastT;step(i?px:need);if(i===V.hear)feel();drawOut(W?progs.get(V.out):P,Z);const c=V.cells[i].firstChild;if(c.width!==Z)c.width=c.height=Z;c.getContext('2d').drawImage(glc,0,glc.height-Z,Z,Z,0,0,Z,Z);if(W){useBuilt(base);G.nodes=base.nodes;G.links=base.links;W.I.forEach((_,k)=>inst.delete(k));if(++v.n===8)judge=i}}
  if(judge)tryJudge(judge);DT=dt0;useMems(live);varyPut(V.L[V.hear]);if(V.wire){const i=V.L.findIndex(v=>v.c&&!v.B);if(i>0&&!tryBuild(V.L[i]))trySet(i,V.tries++<24?tryNext():null)}}
/* a patch without a picture shows the sound that is heard */
function varyWave(c){const W=Math.max(64,Math.round(c.clientWidth*dpr)),g=c.getContext('2d'),b=new Float32Array(1024);if(c.width!==W)c.width=c.height=W;VARY.an.getFloatTimeDomainData(b);let z=0;while(z<500&&!(b[z]<=0&&b[z+1]>0))z++;if(z===500)z=0;g.clearRect(0,0,W,W);g.beginPath();for(let i=0;i<512;i++)g.lineTo(i/511*W,W/2-clamp(b[z+i],-1,1)*W*.42);g.strokeStyle='#6fd3a8';g.lineWidth=2*dpr;g.stroke()}
{const el=$('#vary'),f=el.querySelector('.fld'),cell=e=>{const c=e.target.closest?.('.vt');return c?+c.dataset.i:-1},set=s=>{VARY.s=clamp(s,0,1);varyBar();varyMix()};
  el.addEventListener('pointerover',e=>{const i=cell(e);if(VARY&&!VARY.hold&&i!==VARY.hear)varyHear(Math.max(0,i))});el.addEventListener('pointermove',e=>{if(!VARY?.hold||Math.abs(e.movementX)+Math.abs(e.movementY)<2)return;VARY.hold=false;const i=Math.max(0,cell(e));if(i!==VARY.hear)varyHear(i)});el.addEventListener('focusin',e=>{const i=cell(e);if(VARY&&i>=0&&e.target.matches(':focus-visible'))varyHear(i)});
  el.addEventListener('click',e=>{const i=cell(e),b=e.target.closest('[data-v]')?.dataset.v;if(b==='keep'||b==='cancel')return varyClose(b==='keep');if(i<0&&!b)return;varyPick(Math.max(0,i));/* after a click, Enter keeps */if(e.detail&&VARY)VARY.cells[0].focus({preventScroll:true})});
  f.addEventListener('pointerdown',e=>{if(e.button)return;e.preventDefault();f.focus();f.setPointerCapture(e.pointerId);const x0=e.clientX,s0=VARY.s,w=f.clientWidth,mv=ev=>set(s0+(ev.clientX-x0)/w*(ev.shiftKey?.1:1)),up=()=>{f.removeEventListener('pointermove',mv);f.removeEventListener('pointerup',up);f.removeEventListener('pointercancel',up)};f.addEventListener('pointermove',mv);f.addEventListener('pointerup',up);f.addEventListener('pointercancel',up)});
  addEventListener('keydown',e=>{const V=VARY;if(!V)return;const k=e.key.toLowerCase(),mod=e.metaKey||e.ctrlKey,a=document.activeElement;if(!mod&&k===' '&&!a?.closest('#vary button:focus-visible')){e.preventDefault();a?.blur?.();return}e.stopImmediatePropagation();if(k==='tab')return;
    const at=[...el.querySelectorAll('.vt')],i=at.indexOf(a),d={arrowleft:-1,arrowright:1,arrowup:-3,arrowdown:3}[k];
    if(mod){if(k==='z'){e.preventDefault();varyBack()}else if(k==='s'||k==='o')e.preventDefault();return}
    if(a===f&&d){e.preventDefault();set(VARY.s+(d===1||d===-3?.05:-.05))}else if(d&&i>=0){e.preventDefault();at[clamp(i+d,0,8)].focus({focusVisible:true})}
    else if(k==='r'){for(const v of V.L.slice(1)){v.M.PAST.forEach(dropPast);v.M.PAST.clear()}resetTime()}else if(k==='escape'||k==='v'){e.preventDefault();varyClose(false)}else if(k==='enter'&&!(a?.matches('#vary button:focus-visible')&&+a.dataset.i!==0)){e.preventDefault();varyClose(true)}},true);
  for(const t of['copy','cut','paste'])addEventListener(t,e=>{if(VARY)e.stopImmediatePropagation()},true)}
let lastErr='';const guard=f=>{try{f()}catch(e){if(String(e)!==lastErr){lastErr=String(e);console.error(e)}}};
(function loop(){requestAnimationFrame(loop);guard(()=>inst.forEach(I=>I.draw?.()));guard(renderImages)})();
```
