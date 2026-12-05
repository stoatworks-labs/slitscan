# AGENTS.md: Slitscan

The why. `CLAUDE.md` has the commands; `README.md` the claims and the numbers.

Public at github.com/stoatworks-labs/slitscan, released at **v0.1.0** on 2026-11-02.
**v0.1.1** adds Arena-native presets (seven, below) and the fixes under "Resolume's habits,
found for v0.1.1" in the traps. On macOS Resolume has only driven it through its REST API (the
presets); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 7 presets exactly; the gate passed 9 checks and failed none (1 skipped).

## The idea

Allan asked (2026-11-02) for "a new slitscan and strip photography plugin for resolume,
as demonstrated in https://www.youtube.com/watch?v=qKOAOzVHvFQ" (ShiveringCactus, *VFX
History: Slit Scan*). The video's one idea, and the plugin's: a slit-scan frame is one
long exposure while something moves, so each point of the film records a different
moment of the move. Nothing is warped on purpose. For each pixel the plugin works out
when it was exposed and what it saw then.

Two cameras, four modes:

1. **Scan** (strip photography, the slit at the film). Keeps a film between frames.
   `Rig.h`'s `Scan` says where the slit's centre is, in q (0 at the edge the pass starts
   from, 1 at the edge it ends at): a pass runs from −w/2 to 1 + w/2, so every pixel is
   under a slit of width w for exactly w of the travel. Each frame hands over the
   `Segment`s the slit moved through (two when a pass ends mid-frame). The film pass
   exposes each pixel by the share of its w that segment covered: a running mean in
   linear light, share = Δcover / cover-so-far, held in RGBA16F and ping-ponged. The scan
   pass shows the film behind the slit and Ahead in front of it.
2. **The slit-scan rig** (Corridor, Tunnel, Stretch: the slit at the subject). Keeps
   nothing between frames but where the artwork starts (`Flow`). Each frame is one whole
   exposure, worked out per pixel:
   - the camera's distance over its closest is ρ, falling from Depth to 1 over the
     exposure τ ∈ [0, 1]. Constant Speed: ρ = D − (D − 1)τ. Even Exposure: ρ = D^(1−τ);
   - the slit at offset Gap·Depth from the axis images at a = Gap·Depth/ρ, so a pixel at
     image distance a was exposed at ρ = Gap·Depth/a. That inversion IS the perspective;
   - while exposed it saw the artwork at base + (Start + Travel·τ)·ArtStep;
   - a knife-thin slit's image dwells ρ|dτ/dρ| per unit width: ρ/(D − 1) or 1/ln D, which
     is the light. Divided by the dwell at the reference depth (half way through a
     constant-speed move), so the artwork shows at its own brightness there. A wide slit
     integrates the artwork over its window [τ(ρ(1 + ε)), τ(ρ(1 − ε))], clipped to the move.

   **Corridor** rows are rays from the vanishing point (a point b along the slit images
   at b/ρ as the offset does at a/ρ). **Tunnel** replaces |x| with the outline's gauge
   (its support function: 1 on the outline, scaling with it), and samples the artwork
   behind the outline's point in the pixel's direction. **Stretch** turns it round: the
   clip is a card filling the frame at the camera's closest, a strip of light sweeps it
   from lo − h to hi + h along the roll, and a card point lit at τ lands at its place/ρ(τ).
   Constant Speed makes the strip's offset linear in τ, so one segment is exact; Even
   Exposure is solved in 16 pieces.

## Decisions taken without asking (the brief says decide and write it down)

- **Name and id.** `SW Slitscan`, `SX01`, bundle `com.stoatworks.ffgl.slitscan`, harness
  `sxtest`. Built in `~/dev/slitscan` because the worktree guard blocks a new repo under
  `~/Projects` before it exists, then moved to `~/Projects/resolume/slitscan` and made
  public at github.com/stoatworks-labs/slitscan the same day.
- **What it doesn't redo.** `photofinish` is the other strip camera (slit fixed, film
  moving), and `slipstream` does Dykstra's pinholes and Knoll's rainbow warp stars as
  generated stars. Slitscan is the moving slit (the phone filter) and the three rigs.
- **Units.** Lengths on the image plane are frame half-heights from the vanishing point
  (the top of the frame at +1); the camera's distance is a ratio to its closest; the
  artwork's travel is in clip widths. Flow's start is kept in [0, 2): the period of a
  mirrored clip and a whole number of plain ones.
