# Things that will bite you (part 3 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Anything that changes over time lets the user choose how.** The owner: "Any filter or
  feature/effect that would do a transition or transform should have those ... be customizable, and
  not only offer fade. fade should be the default". A filter that shows and hides scene items offers
  *Change with* and *Lasting* through `src/common/item-transition.*` (any OBS transition, a cut, or
  keep; default fade, 300 ms): Show Source in Use, Show in Scenes, Program Trigger, Link Visibility. A filter
  that animates its own drawing offers a style list, its timings and `add_easing_properties`. Do not
  ship a fixed fade or a fixed curve in anything new.
- **Show in Scenes has the fuller *Change with*** (`add_item_change_properties`, `ItemChange` in
  `src/common/item-transition.*`): *Show with* and *Hide with* apart (hiding is *The same as
  showing* as it comes), the chosen transition's own settings copied into the filter's window from
  that transition's own (`add_own`: tick boxes, numbers, lists and colours; kept as
  `show|<kind>|<its setting>`), and *Settings for*, which switches the controls between the usual
  change and each listed source's own (`for|<source>|...`, *As for all sources* until changed).
  The owner: "must allow you to select the specific settings for the transition type in the filter
  setting, like left right up or down for slide ... each one to have its specific setting set
  independently". The controls are rebuilt in place when a kind or the *Settings for* box changes,
  and when the source list does (`pick_list_on_change`). A slide's and a swipe's direction list
  has one entry of StageKit's own, *Off the nearest edge* (`nearest`, turned into left, right, up
  or down for each item when it is applied, `off_nearest_edge`; a swipe is also told whether it
  is coming in): the owner asked for it by Morph's name for the same thing. OBS's item
  transitions move the picture inside the item's own frame, not across the screen; the owner was
  told so, and that Show/Hide Animation is the one that travels. **Link Visibility has it too**
  (the owner: "Link visibility scene filter should have additional transition options including
  a fallback or other items transition for items that don't have partners"): *Settings for*
  lists the sources of both its lists (`add_item_change_properties(..., "items,elsewhere")`; the
  list setting may name several, comma-separated). A filter saved with the plain two controls
  reads as before: they are the same `transition` and `transition_ms`, and `hide_transition`
  is *The same as showing* as it comes. Under Morph the filter's window offers Morph's
  *Unpaired sources* (`unpaired`) in place of *Other items* (`others`, which only means
  something in a change of scene and is not copied), and, for another transition there, that
  transition's own settings, kept as `show|stagekit_morph|unpaired|<kind>|<its setting>` and
  handed to the item's Morph inside its own settings like `links`. An old filter's `others` of
  Fade and zoom reads as *Unpaired sources* Fade and zoom. The Automatic Source Switcher, Program
  Trigger and the plain capture hide also use this group as of beta231. The controls are rebuilt only when their mark (`change|sig|...`: the source chosen,
  the kinds, Morph's *Unpaired sources*) is missing, and the mark is added **after** the controls
  are made (beta163): making them sets defaults, and a mark taken before did not match at OBS's
  first round of callbacks, which then took the controls off while OBS went through them (a
  use-after-free that crashed one run in four or five; valgrind shows it every time). A window
  that rebuilds its controls from a modified callback must match at that first round; run its
  test section under valgrind.
- **Move Source moves the source in every scene it is in, by default** (`apply_in`). The owner asked for
  that: the camera sent to a spot is there in every scene. The older `where` setting is not read.
- **Shadow sizes are in screen pixels by default.** The owner's old shadows sat on full-canvas scenes,
  so 20 px was 20 px everywhere; a filter on a scaled item is not. The filter divides its sizes by how
  big the item is drawn in the scene on screen (`find_shown_scale`).
- **A hidden item still says how big its source is drawn** (`shown_scale` in
  `src/common/shown-scale.cpp`, used by Shadow, Glow & Outline and Corners & Edges): the scene on
  screen before the others, and in each a showing item before a hidden one. Hidden items were
  passed over up to beta113, so a hidden item's effect was sized for a copy in another scene, or
  for no scaling at all, and put right up to a third of a second after it was shown (the scale is
  looked up every 20 ticks). The owner, of a slide in Show in Scenes: the shadow and outline
  "start out thinner ... then grow or instantly snap to the correct pixel thickness towards the
  end of the transition, which cause the fit to space filter items to adjust unsmoothly".
- **Shadow, Glow & Outline moves scene items on purpose.** The shadow's room makes the source bigger; the
  filter shifts each item showing the source (and grows its bounding box) by that room so the picture
  stays put, and remembers what it applied in `adjusted_*` settings. Anything else that changes the
  room around a source must go through `keep_picture_in_place`, not around it.
- **Shadow, Glow & Outline draws its picture through `Show`, not OBS's `Draw`** (beta: the
  next after 220; `PSShow` in `stagekit-shadow.effect`). The owner: "the border seems to bleed a
  pixel or two on the right and/or left sides of some sources" (a 1920x1080 capture fitted to a
  2560x1440 screen). The filter's picture is the source with its room, the line in that room; an
  item drawn larger samples it bilinearly, so a screen pixel just inside the source's edge took in
  the line's pixel beside it: 1/8 of it at 4/3 (sRGB 99 of 255 red at a screen edge where the whole
  line lay off the screen; up to 245 with odd sizes). `Show` reads only inside the source's (or its
  panel's) box for a point inside it, and is OBS's Draw elsewhere: at scale 1 nothing changes.
  Still open: OBS draws an item through a texture of its own when it is cropped, has a scale
  filter or a blending mode, and then samples the same way (not fixed, not tested). Scene Shadow
  had no such fault: a line shows at a screen edge only in a pixel row the item's box does not
  cover the middle of. Tested in `[outline bleed: ...]` (`STAGEKIT_TEST_ONLY_OUTLINE_BLEED`;
  `STAGEKIT_TEST_BLEED_QUICK=<n>` one size, `STAGEKIT_TEST_BLEED_VERBOSE` every case's edges).
- **Scene Shadow's canvas-edge rule (beta225)** uses the rendered caster's alpha in
  `stagekit-scene-shadow.effect`. Only in the outermost row or column, an opaque neighbour one canvas
  pixel inward suppresses the external line and its neon halo. The inner line and actual scene pixels
  are separate. The regression in `OUTLINE_BLEED` includes a 1.14 px shortfall and a two-column control.
- **Corners & Edges must never change a source's size.** Everything that makes it safe beside the
  other tools rests on that. It belongs before Shadow, Glow & Outline in the filter list (the shadow reads
  alpha, so it follows the shape); when first added it moves itself above an existing shadow once and
  records that in its `placed` setting. After an Auto Frame it shapes the rectangle from Auto Frame's
  `get_picture`.
- **Fit to Space's free space draws an item to look at it as seldom as can be** (`free_box` in
  `src/placement/fit-item.cpp`). *The free space around it* (the owner: a margin of 30 "should
  remain exactly 30 pixel within the edges of the screen, and within 30 pixels of any objects")
  needs to know what shows in every other item. Each is drawn and read back once when first met;
  after that an item that moves or changes size is followed by its box (what shows keeps its place
  in the box), which costs nothing. A widget that starts or stops drawing is noticed by *glances*
  (`glance_step`): one item at a time is drawn 128 px small, handed to the graphics card and read
  back two frames later, which does not stall; a proper look follows only when a glance shows
  another part of the item drawn than at its last look (`looked_`). Until beta106 one item a second
  was looked at properly, in turn, by every filter: the owner's log showed Fit to Space ticks of
  8 to 45 ms, the preview was choppy, and the chat box took seconds to make room for the music
  widget. A glance is not free either: it draws its item once more, filters and all. At fifteen
  a second over every item (beta107) the owner saw the frame time go up, so only an item that
  can come and go is glanced at often (`comes_and_goes`: a browser widget, text, a group, a
  nested scene, and anything once seen to change; twice a second each), and the rest about every
  ten seconds, one at a time. An item's first glance after a look is not trusted as that look's
  measure (they can be seconds apart): the item is looked at once more. What was seen of a
  scene's items is forgotten when a filter joins or leaves the scene (`glance_forget`): a deleted
  scene's entries were taken for those of a new scene made at the same address, and its widget
  went unnoticed (found by a test that failed one run in three). The first build (beta70) read one
  item back every quarter second and all of them after any move; the owner then found camera moves
  "very choppy". Never add a read-back that is read in the same frame on a timer, and none that
  runs while things animate. It only looks while its scene
  is being shown (`obs_source_showing`): every scene's filters tick all the time, shown or not. The space is the largest
  clear one holding the item's place (`anchor_x/y`, saved; retaken when the item is moved by
  anything else, which it lets finish first). Whatever the place lies inside is not in the way. It
  measures by its own two tick boxes and glides to a new space.
