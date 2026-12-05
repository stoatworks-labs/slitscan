# slitscan

Slit-scan and strip photography for Resolume Arena/Avenue, as an FFGL effect. One long
exposure while something moves: a slit sweeping the film (Scan, the phone filter), or a
camera dollying at a slit in front of the clip (Corridor, Tunnel, Stretch: Trumbull,
Lodge, Knoll). C++/GLSL, CMake MODULE → universal `.bundle` (macOS). MIT. ID `SX01`,
display name `SW Slitscan`.

Read `AGENTS.md` before touching the dolly's laws, the dwell, the film's running mean or
the scan's segments.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (writes into Arena's Extra Effects)
- Render offline: `./build/sxtest --out /tmp/frame.png` (the moving card, 150 frames in)
- List parameters: `./build/sxtest --list`
- Set anything by name: `./build/sxtest --set "Mode=Tunnel" --set "Outline=Hexagon"`
- Press something later: `./build/sxtest --at 100 "Restart=1"`
- Film: `./build/sxtest --film 600 --size 1280x720 --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through it: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/sxtest --pipe --size WxH | ffmpeg …`

## Verify
- Everything: `tools/verify.sh` (about ten minutes: fresh universal build, every check
  at 1280x720 and 320x180, again on Apple's software renderer, the Repeated draws step,
  the negative controls, 29 mutants, the sweep, lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest`, the Arena presets, the bench). `OXBOW=` points at an
  oxbow binary if `~/Projects/resolume/oxbow/build/oxbow` isn't built.
- **The scan**: `--still` (bit for bit), `--timecode` (every pixel's frame, a wide
  slit's mean, Ahead), `--skew` (v/s lean, h·s/(s − v) stretch), `--turns` (the scan
  coordinate against atan2/hypot), `--sync` (no GL: the slit's schedule, beats, Once,
  Restart).
- **The rig**: `--perspective` (Corridor against the dolly's forward law), `--exposure`
  (the dwell and a wide slit's window), `--tunnel` (every outline's gauge),
  `--stretch` (card points at place/ρ).
- **The rest**: `--flow`, `--clock`, `--resize`, `--state` (16 checks: the four modes,
  then a host with its own bindings through InitGL, draws and DeInitGL), `--cues`,
  `--names`.
- **The host's habits (v0.1.1)**: `--alpha` (premultiplied in and out: white at alpha 0.5
  gives half the light; Scan never writes colour over alpha), `--hostclock` (no unit
  declared, three draws an instant with late repeats: the vote settles, the slit never
  jumps or moves on a repeat), `--realloc` (no control allocates a buffer once both exist;
  Mirror-then-Repeat = Repeat within 1e-3), `--diag` (first constructor under 1 ms, no
  folder; InitGL makes it through a quoted path; run it first in its process).
  verify.sh runs alpha, hostclock and realloc on the GPU and the software renderer, diag
  once.
- `--repeat N` (any mode) draws every frame N times at one host time, as Resolume does.
  verify.sh's "Repeated draws" step: `--film 90` at `--repeat 3` is byte for byte
  `--repeat 1`, six settings.
- The checks can fail: `--negative` (14 wrong models), `tools/mutate.sh` (29 mutants).
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout).
- No dead controls: `python3 tools/sweep.py` (25 swept, all live; `--bare` lists the
  ones that only act in another mode).
- Render cost: `./build/sxtest --bench`.
- CI (`.github/workflows/ci.yml`, public repo): macOS arm64 build, `sxtest --list` and
  `--offline`, glslc; a Windows x64 build through vcpkg's GLEW. No pixel checks: the
  runner has no GL.
- Release (`.github/workflows/release.yml`): a `v*` tag builds the universal bundle and
  the Windows DLL, zips them, makes a .dmg (`scripts/release-lib.sh`, the fleet's,
  byte-identical to isohypse's) and an NSIS installer, and publishes. A manual dispatch
  builds everything and publishes nothing: that's the DLL to gate in Arena on win-lab
  before tagging. `tools/wincheck.ps1` loads the built DLL as a host does and checks its
  name, id, type and parameter count (`-Params`: the 25 controls plus the About block's
  text and four buttons, 30); change it with the control table.

## Notes
- **Two cameras.** Scan keeps a film (RGBA16F, ping-ponged) and exposes it per
  `Segment` of the slit's travel; the rig keeps nothing but the artwork's start, and
  each frame is one whole exposure solved per pixel.
- **The rig inverts perspective.** a = Gap·Depth/ρ, so a pixel at a was exposed at
  ρ = Gap·Depth/a; the dolly's law turns ρ into τ; the dwell is ρ|dτ/dρ|. The harness
  solves the forward law by bisection instead, so the two can disagree.
- **The clocks are double on the CPU** (`Rig.h`): the scan's phase and the artwork's
  start are reduced before they reach the GPU as floats.
- **No trig in the GLSL.** The roll and the artwork's direction come from the CPU; the
  clockwise scan's angle is Abramowitz and Stegun 4.4.49 (2e-8 rad). `verify.sh` greps.
- **`blend()` not `mix()`** where the film must come through untouched: Apple's software
  renderer's `mix( x, y, 1.0 )` is a bit off y.
- **Premultiplied in and out.** The art pass, the film's running mean and the slit line go
  through `premultipliedToLinear`/`linearToPremultiplied` (`kCommon`): divide by alpha
  before sRGB, multiply after. Exact `toLinear`/`toCode` at alpha 1, so opaque clips are
  unchanged.
- **`ScopedGLState` (`GLState.h`) wraps InitGL, ProcessOpenGL and DeInitGL.** Every
  `ffglex::Scoped*` resets to 0 on exit, so it must capture everything they touch:
  program, textures on units 0 and 1, draw/read framebuffers, vertex array, array buffer,
  active unit, pack/unpack alignment, blend func and equation, plus viewport, clear colour,
  colour mask and the enables. Add a Scoped* binding, add it there.
- **The harness's declared clock never meets the vote.** Anything about the clock-unit
  vote needs `--hostclock` (it paces the vote's wall clock with `SetWallClockForTest`).
  The vote takes the wall time only when the host's time moves: a late repeat draw would
  otherwise stop it ever settling.
- **Changing only Wrap sets the sampler** (`PassBuffer::applyWrap`); it must not
  reallocate the artwork (88 MB at 4K).
- **The constructor never calls `diag::init`**: InitGL does, and the folder is mkdir(2),
  never a shell. Inside Resolume the constructor does touch the disk once: `installBundled`
  writes the presets, and its logger opens the log itself.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the element
  index; Restart acts on the rising edge.
- GLSL reserved words (`patch sample input output filter common active half layout
  flat packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh` greps for them.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no host can
  instantiate the plugin.
- `slitscan_core` is an OBJECT library: the plugin registers itself from a file-scope
  constructor nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- Generated, do not edit: `source/StoatworksAbout.h` (stoatworks-backend's
  `scripts/sync-about.py`), `ATTRIBUTIONS.md` and the README's `attributions` block
  (`scripts/sync-attributions.py`), `.github/FUNDING.yml` and `.github/ISSUE_TEMPLATE/`
  (the backend's sync scripts), and the README block between the `downloads` markers
  (`release/gen-downloads.py`). `StoatworksAboutLinks.h` and `StoatworksAboutParams.h`
  are the fleet's hand-written FFGL half.

- Public at https://github.com/stoatworks-labs/slitscan, released v0.1.0 (2026-11-02);
  v0.1.1 next (the Arena presets and the host fixes).

## Arena presets
- SW Slitscan (`presets/arena/Video Effects/SW Slitscan/`) has seven, all Arena-only
  (there is no Preset control): Stargate, Four-Wall Rush, Time Tunnel, Hex Tunnel Slow,
  Warp Stretch, Phone Time-Warp, Clock-Hand Scan. Ledger `SX01`
  (`arena_presets_embed(slitscan_core … SX01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the
  build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`; ranges are slider positions.
- `keep`: Centre X, Centre Y, Mix, Scan Sync, Flow Sync, Opacity. Restart and the About
  block are not in the schema and never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running
  Arena; redo it when a control changes. `check` and `shots` need Arena restarted on the
  new build. `shots` uses a still picture, so the Scan presets look like the source.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only
  inside Arena/Avenue, once per process, and never deletes: keep preset names stable once
  shipped.

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all
  seven presets listed and recalled exactly (`arena_presets.py check`) and drawn as stills
  (`shots`), never checked moving. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 7 presets exactly; the gate passed 9 checks and failed none (1 skipped). On Windows v0.1.0 has
  been in Arena: plugin-bench's Arena gate
  (`arena/expect/slitscan.json`) on win-lab, Arena 7.27.1 on llvmpipe, 9 passed, 0 failed,
  twice; 17 controls change a still there. Scan's four controls come out inconclusive in
  the gate because Scan passes a still through unchanged and the gate distrusts a frame
  equal to its bare input; read straight off Arena's REST thumbnail they act. Nobody has
  watched Scan Sync or Flow Sync follow Arena's transport, or run it on a real GPU there.
- No Preset control (the seven presets are Arena-only).

## Browser demo
- `demo/` is <https://slitscan-demo.stoatworks-labs.com>; `.github/workflows/deploy.yml`
  deploys it on a push to main (a route, not a custom domain: `wrangler.toml`).
- After a shader edit: `python3 demo/tools/check_shaders.py --write` (verify.sh fails on drift).
- Locally: `python3 -m http.server -d demo`, or `npx wrangler dev` for the real `_headers`.
- Against the plugin: `python3 demo/tools/crosscheck/crosscheck.py` (needs `build-verify/sxtest`,
  Chrome and a GPU). AGENTS.md has the gaps and the last figures.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).
The folder (mkdir(2), one component at a time) and file are made by InitGL's first line, or
by the preset installer's line inside Resolume, never otherwise by the constructor.

    ~/Library/Logs/slitscan/slitscan.YYYY-MM-DD.log
    %LOCALAPPDATA%\slitscan\logs\slitscan.YYYY-MM-DD.log

`SLITSCAN_LOG_DIR` overrides the folder.