- **The defaults** are a Stargate: Corridor, two walls, Gap 0.04, Slit Height 2, Slit
  Width 0.02, Depth 60 (chosen by eye over 40: it fills the frame), Constant Speed,
  Exposure 0 stops, Travel 1, Flow 0.25 widths a second, Mirror. Exposure runs ±4 stops,
  widened from ±2 while looking at Stretch.
- **Stretch's look is not the default.** On the corridor's defaults it is a dim wedge,
  which is the physics: a strip sweeping a card 60× away lights most of it while it is
  tiny. The warp wants Even Exposure, Depth ≈ 6, Exposure ≈ +1.6 stops, Centre X 0.2;
  the README says so. A per-mode set of defaults was not built (a host's parameters have
  one default each).
- **Dolly's options are Constant Speed and Even Exposure.** The spec's "constant
  exposure" became Even Exposure, which says what it does to the picture.
- **Roll rolls the whole rig**, artwork included: the Tunnel's rim is not turned back by
  Roll. Art Angle is the separate control for which way the artwork slides.
- **The first frame primes the film**, as if a pass of it had already been taken, so a
  pass picked up mid-bar or Ahead on Last Pass shows the clip, not black.
- **A resize keeps the film**, nearest texel into the new raster (photofinish shipped one
  that cleared it). The scan's coordinate is a fraction of the frame, so the slit carries
  on over the same picture.
- **About block**: the text line and four buttons (User guide, Project page, Source on
  GitHub, Support the work). `StoatworksAbout.h`, `ATTRIBUTIONS.md`, `.github/FUNDING.yml`
  and `.github/ISSUE_TEMPLATE/` are generated in stoatworks-backend since the plugin was
  registered (2026-11-02); edit them there, never here. A button more or less changes the
  parameter count, which `tools/wincheck.ps1 -Params` in release.yml and plugin-bench's
  `arena/expect/slitscan.json` both pin.

## The traps actually hit

Ordered by how much they would have cost.

- **Apple's software renderer: `mix( x, y, 1.0 )` is not y, and its RGBA16F holds more
  than a half float.** After a resize, 3 and 7 of 57 600 pixels held their frame's value
  a float32 ulp off on the software renderer and exactly on the GPU. Its bilinear read of
  a flat float card at a texel centre comes back a bit off, and its "half float" film
  keeps that bit, which a real half would have rounded away. Plain `mix( src, shown,
  MixAmount )` at 1 then rounded some pixels back to exact and knocked others off, which
  is why one check passed and another failed for the same reason. The scan pass now uses
  `blend()`, exact at both ends, and the frame checks allow 2⁻²⁰ (`holdsFrame`).
- **A reference built from the plugin's own function cannot fail.** The first sync and
  timecode references called `SlitAt` from `Rig.h`, so a mutant there passed everything.
  The harness has its own `slitCentre`. Same rule for the rig: `Camera` in sxtest runs
  the dolly's forward law and solves it by bisection, where the shader inverts it.
- **Pass seams.** At an exact pass boundary the slit is at 1 + w/2 at the end of one pass
  and −w/2 at the start of the next, at the same instant. `--sync` treats that pair as
  continuous (`Track::seam`) rather than as a jump.
- **A wide slit hides a late film.** With width 0.02 the second-to-last frame already
  touches every pixel, so `--still`'s late-scan negative passed. `--still` runs knife-thin
  as well, and the negative now fails it.
- **ffglex's Scoped* bindings clear to 0 on exit** rather than restoring, and
  `FFGLFBO::Initialise` binds under one. So the film is allocated (and a resize copied)
  before anything is bound for the frame. And everything they reset is the host's: keep
  `GLState.h` capturing all of it (below).
- **Resolume's clock** has been seen 499 million ms into a session, where a float can't
  tell one frame from the next. The scan's phase and the artwork's start are reduced in
  double on the CPU before anything goes to the GPU as a float; `--clock` renders a take
  from there and from 0 and compares.
- **`--still` was already an option** (for `--out`, a frozen card). The check's flag ate
  it; the option is now `--frozen`.
- **The copy shader needs MaxUV** when it reads the host's texture (priming the film);
  between the plugin's own buffers it is 1.

