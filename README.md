# slitscan

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. Its behaviour is measured rather
> than asserted: an offline harness drives the plugin's own class in a headless GL context
> and checks each claim against a model of its own. A knife-thin scan leaves every pixel
> holding the frame the slit crossed it in, for all six scan shapes, with none wrong out
> of 921 600. A still picture comes through a whole pass bit for bit. Every corridor,
> tunnel and stretch pixel shows the artwork from the moment the dolly's own law says,
> within its derived bound (worst 0.77 of it). 14 negative controls and 29 one-character
> mutants prove the checks can fail. In Resolume on macOS it's only been driven through Arena's
> REST API: v0.1.1 loads in Arena 7.29, and its seven presets are listed, recalled exactly and
> drawn there as stills on a test picture, never watched moving. On Windows v0.1.0 loads and
> renders in **Resolume Arena** on software rendering, with every control as declared; v0.1.1
> on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 7 presets exactly; the gate passed 9 checks and failed none (1 skipped). The full rundown is under [Status](#status).

Slit-scan and strip photography, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue: the phone filter that stretches your face, Trumbull's Stargate corridor
from *2001*, the *Doctor Who* title tunnel and the *Star Trek* warp stretch, all from
whatever clip you put through it.

![Four frames of the same blue and gold clip. Top left, a corridor of light runs to a vanishing point in the middle, walls, floor and ceiling. Top right, a square tunnel. Bottom left, the clip smeared into a long bright wedge from the left. Bottom right, the clip half rewritten, with a thin white line where the slit is.](docs/hero.png)

<sub>Rendered by `sxtest`, the offline harness, not captured from Resolume. Resolume's
bundled `IntoTheGlow_02`, 1.67 s in at 60 fps. Clockwise from top left: Corridor with
Walls on Four, Tunnel with a Square outline, Scan sweeping Down in 1.05 s, and Stretch
with the settings under [Stretch](#stretch-knoll).</sub>

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/slitscan/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`slitscan-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/slitscan/releases/download/v0.1.0/slitscan-0.1.0-macos-universal.dmg) | 223 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`slitscan-macos-universal.zip`](https://github.com/stoatworks-labs/slitscan/releases/latest/download/slitscan-macos-universal.zip) | 182 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`slitscan-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/slitscan/releases/download/v0.1.0/slitscan-0.1.0-windows-x86_64-setup.exe) | 227 KB |
| x64 · .zip archive | [`slitscan-windows-x86_64.zip`](https://github.com/stoatworks-labs/slitscan/releases/latest/download/slitscan-windows-x86_64.zip) | 119 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/slitscan/releases](https://github.com/stoatworks-labs/slitscan/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Slitscan: the 2001 Stargate and the phone filter, from any clip, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=uUYth8S6Hvk)

## The one idea

**A slit-scan picture is one long exposure, taken while something moves.**

The shutter stays open and a slit decides which bit of the film can see out. Then
something moves: the slit, the camera, or the artwork behind the slit. Each point of the
film is only exposed while the slit lies over it, so each point records a different
moment of the move. Time turns into space, and nobody had to warp anything.

That's the whole trick, and the plugin does the arithmetic of it. For every pixel it
works out when it was exposed and what it could see at that moment.

There are two ways round, and the video that started this
([ShiveringCactus, *VFX History: Slit Scan*](https://www.youtube.com/watch?v=qKOAOzVHvFQ))
covers both:

- **The slit at the film** (strip photography). The scene stays put and a slit sweeps
  across the film in front of it. Each line of the picture is a different instant. That's
  the phone filter, the focal-plane shutter and the rolling shutter.
- **The slit at the subject** (slit-scan proper). A slit sits in front of backlit artwork,
  a camera dollies towards it with the shutter open, and the artwork slides along behind
  it. As the camera closes in, the slit's image sweeps outwards across the film, so each
  point of the picture is a different distance from the camera: a different depth. The
  artwork lands on the walls of a corridor in perfect perspective, because perspective is
  what a camera at that distance does. Douglas Trumbull built a machine to do this for
  *2001*. The plugin does it once a frame.

## The modes

### Scan (the phone filter)

A slit sweeps the frame Down, Up, Right, Left, Clockwise (a hand from twelve o'clock) or
Outward (a ring from the centre), once every Scan Time or in step with Resolume's beat.
Behind it the picture is whatever the slit saw on its way past; ahead of it is the live
clip, the last pass or black. Give the slit some width and each pixel averages the frames
it was under the slit for, in linear light, as film would.

What falls out:

- **A still picture passes through unchanged.** Nothing moved, so there's nothing for the
  slit to record.
- **Things moving sideways lean.** That's the rolling-shutter lean: v/s pixels per row,
  for something moving at v under a slit moving at s.
- **Things moving with the slit stretch, and against it shrink.** A face drifting down
  with a Down scan is recorded h·s/(s − v) tall, which is why the filter makes chins
  three feet long.

### Corridor (Trumbull)

One, two or four straight slits, a camera dollying from Depth times its closest distance
down to its closest, and the clip sliding along behind the slits as it goes. A pixel at a
given distance from the vanishing point was exposed at the one moment the slit's image
passed it, so:

- **The walls are in perfect perspective.** The artwork's rows run to the vanishing point,
  and nothing was drawn to make them.
- **The far end glows.** With Dolly on Constant Speed the slit's image crawls while the
  camera is far away and races once it's close, so the far end of the corridor gets the
  most light, as Trumbull's did. Even Exposure closes in geometrically instead and lights
  every depth the same.
- **The walls stream past.** Flow moves where the artwork starts from one frame to the
  next, so the corridor flies by. It runs in beats or bars if you'd like the Stargate to
  keep time.

### Tunnel (Lodge)

The slit is an outline (circle, square, diamond or hexagon) instead of a pair of lines,
which is how Bernard Lodge built the *Doctor Who* titles. Every ring of the tunnel is the
outline's shape. Lines in the artwork that run the way it travels shear into diagonals
down the tunnel walls, as his did.

### Stretch (Knoll)

Here the clip is the subject rather than the backing. A strip of light sweeps across it
while the camera dollies in, so whatever gets lit late is drawn large and whatever got lit
early sits small, towards the vanishing point. That's John Knoll's warp stretch for *The
Next Generation*. A wide strip smears each column out along its ray.

The defaults are set up for the corridor, and on them Stretch is a dim wedge (which is
what the physics gives you). For the warp, set Dolly to **Even Exposure**, Depth to about
6 (0.28 on the slider), Exposure to about +1.6 stops (0.7) and Centre X to 0.2.

## Controls

| Group | |
| --- | --- |
| **Camera** | Mode (Scan, Corridor, Tunnel, Stretch). |
| **Scan** | Direction (Down, Up, Right, Left, Clockwise, Outward), Scan Time (one pass, 0.25–30 s), Scan Sync (Free, Beat, Bar, 2 Bars, 4 Bars), Ahead (Live, Last Pass, Black: what you see where the slit hasn't been yet), Repeat (Loop, Once), Restart (start a pass now, or on the next boundary when synced), Slit Line (how bright the slit's line is drawn). |
| **Slit** | Walls (Two, One, Four), Outline (Circle, Square, Diamond, Hexagon), Gap (the unexposed hole round the vanishing point), Slit Height (how tall the slit is, which sets how steeply the walls' edges run in), Slit Width (0 is knife-thin), Depth (the camera's farthest distance over its closest, 1.5–200), Dolly (Constant Speed, Even Exposure), Exposure (−4 to +4 stops), Roll (0–360°), Centre X, Centre Y (the vanishing point, or the centre of a Clockwise or Outward scan). |
| **Artwork** | Travel (how far the artwork slides during one exposure, 0.05–8 clip widths), Art Angle (which way it slides, 0–360°), Flow (−2 to +2 clip widths a second, beat or bar), Flow Sync (Free, Beat, Bar), Wrap (Mirror, Repeat). |
| **Output** | Mix. |

Not every control acts in every mode:

- **Scan** reads the Scan group, Slit Width (a share of the pass), Mix, and Centre X and Y
  for a Clockwise or Outward scan.
- **Corridor** and **Tunnel** read the Slit and Artwork groups, except that Walls and
  Slit Height are Corridor's and Outline is Tunnel's.
- **Stretch** reads Slit Width (the strip of light, as a share of the clip), Depth, Dolly,
  Exposure, Roll, Centre X and Y, and Mix. The clip is the subject, so the Artwork group
  has nothing to move.

The defaults are a Stargate: Corridor with two walls, a camera that starts 60 times
further away than it ends, at constant speed, a slit a fiftieth as wide as it is far off
the axis, and the clip sliding one width per exposure and flowing a quarter of a width a
second.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel)
has seven presets for SW Slitscan. Slitscan has no Preset control, so all seven are
Arena-only:

- **Stargate**: the defaults. Corridor, two walls, Constant Speed from 60 times the
  closest distance, the clip flowing a quarter of a width a second. Pick it to get back
  to the out-of-the-box look.
- **Four-Wall Rush**: Corridor with walls, floor and ceiling meeting edge to edge (Slit
  Height 1), a smaller hole (Gap 0.02), Depth 120 on Even Exposure, +0.6 stops, two clip
  widths of Travel and Flow at half a width a second: a brighter, faster corridor all round.
- **Time Tunnel**: Tunnel with a Circle outline, Gap 0.02, Even Exposure, +1 stop, a wider
  slit (0.05), half a width of Travel with Art Angle at 90°, and Flow at half a width a
  second.
- **Hex Tunnel Slow**: Tunnel with a Hexagon outline, Depth 20 on Constant Speed, 0.3
  widths of Travel, Flow at a tenth of a width a second and Wrap on Repeat: a slow
  hexagonal tunnel.
- **Warp Stretch**: Stretch on Even Exposure with a strip of light 0.1 wide, at Depth 60
  and 0 stops; Flow stands still. It leaves Centre X where you have it. For the warp under
  [Stretch](#stretch-knoll), set Centre X to 0.2, Depth to about 6 and Exposure to about
  +1.6 stops after recalling it.
- **Phone Time-Warp**: Scan coming Down in four seconds, a nearly knife-thin slit (0.005),
  Live ahead of it and Repeat on Once: one take of the phone filter, then it holds.
- **Clock-Hand Scan**: Scan sweeping Clockwise every two seconds with the last pass ahead
  of the hand, looping, Slit Line 0.4.

The two Scan presets only show anything on a clip that moves: on a still picture Scan hands
the picture back unchanged. `presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Slitscan, it writes them
into `Documents/Resolume Arena/Presets/Video Effects/SW Slitscan/` (Avenue's own folders in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing.
No preset touches Centre X or Centre Y (that's your framing), Mix, Scan Sync, Flow Sync or
Arena's Opacity. Slitscan only replaces a preset it wrote and you haven't changed: edit one
and yours stays, delete one and it stays gone. Delete the `SW Slitscan` folder to get them
all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1.** v0.1.0 was the first release. v0.1.1 adds the presets above, and:

- Keyed clips with soft edges no longer go dark at the edges in Corridor, Tunnel and
  Stretch: a half-transparent edge now gives half the light of its colour (it gave about a
  ninth).
- In Scan, a keyed clip no longer glows where the slit has partly exposed it, or under the
  slit's line.
- It leaves Resolume's drawing state as it found it after it loads, after every frame and
  when it is removed. Before, it could leave the host's own program, textures, read
  framebuffer and vertex array changed.
- Changing Wrap no longer reallocates the artwork buffer, which was a hitch at 4K (about
  88 MB, allocated and cleared mid-show).
- It picks up Resolume's clock reliably even when Resolume draws the same frame several
  times (for its preview, its output and its thumbnails). Before, if those repeat draws came
  late in the frame, it never worked out whether Resolume counts in seconds or milliseconds
  and stayed on its own clock for good.
- The log folder is made without a shell, and works when the path has a quote in it (an
  apostrophe in your home folder's name used to mean no log).

Measured offline on one Mac, run in Resolume Arena on Windows (v0.1.0), and driven through
Arena's REST API on a Mac (v0.1.1). There's a
[user guide](https://stoatworks-labs.com/software/slitscan/guide/).

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST API.
It loads, and every one of the seven presets is listed under SW Slitscan and recalls exactly
the values `presets/arena.json` asks for, read back through the API. Each was drawn there as a
still on a test picture; none was watched moving, so the fixes above are proven by the
harness, not in Resolume.

### Measured offline, on macOS

`tools/verify.sh` passes on this machine (Apple Silicon, macOS 26) against a fresh
universal Release build. It runs every picture check at **two rasters**, 1280×720 and
320×180, and again on **Apple's software renderer** at 320×180. What it establishes:

| check | result |
| --- | --- |
| `--still` | a still picture through a whole pass, all six directions, knife-thin and 0.02 wide: **0 bytes** differ, both rasters |
| `--timecode` | a card that is a different flat value every frame: after a knife-thin pass, **0 of 921 600** pixels hold the wrong frame in each straight direction at 1280×720 (Clockwise and Outward: 0 wrong, with 225 and 108 too near a frame boundary to call); a slit 0.1 wide gives each pixel the linear-light mean of the frames it was under for, worst 0.57 of its bound; Ahead's Live, Last Pass and Black ahead of a half-done pass, 0 pixels wrong |
| `--skew` | a bar crossing at 8 px a frame under 16 rows a frame leans 0.49 px a row (v/s = 0.5); a bar moving with the slit at half its speed is recorded 160 rows (h·s/(s − v) = 160), and against it 48 (53.3, and the frame schedule says 48) |
| `--turns` | the scan's coordinate in all six directions against `atan2` and `hypot` in double: worst 1.8e-7, 0.18 of its bound (the clockwise angle is a polynomial good to 2e-8 rad) |
| `--sync` | free passes take Scan Time; synced passes are the bar's own fraction at 1/4, 1, 2 and 4 bars; each frame's travel starts where the last ended; Once holds, and Restart restarts at once when free and on the next bar when synced: **0 problems** in 900 frames each |
| `--perspective` | Corridor on a coordinate card, one, two and four walls, both dolly laws: every wall pixel shows the artwork at the moment the dolly's forward law (solved independently by bisection) puts the slit's image there, worst **0.77** of its bound; every pixel off the walls is black |
| `--exposure` | flat white artwork: a knife-thin slit's light against the dwell in closed form, worst 0.00 of its bound (Constant Speed from 1.70 at the far end to 0.05 at the near; Even Exposure 1.000 everywhere); a slit 0.2 wide against its exposure window, worst 0.15 |
| `--tunnel` | circle, square, diamond and hexagon, rolled 30°, artwork travelling at 30°: every level set of the time map is the outline's shape, worst **0.77** of its bound |
| `--stretch` | knife-thin, rolled 45° and off centre, and Even Exposure solved in 16 pieces: every lit pixel shows the card point the strip lit, at its place over the camera's distance then, worst 0.46 of its bound; a strip 0.2 wide against a brute-force sum, worst 0.36 |
| `--flow` | Flow per second, beat and bar, and across ten frames of Scan in the middle: the artwork has moved what the clock says, worst 0.57 of its bound |
| `--clock` | a host clock 499 217 238 ms into its session renders the same take as one starting at 0: Scan to the bit, Corridor within 1e-5 (the artwork's start reaches the GPU as a float) |
| `--resize` | the raster drops from 960×540 to 320×180 half way through a pass: **0** pixels hold the wrong frame afterwards |
| `--state` | the host's GL state comes back, in all four modes, across a resize; from v0.1.1 also a host with its own bindings (textures on units 0 to 3, a program, a vertex array, an array buffer, separate draw and read framebuffers, pixel alignment and a blend equation) gets all of them back from InitGL, six draws with a resize, and DeInitGL: 16 checks. v0.1.0 left the program, two texture units, the read framebuffer and, from InitGL, the vertex array and array buffer changed |
| `--alpha` | from v0.1.1: a clip of white at alpha 0.5 lights Corridor's and Tunnel's walls with half the light of opaque white, worst **0.0000** off (v0.1.0: 0.39 off, about a ninth of the light); in Scan, with a wide slit over a clip flashing between transparent and opaque, and under Slit Line over white at alpha 0.5, no pixel has more colour than alpha (v0.1.0: up to 0.24 over) |
| `--hostclock` | from v0.1.1: no clock unit declared, each instant drawn three times with the repeats up to 0.6 ms and up to 15.5 ms into the frame, from Resolume's milliseconds 499 217 238 in and from seconds at 0: the unit is voted by frame 4, no frame moves the slit more than one frame's travel, and no repeat moves it at all. v0.1.0 never voted with late repeats |
| `--realloc` | from v0.1.1: 12 frames each changing Wrap, Mode, Slit Width and Direction allocate **0** buffers (v0.1.0: 7); Corridor turned from Mirror to Repeat mid-take draws what Repeat from the start draws |
| `--diag` | from v0.1.1: the first constructor takes 37 µs and makes no folder; InitGL makes the log folder through a path with a quote and a space in it (v0.1.0 made none) |
| Repeated draws | from v0.1.1: 90 frames drawn three times each at one host time are byte for byte the take drawn once, in Scan (free, and synced to the bar), Corridor (free, and Flow Sync on Beat), Tunnel and Stretch |
| `--negative` | **14** deliberately wrong models, **14** caught |
| mutation | **29** one-character mutants of the shipped GLSL and C++, **29** caught |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| `tools/sweep.py` | all **25** controls measurably change the picture |
| shaders | all 6 compile through `glslc`, not only through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Slitscan` / `SX01` / `effect` and renders 120 frames through `plugMain` |

Each bound is worked out from what can legitimately move a pixel: half-float rounding,
the mip level the artwork is read at, and the 8-bit weights of the texture filter. Pixels
whose filter reaches the edge of the artwork are left out rather than given a looser bound.

On Apple's software renderer the frame values come back up to two float bits off the
card's, because its bilinear filter is a hair off at a texel centre and its half-float
film holds more than half a float. Frame checks allow 2⁻²⁰ for that, a thousandth of the
gap between any two frames.

### In Resolume Arena, on Windows

v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 7 presets exactly; the gate passed 9 checks and failed none (1 skipped).

For v0.1.0, the fleet's Arena gate (`arena/` in plugin-bench) ran the release workflow's own
Windows build in **Resolume Arena 7.27.1** on win-lab, a Windows VM with no GPU (Mesa's
llvmpipe), twice. Both times the DLL loads and registers as `SW Slitscan`, `SX01`, an effect; all 31 controls (Arena's
Opacity and the plugin's 30) arrive with the names, order, types, ranges and defaults declared;
it renders; and Arena's log stays clean: **9 passed, 0 failed, 1 skipped**.

Against Arena's still test picture, with Flow at 0 so the rig stands still, 17 of the plugin's
controls measurably changed the frame, including every control that acts in Corridor, Tunnel
and Stretch. Scan's Direction, Ahead, Repeat and Slit Line came out inconclusive. Scan hands a
still picture back unchanged, which is the point, and the gate reads a frame identical to its
input as Arena's habit of leaving an effect out of a thumbnail. Read straight off Arena's REST
API instead, Ahead on Live gave the still back to the pixel bar the slit's own row, Ahead on
Black blacked out everything the slit hadn't reached and shrank as the slit came down, Right
moved the black to the side, and Slit Line drew its line. Scan Time, Scan Sync and Flow Sync
only set a pace, which stills can't measure; Restart is a button. Software rendering says
nothing about a GPU, or about speed.

### Cost

Render cost, GPU time by `GL_TIME_ELAPSED`, median of 120 frames after a warm-up, on a
GPU shared with other work, so the small numbers wobble from run to run: at the defaults,
**0.06 ms** at 720p, **0.28 ms** at 1080p and, measured again for v0.1.1, **1.3 ms** at 4K.
The heaviest case tried, Corridor with four walls and a slit 0.3 wide, is **0.27** and
**0.76 ms**, and **3.9 ms** at 4K for v0.1.1. Tunnel and Stretch with a wide slit come
between (up to 2.1 ms at 4K), and Scan is the cheapest (1.0 ms at 4K for v0.1.1). The 720p
and 1080p figures are v0.1.0's. macOS figures only.

GPU memory at 4K: Scan's film is **133 MB**, allocated the first time Scan is used, and the
artwork the other three modes draw from is **88 MB**, allocated the first time one of them is
used. Both are kept when you switch modes, so switching back costs nothing.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above): it loads,
and its presets list, recall and draw as stills. Everything in the table was measured offline
against the plugin's own class in a headless CGL context, plus an `oxbow` load. On Windows,
Arena has only run v0.1.0, on software rendering, on a still picture. Nobody has seen how
Scan Sync and Flow Sync follow Arena's transport, what a GPU other than this Mac's makes of
it, a keyed clip through it in Resolume, or what Resolume's own clips do to the frame rate at
4K.

Corridor and Tunnel treat the artwork as a flat backlit card and the slit as perfectly
sharp, as the real rigs did near enough. Stretch's card fills the frame at the camera's
closest. AGENTS.md lists what else is assumed.

## Browser demo

**<https://slitscan-demo.stoatworks-labs.com/>**: all four modes, every control with its own
name, group and default. The shaders are the plugin's own GLSL, spliced unedited
(`demo/tools/check_shaders.py`, run by `tools/verify.sh`); the CPU half is a JavaScript port,
and `demo/tools/crosscheck/` renders it and `sxtest` over the same frames: in eleven cases
across all four modes every pixel is within one level of the plugin's, and every Scan case is
identical to the bit. It is a demo, not the plugin, and says what it leaves out.

## Build

macOS (universal: Apple Silicon and Intel):

```bash
git clone --recurse-submodules https://github.com/stoatworks-labs/slitscan
```

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
```

```bash
cmake --build build
```

```bash
cmake --install build
```

The last one copies `Slitscan.bundle` into `~/Documents/Resolume Arena/Extra Effects`.
Restart Arena and it's under Effects as **SW Slitscan**.

Windows needs Visual Studio 2022 and vcpkg (for GLEW); see `.github/workflows/ci.yml`.

## Building and testing

```bash
tools/verify.sh
```

That's everything: a fresh universal build, every check at two rasters and on the
software renderer, every frame drawn three times against drawn once, the negative
controls, the mutants, the sweep for dead controls, the bundle's architecture and plist,
an ad-hoc signature, a host's view of it through `oxbow`, the Arena presets, and the
render cost. `CLAUDE.md` lists the checks one by one.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`,
which is committed and compiled into the plugin, and `tools/verify.sh` checks it is
current.

Render a frame of your own:

```bash
./build/sxtest --out /tmp/slitscan.png --set "Mode=Tunnel" --set "Outline=Hexagon"
```

Or put a clip through it:

```bash
ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/sxtest --pipe --size 1920x1080 --set "Mode=Scan" | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -r 60 -i - out.mp4
```

## License

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
