# Things that will bite you (part 10 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Scene Fit and Fit to Space share one engine** (`src/placement/fit-engine.*`, beta155). A Fit
  to Space is one `FitEngine` and one `FitScan` (`fit-item.cpp` keeps only its window and
  registration); a Scene Fit (`stagekit_scene_fit`, `src/placement/scene-fit.*`) is one
  `FitEngine` per entry and one `FitScan` per way of measuring. The engine's tick is cut into
  steps, `prepare` (hidden, coming back, kept size, own visible-pixel cut), `motion` (off
  screen, dragged by hand, anchor), `observe` + `solve` (what is in the way, the goal),
  `publish_claim`, `advance` (the glide) and `apply`, and `FitEngine::tick` calls them in the
  order the old `FitItem::tick` did: change them there, never in one host only. Scene Fit
  works its entries out in the order of *Fitted sources*, top first, then bottom first, and so on
  in turn (up to eight passes, `kPasses`; four, all top first, up to beta194) while one entry's
  new claim moves another's goal, before any glide
  starts: each entry sets off once per change, all in one tick. The list's order is a priority
  only with the Scene Fit's *Priority by list order* (`set_entry_index`; see *Space priority*);
  *Take over Fit to Space* copies `space_priority` per entry and the first filter's
  `list_priority`. An entry's settings are
  `fit|<source>|<Fit to Space's key>` (the self-written ones too: anchors, `keep_w`, `orig_w`
  and the like;
  `kOwnSettings` matches on the last `|` part), but its two lists are `fit_<the name in hex>_skip`
  and `..._share_scenes` (`fit_list_prefix`): a PickList's setting cannot hold a bar and a
  source's name may. The overlap switch `skip_fill_on` is one for the whole Scene Fit, so the
  *Fit to Space Overlap* key works on it. Every entry always carries its own settings (seeded by
  `fit_entry_defaults`, gap 30); with *All sources* the unlisted sources are entries of the same
  kind (see the all-sources entry above). The window has a group per entry
  (`fit|<source>|g`, controls from the shared `fit_add_controls`), only the one chosen in
  *Settings for* (`fit_for`) shown, kept in step with the list by `pick_list_on_change_for`.
  *Take over Fit to Space* (`take_over`) copies each enabled Fit to Space's effective settings
  (defaults included: Fit to Space's gap is 80, Scene Fit's 30) and switches it off. A
  stand-in twin of an entry is not in the way of the others (its item's claim holds that room).
  **Settings: Same for all sources** (`settings_mode`, by number, append-only: 0 *Each source its
  own*, as it comes and for every filter saved before; 1 *Same for all sources*; beta173). The
  owner: "I'd like the Fit to scene filter also have the option to select one or more sources and
  specify the priority for all the selected sources together. that way i can have multiple fit to
  filters with similar settings or priorities instead of multiple for each source." In 1 every
  entry (unlisted ones of All sources too) reads *how* it fits, Space priority included, from one
  set, `group|<Fit to Space's key>` with the lists `group_skip` and `group_share_scenes`
  (`FitEngine`'s `look_prefix`, `set_look`); what an entry writes for itself (`kFitKeys`' `own`:
  anchors, `orig_*`, `keep_*`) stays under `fit|<source>|` either way, so each keeps its home and
  kept size. The window shows one group, `group|g`, and hides *Settings for* and the entries'
  groups. A change of mode is *settled* once (`settle_mode`, against `settings_mode_was`, which
  is not in `kOwnSettings` so a copied filter is not settled again): to 1 the shared set is copied
  from the first entry (the defaults with none), back to 0 it is copied into every entry, so
  nothing moves. It is settled in the window's callback (so the window shows the values at once)
  or, from outside it, in `update`; never as OBS makes or loads the filter (`first_update_`: a
  mismatch is only written down), so a hand-made or saved filter is read as it is. *Take over*
  into an empty Scene Fit on 0 sets 1 when two or more filters fit alike (`same_look`, defaults
  included); into one on 1, the sources take its set (their own copies are kept for 0). Several
  Scene Fits are the owner's *groups*: their entries' claims carry their own `Rank`, so a group on
  *Takes space first* outranks one on *Makes room* entry by entry, one-way, whatever the filter
  order, and with *Priority by list order* on both the higher filter wins; inside one group all
  entries share one rank and go by each other's claims as before (`kPasses` unchanged).
  `set_claims_firm` and `above_` needed no change. Tested in `[scene fit groups: ...]`
  (`scene_fit_groups_test`, alone with `STAGEKIT_TEST_ONLY_FIT_GROUPS`).
  Not done in Scene Fit (each its own change later): dropping `kComingBack`, one glide time for
  all entries during a window switcher's change, a Link Visibility test in both orders, the
  window-switcher sync test, and the cost test against seven Fit to Space filters (it waits for
  `stagekit_timing_take`).
- **Fit to Space is idle off screen** (`FitEngine::idle`, perf cut 1): with its scene not
  showing and nothing asked of it (`dirty_`, `placed_`, `shared_in_`, `new_item_`) its tick is
  skipped but every fifteenth, each engine on a frame of its own, and the time skipped is added
  to the next full tick (`idle_s_`), so a kept size waiting to be read and a hidden item's room
  carry on as before. The tick the scene comes on is a full one (`kArriving`: no glide). The
  room a shadow takes is read again only when `shadow_room_revision()` changes (perf cut 2),
  raised in `ShadowBackdrop::update` and `settle_items`: anything else that changes the room
  must raise it too. `stagekit_test_fit_counts` (a global proc) gives a fit filter's full ticks
  and glides, for the tests.
  **A Scene Fit is idle as a whole** (2026-11-19, the owner's log: three Scene Fits 0.04 to
  0.06 ms a tick, the largest part of StageKit's ticks). Off screen it decides before anything
  else (no counting of sources, no scans, no passes) and ticks fully every fifteenth tick. On
  screen it skips its tick but every `kRestEvery` (30) once `kQuietTicks` (30) full ticks in a
  row found nothing moved, every entry at rest and not `settling()` (a move or resize by hand, a
  glide, a wait, a window switcher's change, a home's space, a scene just shown), nothing
  `pending()`, and the same `RestKey`: `scene_revision()`, `claims_revision()` (raised by
  `claim_set` only when a claim changes, and `claim_clear`), `glance_revision()` (a glance that
  sees another part drawn) and `shadow_room_revision()`. A window switcher's change raises
  `scene_revision_bump()` when its mix starts. Skipped ticks still glance (`glance_at_rest`,
  every other tick, every showing item) and give their time to `prepare`. *All sources* is
  counted again only when the scenes' revision changed, or every 2 s. Measured with
  `SCENE_FIT=1 tests/run-perf.sh` (the synthetic collection with one Scene Fit per layout
  scene): Scene Fit 78 to 28 µs a frame on Live, 109 to 32 on Chat Live, 22 to 13 on Standby, about 15
  of it the glances' drawing, which a full tick at rest did every tick before too; nothing on
  screen 15 to 16 (unchanged: the full tick every fifteenth is most of it).
<!-- ==== end scene-filters:fit ==== -->
<!-- ==== scene-filters:standby-corners ==== -->
- **Scene Standby and Scene Corners keep a filter on each source; neither draws** (Scene Corners
  except with *Corners on: The whole scene*, below)
  (`src/placement/scene-standby.*`, `src/placement/scene-corners.*`, both through
  `src/common/managed-filter.*`, `ManagedSet`). Each adds a `stagekit_standby` or `stagekit_corners`
  to each source it covers, with `managed` and `managed_by` (the scene's name) in its settings, and
  pushes only the look keys that differ, from its own tick (once a second on screen, three off it, at
  once after a change; never before `scenes_loaded()`). A filter takes its look only from the scene
  filter in the scene it names; when that one is gone the first other one covering the source (by
  scene name) rewrites `managed_by` and takes it over: no last-edited-wins. A filter of the kind the
  user made (no `managed`) is left alone and no second one is added. One is taken off only from a
  scene filter's tick, after `kManagedGraceS` (3 s) covered by none, **never from `destroy`**, which
  also runs at a change of collection and at shutdown. Scene Corners is the switch for its filters
  (`mirror_enabled`, on an edge of its own state); Scene Standby never switches its filters on again.
  The registry (`g_entries`, and Scene Standby's `g_hidden`) holds no item and no strong reference:
  copied out under its lock, nothing held while OBS is asked.
- **A managed Standby filter goes idle, never away by itself**: not covered for 2 s by an enabled
  Scene Standby with *Show when no image* (`check_managed`, `idle_`), it draws straight through and
  takes the size of what comes before it. `Standby::update` makes the image again only when
  `picture`, `file` or `source` change (`made_`, the `test_state` proc): a pushed duration made it flash.
- **Stand-ins are per scene since Scene Standby** (`sync_stand_ins`): a scene has them when the
  filter's own `when_hidden` is ticked (every scene) or its Scene Standby lists the source under
  *Show when hidden* (`scene_standby_hidden`, that scene's change, per source). `g_stood_in` is
  (scene, source) pairs, so the transitions owner is per item: in a scene without stand-ins the item
  is free for Show in Scenes and Scene Transitions. An item in a group was owned before and is not
  now (it never had a stand-in). The change given to each scene is remembered as text (`applied_`) so
  a change made in the Scene Standby is applied again. `sync_stand_ins` resolves *As the scene sets*
  (`resolve_item_change`, in the item's scene) before the change is swapped for the twin.
- **Scene Corners leaves the background out by size alone** (`screen_share` in
  `src/common/scene-util.hpp`, which Scene Fit uses too: bounds, or source size
  times scale less crop; no `refresh_item`, which would mark the scene changed every second): items
  from the bottom while each covers 90 % of the canvas, with *All but the background* only (*All
  sources* covers the background too). Corners & Edges' look controls and defaults are
  shared (`corners_add_look_properties`, `corners_look_defaults`), so the keys are the same.
- **Scene Corners' *Corners on*** (`corners_area`, by number, append-only: 0 *Each source*, as it
  comes and as every filter saved before reads; 1 *The whole scene*; 2026-11-17). Proposed to the
  owner with Scene Shadow's *Shadow from* ("a whole-scene option ... the scene's picture itself gets
  Corners & Edges' look at the canvas edges, as one shape"); the owner: "yes to both". With 1 the
  scene filter **draws**: the scene (`draw_filter_input`) cut by `CornersPaint` (moved out of
  `src/shape/corners.cpp`, which Corners & Edges now draws with too; `CornerShape`,
  `read_corner_shape`) over the whole canvas, sizes in canvas pixels (`screen_px` hidden), once a
  frame (`last_frame_`, as Scene Shadow). It publishes no source, so the managed filters go by the
  usual grace and come back on 0. It keeps itself after every Scene Shadow and Scene Blur
  (`keep_last`, twice a second once `scenes_loaded()`, logged), so the shape is cut last; Scene
  Shadow passes over a Scene Corners before it, as it does a Scene Blur; Scene Blur (its file not
  touched here) may say once in the log that a filter draws before it, for the half second until
  it moves. `draws_nothing` in Morph asks `scene_corners_draws` for Scene Corners (no longer by id
  alone), and `morph_accept_drawing_filter(scene_corners_draws)`: **Morph carries the shape**
  (`scene_corners_now`, `Morph::draw_rounded`): the change (morph, shadow and all) is drawn into a
  canvas picture and cut to `lerp_corner_shape` of the two scenes' shapes (a scene without one is
  the other's at no size; the style changes half-way). Tested in `[scene corners: the whole scene]`
  (`scene_corners_whole_test`, alone with `STAGEKIT_TEST_ONLY_CORNERS_WHOLE`; contact sheet
  `docs/images/scene-corners.png` from `$out/scene-corners`): corners cut, edges and inside
  untouched (0 off), filters off after the grace and back, outline, morphed half-way with corners
  at half size, moved after a Scene Shadow and both drawing. Only OpenGL.
  Corners & Edges' *Which corners* group is named `corners_which` (it was `which`, which Scene
  Corners' list of sources already had: OBS refused the group, leaked it, and Scene Corners' window
  had no corner tick boxes until then). A plain group holds no setting, so nothing saved changes.
<!-- ==== end scene-filters:standby-corners ==== -->
<!-- ==== scene-filters:shadow ==== -->
- **Scene Shadow** (`src/look/scene-shadow.*`, `src/look/look-paint.*`,
  `data/effects/stagekit-scene-shadow.effect`; beta155): a scene filter that draws, over
  OBS's own picture of the scene. A filter that drew every item itself (the first design, with
  corners in it) would have had to repeat OBS's item drawing with public calls only (crop to
  bounds, scale filters, blending, groups, nested scenes, item transitions to their last frame):
  each a way to break the owner's main scenes. So corners are Scene Corners' Corners & Edges per
  source, and only a mask is drawn here, where a mistake shows as a slightly wrong shadow edge. The scene draws itself (`draw_filter_input`); the filter then draws the scene's items
  again with `LookPaint::draw_item` as two silhouettes, S (the casting sources) and M (every
  source not background; skipped when it would equal S), and lays the Kawase-blurred S over the
  picture **off M** (`MaskedShadow`, `Ring` for the outline). That pass works **in linear light**
  (`to_linear`/`to_srgb` in the effect): OBS lays a source over what is under it in linear
  light, and done on raw values the shadow came out darker than the per-source filter's (52
  against 84 on grey 128). **Only the part of a pixel no source covers is shadowed** (`split_at`
  in the effect, beta186): M holds the sources as drawn (premultiplied), so a pixel splits into
  their part and what is under them, and the shadow and the outline go on the second only
  (`laid_under`). Shadowing the whole pixel by the uncovered share, as before, left most of what
  is under a smoothed edge unshadowed: the owner's "text with the scene shadow has a noticeable
  separation from the shadow", a 1 px bright line of the orange background between each glyph
  and its hard shadow (red 139 against at most 66 in the test). Where M's colours differ from
  the scene's (an overlap, a background listed above a source) what is under is held to the
  uncovered share, so a source's inside is never darkened. It never moves or resizes anything. An item whose show or hide
  transition runs is drawn through the transition (`item_transition_running`: a show's second
  side, a hide's first side, is the item's source), so its shadow fades with it; drawing it a
  second time after the scene has drawn it does not keep it from ending (tested by the
  transition's `transition_video_stop`: the tests have no sound until the layout section, so the
  sound half never ends there). Flags by item id (`ShadowFlag`: background, casts, masked) are
  worked out in the tick (`classify`), four times a second while the scene shows or was drawn or
  asked for by Morph in the last second, at once on coming into view or a settings change, never
  before `scenes_loaded()`; **and in the very tick an item is added to a scene in view**
  (`has_new_items`, beta186: when `scene_revision()` has changed, the scene's item ids are
  compared with the flags', and a new one makes the look due at once). The item Morph's layer is
  put into the scene on OBS's own thread (beta199) and only starts drawing from the item Morph's
  next tick callback (`take_up_layers`), which OBS calls before it ticks sources; so this
  filter's tick in that frame, or an earlier one, has looked at the layer before the frame that
  first draws it. Up to beta174 an item not yet looked at was masked and
  cast nothing for up to a quarter second, and the layer is what draws both items of an item
  Morph (their own transitions draw nothing while *Paired*): the shadow of the pair went for
  that time at the start of every item Morph, the owner's "shadows flicker when ... i
  switch/show or hide sources inside a scene" (shadow 155.8 against 362.4 in the test, at the
  layer's first frames). An item still not looked at when drawn (none should be) is masked and
  casts nothing, but the Morph layer always casts. Fade and Slide never flickered (worst 0.97 of
  the frames round it), nor did a change of scene with Morph or a scene coming into view.
  Tested in `[scene shadow: no flicker through transitions]` and `[scene shadow: no gap at a
  smoothed edge]` (alone: `STAGEKIT_TEST_ONLY_SHADOW_FLICKER`; with sound, last in the file).
  **A frame-by-frame test draws on OBS's video thread**, from a main-rendered callback, and
  makes its changes from a tick callback, by the video clock: drawn from the test's own thread
  while OBS ticked, a scene showed blinks OBS cannot show (an item moved from another thread is
  seen with its matrix half-made, an item transition ticking has its textures locked and draws
  a hiding item as nothing), and on a busy machine the queue's full run failed on them.
  A filter taken off while it is drawn (from another thread) has no parent any more, and OBS's
  `obs_source_skip_video_filter` then crashes: Scene Shadow gives up through
  `skip_filter_input` (`src/common/filter-input.hpp`), as every filter now does (see *A filter
  skips with `skip_filter_input`*).
  Background:
  listed, or the unbroken run of bottom items covering nine tenths of the canvas (groups only if
  listed); the Morph layer casts and is never background; a stand-in twin takes its owner's
  flags; a source with an enabled Shadow, Glow & Outline casts nothing. Drawn **once a frame**
  (`last_frame_`, with size and linear-light state): later draws in that frame reuse the picture.
  Skips itself with a drawing filter before it (`morph_draws_nothing`, logged once), on a group,
  on an HDR canvas, before loading, and with nothing to draw. Its sizes are canvas pixels; it
  has no `shown_scale` and no room.
  **Morph carries it** (without it every change between Live and Chat Live would be a
  cross-fade; `morph_accept_drawing_filter(is_scene_shadow)` in `register_scene_shadow`, so
  `plain_scene` takes such a scene apart): when either scene has one
  (`scene_shadow_now`, a copy of the look faded by its switch and the flags, taken each frame),
  `Morph::draw_shadowed` draws `draw_morph` three times into canvas pictures, `pass_` Picture,
  Cast and Mask (only when some item is masked but does not cast), each part weighted by what
  it does in the old and the new scene mixed by eased t (`weight`, `flags_of`; a part drawn
  part-way goes through `draw_part`/`draw_texture`'s new `opacity`), and composes them with
  `LookPaint` and `lerp_look` (a missing side, or a part switched off, is the other side's at
  opacity 0). A scene with no Scene Shadow gets the flags one would give it as it comes
  (`scene_shadow_default_flags`, worked out with the plan), so the shadow fades over its
  background. The item Morph needs nothing: its layer item casts.
  **A fading source and its line and shadow are one flat picture** (the owner, after beta210: "fading
  ones using the secondary animation still have the multiply/transparent issue"; after beta211,
  whose one presence picture for everything left a hole where another fading source stood: "outline
  issue is worse now"). Two rules, both from the same fault: a line laid on a picture in which its
  source is already part-way see-through shows through that source and through whatever it is
  fading over.
  - **In Morph, parts in one scene only are drawn a scene's side at a time** (`Side`, `side_`,
    `fading_parts()`): the change is drawn twice, each time with one scene's own unpaired parts
    whole (every pair and every Make room mover without a fade is in both), each side composed
    with that scene's own look (`lerp_look` at 0 and at 1), and the two finished pictures are mixed
    (`LookPaint::mix`, technique `MixSides`, linear light). So half-way every pixel is half the old
    scene with its lines solid and half the new. Never outline the mixed picture when parts fade:
    the line was laid over both scenes' pictures at once. With no unpaired masked part the change
    is drawn once, as before.
  - **In a scene, a source whose show or hide transition runs (and the item Morph's layer:
    `LookPaint::may_fade`) is laid in a stage of its own** (`SceneShadow::add_stages`,
    `LookPaint::Stage`, `compose_stages`): the whole sources are one `compose`, each fading one
    (those whose lines cannot meet together, `shadow_layers`, six at most) another over it, with a
    `presence`: the mask with that source whole on it (`draw_presence`, its alpha over the most
    alpha in it, `VisibleRect::top`). The shader's `laid_amount` keeps a line off the whole of the
    presence, which is why a presence may only go with a cast of the fading sources themselves:
    another source's line under a fading one must still show through it.
  `lay_over` repeats the frame's stages. The canvases come from a pool (`canvas()`).
- **Scene Shadow's *Shadow from*** (`shadow_from`, by number, append-only: 0 *The scene as drawn*,
  as it comes and as every filter saved before reads; 1 *Each source by itself*; 2026-11-17). Put to
  the owner with Scene Corners' *Corners on* ("every casting source gets its own shadow ... falls
  onto whatever lies under that source, other sources included, and is covered by the sources
  above it, the way separate per-source Shadow, Glow & Outline filters would look"); the owner:
  "yes to both". Drawn in **layers**, not a pass per item: `shadow_layers` (in `look-paint.*`)
  cuts the stacked items (not background, drawn: `item_drawn_box`, from the draw transform on the
  drawing thread, never `item_box`) bottom first into runs whose boxes grown by `shadow_reach`
  (offset, twice the softness, the line) do not meet; a run is one layer, at most
  `kShadowMostLayers` (12, the last takes the rest). Per layer a cast (its casting items) and a
  mask (its items and every layer above, made top-down by `copy_onto` the mask above);
  `LookPaint::compose_layers` lays layer by layer from the bottom over the picture so far
  (`between_` ping-pong; the effect's `image_straight` says the input is compose's own straight
  alpha). Exact for opaque sources: a pixel takes the shadows of the layers above its topmost
  source. Sources apart are one layer, the same cost and picture as mode 0 (tested 0 off). Once a
  frame as before; `lay_over` (Scene Blur's *Each source by itself*) chains the same layers over
  its redraw, and each layer draws Scene Blur's blurred pictures as before. `lay_over` now takes
  a shadow up to two frames old and only from an enabled filter: a drawing from outside OBS's
  video thread (the tests' `render`) could see the frame's time move on between the shadow's
  drawing and Scene Blur's, and lost the shadow on the blurred source (seen once in a full run). The `layers` proc
  gives the last frame's count. **Morph** (`draw_layers`): when either side is *Each*, the parts
  are layered the same way by the union of their quads in both scenes plus 5 % of the canvas for
  an overshooting curve, `in_layer` (parts `layer_lo_`..`layer_hi_`) limits the Cast and Mask
  passes (`weight`, `draw_side`), and `compose_layers` composes. Both sides shadowed and drawing,
  with different *Shadow from*: a cross-fade (`mix_cb`), logged once per scene (either way all
  along would jump at one end). Tested in `[scene shadow: each source by itself]`
  (`scene_shadow_each_test`, alone with `STAGEKIT_TEST_ONLY_SHADOW_EACH`; frames 5 to 8 of
  `docs/images/scene-shadow.png`): against two per-source Shadow, Glow & Outline filters at most
  1 level off (0.036 mean), 2 layers and 1 apart, outlines, with Scene Blur on the lower source,
  morphed half-way with the shadow falling, the mixed cross-fade. Only OpenGL.
  Each layer goes through `compose`, so `split_at` (only the uncovered part of a pixel is
  shadowed) holds here too, and the tick's look for a new item is the same in both modes. Since
  that reads the mask's colours, a layer's mask is its own sources drawn first and the mask above
  laid **over** them (`copy_onto(..., over = true)`, in `render_layers` and Morph's
  `draw_layers`), so what is on top is on top in the mask; copied first, as in beta176, a lower
  source's colours stood where it showed through a higher one's edge. `[scene shadow: no gap at
  a smoothed edge]` checks both modes, the disc a layer above a small block's.
<!-- ==== end scene-filters:shadow ==== -->
<!-- ==== scene-filters:blur ==== -->
- **Scene Blur** (`stagekit_scene_blur`, `src/look/scene-blur.*`; the shared blur in
  `src/blur/blur-pipeline.*`; two techniques, `MaskPiece` and `MaskedComposite`, in
  `stagekit-looks.effect`; 2026-11-17, the owner: "also make another scene filter. The filter is
  a blur filter ... blur all sources, live and capture sources only, specific sources, and also
  never blur or ignore specific sources. Also, there should be a companion stream deck key").
  - **Per scene by drawing over the scene**, as Scene Shadow does, never by Blur filters on the
    sources: a source's filters go with it into every scene, and the owner asked for the blur in
    one scene only. The scene draws itself (`draw_filter_input`); then a **mask** is drawn from
    the top item down, each item by way of a picture of its own (`LookPaint::item_picture`, new:
    its source, crop and running show or hide transition at the source's size, and the draw
    transform), with "under" blending (`GS_BLEND_INVDSTALPHA, GS_BLEND_ONE`) so its coverage
    counts only where nothing above it covers, red where it is blurred and nothing where it is
    kept clear. Blending a source over the mask could not be trusted: nested scenes and groups
    set their own blend state, which is why each item goes through its own picture. Items under
    the lowest covered one are skipped. The **picture blurred** is the scene, or, when a sharp
    item lies above a covered one (`sharp_above`), the scene drawn again without such items
    (`tr_under_`), or the sharp camera's colours smeared into the blurred game round it (the test
    *the sharp badge is not smeared* fails without it, by 57 levels). Then `BlurPipeline::run`
    and `composite_masked` into `tr_out_`, drawn out following `gs_get_linear_srgb()`. Once a
    frame (`last_frame_`), as Scene Shadow.
  - **Coverage** (`cover`, by number, append-only: 0 *All sources*, 1 *Live and capture
    sources*, 2 *Chosen sources*), worked out in the tick four times a second while on and
    showing (`classify`, per item id, `covered_`); nothing while off. Live is Blur's rule,
    shared as `live_captures_in` (`src/blur/ramp-blur.*`: `find_live` split into
    `collect_live`), plus media (`ffmpeg_source`, `vlc_source`), which the owner named.
    *Never blur these* (`never`) wins over all three, also for a Cropped View of a listed source;
    a group or nested scene counts as live only by a live capture in it that is not listed. A group or
    nested scene is one item: blurred or sharp whole. A Standby stand-in follows its item; the
    item Morph's layer is covered only with *All sources*. An item added since the last look
    stays sharp until looked at.
  - **The Blur filter's code was moved, not copied**: `BlurLook`, `BlurRamp`, the enums, the
    controls (`add_blur_look_properties`, `add_blur_ramp_properties`, same names and numbers),
    `blur_at_level` and every pass are in `blur-pipeline.*`; `RampBlur` holds a `BlurPipeline`.
    Its log line on a missing `stagekit-blur.effect` still says *Ramp Blur*. Scene Blur needs
    `stagekit-looks.effect` (the mask): without it it draws nothing.
  - **SwitchRamp** for on and off (`ramp_in_ms`, `ramp_out_ms`, `ease_*`); *Blur transition*
    (`ramp_style`) chooses grow or fade as in Blur. A state restored at load is taken as it is
    (SwitchRamp's first tick). Hotkeys on the scene: `stagekit.sceneblur.toggle.` / `.on.` /
    `.off.` + the filter's name, made again on a rename keeping their keys.
  - **Morph**: `morph_accept_drawing_filter` now keeps up to eight predicates (it held one,
    Scene Shadow's). Scene Blur is accepted only while it blurs nothing (`blurs_nothing`: level
    0, or no covered item showing at the last look); while it blurs, `plain_scene` refuses the
    scene and the change is Morph's cross-fade, which keeps the blur on screen all the way.
    Carrying the blur through a morph (masks per pass, as Morph carries Scene Shadow) was
    looked at and not built: not asked for, and the picture blurred would have to be the
    morph's own. Tested: cross-fade logged while blurring, morphed when off or blurring nothing.
  - **Filter order**: anything enabled before it that draws, other than a Scene Shadow, makes it
    stand aside (logged once). It keeps itself after every Scene Shadow (`keep_after_shadow`,
    from the tick twice a second, on or off, once `scenes_loaded()`, as Standby keeps itself after
    an Auto Frame), so either add order works; and Scene Shadow passes over a Scene Blur before
    it (`kSceneBlurId` in its `look_again`) for that half second instead of standing aside.
    Tested both ways (`... first: Scene Blur is kept after Scene Shadow and both draw`).
  - **Vendor**: `ListSceneBlurs` and `SceneBlur` (`scene_blur_list`, `scene_blur_press`; a toggle
    over several is all off when any is on, else all on), and `SceneBlurChanged` from the tick
    when `ramp_.active()` changes (not at the first tick), through `emit_event` so the tests see
    it. Both requests are in `stagekit_vendor_call` for the tests.
  - **Stream Deck key** *Scene Blur* (`.sceneblur`, `src/actions/scene-blur.ts`,
    `src/scene-blurs.ts`): features.json's new `scenes` list (make-plugin-files.py writes its
    page from it: *Blur filter* `getSceneBlurs`, *Scene* `getSceneBlurScenes` refreshed when the
    filter changes, *On press*), *Blur style* and *Scene type* lists as Blur All (`LOOK_KEYS`,
    `sceneKeys`; `sceneBlurShown`: the scene type with the blur style's badge, else `sceneBlurPicture`),
    `sceneBlurTitle`, `showOnOff`, `remembered` with the filter's look as `type`. Plugin 0.21.0.0
    (beta161). The OBS side reports `style` (`blur_style_name`), an entry of key-types.json's
    Blur style list (fourteen: the blurs, `trail`, the mosaic shapes, `glass` for any mosaic with
    glass), which is what the key shows on *Automatic*; keep the two in step.
  - **Blur area** (`blur_area`, `Area`, by number, append-only: 0 *The scene as drawn*, as it
    comes and as every filter saved before reads, 1 *Each source by itself*). The owner: "i want a
    configuration option to keep scene filters within the bounds of a source, or overlay the
    whole source. see the difference between the local source blur filter and the scene blur
    filter with the same settings. the scene blur filter doesn't seem to go all the way to the
    edges". Blurring the finished scene, the cells along a source's edge took in the background
    round it, and the mosaic's grid is the canvas's. With *Each source by itself*
    (`render_each`): each covered item's picture (`LookPaint::item_picture`: its source, crop and
    running show or hide transition, at the source's size) is blurred by itself with
    `BlurPipeline::blur_into` (the Blur filter's own run and composite, so origin, rotation, zoom
    centre and strength are the source's, as on the source) once a frame (`cache_` by item id,
    `blurred_item`; a trail of its own per item, `BlurTrail`, moved on by the video frame's time;
    let go 2 s after last use, and all of them when the blur is off or draws the scene as a whole).
    Then the covered items' boxes are drawn (`tr_boxes_`), the scene is drawn again from its items
    (`tr_redrawn_`: a covered item as its blurred picture, `LookPaint::draw_picture`, the rest
    with `draw_item`), the frame's Scene Shadow is laid over that again
    (`scene_shadow_lay_over`: the same cast and mask, `compose` into its own `tr_over_`), and that
    goes over the scene inside the boxes only (`composite_masked`, mix 1). Outside the boxes the
    scene is OBS's own; inside, the redraw does not follow a crop to bounds, scale filters or
    blending modes (as `tr_under_` before it). Tested equal to a Blur filter on the source: 0.00
    off in the box and along the edge for hexagons, Gaussian and whole cells. A crop is the edge:
    the per-source filter blurs the whole source and OBS crops it after, so at a crop the two
    differ. Whole cells keep the screen's edge (open sides, see the mosaic entry).
  - **Mosaic edge only with Each source by itself** (beta167): `update` clears
    `look_.whole_cells` for *The scene as drawn*, where the control is hidden. The owner: "If
    whole cells is selected then the mode is switched back to whole scene as drawn, the whole
    scene edge retains the border/blur": the setting was still read and cut the cells along
    the screen's edge.
  - **The scene as drawn is kept to the mask** (beta167). The owner: "scene as draw, causes a
    visual gap between the shadow, outline/glow effect": a mosaic cell or blur tap along a
    covered source's edge averaged in the background round it (40.7 off along the top edge in
    the test), a light band between the source and its outline. Now the picture blurred is
    `keep_to_mask` (`KeepToMask`: its alpha times the mask) and every pass averages colour by
    alpha, so only covered pixels count (exactly, through the separable Gaussian and Box too);
    `composite_masked` with `keep_alpha` takes the blur's colour and the scene's own alpha. A
    mosaic cell that only just reaches in looks further in (the mosaic entry). Tested: a Gaussian
    along the edge 0.23 off the Blur filter on the source (25.6 before); the hexagon mosaic's edge cells have no
    background blue in them (most blue 194, the source's own at most 200; 255 before). With *All
    sources* the background is covered too and nothing changes there: separating sources inside
    the covered area is *Each source by itself*'s job. No existing scene-blur expectation relied
    on the bleed.
  - **Scene Shadow takes the blurred shape** of a source blurred by itself: in its render it looks
    for an enabled Scene Blur on the scene and draws each casting or masked item through
    `scene_blur_item_picture` (the same picture, made once a frame by whichever asks first;
    Scene Shadow draws first, inside Scene Blur's `draw_filter_input`), else as before. So the
    shadow, glow and outline follow whole cells, and a soft blur's soft edge, and stay sharp
    over the blurred source (Scene Blur lays the frame's shadow over its redraw). With *The scene
    as drawn* nothing changes: shadows are blurred with what they fall on. Morph never carries
    this: it cross-fades while a Scene Blur blurs.
  - Tests: `[blur edges: each source by itself, and whole cells]` (`blur_edges_test`, a
    stand-in kind `stagekit_test_photo`; alone with `STAGEKIT_TEST_ONLY_BLUR_EDGES`, which also
    runs the controls test; contact sheet `docs/images/blur-edges.png` from `$out/blur-edges`):
    the match above, nothing of the background in the top cells, drawn twice alike, whole cells
    for every shape and a turned pattern, an outline after a Blur filter and a Scene Shadow's
    outline jagged with whole cells (inside the box too) and straight without, Temporal and
    Kawase each source by itself; and since beta167 the scene as drawn kept to the source (mosaic
    and Gaussian), the screen's edge kept with whole cells (a full-screen background and a source
    running off the left) and a Mosaic edge left on Whole cells ignored by the scene as drawn.
    `scene_blur_controls_test` checks *Blur area* and *Mosaic edge*'s visibility and defaults.
  - Tests: `[scene blur]` in `tests/ambient-test.cpp` (stand-in captures of kind `xshm_input`
    drawing a checkerboard, sharpness measured as the mean step between neighbouring pixels),
    `streamdeck/tests/obs.test.ts` (stand-in server). Not run on Windows or Direct3D; the key not
    on a real Stream Deck.
<!-- ==== end scene-filters:blur ==== -->
<!-- ==== scene-filters:perf ==== -->
