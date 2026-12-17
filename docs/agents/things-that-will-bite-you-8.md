# Things that will bite you (part 8 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Auto Capture can show the capture's Standby Picture** (`no_game_standby`, *No game: Standby
  Picture*, off as it comes; `hide_standby`, *Hide shows Standby Picture*, on; hotkey
  `stagekit.active.hide.` + filter name, the window switchers' beginning, so the Stream Deck
  *Manual Window / Source* key's *hide* serves it). It goes through `standby_cover_set`, which
  lends the Standby Picture Auto Capture's own transition (`standby_style`, by the Standby
  Picture's numbers; `standby_ms`; `standby_ease_*`) for that change in and the one back
  (`lent_`, `own_` in `src/capture/standby.cpp`); then the filter's own settings apply again. The
  owner: "add an option for no game: show standby image, with transition options similar to
  other filters". Without a Standby Picture, hiding hides the capture's items in every scene.
- **Ambient Background's patterns** (`base_type` 3, `BaseType::Pattern`, *Background from: A
  pattern*; the owner, 2026-11-19: "id like to have some animated ambient background choices
  added too. some procedural ones that would be appealing"). `pattern` (by number, append-only,
  `kPatternTechniques`: 0 Aurora, 1 Plasma, 2 Lava, 3 Waves, 4 Bokeh, 5 Stars, 6 Gradient,
  7 Nebula, 8 Grid, 9 Rays; since beta215, at the owner's word ("maybe also add some more
  procedural animations for the background and borders. I'd like at least one of them to be like
  a circuitry/circuitboard animation style"): 10 Circuit, 11 Hex, 12 Rain, 13 Tunnel, 14 Ripples,
  15 Embers, 16 SunGrid, **in a second file, `stagekit-patterns-more.effect`**
  (`kPatternFiles`, `pattern_file`; its helpers are copies of the first file's): the first ten
  have not been seen on Direct3D either, and a refusal of a new one must not take them along. A
  background holds the one file its pattern is in (`patterns_tried_` says which). A further
  pattern goes in a file of its own or the newest one, never one that has shipped. **The circuit
  family is a third file, `stagekit-patterns-circuit.effect`** (after beta215; `pattern_file` 2:
  10 Circuit, moved there, and the appended 17 CircuitTraces, 18 DataLines). The owner, of
  beta215's Circuit board (random cells of traces, a few creeping lights): "i don't really like
  the circuit board effect animation. it needs major improvement", then reference pictures of
  three looks, each on dark and on light boards. Circuit board (`cc_ribbons`): rows, each a ribbon
  of 3 to 12 traces (or one thick one) that lies at a hashed place per 2.4-unit cell and moves to
  the next cell's place by one 45° run, trace k turning `off_k * 0.4142` earlier or later so the
  ribbon keeps its width; only the nearest three traces are worked out per pixel; where a ribbon
  stops (`cc_there`) each trace ends in a ring pad, in a slanted row; lights are `cc_pulse` (each
  trace's own, and the ribbon's together, staggered); a chip (even cells only, Detail over about
  20 %, the ribbon fans into it), soldered pads and a pour at a higher Detail; the same function
  turned a quarter, dimmer, lies under it. Circuit traces (`ct_bundles`): the same along y from
  the top edge, each trace stopping in a filled pad that flashes as its light arrives, plus
  `cc_motes`. Data lines (`dl_lines`): one thin line a row with a smoothstep step per cell, end
  dots, dashes of light, motes, smoke by `dl_noise`. **None adds light to the board: every light
  is a `lerp` towards its colour, and `cc_hot` goes to white on a dark Colour 1 and to a deeper
  tone on a light one**, so cream boards work. The board stands still; only lights move.
  `tests/make-pattern-preview.sh` writes a GIF of any pattern (`STAGEKIT_PREVIEW_PATTERN`, not a
  test) and prints what a frame costs; on llvmpipe, against Nebula: 1.6, 1.35 and 1.2 times),
  `pattern_colour1`..`3`, `pattern_speed` (%, -400..400), `pattern_scale`,
  `pattern_detail`. Each is a technique of **`data/effects/stagekit-patterns.effect`, a file of
  its own** with no texture, loaded only when a pattern is first chosen (`patterns_tried_`); if it
  does not load, one error is logged and the standby image (or the file) is the background.
  `draw_pattern` draws it into `tr_base_` at the working (half) size, and from there it is the
  base like an image: saturation and glow in `Layer`, capture blend and transition, Darkest level,
  blur, bloom, mosaic, Final. **Motion is not applied** (`draw_base` lays it down stretched, the
  Motion group is hidden): a pattern moves by its own Speed. Time is `pattern_phase_`, 0..1 through
  a loop of `kPatternLoopS` (240 s at 100 %), moved on in the tick by the frame's seconds and
  wrapped there; the shader gets only `phase` and every motion is `turn(k)` or `frac(phase * k)`
  with a whole k (drifting cells are numbered round sixteen, `wrap16`), so the loop has no seam and
  no large number reaches the shader. Keep to that in a new pattern, and to small-number `hash`
  (no `sin(x) * 43758`). *Colours from capture* was asked for only if cheap and is not built:
  nothing here knows the capture's colours without a read-back. Test seams, settings only the
  tests write: `test_pattern_time` (seconds; the phase is that times the speed) and
  `test_pattern_effect` (another file name, to miss). Tested in `[ambient background: patterns]`
  (`ambient_patterns_test`, alone: `STAGEKIT_TEST_ONLY_AMBIENT_PATTERNS`, its own run in
  `run-tests.sh`; sheet `docs/images/ambient-patterns.png` from `$out/ambient-patterns`). Only
  OpenGL; not seen on Windows.
  **The hexagon and dot patterns are a fourth file, `stagekit-patterns-hex.effect`**
  (`pattern_file` 3, `kFirstHexPattern`; the owner's "pattern batch 2", from reference looks):
  19 HexColumns, 20 Mesh, 21 Halftone, 22 DotGrid, 23 HexWire, 24 HexMosaic. All but Hex columns
  are also outline designs 29 to 33 (`OutlineDesign::Mesh` to `HexMosaic`, `file_of` 3; Hex
  columns is a view, not a texture). Colour 1 is the ground in all six, whatever the reference
  said (one had Colour 1 at one side): what is lit goes from Colour 2 to Colour 3, and
  `hx_light` / `hx_hot` do for a light ground what `cc_hot` does. `hx_cell` is the comb (a
  point up, one unit wide; local place and the cell's middle), `hx_soft` a pixel's width for
  the edges' smoothing. Hex columns: a column's top is its cell moved up the screen by its
  height; a pixel belongs to the front-most of the six cells met going down the screen from it
  in steps of half a hexagon's side that covers it (heights stay under 1.1 so six steps are
  enough: raise the loop with the height). Halftone's large comb turns a sixth of a turn in a
  loop about a cell's middle, which brings it onto itself, and its wave goes by the cell's place
  on the screen, never by a hash of the cell's number, or the loop would have a seam. Dot grid's
  stars look seven dots along the row and seven along the column (the one loop with real cost:
  about 1.5 times Mesh on llvmpipe). Tested in `[hexagon and dot patterns: ...]`
  (`hex_patterns_test`, alone: `STAGEKIT_TEST_ONLY_HEX_PATTERNS`, its own run in `run-tests.sh`;
  sheet `docs/images/hex-patterns.png` from `$out/hex-patterns`): each not flat on a dark and a
  light palette, moving calmly, no jump a fifth of a second either side of the loop's end, the
  five fills in both filters, the file missing. `tests/make-pattern-preview.sh` takes
  `STAGEKIT_PREVIEW_SIZE`. Only OpenGL.
- **Ambient Background's Bloom has two styles** (`bloom_style`): 0, the bright parts shine
  (threshold, screen-blended); 1, *Whole picture, amplified*: all of the picture's light added
  back (`BloomAmplify`), which is what the bloom in the owner's old collection did
  (obs-shaderfilter's `bloom.shader`, Angle_Steps 1, Radius_Steps 20, ampFactor 4 to 10; 100 %
  here is its ampFactor of 1). The owner: "the bloom effect ... is not the effect i intended. I
  like the bloom effect from my old scene collection".
- **Ambient Background's Darkest level** (`darkest_level`, 0 to 100 %, 0 as it comes: off, and
  no pass is drawn; `darkest_fill`, by number, append-only: 0 *The background image*, 1 *A
  colour*; `darkest_color`, a mid grey, shown only for a colour; beta192). The owner: "is there
  a way I can prevent the background from ever becoming completely black, even when the ambient
  background is capturing a live feed that has completely black content?", then "add darkest
  level as a configurable option". **The level is how bright black becomes, and the lift is
  made before the blur** (2026-11-19, beta196; the owner, with a mostly black capture,
  hexagons and 1 % toward a bright image: "Even at 1%, Darkest level seems to bright a lot. it's
  also not smoothly blended. the darkest level should be effected by the blur settings"). Up to
  then the `Lift` pass ran last, on the finished picture, and laid the *whole* image over
  anything darker than 1.5 x the level (the level only set that threshold), in a band a pixel or
  two wide next to the blurred black: the full image at 1 %, a hard edge, and never blurred or
  cut into cells. Now `Lift` (in `stagekit-looks.effect`) runs on `tr_scene_` (the image with
  the capture over it, half size, raw values) into `tr_lift_`, and that is what the blur or
  trail, bloom (its bright parts too) and the mosaic take; `Final`'s overlay, vignette and
  brightness come after, for the lift as for the rest (nothing is pre-applied to the fill any
  more; so, unlike beta192, a Brightness under 100 % or a vignette of 2/3 or more can take a
  colour floor below the level, which the README and the tooltip say). `tr_scene_` itself stays unlifted: it is what a change of capture keeps (`tr_was_`), and
  lifting a kept picture again would lift it twice. The floor `F`: toward the image, the image
  times the level (100 % is the image itself); toward a colour, the colour scaled to the
  level's luminance (grey for what a saturated colour cannot give). Then, with `l` the part's
  luminance and `Lf` the floor's, a quadratic smooth maximum with a knee `k`:
  `h = saturate(1 - |l - Lf| / k)`, `m = max(l, Lf) + k h^2 / 4`, and
  `out = rgb + F (m - l) / Lf`: black is `F` exactly, the luminance rises smoothly and never
  falls (no band), and what is added is the floor's colour, so a part's own bright colours keep
  their hue. `k` is `Lf` (nothing changes from `2 Lf` up), except toward the image, where it is
  `min(Lf, Li - Lf)` with `Li` the image's own luminance there: as wide as `Lf` above 50 % the
  knee reached the image's own brightness and made the image itself brighter, by a quarter at
  100 % (found in review before release), so the image round a capture was brighter than the
  image in its black parts and dimmed when a dark capture came in. Now no part toward the image
  is made brighter than itself or the image: the image alone is left as it is at every level,
  up to 50 % nothing differs, and 100 % is `max(l, Li)` (a plain maximum, `k` 0). The image fill is
  `tr_scene_` itself while it holds the image alone (no capture, no change under way: no copy),
  else the image drawn alone into `tr_fill_` the same way and size, unblurred (the blur comes
  after). No image under *Background from*: the colour. A black capture counts as no capture
  after two seconds (`live_shows_something`), so this is for a capture that is dark but not
  empty. Cost while on: one half-size pass (it was full size), plus the image drawn once more
  while a capture is in (it was also blurred). Every uniform of `Lift` (`lift_level`,
  `lift_color`, `lift_image`, `image`, `image2`; `lift_brightness` and `lift_vignette` are gone)
  is set at each run; the test gives the shader other values first for each fill, a new colour
  each time (a colour left in the shader by the first would hide an unset `lift_color` in the
  second). A saved level keeps its number and now looks much darker toward the image: that is
  the fix. Tested in `[ambient background: darkest level]` (`ambient_darkest_test`, alone
  `STAGEKIT_TEST_ONLY_AMBIENT_DARKEST`; sheet `docs/images/ambient-darkest.png` from
  `$out/darkest`): 1 %, 10 %, 30 %, 75 % and 100 % against the image's own brightness,
  monotonic, the image alone lifted toward itself unchanged at 30, 75 and 100 % (the knee as
  wide as `Lf`: 21.5 levels off at 100 %), 0
  exactly off, the largest neighbour step under a strong Gaussian no larger than without the
  lift (beta192's code: 82 against 5), every square mosaic cell one colour (beta192's: 201
  apart). Not run on Direct3D.
- **Auto Capture keeps its capture shown** (`keep_ready`, on by default, `obs_source_inc_showing` on
  the capture). OBS stops a Game Capture about 0.3 s after the last scene showing it is left and
  hooks it again on the way back; the owner's log showed that at every scene switch.
- **A Move Source press looks at each source once** (`seen_part` in `src/placement/place-item.cpp`), not
  once per scene: what shows of a source is the same part of its box everywhere. A press that moved
  the camera in twenty scenes took 40 to 70 ms before a single frame of the move. An item straight
  in its scene that only moves is stepped from where it began (`Move::plain`), with nothing looked
  up on the way.
- **Stream Deck key art has no words, and every option has its own picture and title.** The owner:
  "there should be icons specific to each option, and this goes for every stream deck key",
  "remove the embedded text names of the keys in the art, but ... make sure the Title for the key
  is set accordingly based on the options selected". `streamdeck/tools/make-option-icons.py` takes
  the words out of every pack picture (run it after `import-icons.py`) and draws the pictures the
  pack has none of into `imgs/pack/<palette>/options/` (the pack's own little screen with a
  drawing in it), listing them in `src/pack.json`. `src/titles.ts` is what each key calls itself
  (`setTitle` in every action's `show`); a title typed in Stream Deck wins. A new option gets a
  drawing in `DRAWINGS`, a line in `src/pictures.ts` and a title, or it shows the plain key.
  **Every key's picture is the pack's framed screen with a drawing in it** (the owner: "all keys
  for the plugin must be of consistent design language and styling"): since beta150 the arrange
  tools, slides, camera places, hook keys and plain keys are drawn there too (`copy-all`,
  `slide-*`, `camera-*`, `hook-*`, `plain-*`), not taken from the pack's older `tools`,
  `camera`, `capture` and `plain` groups, which stay listed only so a picture a key was given by
  hand still loads.
  Each key offered also has its own small icon in Stream Deck's list of actions
  (`tools/make-action-icons.py`, `ICONS`, white lines, 20 and 40 px, into
  `imgs/actions/<key>/icon`); the owner, of a list where all keys showed one of two drawings:
  "I'd like all of the stream deck buttons to get specific icons". A new key gets a drawing there;
  `tests/features.test.ts` fails if two keys share one.
- **Every key chooses its image from type lists, not an Image list** (beta156,
  `streamdeck/src/key-types.ts` and `key-types.json`). The owner: "instead of having an image list
  on all the streamdeck buttons, have a similar source type, scene type, etc style list relative to
  the button function"; then "I don't want any of the buttons, or the options specific to my
  stream scene collection, but I do want the specific icons I had"; and "Dolphin isn't handheld ...
  make as many scene and source types as possible and provide the proper respective icons". So:
  - **Any combination** (beta164; the owner: "I need all my original Scene type icons to exist in
    the types lists ... I want to be able to set any combination"). A Source type list offers its
    key's types first, then every other source type (`More: <group>`) and every scene type as
    `scene:<id>` (`Scenes: <group>`); a Scene type list offers every source type as
    `source:<id>` (`Sources: <group>`) after the scene types. `sourceTypePicture` and
    `sceneTypePicture` follow the prefix, so every resolver gets it; `distinct` drops a picture
    already offered higher in the list and marks a repeated name (*Console (scene)*). The
    Corners & Edges key, which had a look list only, has a Source type list too. The `only`
    lists are now what comes first, not all there is. Tested: every key offers every scene
    picture and every source type.
  - **Generic types, the owner's art.** Every type is a general one (Game, Retro game, Capture
    card, Facecam, Gameplay + chat, Holding screen ...; no product names either: "Stream
    controller", not the brand); a test fails on an owner's scene, source,
    app or device name in any list (`owners` in `tests/key-types.test.ts`). Each type's picture is
    the owner's pack art for that type *and the key's function* where there is one (`art` in the
    JSON, by family: `show` the *show hide* pictures, `shadow` *shadow by source*, `blur` the
    *blur <style>* pictures in the filter's style, `mode` the *scenes* layouts), otherwise the
    type's own picture (`base`: a drawing of `make-option-icons.py`'s `TYPES`/`MORE_TYPES`, a
    `devices` picture; never the pack's `filters/app-*`, see *Layout*). Scene types are the owner's *scenes*
    pictures under generic names (*dolphin gba* is **Console + handheld link**, and its source
    pictures *gba link 1/2* are *Linked handheld screen* and *Second linked handheld screen*: the
    owner, "Retro icon should be specific to GC+GBA"; *Retro gaming*, *Classic gaming* and *Retro
    game* have drawings of their own; *hd60s* is *Capture card*, the
    beta154 Live / Chat Live / Standby pictures *On air*, *On air + chat*, *Holding screen*) and
    `options/scene-type-<id>` drawings (`SCENE_TYPES` in `make-option-icons.py`) for the rest.
    Four families of drawings were added at the owner's word ("create as many device, status,
    style, activity icons as possible for every key that it's relevant to"): devices
    (`MORE_TYPES`, as source types in *Devices & audio* and *Cameras*), status (source types in
    *Status & holding screens*, reused as scene types), styles (`STYLES`, `options/style-*`: blur
    and mosaic looks, edges, shadow looks, transitions) and activities (`SCENE_TYPES`, also source
    types in *Activities*, offered only by the Scene Mode key). Show in Scenes offers every source
    type but the activities; each other key only what fits its job (`SOURCES`, `LOOK_KEYS`).
    A Blur style the pack has no blurred pictures of draws a source in the nearest one
    (`packBlurStyle`). The pack's *standby by source* pictures are not offered: without the words they carried all
    nine are the same mountain. Within one list no value, name, picture id or picture file repeats
    (tested).
  - **Settings.** `sourceType` (Source type, or *Mode type* on the Scene Mode key; ids append-only,
    the Scene Modes filter's *Mode type* in OBS offers every source type of the Scene Mode key's
    list, the same ids in the same order since beta182: `tests/mode-types.test.ts` reads
    `kTypes` in `scene-modes.cpp` and fails when the two differ), `sceneType` (Scene type), `look` (Blur style, Corner style, Shadow style,
    Transition, Position, Capture type). Each list starts with *Automatic*, value `auto`; unset or empty reads the same. Since beta160
    every key a user can add has one (tested from the manifest): the keys whose own list is what
    they do (Arrange tool, Dock Option, Slide to Edge, Set Aspect Ratio, Manual Window / Source:
    `OWN_LISTS`) have a Source type too, Capture Active Window and Move Source / Move Scene Item a
    Source type beside their look, Blur All a Scene type beside its Blur style (the owner: "no
    types selection for manual window/source? all keys must have the options"). `make-plugin-files.py` writes the lists into
    the pages from `typeLists()` (it runs node on `key-types.ts`), as static `<optgroup>`s with
    `placeholder` and the tip as the item's `title`.
  - **Resolution order:** a type chosen in a list; else the image kept from the old Image list;
    else Automatic as before (a Show in Scenes key: the pack's picture of the source by name, then
    the type its name speaks of, `typeOfName`, then its OBS input kind, both drawn as show-key art).
    Each entry of every list is checked to be what the key itself shows for it.
  - **Old keys keep their look.** A key's `picture` (the old Image list) is put aside once
    (`settle` in `actions/shared.ts`, `adoptOld`) as `oldImage` with `oldImageWhile`, the type
    settings at that moment; `keptPicture` shows it while they are unchanged. Where a type of the
    key's lists shows that very picture (`typeForKept`, tried with the key's own resolver), the
    type is set instead so the page says what it is. Choosing anything in a list, Automatic
    included, drops it. Hook and Manual Window / Source keys' old `sourceType` (beta155) is the
    value of their new Source type list (since beta160 drawn as the type with a badge, no longer as
    `hook-type-*`).
  - **A type and a function on one image** (beta160; `*Shown` in `src/pictures.ts`,
    `src/compose.ts`, `tools/make-badges.py`). With a type chosen on a key that also does
    something of its own (step, tool, option, slide, ratio, capture kind, blur style, destination),
    the image is the type's picture with that function as a badge, 54 x 36 px, top right
    (`BADGE_AT`); a Move Source / Move Scene Item key has a second badge top left for its filter's
    `linked` (flipped or not) or `apply_in` (this scene, a chosen scene), which `seen` keeps. The
    on/off mark stays top left on two-state keys: the badge goes over the marked file
    (`layersOf`). Badges are drawn beforehand in every palette (`imgs/pack/<palette>/badges/`,
    listed in `src/badges.json`, SVGs in `svg/badges/`), from make-option-icons.py's drawings or
    their own (`OWN`); the combinations (types x functions x palettes x on/off) are too many to
    draw, so the plugin lays them together when a key is shown: plain Node (`node:zlib`) PNG
    reading and writing, a `data:image/png;base64` URL to `setImage`, cached per combination. A
    PNG, not an SVG with the PNG inside: Stream Deck takes PNG data URLs as it takes files, and
    whether its SVG renderer draws an embedded raster was not something to find out on the
    owner's deck. **Automatic is unchanged**: no type, no badge, the same file path as before
    (tested for every function and setting). A new key with a function gets a `*Shown` function,
    a badge per function and a Source type in `SOURCES`; run `make-badges.py` after
    `make-option-icons.py`. Not seen on a Stream Deck.
  - **Layout** (beta166; `layout`, `layoutList` and `LAYOUTS` in `src/key-types.ts`, `laidOut` in
    `src/pictures.ts`, `src/layouts.json`). The owner: "every icon should have a standalone version,
    live/no chat version, and a component/chat version", then "perhaps have a selector to choose the
    layout and a second selector for the specific type". Every key with a Source type or Scene type
    list has a *Layout* list just before it (`make-plugin-files.py` puts it there): `auto`
    *Automatic*, `standalone`, `live` *Live (no chat)*, `chat` *Live + chat* (append-only). It is
    **not** one of `typeLists` (so `typeForKept` never sets it) and not in `snapshot` (choosing a
    layout keeps an image from the old Image list, laid out). Automatic is unchanged: `laidOut`
    returns the very `Shown` it was given (tested). The layouts are the pack's game capture and
    game component scenes (02/03): `make-option-icons.py`'s `layout_pictures` takes the gamepad out
    of them (`GLYPH`, the frames `layouts/live-frame`, `layouts/chat-frame`) and draws each type's
    drawing in the panel (`PANEL`, `LAYOUT_SIZE` 1.1) as `layouts/<live|chat>-<drawing>`, for every
    drawing a source type's `base` or a scene type's `picture` is, and those of `GLYPH_OF` (the
    pack's scene pictures by the drawing of what they show): 100 drawings, 202 pictures a palette
    with the frames, status copies by `make-state-icons.py`, SVGs in `svg/keys/<palette>/layouts/`.
    **One template per layout, for every type** (beta166's second pass; the owner, of the first
    contact sheet: "they should all be consistent. for the live the square camera image should be
    in the same position for all, but the window icon appears to have it moved to the bottom.
    also, App 3D, or any app type should not have a specific letter or anything. it should only be
    images relevant to the source, capture, type etc. also, all the standalone icons appear to
    have the images offset to the left. make them all centered. fix the icons universally"). So:
    game, window and capture card are drawn in the template too (the pack's 05 to 08 put the
    camera elsewhere or show a bar; the pack's scenes stay as scene types); the three app types
    that were the pack's lettered `filters/app-blender`, `app-zbrush`, `app-fusion-360` (and
    their show, shadow and blur art) are drawings now (`type-app-3d` a wireframe cube,
    `type-sculpting` a bust and a loop tool, `type-cad` a set square and a ruler; no type picture
    is a program's logo or letter, tested; an old key's hand-chosen app picture still loads); and
    **every drawing is centred** (`centred` in `make-option-icons.py`, by the ink's bounds,
    `bounds`, applied to every entry of `DRAWINGS` and to the badges' `OWN`): `SCREEN` is now a
    box round the key frame's centre (`FRAME` 14..129 x 17..81, centre 71.5, 49), `ERASE` what is
    cleared of the pack's own glyph. Up to beta164 every key drawing sat 7.5 px left of the
    frame's centre. The pack's small camera in the screen's bottom right corner is the pack's own
    (its app pictures have it) and stays. Tested: every options picture, layout picture and badge
    has its ink's middle within 2 px of its frame's, panel's or badge's middle.
    `laidOut` goes by the picture the key would show: a Source type's function art (eye, shadow,
    blur, mode) is taken back to the type's `base` (`typeBehind`), then `byPicture`, then
    `glyphOf`; a picture with neither (the standby image's, a key on Automatic, a kept image) is laid,
    smaller, into the frame's panel when the key is shown (`inset`; `laidIn`/`shrink` in
    `src/compose.ts`, the key's whole picture, `crop`), and the on/off mark is put on that whole
    (`imgs/marks/on|off.png`, the off look as `make-state-icons.py` makes it). *Standalone* changes
    only the six pack scenes that are layouts themselves (`standalone`): their drawing alone.
    Every action goes through `imageOf`/`showOnOff` with the key's settings (not its palette
    alone), so there is no per-action code. Badges and marks are laid as before. Not seen on a
    Stream Deck.
  - **Stream Deck's own image menu**: titles are documented (setTitle "can only be set by the
    plugin when the user has not specified a custom title"); for images the SDK's types say only
    that state images "can be overridden by the user", nothing of setImage against a user's image.
    It is believed, not proven, that a user's image wins. Not tried on a Stream Deck.
- **The Scene Mode key** (`src/actions/mode.ts`, UUID `.mode`, beta155; tied to one filter since
  beta178) is for the Scene Modes filter through its vendor requests: `ListSceneModes`,
  `GetSceneMode` and `SetSceneMode` with `how` `on`, `toggle`, `next` or `none`; the
  `SceneModeChanged` event (`obs.on("mode")`) makes every Scene Mode key look again. The owner,
  of beta174: "the scene mode button when set to toggle needs to actually have icons that change
  to the respective mode icon. Also how does toggle work with more than two scene modes?", then
  "allow for the mode key to have a layout/mode type selection for each associated mode. Also,
  the key should connect to the selected scene mode filter, not individual modes in all filters,
  and it should allow configuration of the specific modes as desired, whether it's on, off,
  toggle, or next". So (`src/modes.ts`, all pure):
  - **Settings**: `modeFilter` (`scene␟filter`, the *Scene Modes* list, `getModeFilters`),
    `press` (`on` as it comes, `off`, `toggle`, `next`), `mode` (a mode id, for on and toggle;
    the *Switch to mode* list (*Mode* up to beta179), `getFilterModes`, refreshed by the page's script when `modeFilter` changes),
    `longPress` (`none` as it comes, or the same four), `longMode` (unset: `mode`), `holdMs`
    (`HoldPress` in `src/hold.ts` and `withHoldBar`, as the Stream and Record keys), and
    `perMode` (`{ <id>: { type?, layout?, skip? } }`). A key saved before (`target`
    `scene␟filter␟mode id`) is moved once by `migrateModeKey` (its press stays). Ids are a
    filter's own (`m1` in two filters are two modes): choosing another filter clears `perMode`,
    `mode`, `longMode` and `modeFor` (`modeFilterWas`).
  - **The page: a mode, then its settings** (2026-11-18; the owner: "the scene modes key is very
    long in the configuration when the different modes are stacked. allow the mode to configure
    to be selected from another selector under the scene modes selector, and have it's
    configurations configurable"). In order: *Works with* (as on every page); *Scene Modes*;
    *Mode settings* (`modeFor`, the filter's modes; *Settings for* up to beta179) and right
    under it that mode's *Use in Next*
    (`modeUse`), *Layout* (`modeLayout`) and *Image* (`modeType`); then an open *Key* fold-out
    with *On press*, *Switch to mode* (`mode`; *Mode* before), *Long press*, *Long press mode*,
    *Hold time* and *Palette*. The key-wide *Layout* (`layout`) and *Mode type* (`sourceType`)
    rows are gone from the page (`page(..., lists=False, palette=False)` in
    `make-plugin-files.py`; the tests know `mode` as the key whose type lists are per mode) but
    are still read for keys saved with them, with exactly the old precedence: `layout` behind
    every mode without its own Layout, `sourceType` behind the key's own mode only (extended to
    every mode it would change what Toggle and Next mode keys show for the other modes). The
    own mode's *Image* list loads `sourceType` so the page shows what the key shows; an edit
    there takes its place (`sourceType` set to `auto`). Which mode it was loaded for is kept
    (`modeTypeKeyWide`), so changing *Switch to mode* reloads the lists and is never read as an
    edit of the Image (it neither writes the old mode an image nor erases `sourceType`; tested).
    *Mode settings* is chosen for the user
    when empty: the key's `mode`, else the filter's first mode (`editModeSettings`' `firstMode`,
    read in `upToDate`). Tested: an old key with `layout`/`sourceType` and no `perMode` shows
    the same image, title and state after its page is brought up to date, for its own mode, another
    mode and none (`tests/obs.test.ts`); the page's order and labels (`tests/key-types.test.ts`).
    Plugin 0.28.0.0.
  - **Each mode's settings on a generated page**: one *Mode settings* list (`modeFor`, the
    filter's modes) and, under it, *Use in Next* (`modeUse`), *Layout* (`modeLayout`) and *Image*
    (`modeType`): `modePictureLists()` in `src/key-types.ts`, the key's own Layout and Mode type
    lists under those settings, kept out of `typeLists` so `typeForKept` never sets them.
    `editModeSettings` (on willAppear and every didReceiveSettings) loads the chosen mode's entry
    into the three lists when `modeFor` changes (`modeForWas`) and stores them back when they
    change. Chosen over rows built by a page script (sdpi-components' API would have had to be
    driven by hand, untried) or a fixed number of slots; Scene Fit's *Settings for* in OBS works
    the same way. That the page shows the values the plugin writes back (`setSettings` →
    didReceiveSettings in the page) is believed, not seen on a Stream Deck.
  - **Next mode** sends the filter's own `next` while every mode is used (`How::Next` in
    `scene-modes.cpp`: the mode after the one on, in order, round again; from none, the first;
    never to none). With a mode left out (`skip`) the plugin reads `GetSceneMode` and sends `on`
    with the next used mode after the one on (`modeRequest`): two presses inside one round trip
    can then land on the same mode. *Toggle* with more than two modes goes only between its mode
    and the one before (`How::Toggle`); the README says to use Next mode to go through them.
  - **Image and title** (`shownMode`, `followedModePicture` in `src/pictures.ts`,
    `followedModeTitle`): *Switch on* shows its own mode, lit while on, titled with its name, as
    before. The others show the mode that is on, titled with its name, or the plain mode key and
    *No mode*; lit: Toggle while its own mode is on, Switch off and Next mode while any is. A
    mode's picture: `perMode[id].type`; for the key's own mode the key's Mode type, then the
    image kept from the old Image list; then the mode's *Mode type* in OBS, the type its name
    speaks of (*GBA* is a handheld), then `options/mode`; drawn as a mode (`art.mode`). Its
    Layout: `perMode[id].layout`, else the key's. `remembered` keeps, for the three that follow,
    the mode that was on (`Seen.id`, under `for` = the target + `|follows`); a Switch on key keeps
    what it kept before.
  - Tested against a stand-in server in `tests/obs.test.ts` (an old key, Next with every mode
    and with one left out, Switch off, Toggle, per-mode pictures and layouts, Automatic, a long
    press, OBS gone) and `tests/key-types.test.ts` (the per-mode lists), not against the real
    filter or on a Stream Deck.