### Resolume's habits, found for v0.1.1

Each was a real defect, and each has a check that fails on v0.1.0's code.

- **An effect's input and output are premultiplied.** The art pass linearised the code and
  multiplied by alpha again, so a white edge at alpha 0.5 lit the walls with 0.107 of opaque
  white's light, not 0.5; the film pass mixed the codes' light as if opaque, and the slit line
  put white over a keyed clip without its alpha, so Scan wrote more colour than alpha (up to
  0.24 over), which glows when Resolume composites it. `premultipliedToLinear` and
  `linearToPremultiplied` (`kCommon`) divide by alpha before sRGB and multiply after; both are
  exactly `toLinear`/`toCode` at alpha 1, so opaque clips draw bit for bit as before. Stretch
  reads the same art pass, though `--alpha` measures only Corridor, Tunnel and Scan.
- **The host's GL state.** `ScopedGLState` restored the viewport, blend, clear colour,
  depth/cull/scissor, vertex array, array buffer, active unit and colour mask, but every
  `ffglex::Scoped*` the passes use resets to 0 on exit: v0.1.0 left the host's program,
  textures on units 0 and 1 and read framebuffer changed after a draw, and the vertex array and
  array buffer after InitGL (shader compiles and the quad). **`GLState.h` now also captures the
  program, the textures on units 0 and 1 (the only units the passes bind), draw and read
  framebuffers, pack/unpack alignment and the blend equation, and InitGL and DeInitGL run under
  it too.** Keep it capturing everything the Scoped* helpers reset to 0. `--state`'s second half
  (a host with its own bindings on units 0 to 3, unit 2 active) checks it: 4 checks became 16.
- **Wrap reallocated the artwork.** `PassBuffer::Ensure` compared the wrap with the size and
  format, so changing Wrap destroyed and reallocated the artwork (about 88 MB at 4K, mip chain
  and all). It is a sampler setting: only the wrap changing now sets it (`applyWrap`).
  `--realloc` counts allocations through `PassBuffer::AllocationsForTest()` (7 on the old code
  over 12 frames changing Wrap, Mode, Slit Width and Direction; 0 now).
- **The harness always declared its clock unit, so the vote Resolume relies on was untested.**
  `sxtest` called `SetClockScaleForTest`, so no rendered check ever ran the unit vote. Run it,
  and it broke: the vote compared host steps with wall steps, and the wall time was taken at
  every call, so a repeat draw late in the frame (Resolume draws each instant two or more times)
  left the next frame's wall step a sliver of the host's, a ratio outside both windows, no vote,
  and the plugin on the wall clock for good. **The wall time is now taken only when the host's
  time moves.** `--hostclock` declares nothing and paces the vote's wall clock itself
  (`SetWallClockForTest`), with repeats up to 0.6 ms and up to 15.5 ms into the frame, on
  Resolume's milliseconds 499,217,238 in and on seconds from 0. Anything about the vote needs
  `--hostclock`.
- **Repeat draws were already harmless.** Everything steps by elapsed time, so on the old code
  too a take drawn three times a frame was byte for byte the take drawn once. verify.sh's
  "Repeated draws" step is a guard, not a fix.
- **The log folder came from `std::system( "mkdir -p '…'" )`**: a shell inside the host's
  process, and a quote in the path (in `$HOME` or `SLITSCAN_LOG_DIR`) ended the quoting, so no
  folder and no log. `Diag.cpp` makes it with mkdir(2), one component at a time. The
  constructor still never calls `diag::init` (it was already 40 µs on v0.1.0; InitGL opens the
  log), but **don't write that the constructor touches no disk**: inside Resolume the first
  instance runs `installBundled`, and its logger (`presetLog`) calls `diag::init` itself so the
  line isn't lost. `--diag` must be the first log line of its process, so verify.sh runs it
  once, outside the software-renderer loop.

## Verified, and assumed

