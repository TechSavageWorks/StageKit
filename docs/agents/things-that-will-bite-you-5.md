# Things that will bite you (part 5 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Morph between two items of one scene is drawn by a layer, not by the items' transitions**
  (`src/transition/item-morph.cpp`). The owner: "id like a similar morph effect when showing and
  hiding objects ... morph should be a transition in show in scene, and follow the same rules as
  the global morph source links, or specify source links in the filter". What that rests on:
  - OBS draws an item's show and hide transition inside the item's own frame, often by way of a
    picture the size of that frame (any crop, scale filter or blending mode does it), so nothing
    drawn there can cross the screen. A private source of the scene's size (`stagekit_morph_layer`)
    is added to the scene straight above the two items, locked, for as long as the change lasts,
    and taken out after. It draws the pair as the Morph transition does.
  - The two items are hidden and shown for OBS and everything else from the first moment. Their
    own transitions are the Morph transition as an item's (`ItemMorph`): *Paired* draws nothing,
    *Alone* goes by *Unpaired sources* (below), *Waiting* is a hiding item left as it is and a
    showing one not drawn yet.
  - **Unpaired sources** (`unpaired`, a string, `morph_fade` as it comes; in Morph's own window
    and, copied, under Morph in every fuller *Change with*): how an *Alone* item comes or goes.
    `morph_fade`, `morph_zoom` and `morph_slide` are drawn by `alone_cb` (the slide off the
    nearest edge of the item's scene, `item_morph_item` + `item_off_nearest_edge`, inside the
    item's own frame: `gs_draw_sprite_subregion`); `none` is a cut (shown whole, or gone, once
    *Alone*); any other transition id (`item_transition_is_fallback_kind`: not Morph, not a
    stinger) is a private transition of that kind (`fallback_`) with its settings from
    `unpaired|<kind>|...` (a slide's or swipe's *Off the nearest edge* made a direction), set up
    in `start_alone` as a scene starts an item's own (nothing to the item when shown, the item to
    nothing when hidden) and driven in `OBS_TRANSITION_MODE_MANUAL` by the change's own clock,
    not eased (it eases itself). It is never driven to 1: at its end OBS's transition draws its
    first side again, which for a hide is the item, so the last frames are drawn by Morph itself;
    it lets go of the item at the next start or stop (`let_go_fallback`). **Never give it a manual time of exactly 0**: since OBS 32 `obs_transition_set_manual_time(..., 0)` cancels a manual transition back to its first side (a shown item drew nothing for the whole change, a hidden one stayed whole); its time starts at 0 by itself, and `draw_alone` gives at least `kFallbackLeast`. A Morph saved before
    reads `others` (Fade and zoom stays so; Slide, then a fade for an item, stays a fade). Which
    side is the item's is still read from the transition's sources (`alone_in_`). Tested in
    `[link visibility: show and hide transitions, and Morph's unpaired sources]`, each way in and
    out while a pair morphs beside it; not seen on Windows.
  - Pairs are found whoever hid and showed the items. Every Morph says when it starts
    (`item_morph_started`); on the next tick the ones that are an item's are looked up in the
    scenes (`find_items`), and a hide and a show in one scene within `kGraceNs` (0.1 s) pair up
    when their sources are linked in *any* Morph's settings (`g_said`), or are the largest of each
    at 15 % of the screen or more (`pair_main`). Only in a scene that is showing and for items
    straight in it: a group would grow to the layer's size.
  - **One item can be in two changes** (beta158). An item left over after the pairing changes into
    (or out of) one already paired, in this tick or within `kGraceNs` before (a `Paired` entry is
    offered again with `taken` set, while its item is still hidden or shown as it was), by the same
    two rules: linked, then the largest left over with the largest of the other kind. Each such pair
    is a job and a layer of its own. The owner's Live scene: showing a capture hides the full-screen
    DSLR (Link Visibility, *Show only one*) and brings back Square Camera (a *Follow the first* link
    per capture), and their Morph links say DSLR ↔ Square Camera. The camera took the corner view,
    as the owner intends, and the capture, left over, popped in at the end (faded in by itself in
    beta156 and beta157, `alone_in_` below): "when I switch to window or game source from DSLR by
    hiding DSLR, it doesn't smoothly morph and transition into the new source like all the others
    do". Now the capture comes out of the DSLR as well, and whichever order the three changes arrive
    in, the result is the same. Tested in `[morph between items]` (both ways, the capture a moment
    late, a small unlinked item still fading by itself) and in the first case of `[a capture shown
    in the camera's place ...]` (two layers at once; the capture's own transition draws nothing);
    not yet seen on Windows. **Joining as the main image needs a third of the screen on both
    sides** (`kJoinShare`, beta159), not the main image's own 15 % (`kMainShare`): at 15 % the
    owner's chat box (Chat Box Group, 16 %) joined the full-screen DSLR's change in Chat Live, where
    showing DSLR hides Window Capture and the chat column (the owner: "the camera is morphing from
    the chat box"). Their collection by then had no Morph links at all, and DSLR in Chat Live.
    Joining by a link has no size rule. Every pairing is logged once (`start_job`'s `why`:
    `Morph: 'A' changes into 'B' in '<scene>' (linked | main image | ..., joining a change under
    way)`): ask for the log before guessing which rule paired two items.
  - The change goes by the shown item's transition's clock, and the tick ends it at the very frame
    that transition draws the item itself: OBS's video time is the same in a frame's tick and its
    drawing. Do not time it any other way, or there is a frame with both or with neither.
  - **The layer is put into its scene and taken out on OBS's own thread, never from the tick**
    (beta199; `ui_work`, a task asked for with `obs_queue_task(OBS_TASK_UI, ..., false)`
    through `src/common/ui-task.*` and never waited for). The owner (2026-11-19): OBS "probably
    froze. it's happened a bunch of times while pressing streamdeck buttons, and the average time
    to render has been a lot higher". No crash file: a hang. Four freezes in their logs (beta179,
    beta195, beta196) each ended within 0.2 s of the item Morph adding or removing its layer **from
    its tick callback**, which is how it was done up to beta198. What goes wrong there: libobs
    calls tick callbacks holding `draw_callbacks_mutex`; `obs_scene_add` registers the item's
    hotkey pair (under `hotkeys.mutex`) and signals `item_add` and `reorder`;
    `obs_sceneitem_remove` holds the scene's video and audio mutexes while the `item_remove`
    handlers run (a signal's own mutex is held for all its handlers), then unregisters the hotkeys
    and may destroy the source. Every handler runs on the calling thread: OBS's window's (it
    builds a Sources row for the item), obs-websocket's, the Elgato Stream Deck plugin's (it lists
    every scene item at each add and remove). Meanwhile OBS's window thread connects to that
    scene's signals (taking each signal's mutex) and runs routed hotkey callbacks holding
    `hotkeys.mutex`. The drawing thread, holding its locks, waits for one the window's thread
    holds while the window's thread waits for one of the drawing thread's: neither moves again.
    Which two locks it was on the owner's machine is **not proven** (there is no memory dump);
    the fix does not depend on it. So:
    - **The tick only looks and decides.** It never adds or removes a scene item, never makes a
      source, never lets go of what may be the last reference to an item or a source (those go
      into a `Bin`, which OBS's own thread empties), and never calls `refresh_item` (which has OBS
      signal `item_transform` to every listener). It measures by the place OBS last worked out
      (`shown_of`; `item_off_nearest_edge(..., true)`, `item_box(item, true)`): in a scene on
      screen that was as the last frame was drawn. The layer draws the same way
      (`MorphPaint::look(..., false)`): it is an item of the scene being drawn, which has worked
      every item's place out before drawing any. (The Morph between scenes still works places out
      as it draws: neither of its scenes is being drawn.) And it never waits for a scene's locks
      with OBS's list of sources locked: `find_items` lists the scenes first, each held into the
      `Bin`, and goes through each after `obs_enum_scenes` has returned. OBS's own thread takes a
      layer out with its scene locked and every `item_remove` listener called meanwhile; one that
      asks OBS for a source there would wait for the tick, and the tick for the scene. (Whether
      any listener on the owner's machine does is not known. The other filters' walks still go
      through a scene inside `obs_enum_scenes`: see the handoff.)
    - **A change is claimed first and drawn later.** `start_job` and `start_solo` make the `Job`
      (it takes hold of the two items, their sources and the transition whose clock it goes by)
      and count a claim on each entry (`Entry::claims`). A claimed entry still reads *Waiting* (the
      hidden item whole, the shown one not drawn), is not paired afresh and does not go *Alone*.
      `ui_work` puts the layer in (`place_layer`: the source made, `obs_scene_add`, locked, moved
      only when the top is not its place, its own place worked out there and then, the two sources
      kept showing) and says `Job::placed`; **the next tick** (`take_up_layers`) makes the entries
      *Paired* and says `Job::drawing`, between two frames, so no frame has both or neither.
      However late the window's thread is, nothing blinks; a change that is over before its layer
      comes gets none (`ui_work` passes over a job that is `done`) and ends as a cut.
    - **A change that is over is handed back** (`end_job`, into `g_to_end`): `ui_work` takes its
      layer out (`take_out`) and lets go of all it held (`Job::let_go`). **A layer is only taken
      out of a scene that can still be held** (a strong reference from the job's weak one, for
      that call): a scene whose last reference is gone takes its own items out on OBS's thread
      for unmaking things and is freed straight after, and `obs_sceneitem_remove` reads the
      item's scene without a lock, so it could lock, and take the item out of, a scene being
      freed. A scene that cannot be held is left to take the layer out itself. The layer holds
      `Job::use` while it draws; `let_go` takes it only to mark the change gone and take the
      references out, and lets go of them **after** the lock is released: letting go of a source
      or an item may wait for the graphics lock (a source that stops showing, an item's own
      picture unmade), which a drawing waiting for `use` would be holding. Never call into OBS
      with one of this file's locks held on OBS's own thread. One that ended before it drew gives
      its claims back, and its entries go *Alone*: left *Waiting* they were paired again at every
      tick (the first build of this made a change a frame).
    - **`ui_work` goes by what waits when it runs**, not by what waited when it was asked for
      (one task on its way at most, `g_asked`). So a task that comes after `item_morph_let_go()`
      or `item_morph_stop()` finds nothing to do. Those two are called on OBS's own thread (the
      frontend's event) and do it all there and then: `end_all()` under `g_tick_mutex`, then
      `ui_work()` itself. From the tick (`!scenes_loaded()`), `end_all()` is followed by the task.
    - Where there is no window, and so no such thread (`ui_thread_there()` false: the tests'
      other programs), `ui_work` is run as the tick ends.
    - **A layer per change, not one kept in each scene.** One long-lived layer was looked at and
      left for now: its place in the stack depends on the pair (so most presses would still
      reorder it, with the same signal and the same save by OBS), two changes at once need two,
      and an item kept there would be in OBS's Sources list, in every saved scene and in every
      list a Stream Deck or websocket client reads. OBS still saves the collection when a layer
      goes in and when it comes out; what one tick asks for is done in one task. OBS's window
      also selects every item added to a scene and deselects the rest of that scene
      (`OBSBasic::AddSceneItem`, `select_one`): each layer takes the selection in its scene, as
      it has since there was an item Morph. Read from OBS's source, not seen; not put back (the
      handoff says why).
    - Tests: `[the item Morph's layer is put in and taken out on OBS's own thread]`
      (`morph_ui_task_test`, alone: `STAGEKIT_TEST_ONLY_MORPH_UI_TASK`). The test program's main
      thread is OBS's own thread: `ui_thread_start` sets a handler (`obs_set_ui_task_handler`)
      that keeps the tasks, `sleep_ms` runs them, each `g_ui_delay` frames after it was asked
      for, and StageKit is told there is such a thread (`stagekit_test_ui_tasks`). A test that
      has seen what it wanted of a late task lets it come with `ui_tasks_release` (`tasks_done`
      does): never wait a number of frames for one, or the test goes by how fast the machine
      draws (the first build needed 31 frames a second to pass). Frames are
      looked at from `obs_add_main_render_callback`: on OBS's drawing thread, between one tick
      and the next, as OBS draws them. `stagekit_test_item_morph_layers` gives the layers put in
      and taken out and on which thread, and how many were left to a scene that was going;
      `stagekit_test_item_morph_let_go` is the frontend's
      event. The gate's second section (`scene_walk_test`) has a listener of `item_visible` that
      needs the scene from another thread before it lets the caller go on: with a scene locked
      round the change (Show in Scenes and Link Visibility up to beta198) it never gets it. The
      same test program with the beta198 plugin fails both sections. No memory error under
      valgrind (the checks of timing fail there). Not seen on Windows.

    Everything stops at `item_morph_stop()` (OBS closing, unload).
  - **Nothing here holds a scene, and an item only while its change is drawn** (beta170). An
    item's Morph transition is known (`Entry`) from its start until OBS says it stopped, and OBS
    says that only when the transition is drawn to its end with its sound ended: never for a
    scene out of view, never in the tests before they turn sound on. Up to beta167 each entry
    held its scene and item, so a scene held its items, they their sources and transitions, and
    each transition kept the entry that held the scene: all of it stayed until the entry was
    given up on, 20 s later. A change of collection or exit in that time found them held (OBS's
    "Not all sources were cleared"; in the tests "N source(s) were remaining" and "Double
    destroy" at shutdown, 39 lines in the new section). Now an entry keeps a weak scene and the
    item's id, and each tick finds the item afresh (`reach`, outside `g_mutex`: OBS calls in here
    holding a scene's lock) and hands what it took hold of to OBS's own thread as it ends (`Bin`,
    `hand_over`; until that thread gets to it, at once in practice, the references are still
    held). The nearest edge a
    transition needs is worked out in the tick when the entry is made (`item_morph_edge`); the
    item is never handed out. A change (`Job`) holds its two items and sources while it is drawn,
    and a weak scene; it ends when its scene is gone, and the layer lets go of it in
    `take_out`, not when OBS destroys the layer. Everything is let go of (`end_all`, then
    `ui_work`) at `SCENE_COLLECTION_CHANGING` and `CLEANUP` (`item_morph_let_go`, from the frontend
    callback in `plugin-main.cpp`: OBS clears the collection at once, no tick comes between), in a
    tick while `!scenes_loaded()` (the letting go by a task), and at `item_morph_stop()`. Tested in `[the item Morph lets go of scenes
    and sources]` (`STAGEKIT_TEST_ONLY_MORPH_HOLDS`; `stagekit_test_item_morph_held`, a global
    proc, gives the entries and changes held) and at the end of the Link Visibility section.
  - Anything that goes through a scene's items to fit round them, line up with them or snap to
    them must pass the layer over (`is_morph_layer` in `src/common/scene-util.hpp`): Fit to Space,
    the arrange tools' obstacles and the Morph transition's own plan do.
  - A filter with the fuller *Change with* (Show in Scenes) has its own links (`morph_links`, made
    with `add_morph_link_properties`), handed to its items' Morph transitions as their `links`
    setting, shown only while Morph is chosen. The other three filters go by the links made
    elsewhere and by the main picture.
  - A comparison of two times taken from the clock at different moments must not be made by
    subtracting unsigned numbers: the first build ended every change in the tick that began it.
  - **An item shown with nothing to change from fades in** (`alone_in_`). OBS hands a
    transition's drawing callback a see-through placeholder for the side with no source, never
    nothing, so which side is the item's is read from `obs_transition_get_source`, never from
    which texture is there. Up to beta154 `a ? a : b` drew the placeholder: a shown *Alone* item
    drew nothing for the whole change and appeared at once at its end (a hidden one faded, which
    is all the tests looked at). The owner saw it when one hide met two shows: "when I switch
    from DSLR to windows ... the DSLR morphs into the square camera as I intend ... the source
    just instantly appears", and with the camera linked to a capture instead, "now the square
    camera just pops in". Their settings were not at fault. Tested in `[a capture shown in the
    camera's place ...]`, last in the test file (it needs sound, as the layout section does).
- **Fade and Zoom** (`stagekit_fade_zoom`, `src/transition/fade-zoom.cpp`; the owner: "also add
  fade and zoom as a transition") is a transition like OBS's own, so it is in every list of
  transitions by itself. One side (an item): it fades as it grows or shrinks. Two sides (a change
  of scene): the old scene stays underneath and the new one fades in over it as it grows, so the
  picture is whole all the way. *Smallest size* stays at 100 % or under: larger would be cut off
  at the item's frame. Which case it is goes by the transition's sources (`has_a_`, `has_b_`), not
  by the textures it is handed (a placeholder stands in for a missing side): up to beta154 an item
  hidden with it was drawn as a change of scene into nothing and stayed whole until it went.
- **Make Room** (beta175; the owner: "a transition in which sources move off screen on the closed
  side of the screen based on other objects morphing into the scene? can it be its own transition,
  but also an "other" transition to be used for objects with no link set up in morph? ... the
  sources would move off screen, on the closest screen edge but away based on the incoming morph").
  Three ways in, one rule:
  - Morph's *Other items* `Others::MakeRoom` (3) and *Unpaired sources* `kUnpairedRoom`
    (`morph_make_room`, in `item-morph.hpp`), both appended; settings `room_way` (`RoomWay`: 0 away
    from the morph, 1 nearest edge only, append-only) and `room_fade` (off as it comes). Rules
    offer it too (`kLastOthers`).
  - The transition `stagekit_make_room` (`kMakeRoomId`, in `morph.hpp`): **the Morph class with
    `room_` set**, registered in the same loop of `register_morph`, so it is in every transition
    list by itself and in `add_kinds`. `update` fixes `others` and `unpaired` to Make Room; its
    window (`get_room_properties`) has no *Other items*, *Unpaired sources* or rules. Do not fork
    Morph's logic for it. As an item's transition it **never pairs** (`MorphSaid::pairs` false:
    `can` and `largest` pass it over), and `add_own` leaves out its pairing and link controls in a
    filter's window. It is not a fallback kind (`item_transition_is_fallback_kind`): Morph's own
    `morph_make_room` is.
  - **The direction rule** (`room_edge` in `morph-paint.*`): the middle of what morphs in
    (`RoomCentre`, boxes weighted by area), a line from it to the source's middle; the candidate
    edges are those the line points to by more than 2 % of its length (left if dx < 0, and so
    on); of those, the one with the least travel to be all off the screen (the same travel the
    plain Slide uses); a line under 1 % of the screen's diagonal, or no middle, is the plain
    nearest edge. In the scene Morph (`find_room_centres`, every frame from the plan's parts) the
    middle is the paired parts' boxes in the new scene for a leaving item and in the old scene for
    a coming one, leaving out pairs that neither move nor resize (1 px) and backgrounds (90 %).
    Without *Fade while moving* the moving items are drawn whole straight into the target after
    the run's backgrounds are cross-faded (`Only::Fills` / `Only::Movers` in `draw_side_items`).
  - **As an item's change** (a Morph's *Alone* item with Make Room, and every Make Room item): the
    tick, when an entry in a scene on screen and not in a group has waited out its 0.1 s, starts a
    job with one side (`Job::solo`, `start_solo`) with the item Morph's layer, so the item crosses
    the screen. Like a pair, it is claimed first: it still reads *Waiting* (a hidden item whole, a
    shown one not drawn) until OBS's own thread has put its layer in, and is `Paired` (its own
    transition draws nothing) from the tick after; it never slides inside its own frame first.
    Every edge of a tick is worked
    out before any job starts (`room_centre`): for an item going, the destinations of the jobs in
    its scene, the items of the other kind that started near it, and any item of the scene whose
    own show transition is running (`item_transition_running`, any kind: a Fade and Zoom shown
    beside it counts); for one coming, the reverse. A solo job ends when its clock runs out, its
    item's visibility flips back, it leaves the scene or the scene is removed; like a pair's job
    it keeps its scene weakly and holds its one item only while the change lasts (beta170's rule). Out of view or in a group there is no
    layer: `start_alone` takes Make Room for a Slide inside the item's frame (fading with
    `room_fade`). The log has one line per item: `Morph: 'X' makes room in 'S', by the right
    edge (away from the change under way)`.
  - Tested in `[make room: ...]` (`make_room_test`, alone: `STAGEKIT_TEST_ONLY_MAKE_ROOM`), the
    frames in `docs/images/make-room.png`. Not seen on Windows; the item version waits the item
    Morph's 0.1 s before it moves, like Morph's own *Alone*.
- **Blur goes to 1000** (`kMaxStrength`; it was 250 and the owner asked for more). A Gaussian or box
  blur set above `kTapLimit` (250) is drawn the Dual Kawase way for its whole ramp, so there is no
  change of look part-way through a ramp. Zoom's pull is still worked out from 250. Ambient
  Background's own blur goes to 1000 as well (`kBlurLevels` 8), asked for in the same breath.
- **Blur's "And live captures on screen" has a list it leaves alone** (`never`, *Never blur
  these*, a PickList of captures; `lead_others` in `src/blur/ramp-blur.cpp`). The owner: "there
  should be an exclusion option ... so cameras for example can be intentionally excluded from
  blur". It only holds back that tick box: a source named under *Blur these too* is still
  blurred, and so is one with a Blur of its own under the *Blur All* hotkeys.
- **The mosaic is one shader for the Blur filter and Ambient Background** (`Mosaic` in
  `data/effects/stagekit-looks.effect`): seven cell shapes by
  number (`PixelShape`: square, hexagon, circle, triangle, Voronoi, rhomboid, triakis; append-only),
  smoothing, an origin and a rotation. The owner showed Composite Blur's lists and asked for
  "similar blur settings added to the blur filters and ambient background". The old *Hexagons* blur
  type (6) is read as Pixelate with hexagon cells and rewritten so in the settings. Hexagon and
  circle cells keep the old hexagon size; the other shapes are scaled to cover about the same area.
  Like every shader here it has only run on OpenGL: it keeps to constant loop bounds, `float(i)`
  casts, no `inout` and no `atan2`.
  *Glass* (`pixel_glass`, the `glass` uniform, beta134): each cell lit from the upper left by
  where the pixel lies in it (one more `cell_centre`, no more reads of the picture). The owner:
  "make the mosaic glassy ... with no or extremely low impact on performance". Two styles
  (`pixel_glass_style`, `glass_style`, by number, append-only): 0 *Dome*, 1 *Flat plate*, in the
  owner's words "a hexagon that has flat sharp edges because it's a flat plate of glass, and ...
  a curved dome glass". The plate's bevel has straight facets for squares and hexagons (the
  hexagon's three axes are those of `hex_centre`: change them together) and is round for the rest.
  *Mosaic edge* (`pixel_edge`, `MosaicEdge`, by number, append-only: 0 *Cut at the edge*, as it
  comes, 1 *Whole cells*; `BlurLook::whole_cells`, the `whole` uniform; a control of the shared
  look, so the Blur filter and Scene Blur both have it, Scene Blur only with *Each source by
  itself*). The owner: "I'd like if there was a configuration to have the shadows or other applied
  strokes, glows or filters in general take on the visible pixel shape, so when a screen is
  blurred it can take on the pixel shape for example". With whole cells a tap whose cell the
  picture's edge cuts gives nothing (`cell_whole` in `mosaic_tap`), so the outline is whole cells
  and the alpha follows it; with smoothing it fades into the cells left out. The picture cannot
  grow, so cells are only left out, never drawn past the edge. Each shape is judged by its own
  corners (`inside_by` on the cell's corners turned back to the picture, half a pixel of slack),
  a circle by its radius (the gap cell between three circles by 0.29 of a cell), a Voronoi cell by
  its 24 neighbours (`voronoi_whole`: whether the cell reaches the line of any picture edge,
  worked out as a stretch of that line, only for cells within a square's diagonal of an edge).
  Anything after the Blur filter that reads alpha (Shadow, Glow & Outline, Corners & Edges)
  follows the cells by itself; a test checks that an outline after it is jagged. The nine taps are
  a loop since then (`PSMosaic`): written out nine times, the Voronoi test made a very long shader,
  and Direct3D compiles every technique of the file when OBS loads the plugin. Not run on
  Direct3D. **Open sides** (`BlurLook::open_edges`, the `open_edge` uniform, beta167): a side of
  the picture that is no edge, because the screen cuts the source there anyway; `inside_by` and
  `voronoi_whole` never reach it. Only Scene Blur's *Each source by itself* knows where a source
  is on screen and sets them (`blurred_item`: a side whose two corners, through the item's draw
  transform, are both at or past one screen edge, half a pixel of slack). The owner, of beta165:
  "Whole cells blur also blurs the entire scene border" (the full-screen Ambient Background lost a
  row of cells all round, a black notched border). The Blur filter on a source cannot know it
  (one source, many scenes and places) and still cuts there: the README says to use Scene Blur.
  **Every uniform of the mosaic is set at every run, by every user, through one helper**
  (`MosaicUniforms` / `MosaicLook` in `src/common/mosaic-uniforms.hpp`, used by `BlurPipeline`
  and Ambient Background, after beta170). OBS shares one copy of an effect file between all who
  load it, empties an effect's values at the end of each technique and passes over a uniform with no
  value when it hands values to the shader, so a uniform a user leaves out keeps whatever the
  shader was last given by anyone; and **Direct3D draws nothing while a uniform has never been
  given a value** ("Not all shader parameters were set"; OpenGL takes zeros, so the tests never
  saw it). Ambient Background set none of `whole`, `open_edge` and `fallback` (added for Scene
  Blur in beta165 and beta167): on Windows its mosaic drew nothing, a black background, until a
  Blur or Scene Blur had run once in the session, and kept working after. The owner: "ambient
  background does not show unless i turn on scene blur. it remains visible after turning blur
  off", then "turning off mosaic brought it back". With a black background Scene Shadow's
  shadows did not show either; nothing was wrong with it. A new uniform of the mosaic goes in
  `MosaicLook` and `MosaicUniforms::set`, never in one caller; a new uniform of any shared
  effect file must be set by every user of every technique that reads it. Tested in
  `[Ambient Background's mosaic sets every uniform of the shared effect]`
  (`STAGEKIT_TEST_ONLY_BLUR_OFF_DRAW`): the shader is given other values first, as another user
  would, and the background must look the same (only the hexagon case tells the two apart).
  **Kept to a mask** (`fallback` uniform, `run`'s `kept_to_mask`): Scene Blur's *The scene as
  drawn* hands the mosaic a picture whose alpha is the mask, so its taps (weighted by alpha)
  take in only covered pixels; a cell whose nine taps near its centre all miss looks on a ring at
  0.42 of a cell, and failing that takes the pixel's own colour, never one from outside.
- **New shader code goes in `stagekit-looks.effect`, not in the older files.** The mosaic, the
  trail and bloom live there so that, should Direct3D refuse any of it, `stagekit-blur.effect` and
  `stagekit-ambient.effect` still load: both features then log one error and fall back (squares and
  hexagons by the old techniques, no Temporal, no Bloom). The tests ran that way once, with the
  file moved aside. One effect file that fails to compile takes every technique in it with it; do
  not add untried code to a file an existing feature needs.
