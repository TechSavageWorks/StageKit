# Things that will bite you (part 11 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Outline corners, matching widths, the outline through Morph, the glow** (2026-11-19; the owner:
  "the Outline filter should have corner types configuration", "the outline seems thicker than the
  scene outline objects", outlines "semi-transparent" during a Morph, "the glow feature is not the
  quality I expect"). `outline_corners` (by number, append-only: 0 *Follow the source*, as it
  comes; 1 rounded, 2 bevel, 3 notch, 4 scoop, Corners & Edges' styles + 1) and
  `outline_corner_size` in both filters (controls shared: `add_outline_corner_properties`,
  `add_intensity_property`, `outline_glow_defaults` in `look-paint.*`). Not 0: the line is a shape
  round the box (the source rect, or its panel, in `stagekit-shadow.effect`'s `box_line`; per
  item in Scene Shadow: `LookPaint::draw_item_ring` / `draw_box_ring`, technique `BoxRing`, into
  a ring canvas per frame or per layer, which `compose(..., ring)` / `compose_layers(..., rings)`
  read instead of dilating the silhouette; the box is **what shows of the source** (`VisibleRect`
  in `look-paint.*`, techniques `RectFirst`/`RectReduce` in `stagekit-looks.effect`, blocks of 8 by 8
  reduced on the card to one 32-bit float pixel, nothing read back; `rect_tex` in both effects; the
  item drawn by itself with `item_picture`, Morph's part with `cropped`), so see-through margins (a
  widget's, a capture's) no longer stand the line off the picture on some sides; `outline_corners`
  5 is *Square* (a rounded corner of no size). **Never pick between a value and a far-off "empty"
  one with `lerp`**: Direct3D's lerp is a + t(b - a), and with the first build's 1e9
  sentinel it lost up to some 32 of the picture's pixels, which put the owner's square lines off
  their pictures and lost their bottom sides (OpenGL here computed it exactly; the tests never
  saw it). The sentinel is 65536 / -1 and the shaders pick with `a * (1 - t) + b * t`. A source
  filling under nine tenths of that rectangle (alpha summed by `AreaFirst`/`AreaReduce`, `Seen`),
  or turned (`box_turned`), keeps a following line: the ring canvas holds the box lines in alpha
  and those sources in red, both drawn with `GS_BLEND_OP_MAX` (`draw_box_ring`, `draw_follow`,
  technique `FollowGate`), and `line_reach` dilates the red (`follow_tex`). The outer corner is capped (`line_corner`) so the box's own square corner stays under the line, and the line never lies inside the box; Morph draws it in `Pass::Ring` at each part's quad
  with its weight, so the run's cross-fade fades it). **Scene Shadow's shadow is thrown by the
  outlined shape** (technique `Outlined`, `LookPaint::outlined_`), as the per-source filter's
  always was (its card includes the line). Widths were measured equal (10.00 px at scale 1 and
  a half, shadow off); the thicker look was that difference: the per-source shadow starts past the
  line, Scene Shadow's started under it, and had square corners behind a rounded line. In Morph,
  a source in both scenes and one in one scene were already right (solid; the line's alpha equals
  the source's, in linear light); what went see-through was **two different sources changing into
  each other**: their silhouettes were mixed like their pictures, so a shape one lacked counted
  half. The Cast pass now draws that pair at `1 / max(t, 1 - t)` strength. *Intensity*
  (`glow_intensity`, %, 100 as it comes: `densified`, `1 - (1 - a)^k`, a soft knee, no clip). The
  blur for shadows (`KawaseBlur(true)`: 16-bit, one more level at half the step, a full-size tent
  at the end) and Shadow, Glow & Outline's final picture (`tr_final_`, 16-bit, written in linear
  light when OBS draws in linear light, `out_linear`, read without an sRGB view) take the steps
  out of a soft tail: in eight bits one alpha step near black is some thirteen levels on screen.
  Scene Shadow's output is dithered by 0.9 of a level (`finished`). Tested in `[outline and glow:
  ...]` (`outline_glow_test`, alone: `STAGEKIT_TEST_ONLY_OUTLINE_GLOW`; `docs/images/outline-glow.png`
  from `$out/outline-glow`). Only OpenGL.
- **Outline designs** (`outline_design`, by number, append-only: 0 Solid, as it comes and as every
  saved filter reads; 1 Double line, 2 Dashed, 3 Dotted, 4 Gradient, 5 Neon, 6 Inner line, 7
  Marching dashes, 8 Travelling gradient, 9 Pulse, 10 Shimmer, 11 Rainbow; the owner: "would be
  nice to have some additional outline/border types and designs as well as maybe some animated
  and/or procedural ones"). The same keys in Shadow, Glow & Outline and Scene Shadow
  (`outline_color2`, `outline_dash`, `outline_gap`, `outline_speed`, `outline_neon`), one struct
  (`OutlineDesign` in `src/look/look-paint.hpp`, inside `ShadowLook`), one set of controls
  (`add_outline_design_properties`, shown per design by the list's callback, never a slider's)
  and one uniform helper (`DesignUniforms`: `design_kind`, `design_color2`, `design_dash`,
  `design_gap`, `design_phase`, `design_turn`, `design_pulse`, `design_glow`, the same names in
  both effect files, set at every run of a technique that draws a line). The shader text
  (`design_at`, `design_rgb`, `dash_cover`, `along_box`) is in both effect files: **change the two
  together**. What it rests on:
  - **Solid costs nothing and is the line as it was**: the design is mixed in by
    `step(0.5, design_kind)`, and nothing ticks. Time is OBS's video frame time, wrapped in
    double precision in `DesignUniforms::set` into a phase (0..1), a turn (0..1) and the pulse's
    level, so a shader never sees a large number (the Direct3D lesson). *Speed*: pixels a second
    for Marching dashes; 600 is one round a second for Travelling gradient, Shimmer and Rainbow;
    100 is one pulse a second; 0 stands still.
  - **A box line** (corners Square, Rounded, Bevel, Notch, Scoop) goes by how far round its box a
    point is (`along_box`, clockwise from the top left, a whole number of dashes or dots round
    it, a corner in the middle of a dash) and how far across the line (`d_in`, `d_out`). In Scene
    Shadow `BoxRing` works that out per source and writes it beside the line: alpha is still the
    whole line (what throws the shadow), green how much of the line is there, blue what its
    colour goes by; `Ring` reads them. **A line that follows a shape** (corners *Follow the
    source*, text, turned sources) has no box: Shadow, Glow & Outline goes by how far round the
    rectangle that shows of the source a point is, seen from its middle (`around_middle`, no
    `atan2`); Scene Shadow, whose last pass is the whole canvas, by the canvas's diagonal
    (x + y), one pattern for the scene, so dashes there are slanted cuts and travel right and
    down. Across such a line only quarter steps are known (the four rings of the reach loop):
    Double and Neon are coarser there and Dotted is dashes the line's width long.
  - **The drop shadow is thrown by the whole line.** Scene Shadow's `Outlined` reads alpha only;
    Shadow, Glow & Outline draws its `Outline` pass once more with Solid (`tr_plain_`) when a
    design and the shadow are both on. **Neon is a tube with a halo of light past the line** (after beta217; the
    owner, of beta212's, which kept its glow inside the line's width and went to white: "neon
    just looks white"). The line is whole (its shape is Solid's, so the shadow and the room it
    throws are the line's), coloured by `design_rgb`: brighter along its middle, towards white by
    no more than the colour is bright, a black line a dim rim. The halo is **one more blur,
    only while Neon is chosen** (`halo_blur_`, a second `KawaseBlur`, made when first wanted),
    of the sources with their line (Scene Shadow's `outlined_`, made for Neon without a shadow
    too; the per-source filter's card), read as `saturate(2a)` squared, so it is whole at the
    line's edge and gone at the reach: `OutlineDesign::halo_reach` = width x `glow`
    (`outline_neon` %, 10 to 400, 150 as it comes; it was the glow's share of the width, 10 to
    90), blurred at `kHaloBlur` (1.4) a pixel of reach. `DesignUniforms::set_halo` sets
    `halo_tex` and `halo_color` at every run of `Ring` and `Compose` (a stand-in and no light
    for every other design: times nothing, so they are bit for bit as they were; `design_glow`
    is gone from both files). The light's colour is the outline colour at full brightness with
    as much alpha as it is bright; under 0.12 it is the second colour's if brighter (the
    control shows for Neon), else none. Scene Shadow screens it onto what is under the sources
    in linear light (`laid_amount`, so it fades as one with its source, and Morph carries it
    through `compose`); Shadow, Glow & Outline lays it over the shadow and under the card and
    takes room for it (`padding_for`, so the items are settled as for any room). Not with an
    outline *Made from: the image*. No flicker with Speed: not asked for.
  - **Inner line** needs a box line: inside the box down to a hole with the line's corners, no
    line outside (a following source keeps a solid outer line). In Scene Shadow it lies on its
    source (`Ring`, over the whole pixel, faded with the source by `Split::there`), so every
    source stacked above takes it out of the ring canvas first (`LookPaint::cover_ring`, and in
    `draw_item_ring`; `ShadowLook::inner_line`). Morph's own ring drawing does not, so during a
    morph an inner line can show on a source above it.
  - `lerp_look` carries the design (`lerp_design`: the kind changes half-way; sizes glide only
    between two of one kind). A picture-filled outline (*Made from: the image*) takes a design's
    shape but keeps the image's colours.
  - Tested in `[outline designs: ...]` (`outline_designs_test`, alone with
    `STAGEKIT_TEST_ONLY_OUTLINE_DESIGNS`; contact sheet `docs/images/outline-designs.png` from
    `$out/outline-designs`). Only OpenGL.
- **Outline designs filled with a pattern** (`OutlineDesign::Aurora` 12 to `Embers` 26, appended:
  Aurora, Plasma, Lava lamp, Waves, Nebula, Gradient flow, Starfield, Bokeh, Rays, Circuit board,
  Hex grid, Matrix rain, Tunnel, Ripples, Embers; then 27 CircuitTraces and 28 DataLines, with the
  circuit file as a third in `kFiles` / `file_of`; then 29 Mesh, 30 Halftone, 31 DotGrid, 32 HexWire
  and 33 HexMosaic from the fourth file; `pattern()` is `Aurora` to `kLast`; `kTechniques` in order;
  `src/look/outline-pattern.*`; beta215). The owner: "can any of the new background animations
  have counterparts for the outlines/borders?" The line's shape is whatever it was; its colour at
  each pixel is read from a picture of the pattern.
  - **Nothing of the patterns is in the outline's shader files.** `outline_pattern_texture` draws
    the pattern with Ambient Background's two pattern files (`kFiles`, `file_of`: the first ten
    and the later ones, each loaded when first asked for; every uniform set at every run, Detail
    fixed at 0.5) into a small picture, half the size it is shown at; the two
    outline effects gained only `pattern_tex` and `pattern_on` and one line each
    (`colour * (1 - pattern_on) + pattern * pattern_on`: times one and plus nothing while off, so
    designs 0 to 11 are as they were, bit for bit). `DesignUniforms::set(design, pattern,
    stand_in)` sets both at every run of a technique that reads them (`stand_in`, any texture,
    while there is no pattern: Direct3D draws nothing while a uniform has no value). In the
    shaders a pattern kind is a solid line (`design_at` gives 1, 0). If the patterns' file does
    not load, the line is the outline colour and the log says once `Outline patterns are not
    available (...)`. Do not move pattern maths into the outline effect files.
  - **One picture per (pattern, three colours, size, moment, picture size) a frame**, for all who
    ask (`g_entries`, used only in a graphics context); at Speed 0 it is drawn once and kept. A
    picture not asked for in 2 s is let go of (at the next asking, or by a tick callback when
    nobody asks), all of them at unload (`outline_pattern_stop`). The moment is the video frame's
    time, wrapped to the 240 s loop in double precision (Speed 60 is Ambient Background's 100 %).
  - **Where the pattern lies**: Scene Shadow and Morph (`LookPaint::compose`) draw it over the
    canvas, so the lines of every source are windows onto one pattern. Shadow, Glow & Outline
    draws in the source's space and does not know where the source is on screen: the pattern lies
    over the source and its room, sized as on the canvas (canvas height over the picture's, and
    by the shown scale with sizes in screen pixels, `pattern_shown`), and goes with the source.
    An outline *Made from: the image* keeps the image's colours.
  - Settings: the outline colour is colour 1, `outline_color2` colour 2, `outline_color3` (new)
    colour 3, `outline_pattern_scale` (new, %, *Pattern size*), `outline_speed`. `lerp_design`
    mixes the new two between two of one kind. Grid pulse was left out: in a line a few pixels
    wide it is ground colour with a tick every 150 px. Sun grid too: a view with a horizon, not
    a texture. A new pattern for both goes at the end of both lists (`kPatternTechniques`,
    `OutlineDesign` + `kTechniques` + the names in `add_outline_design_properties`).
  - Tested in `[outline patterns: ...]` (`outline_patterns_test`, alone with
    `STAGEKIT_TEST_ONLY_OUTLINE_PATTERNS`; contact sheet `docs/images/outline-patterns.png` from
    `$out/outline-patterns`); it also writes designs 0 to 11 at speed 0 to
    `$out/outline-patterns-same`, to compare with another build's. `stagekit_test_outline_patterns`
    (a global proc) gives the pictures held and drawn; the setting `test_pattern_effect` on either
    filter names another file in the patterns' place. Only OpenGL.
- **Position X, Position Y and Rotation** (`src/common/pattern-frame.hpp`, `PatternPose`,
  `pattern_frame`; the owner: "the ambient background image/animations and shadow
  outlines/animations should have similar transform controls as the blur/mosaic feature with x,
  y, and rotation controls"). Offsets in % of the picture (-100 to 100), rotation in degrees
  clockwise (-180 to 180, the mosaic's *Rotation* label), **all 0 as they come, and at 0 every
  value handed to a shader is exactly what it was before** (tested against the keys absent).
  Ambient Background: `base_pos_x`, `base_pos_y`, `base_rotation`, for every base. An image or
  source is turned in `PSLayer` (`pose`, a 2x2 matrix in uv worked out on the CPU in pixels, and
  `pose_shift`; both set at every `draw_layer`, the identity for the live and kept layers); the
  layer's own wrapping fills what a turn uncovers, so there is no cover scale and no empty
  corner, and the drift is turned back on the CPU so it stays across the screen. A pattern:
  the three patterns files' vertex shader turns the uv (`frame`, `frame_shift`, **set by both
  users of those files at every run**: Ambient Background and `outline-pattern.cpp`); the
  pattern is drawn as for the screen the turned picture fits in (`aspect` and `scale` are
  adjusted), so its uv stays within 0..1 and features keep their size; the few patterns that
  ignore `scale` (Lava lamp, Ripples, Rays) come out larger when turned. Outlines:
  `outline_pos_x`, `outline_pos_y`, `outline_rotation` in `OutlineDesign::pose`, read by
  `read_outline_design` for both filters, carried by Morph (`lerp_design`, between two of one
  kind). A pattern fill: the pose is part of the shared picture's `Key`. The designs that go
  round the border (`OutlineDesign::turns()`: Dashed, Marching, Gradient, Travelling, Shimmer,
  Rainbow): the rotation alone, added on the CPU to `design_phase` / `design_turn` (rotation /
  360; the two shaders no longer gate those by design, the CPU sends 0 where nothing moves).
  X and Y mean nothing to a line set out along its border and are shown for pattern fills only;
  the other designs show none (`design_modified`). Tested in `[pattern transform: ...]`
  (`pattern_transform_test`, alone with `STAGEKIT_TEST_ONLY_PATTERN_TRANSFORM`, frames in
  `$out/pattern-transform`). Only OpenGL.
- **Outline design Ambient Background** (`OutlineDesign::Ambient` 34, appended; the owner: "a
  border/shadow/outline option to follow the ambient background setting for pattern, but also
  background image or live, including mosaic and blur configurations"). The line shows an Ambient
  Background's finished picture, in both Shadow, Glow & Outline and Scene Shadow. Settings:
  `outline_ambient` (*Background*, a string: "" *Automatic* as it comes, or a background's name;
  followed on a rename, `renamed` in `outline-ambient.cpp`), `outline_ambient_bright` (*Fill
  brightness*, 0 to 300 %, 130) and `outline_ambient_sat` (*Fill saturation*, 0 to 300 %, 120);
  `outline_pattern_scale`, `outline_pos_x/y` and `outline_rotation` lay it out as for a pattern.
  - **The picture is the one the background drew** (`src/ambient/ambient-frame.*`): every Ambient
    Background joins a registry when made (`ambient_frame_join`, a number never used twice, a weak
    reference), publishes its finished texture and the video frame at the end of each `render`
    and leaves in its destructor, in the graphics context. `ambient_frame_get` hands out that
    texture; one not drawn in the last two frames (in no scene on show) is drawn once into a
    scratch texrender, for everyone asking that frame. Nobody draws the background a second time.
  - **Which background** (`outline-ambient.*`): `outline_ambient_choice` turns the name into a
    number the `OutlineDesign` carries (`ambient`); `outline_ambient_resolve` gives the answer
    kept for (choice, scene), **never looks anything up itself**, because it is called while
    drawing: OBS draws the main view holding the view's channel lock, which
    `obs_get_output_source` (in `scene_on_screen` without the frontend) takes again; the first
    build hung there. The lookup is made by a tick callback (`look_tick`, when a background comes
    or goes and four times a second) and by `outline_ambient_warm` from each filter's tick, so the
    first drawing has an answer. Automatic: the first Ambient Background in the filter's scene
    (Scene Shadow: its own scene; groups looked into), then the one in the scene on screen (the
    source filter starts there), then any; a named one that is gone reads as Automatic. The scene
    is held weakly and a choice not asked for in 5 s is let go of.
  - **Laid out** by `data/effects/stagekit-outline-ambient.effect` (its own file: refused, only this
    fill goes, logged once, the line is its outline colour) into one picture per background,
    size and layout a frame, shared (`Key`); every uniform set at every run; mirrored at the
    edges. Scene Shadow: the picture is the canvas, so the line shows the background where it
    lies (at the defaults exactly the background, then lifted). Shadow, Glow & Outline: the
    source's own picture, at the canvas's scale, **the background's middle on the source's
    middle** (`AmbientCover`): the filter does not know where the item is on screen (one source,
    many scenes). Brightness and saturation are the fill's own (`PSFill`).
  - Morph carries it (`lerp_design`: the nearer side's background, brightness and saturation
    mixed), and Scene Blur's `lay_over` with the rest of Scene Shadow's look. **The drop shadow
    and glow do not take it**: a shadow in the picture's own colours exists (`shadow_fill`), but
    one in the background's would be another texture through both filters' shadow passes; not
    done.
  - Tested in `[outline: filled with an Ambient Background ...]` (`outline_ambient_test`, alone
    with `STAGEKIT_TEST_ONLY_OUTLINE_AMBIENT`; frames in `$out/outline-ambient`, with
    `STAGEKIT_OUTLINE_AMBIENT_FRAMES` a few moving ones). `stagekit_test_ambient_frames` and
    `stagekit_test_outline_ambient` (global procs) give the backgrounds known, the extra
    drawings and the pictures held. Only OpenGL.
- **Frame time** (`src/common/timing.*`, `src/common/scene-rev.*`; the harness `tests/collection-perf.cpp`,
  `tests/make-perf-collection.py`, `tests/run-perf.sh`, `tests/perf-compare.py`). The owner's
  *Average time to render frame* went from under 1 ms to 1.1 ms: all of it `tick_sources` (0.25 to
  0.45 ms median), none of it drawing. What was established:
  - **Measure before claiming a saving, with the harness, and give its numbers.** `run-perf.sh
    <build dir>` writes the synthetic collection (18 scenes, 36 Fit to Space, 23 shadows, 14 Show in
    Scenes, 10 Link Visibility, 4 Standby: the shape of the owner's, nobody's sources) **on a quarter
    canvas** (`--scale 0.25`), shows Live, Chat Live, Standby and then nothing (`(off)`), and prints
    per kind: instances, µs a frame, µs a frame without ticks of 1 ms or more, and per call mean,
    p50, p95 and max. At 2560x1440 llvmpipe draws a frame in 0.3 s, and every timer (4 Hz, 10 Hz)
    then fires at every tick: the first baseline said Ambient Background cost 40 µs a tick, which
    was its 10 Hz look running every frame. Fit to Space's read-backs wait for llvmpipe (the ticks
    of 1 ms or more); compare the "without" column. `PLUGIN=` measures another build the same way.
    The frontend's "Tried to call ... with no callbacks" lines are dropped before formatting, or
    every `scene_on_screen()` cost a formatted log line OBS does not have.
  - **`stagekit_timing_take(out string json)`** gives per kind the calls, µs, p50 and p95 per call
    (`Spread`: eight buckets per doubling), the longest, the ticks of 1 ms or more apart
    (`tick_long_us`), and StageKit's ticks per frame (p50, p95, max: `frame_add`, keyed by
    `obs_get_video_frame_time`). The 30 s log lines are ms with three decimals, plus one line for all
    of StageKit's ticks a frame when over 0.1 ms. `stagekit_test_looks` counts the periodic looks
    below that were not skipped, and every scene signal by name (what keeps changing at rest).
  - **`scene_revision()`** goes up on every `item_add`, `item_remove`, `item_visible`,
    `item_transform`, `reorder` and `refresh` of every scene and group (connected at the first call
    and at `source_create`; the signal only counts). A periodic look that depends only on what is in
    the scenes compares it and is skipped when nothing changed, with a slow look anyway:
    Show in Scenes' *Follow what is shown* (still on its quarter second, skipped unless the revision,
    a press, its settings or loading changed, or the last look found a mode settling; a look every
    2 s anyway), Link Visibility's *Follow sources* (every tick as before when one of its
    items or leads changed or no state is followed yet, else every fifteenth tick), a shadow's scale check
    (every 20 ticks only when the revision, the scene on screen, the source's size or its settings
    changed, else every 120) and its *Keep it on screen* (also while an item has not been still for
    0.4 s yet), and Ambient Background's sources (10 Hz only on a change of revision, scene on
    screen or settings, else 2 Hz). **Anything that changes what those go by without a scene signal
    must call `scene_revision_bump()`**: a Link Visibility that takes another state or is switched
    off, a Show in Scenes switch turned (`enabled_cb`) do. A size change of a source in a scene that
    is not drawn sends no signal (OBS signals it in `scene_video_render`), so a look that depends on
    sizes compares the size itself.
  - **`refresh_item` is quiet** (`scene_signals_quiet`): setting an item's position to itself made
    OBS signal `item_transform` at every measure, twice a second in a shown layout scene, and every
    look above ran as if something had moved. It counts a change only when the box did change.
  - **A shadow's scale is not taken when it goes straight back** (`prev_sx_`): in a bounding box the
    scale read depends on the room the shadow takes, and the room on the scale. Rounded to pixels
    the two took turns between two values for good (34 and 35 px on the synthetic captures; also in
    beta162), moving every item showing the source by a pixel and back three times a second. A
    scale that returns to the one before, by under 2 %, is that cycle and is kept as it is.
  - `shown_scale` measures only the item wanted and groups and nested scenes on the way: a source's
    size goes through all its filters, and measuring every item cost 26 µs a look.
  - Settings a tick needs are kept behind a `shared_ptr<const ...>` made in `update` (Link
    Visibility's `Config`), never copied each tick; Standby copies its image's strings only when it
    makes the image again.
  - **Periodic jobs start at `stagger_phase(source, period)`** (the source's uuid), so a dozen
    filters with one period do not all work in one frame (p95). Not done: Fit to Space's own ticks
    (its idle and glance rules above stand), Standby's 4 Hz stand-in look (a Scene Standby's list is
    not a scene signal), the window switchers.
  - Before and after on the synthetic collection (µs a frame of StageKit's ticks, without those of
    1 ms or more): Live 169.5 to 98.6, Chat Live 163.3 to 106.8, Standby 137.3 to 98.4, nothing on
    screen 138.4 to 77.0. Link Visibility 2.9 to 0.7 µs a tick, Shadow 2.2 to 0.9, Ambient
    Background 13 to 3.5, Show in Scenes 0.6 to 0.3. Fit to Space, untouched, is now the largest.
<!-- ==== end scene-filters:perf ==== -->