Verified on this Mac (numbers in README Status): everything `tools/verify.sh` runs. In
words: a still picture survives a pass bit for bit; every pixel of a knife-thin pass holds
the frame the slit crossed it in, and a wide one the linear-light mean of its window; the
skew and stretch of moving subjects are h·s/(s − v) and v/s to the frame schedule; the
scan's coordinate is atan2 and hypot to 2e-7; corridor and tunnel pixels show the
artwork from the moment the dolly's forward law puts the slit's image there, lit by its
dwell; Stretch lands each card point at its place/ρ; Flow follows the clock in seconds,
beats and bars; the clock's origin changes nothing; a resize keeps the film; the host's
GL state comes back, its own bindings included, from InitGL, every draw and DeInitGL; a
keyed clip's soft edge gives the light of its colour times its alpha; the unit vote settles
by frame 4 with late repeat draws; no control reallocates a buffer once both exist; repeat
draws change nothing; the log folder is made through a path with a quote in it.

In Arena 7.29 on macOS (v0.1.1), through its REST API: the plugin loaded, all seven presets
are listed and each recalls exactly (`arena_presets.py check`), and each was drawn there as a
still on a test picture (`arena_presets.py shots`). None was checked moving; Phone Time-Warp
and Clock-Hand Scan look like the source in those stills because the test picture is still.

Assumed, not measured:

- **A perfectly sharp slit on a flat backlit card.** No lens blur, no depth of field, no
  light falloff off axis (cos⁴), no flare. The real rigs were close to this; the plugin
  is exact to it.
- **The artwork's mip level** for the corridor and tunnel is the hardware's, from the
  knife-thin mapping's derivatives. A wide slit's taps (up to 24) are at that level, so a
  very wide slit with a fast Travel is undersampled along τ rather than blurred further.
- **Stretch's card** fills the frame at the camera's closest, and anything off it is
  black. Even Exposure's 16 pieces are a piecewise-linear strip offset; the checks bound
  the result, not the piecing.
- **Resolume's input** arrives sRGB-encoded; the plugin linearises with IEC 61966-2-1 and
  encodes again. A host handing over linear light would be lit twice over.
- **The host's beat**: Scan Sync and Flow Sync read `SetBeatInfo`'s bar phase and BPM as
  the fleet's other plugins do. Unmeasured in Arena.

## Would this hold on another rasteriser, at another raster?