- **Shadow, Glow & Outline's "Keep it on screen" only touches an item that is still**
  (`keep_in_view`): a plain item (no bounding box, not in a group, not rotated or locked) whose
  picture is on the canvas but whose effect runs off an edge is scaled down, keeping its shape,
  after 0.4 s without moving. An item being dragged or gliding in, or whose picture is itself off
  the canvas, is left alone. It is one-way: the item does not grow back. Items with a bounding box
  are whoever set the box's business; Fit to Space asks `shadow_kept_in_view` and fits the shadow too.
- **Fit to Space has no "size it by hand".** One was built (beta71: a resize in the preview became the
  box's width and height) and the owner had it removed: "i don't know if the size by hand really
  works. just remove it". An old `by_hand` setting is ignored. Do not bring it back unasked.
- **Ambient Background does not blend in a standby picture** (`live_skip_standby`, on by default):
  `standby_waiting()` says the capture is only showing its Standby Picture. The owner's background
  turned into the still start image.
- **Every filter and source is registered through `register_timed`** (`src/common/timing.*`), not
  `obs_register_source`. It keeps time of each kind's tick and drawing and, twice a minute, writes a
  `timing, last 30 s:` line to OBS's log for any kind with a call over 3 ms or over 2% of the time;
  nothing while all is quick. A filter's drawing time includes what it draws from. It measures the
  processor's side only: a slow shader shows up as OBS's own rendering lag, not here. Ask the owner
  for the log when frames drop; do not guess. A tick callback that is no source's own
  (`obs_add_tick_callback`) is timed with `timed_tick_callback(id, tick)`: give OBS what it returns.
  The item Morph's is `stagekit_item_morph` (beta199); before, its cost was in no timing line.
- **Fit to Space's free space takes the roomiest of the spaces that are as good as equal**
  (`free_space`: pictures within the filter's *Tolerance*, 8 px as it comes; the owner asked for it to be a setting). The owner's music widget, set to the same width as the
  column above it, was read a few pixels wider (what shows is measured on a small copy), and the
  space stopped 95 px above the screen's edge to keep those pixels of width.
- **The dock's two measuring options show on the Place tab as well as the Arrange tab**
  (`placeVisible`, `placeNoShadow`, the same options, each following the other), and the Arrange tab
  has its own *In every scene* (`arrange_every_scene`, off as it comes: a tool's result is copied to
  the other scenes with `copy_to_every_scene`). Both asked for by the owner on beta87.
- **Fit to Space can leave the size alone** (`resize`, *Resize it to fit*, ticked as it comes).
  Unticked, the picture keeps the size it has (`keep_`, read from the item once and again after a
  resize by hand) and lies in its space by *Align in the space*. The owner: "move the box
  without changing the shape
  or size to fill the gap ... a safety option as well informing the filter to not resize".
  A new filter starts ticked and fits the item the moment one is chosen, so the size an item has
  before the filter first touches it is saved (`orig_item`, `orig_w`, `orig_h`) and is what
  unticking goes back to when no size was ever kept: the owner's chat box had been shrunk to its
  space before the box could be unticked ("it shrinks"). **A size kept before (saved; set by
  hand or read when first kept) wins over it** (beta194, 2026-11-18): the owner's camera, set by
  hand to 0.4765 of its source, came back at 0.4899 (the size from before the filter) after
  *Resize to fit* was ticked and unticked. The size kept is only ever written while unticked, so
  it is never a fitted size. It is read again at every update (`saved_keep_item_`,
  `saved_keep_`), so a rename of the source (which rewrites `keep_item`) keeps it.
- **A kept size is a size on the screen, not a scale of the source** (`KeptSize keep_` in
  `fit-engine.hpp`; beta198, the sizes in its source and the rest beta200). The owner,
  2026-11-19: "I had sized the GBA screens to fit the space, and they've shrunk even when they
  are set to not resize". A window capture's source changes size with its window, and a scale
  times that was another size on the screen. Kept and saved: `keep_w`, `keep_h` (scene pixels of
  what shows of it), `keep_sw`, `keep_sh` (the whole picture in its source then), `keep_pw`,
  `keep_ph` (what showed of it), and `keep_k` (the scale, written for a version before beta198);
  the size from before the filter as `orig_w`, `orig_h` (and `orig_k`). All in `kOwnSettings`
  and Scene Fit's `kFitKeys`. The rules:
  - A source of another size is drawn as large as fits in the size kept (`p.keep_w`,
    `p.keep_h`: the same shape at the same size, another shape inside it). A source with no
    image (0x0) is never touched and never writes a size.
  - **Its source the size it was kept at, and another part of it shows: the scale stays**
    (the same-size rule at the end of the kept block in `prepare`), and the size kept becomes
    what shows now at that scale. In beta198 what shows was fitted into the size kept whatever
    the source, so a group or a widget that drew more of itself (a chat box with more lines)
    shrank. Only once what shows is known (`own_known_`).
  - **Only a scale known** (`KeptSize::k`): a collection saved before beta198, or a size read
    while no size could be read. It gives the picture that scale, as every version up to
    beta197 did, and becomes a size at the first tick one can be read (`readable` in
    `prepare`): the source steady for half a second, what shows of it known, and **no Standby
    Image standing in** (`standby_waiting`, asked four times a second at the most). While a
    capture waits, its Standby Image has its own shape, as tall as the capture last was or
    1080 px: beta198 turned an old scale into a size against that image (about twice too large
    for the owner's handheld windows, which are under a Scene Standby). Nothing waits for a
    conversion: up to beta198 a source that never kept its size for half a second was not
    fitted at all while its old scale waited.
  - **Read off the item only when it is not the size the one kept gives it** (`same`): a
    source only moved, or the filter switched off and on, keeps the size kept. Read again off a
    picture of another shape than the one kept (a 4:3 window fitted inside a 3:2 size), it
    became that picture's size, and the first window came back smaller.
  - A size kept by beta198 has no sizes in its source: they are filled in once the picture has
    the shape kept (`KeptSize::refs`).
  - The log says `the size kept for '<source>' went from W x H to W x H px (<reason>)` whenever
    it is read anew (resized in the preview, placed by a tool, switched on, settings changed),
    and one line when a scale becomes a size. Ask for the log when a size drifts.
  Tested in `[fit: a kept size is the size on the screen ...]` (`fit_keep_size_test`, alone
  with `STAGEKIT_TEST_ONLY_FIT_KEEP_SIZE`, and at the end of `STAGEKIT_TEST_ONLY_FIT_ENABLE`):
  a source made half the size, empty, 4:3 and back; a nested scene that shows four times as
  much of itself (beta198 drew it at an eighth of its size instead of half); an old collection
  loaded, and the filter switched off and on, while a Standby Image stands in.
- **Fit to Space's kept size is read from the item on three occasions only**: when the filter is
  given another item, when *Resize it to fit* is unticked (then the size last kept, else the size
  from before the filter), and after a resize by hand, which starts only on an item that is
  selected, showing, and whose source has kept its size for a second, and **counts once the box
  has kept still for `kHandStill` (0.3 s)**, its source's size not changing meanwhile (a change
  starts the wait again) (`hand_on_`, beta194); the item is left alone
  meanwhile and the resize is followed to its end even if the item is no longer selected. Read on
  every tick (up to beta194), a drag and the dock's Stop resizing at edges glide after it
  (`step_glides`: the allowed size for one frame, back to where it was let go, then a glide there)
  were read once a frame, 53 times in the test; the owner's log had "went from 0.9021 to 0.5563
  ... (resized in the preview)" and back within two frames, then a run of small steps, each one
  making the whole column be worked out again. Any other change of settings leaves it. The owner's
  camera, with *Resize it to fit* unticked, got smaller each time it was hidden and shown
  (beta98/99). **The cause was not reproduced here**: two tests built to match (a shadow in screen
  pixels, a camera drawn at a quarter of its source) passed without the fix. The filter logs
  `the size kept for ... went from ... to ...` with the reason whenever it re-reads the size
  (in px since beta200; beta198 had dropped the line); ask for the log if it happens again.
- **Fit to Space never puts an item past the screen's edge, and does nothing on a group.** With
  *Resize it to fit* unticked, a space narrower than the item used to centre it past the edge (the
  owner's chat box, pushed off the canvas by the game growing beside it); it is now held the gap
  inside the screen (`inside`). The owner had also added the filter to the *group* holding the chat
  box, where the "scene" is the group itself: the filter now stays idle there and says so in its
  settings (`Fit.OnGroup`). It belongs on the scene, with the group as its item.
- **Fit to Space's "Use visible pixels" counts for the fitted item too** (`own_cut_` in
  `src/placement/fit-item.cpp`): the part of the item's picture that shows is what is fitted, kept
  and held clear, not its box. The owner, of a group wider than its grey panel: "only the visible
  pixels in the group, or any other item should be counted. otherwise, what's the point of that
  setting?" It is looked at when first met, half a second after its picture last changed size, and
  every three seconds while it sits where it was put; also while its box hangs past the screen's
  edge (beta194: the source is drawn by itself to be measured); and a cut under a fiftieth of the
  picture is taken for measuring error. The picture is the source less its crop and, with *Ignore
  shadows & outlines*, the shadow's room (`own_sw_`), so a change of a shadow's room alone keeps
  what was seen (beta194: sized in screen pixels, the room changes at every resize, and for half
  a second each time a letterboxed window was fitted with its empty margins). Sizes kept are
  sizes on the screen of what shows (see *A kept size is a size on the screen*), and hold
  whatever part shows while the source keeps its size.
- **Two Fit to Space filters in one scene go by each other's destinations** (`Claim`, `claim_set`,
  `claim_of` in `src/placement/fit-item.cpp`): each says where its item will be once it has got
  there and whether it resizes it, and the other takes that for the obstacle, a claimed group as
  one thing. **Rule B** (beta203; the note above `kept_in_room` in `src/placement/fit-engine.cpp`):
  a kept-size item lies where its *Align in the space* puts it (`kept_in_room` takes only the
  alignment), and nothing chases because the dependence is one-way: a fit that resizes its item
  goes by what a kept-size fit of its own standing *holds* (`Claim::least`, its size at its home,
  `Obstacle::holds`, `FitScan::obstacles`' `mine_resizes`), never by where that item lies in its
  space; the kept-size fit goes by the resized ones' claims. Between two kept-size fits, or two
  resized ones, they go by each other's claims as before. Up to beta202 a kept-size item beside
  something that resizes went against the far, firm side whatever its alignment (`soft_sides_of`)
  and was packed with a resized picture above or below it (`lean_y_of`, `trim_for_kept_in`):
  both removed, with `grows_*`/`leans_*` on `Claim` and `Obstacle`. Switched on with its item
  exactly where it last put it, a fit keeps its anchor (`on_as_put_`), or the resized sources
  beside a kept-size one would take its room at every switch off and on. Tested in
  `[fit align: ...]` (`fit_align_test`, alone with `STAGEKIT_TEST_ONLY_FIT_ALIGN`): each place,
  kept and resized, and two fits beside each other at rest for 2 s, in a Scene Fit and as two
  Fit to Space filters.
- **A resized picture that has no use for more height was packed with a kept-size item above or
  below it, top first** (`lean_y_of`, `trim_for_kept_in`; beta194 to beta202, for the owner's
  chat box under their camera: "the chat box is more than 30px from the visible border of the
  camera box"). Removed in beta203 by rule B: such a chat box lies by its *Align in the space* in
  the room under the camera; set it to *The top* to have it the gap under the camera's picture.
- **A resized picture's box is its picture where another resized fit lies beyond it** (`trim_to_picture_in`
  in `src/placement/fit-engine.cpp`, beta194, 2026-11-18). The owner's GBA mode: two 3:2 handheld
  windows and a 16:9 camera view share a column, all resized, all held by its width; the camera's
  box took about 1250 px of the column's height while its image used a third of that, and GBA 1
  looked squeezed to a sliver. The claim was always the picture; the box was the whole roomiest
  space (`free_space`'s tolerance). Now, along an axis the picture does not fill, with the claim
  of another fit that **resizes** its item beyond it on that axis (above or below, or beside;
  `gives_`), the goal is cut to the picture
  where it lies by *Align in the space*: nothing moves on screen, claims are the same, the box
  shows what the item takes, and the saved bounding box (what a source with no image yet holds,
  `holds_room`) is the picture too. `grows_x`/`grows_y` are judged on the space before the cut
  (`space_grows_*_`). Alone in its space nothing is cut, and **a kept-size item beyond it does
  not count**: it has no use for the room, and the space is the item's own. The first build cut
  against any claim, and in a layout scene a 4:3 capture beside the kept-size camera and chat
  column got a 427 px box in the 480 px capture's space (`[layout scenes: changing the capture
  leaves the rest where it is]`, five checks in both filter orders: the space written a pixel
  larger was not the same one, and a squarer capture shown again or switched on out of view was
  53.33 px off its space). That section runs alone with `STAGEKIT_TEST_ONLY_LAYOUT`
  (`layout_scenes_test`; it turns sound on itself). **The cut box holds only while the
  picture is the shape it was cut for** (`reshaping`, `room_goal_`/`room_cur_`, glided with the
  goal): a picture of another shape (a window dragged wider, a capture changing resolution, an
  Auto Frame settling) is given the space before the cut in `apply`, and claims from it, until the
  new shape has held 0.5 s and the next solve cuts again from there. In the cut box OBS could only
  shrink it, for that half second and the glide after: the rule that Fit to Space gives OBS the
  space so a changing picture never lags still holds. A window switcher's change is excluded (it
  takes the new shape at once). Tested in `fit_owner_test`: the camera's view turned from 16:9 to
  taller is 120 px high four frames later (88 squeezed into the cut box without it). A goal that is the picture changes only when the picture does, which
  is most of G4 below. Test canvas: camera box 120.0 high for an 88 px picture before, 88.4 after.
- **"Its sources did not settle in 4 passes"** (the owner's logs, within 10 s of start and after
  mode changes; beta194). Two causes, both fixed: the goals of a column's resized entries were
  their spaces and chased each other's edges geometrically (cut to the picture, above), and an
  entry whose space ends at one listed after it (the camera between the two windows) waited a pass
  for that one each time, so from the owner's saved slivers a column of three needed six passes.
  Passes now go down the list and back up it in turn, eight at most. Not to be raised further
  without a test that needs it: a tick that does not settle is kept as it is and finished in the
  next. Tested in `[fit: the owner's layout scene (G1 to G5)]` (`fit_owner_test`, alone:
  `STAGEKIT_TEST_ONLY_FIT_OWNER`, a quarter-scale stand-in of their scene, generic names): both
  modes, six switches, Takes space first in both modes, Resize to fit ticked and unticked, a resize
  by hand and the dock's glide, each with 5 s at rest (nothing moves, nothing logged).
- **Space priority decides which fit makes room for which** (`space_priority`, `SpacePriority`,
  saved by number, append-only: 0 *Shares space*, 1 *Takes space first*, 2 *Makes room*; and
  `list_priority`, *Priority by list order*, a Fit to Space's own and a Scene Fit's for all its
  entries; `Rank`, `outranks` in `src/placement/fit-engine.hpp`). The owner: "fit to higher in the
  list would have higher priority", then "a selector to set source as dominant, equal, and less",
  then "a tickbox that would disable the selector and make list order the priority". Each claim
  carries its fit's `Rank`, found afresh at every `prepare` (the filter's `applied_index`, a Scene
  Fit entry's place in *Fitted sources*), so moving a filter up or down counts at the next tick and
  is followed with a glide (`observe` sees the obstacles change; nothing listens to
  `reorder_filters`). `FitScan::obstacles` with `mine`: a claim `mine` outranks is in the way
  **only by what that fit holds whatever happens** (`Claim::least`, beta194): for a fit that
  keeps its size, that size round its home (its anchor), on the screen; a resizing fit holds
  nothing and is not in the way, as before (it shrinks to make room, so it is never covered).
  Never by where it is going (`box`), which follows the higher fit's claim. A claim that outranks
  `mine` is firm (`gives` false, `above`). Two ranks neither outranking the other go by each
  other's claims exactly as before. So between two fits of different standing the dependence is
  still one-way and there is nothing to chase: the higher goes by the lower's home and kept size
  (which change only when it is moved by hand, resized by hand, shared, shown or hidden), the
  lower by the higher's claim. Up to beta194 a kept-size lower was not in the way at all either,
  and the owner's game on *Takes space first* covered the camera and the chat box beside it
  (test: 576 and 1278 px² of overlap), which cannot shrink. The owner: "they aren't supposed to
  ever cross borders of other sources unless specifically allowed with the overlap setting"
  (2026-11-18). Priority decides who gives way, never overlap. Two variants were built and taken
  out: a resizing lower's home as a point in the way (it changed the shape of the higher fits'
  spaces, and two higher ones sharing a column then crept for good, half a pixel a tick, in
  `[scene fit groups]`), and passing over a home lying inside the higher's own claim (hysteresis:
  the higher grew over it while that item was hidden and never gave it back). Consequence: a
  higher fit now moves when a kept-size lower item is hidden or shown (its home comes and goes),
  as a fit that shares does, and comes back exactly. Rules: both
  `list_priority`: the higher in the filter list (then the entry order) wins; otherwise a ticked
  one counts as *Shares space* and the levels decide. An outranking fit that covers a lower fit's
  anchor would otherwise be ignored by it (a box holding the anchor is not in the way):
  `free_space`'s `firm` list makes such a box count and looks for the space just off each of its
  sides, for that answer only; the anchor itself is not moved, so the lower item goes home when
  the higher is hidden. "Honouring a lower fit when it costs nothing" was tried on paper and left
  out: a higher fit that looks at a lower one's claim at all depends on it again, and a centred
  picture then crept towards the wall one glide at a time. The default is *Shares space*, list
  order unticked, for new and saved filters alike, so no layout changes by itself. Only the free
  space claims; a fit in the whole scene or an area takes no part. Tested in `[fit priority]`
  (`fit_priority_test`, run alone with `STAGEKIT_TEST_ONLY_FIT_PRIORITY`).
  **With All sources** (beta162) each unlisted entry of a Scene Fit has its own *Space priority*
  (`fit|<source>|space_priority`) and, by list order, comes after the listed ones, from the top of
  the scene down. `set_claims_firm`'s step out of a claim passes over an `above_` claim and leaves
  it to `free_space`'s `firm` sides; an outranked claim is in `boxes_` only as its `least`. Tested
  at the end of `[fit priority]`: All sources, the game taking its space first, a source put down
  inside it (resized: unchanged by beta194's `least`, which only kept-size fits have).