- `--sync`, `--cues`, `--names`: no GL, double precision.
- `--still`, `--timecode` (knife-thin), `--resize`: frame-index cards whose values are
  k/1024, exact in half float. Pixels whose centre lies within a float's rounding of a
  frame boundary (the clockwise and outward scans' curved boundaries) are skipped and
  counted, not guessed. On a GPU, bit for bit; within 2⁻²⁰ (a thousandth of a frame's
  step) on the software renderer, for the reason in the traps.
- `--timecode` (wide): the linear-light mean of the frames in the window, each weighted
  by its share, through sRGB both ways: bound from half-float rounding of the running
  mean and the 8-bit code it lands in.
- `--turns`: the scan coordinate read out of the shader (`kHookShowQ`), against atan2 and
  hypot in double: bound from the polynomial's 2e-8 rad and float's position rounding.
- `--perspective`, `--tunnel`, `--flow`: ramp cards (red the artwork's u, green its v,
  blue flat 0.5), so lin(red)/lin(blue)·lin(0.5) is the u a pixel shows. The bound per
  pixel is (3 + level)·2⁻¹² for half-float rounding, plus 2^(level + 1)/(256·min(w, h))
  for the filter's 8-bit weights at the pixel's mip level, plus 1e-5; pixels whose
  footprint (4·2^level texels) reaches the artwork's edge are left out and counted. Both
  rasters.
- `--exposure`: flat white artwork, the light against the closed-form dwell and the
  window solved by bisection; half-float bounds.
- `--stretch`: knife-thin, a card point's place solved forward; wide, a brute-force sum
  over 40 000 samples on a 160-wide grid.
- `--clock`: Scan bit for bit; Corridor within 1e-5 (the artwork's start reaches the GPU
  as a float).
- `--state`: state queries. Raster-independent. From v0.1.1 16 checks: the four modes
  across a resize, then a host with its own bindings through InitGL, six draws and DeInitGL
  in each mode.
- `--alpha` (v0.1.1): white at alpha 0.5 against half of opaque white's light, within 0.01
  (measured 0.0000); in Scan, colour never over alpha by more than 0.001.
- `--hostclock` (v0.1.1): the vote's wall clock is the harness's, not real time; the unit
  by frame 8 (it settles by 4), no frame moving the slit more than one frame's travel, no
  repeat moving it.
- `--realloc` (v0.1.1): an allocation count, exact; and Mirror-then-Repeat against Repeat
  from the start within 1e-3: exact on this Mac's GPU, but Apple's software renderer is
  1.2e-4 off in about one run in four, and the two wraps are 0.69 apart, so 1e-3 still tells
  them apart.
- `--diag` (v0.1.1): wall time under 1 ms for the first constructor; once, on the GPU run
  only (it must be the first log line of its process, and its timing means nothing on the
  software renderer).
- Repeated draws (verify.sh, v0.1.1): `--film 90 --size 160x90` with `--repeat 1` and
  `--repeat 3` compared with `cmp`, in six settings across the four modes.

All of it but `--diag`, `--sync`, `--cues` and `--names` runs again on Apple's software
renderer at 320×180 in `verify.sh`.

## The negative controls and mutants

Each check fails against a wrong model (`--negative`, 14): the film exposed a frame late
(caught by `--sync`, `--still`, `--timecode` and `--skew`); no slit at all; depth linear
in image distance instead of perspective; parallel rows; no dwell; every outline round;
the card standing still while the strip sweeps; Flow backwards; milliseconds read as
seconds; a resize that forgets the film; every cue ramped.

`tools/mutate.sh` changes one character of the shipped GLSL or C++ 29 times (the dolly's
laws, the dwell, a wide slit's window, the rows, each outline, the atan polynomial, the
scan's coverage, share and sRGB, the strip's sweep and the card's size, the pass's start,
the sync's bar counts, the reference dwell, the beat, the outline's and artwork's aspect;
from v0.1.1 a premultiplied clip's colour taken as code times alpha, caught by `--alpha`,
and the vote's wall step taken at every repeat draw, caught by `--hostclock`) and requires
the named check to fail; all 29 are caught. The negative controls are still 14: the v0.1.1
checks are proven able to fail by the two mutants and by failing on v0.1.0's code.

## The sweep's honest list

`tools/sweep.py` sweeps all 25 controls, each in a context where it should act (Mode=Scan
for the Scan group, Mode=Tunnel for Outline, Travel=0.8 for Wrap); all are live.
`--bare` (no context) lists Direction, Scan Time, Scan Sync, Ahead, Repeat, Restart,
Slit Line and Outline as dead and Wrap as weak: the Scan group only acts in Scan, Outline
only in Tunnel, and Wrap only shows once the artwork travels far enough to reach the
clip's edge. That run exits 1 on purpose.

## The browser demo (2026-11-02)

`demo/` is <https://slitscan-demo.stoatworks-labs.com>, built to the fleet's `resolume-demo`
kit rules (`~/Projects/resolume/specs/DEMO-BRIEF.md`), from isohypse's. What a reader of it
must know:

- **The shaders are the plugin's**, all eight pieces plus kVersion, spliced by
  `demo/tools/check_shaders.py --write` into `demo/shaders.js` and compared character for
  character, with the JOIN on both sides (`Assemble( Pass )`, kScanCommon for film and scan
  only, InitGL's five stages, plugin.js's copy). All five programs compile and link in WebGL2
  as spliced: nothing needed `port()` beyond its version and precision lines. `tools/verify.sh`
  runs the check.
- **The CPU half is a port**: Controls.cpp and Rig.cpp in full (between the PORT markers in
  `demo/plugin.js`), and the CPU half of Slitscan.cpp -- SetFloatParameter's press edge,
  ProcessOpenGL, ensureFilm, drawCopy, bindScanCommon, renderScan, renderSlit (between the
  FRAME markers). Change those and you change the port too. Not ported: the clock-unit vote
  (the page's clock is seconds) and the negative-control setters (Hooks stays 0).
- **Same formats**: film and artwork RGBA16F (EXT_color_buffer_float, or the page stops and
  says so), the film nearest, the artwork mipmapped with Wrap's edge.
- **No host tempo**: Scan Sync and Flow Sync run on the plugin's own 120 BPM. Restart is a
  toggle the page releases after one frame; Centre X and Y are plain sliders.
- **The page's own `differences` list says all of this on the page.** Keep it true.
- **v0.1.1:** the premultiplied-alpha fix is in the shaders, so `demo/shaders.js` was
  regenerated with `check_shaders.py --write` and the page has it. The vote fix is in the
  clock the page doesn't port, and the Arena presets are Resolume's menu, not a control; the
  page keeps its own.

How it was verified, and how to again (it needs this Mac's GPU and Chrome, so verify.sh does
not run it):

- `demo/tools/crosscheck/crosscheck.py [--size 1280x720]` (after verify.sh, or
  `cmake --build build-verify --target sxtest`): the harness's moving card, 60 frames at
  60 fps, taken from the plugin in Scan at Mix 0, fed to `sxtest --pipe --bpm 0` and to the
  page through `window.slitscanDemo.renderCase` (a fresh instance on the same clock) in
  headless Chrome, the last frame compared. Eleven cases: Corridor at the defaults, four walls
  on Even Exposure with a wide slit, one wall on Repeat; Tunnel square and rolled, hexagon
  flowing backwards; Stretch on the README's warp recipe and wide and rolled; Scan down
  looping, clockwise onto black with a wide slit, outward Once on Last Pass with the line,
  left with a wide slit at Mix 0.7. 2 November 2026, M4 Max, Chrome through ANGLE on Metal:
  every case 100.000% of pixels within one level of 255, at 640 × 360 and 1280 × 720; all four
  Scan cases identical to the bit at both, the rig's at most two levels off anywhere. The
  negative control (the page one frame short) is 87.6% at 640 × 360 and is caught. No other
  GPU or browser has been compared.

## Not done

- **In Resolume on macOS, only driven through REST**: v0.1.1's presets in Arena 7.29
  (above). The alpha, GL-state, Wrap and vote fixes are proven by the harness against what
  Arena does, not watched in Arena. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 7 presets exactly; the gate passed 9 checks and failed none (1 skipped). On Windows v0.1.0's
  release build passed the fleet's Arena gate in Arena 7.27.1 on win-lab (llvmpipe, no GPU),
  twice: 9 passed, 0 failed, 1
  skipped, all 31 controls as declared, 17 of the plugin's moving a still. The gate calls
  Scan's Direction, Ahead, Repeat and Slit Line inconclusive, because Scan hands a still
  carrier back unchanged and `grab()` distrusts a frame equal to its bare input (Arena's
  thumbnail glitch); read directly over REST they acted as they should. A gate that wants
  them measured needs a moving carrier, not a looser expectation. Nobody has watched Scan
  Sync or Flow Sync follow Arena's transport.
- No Preset control; the seven presets are Arena-only (the browser demo's menu is the
  page's own).
- Not built: Dykstra's pinholes and rainbow stars (slipstream has them); a twisting
  outline (it would need per-pixel trig, which the GLSL avoids); a slit whose shape is
  drawn from the clip.
- Open questions for Allan: whether Stretch should get its own defaults by some other
  route (a Look option?); a Scan whose slit follows the beat inside a pass, not only at
  its ends; a Corridor whose two walls see different halves of the clip.

## Arena-native presets (v0.1.1)

Seven presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Stargate (the
defaults), Four-Wall Rush, Time Tunnel, Hex Tunnel Slow, Warp Stretch, Phone Time-Warp and
Clock-Hand Scan. The README and the guide describe each. Ledger keyed `SX01`.

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(slitscan_core … SX01)`) compiles that in, so commit both: the build
  needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's `build . --check`
  and fails if the XML is stale; it is skipped loudly when the kit is missing
  (`ARENA_PRESETS_KIT` overrides the path).
- **Choices are written by option NAME** ("Corridor", "Even Exposure", "Last Pass"), looked
  up in `presets/arena-schema.json`, never by position. Ranges are slider positions (0..1),
  as Arena stores them; `Controls.cpp` maps them.
- **`keep` (no preset touches them):** Centre X and Centre Y (framing), Mix, Scan Sync,
  Flow Sync and Arena's Opacity. Restart is a button and the About block text and buttons:
  neither is in the schema, so neither is carried.
- **Warp Stretch is not the README's warp recipe**: Centre X is kept, and the preset holds
  Depth 60 and 0 stops. The docs say how to get the warp from it.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control
  list into `presets/arena-schema.json` (redo it when a control changes); `check` and
  `shots` need Arena restarted on the new build, because it reads the preset folder once,
  at startup. `shots` draws a still test picture, so the two Scan presets look like the
  source there.
- **The install:** the constructor calls `installBundled` once per process, only inside
  Arena or Avenue. It replaces only a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks: keep the names stable.
  `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never
  here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build`
  refuses one.
