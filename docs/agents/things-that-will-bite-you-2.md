# Things that will bite you (part 2 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Edits made by a person go into OBS's undo list** (`add_transform_undo` in
  `src/dock/arrange-tools.*`): the arrange tools, snap on release, the dock's Send to buttons. Moves
  fired by filters and Stream Deck keys do not; they are part of the show.
- **Slide to the next edge** (`slide_offset` in `src/dock/arrange.*`) stops the leading edge `gap`
  short of the next edge ahead: the near side of an item in the path, then (next press) its far side,
  then the screen's edge, never past it. The owner asked for exactly that: stop at the first edge,
  pass through on the next press. A press made while the item is still gliding starts from where the
  last slide ends. The dock sends the result as a Move Source to *a spot on the screen*
  (`Destination::Spot`, the box's top-left in canvas pixels), so with *In every scene* the item lands
  on the same spot of the screen everywhere, grouped or not. Do not send a slide as a saved spot: that
  is the item's own position, which means something else inside a group.
- **Move Source's "every scene" skips groups in `obs_enum_scenes`**: OBS lists each group as a scene too,
  and reaching a grouped item that way moved it a second time as if the group were the screen.
- **Dock keys are Move Source filters on the item's source**, not Move Scene Item filters on the scene. The
  owner presses them from Stream Deck Filter keys on the camera.
- **Show Source in Use follows the app in use, and nothing else.** The owner's old macros ran while a listed
  program had the focus: the capture follows from one listed app to another, stays on the last one
  while anything else is in front, and goes back to an earlier capture when an app closes. It acts on
  events (an app opens, closes or is clicked into), never continuously, so a capture shown by hand is
  kept. The change is OBS's own show and hide transition on each item, which the filter sets; do not
  build a second fade.
- **Show Source in Use's captures switched to by hand** (`by_hand`) are how the owner holds a window that is
  not one of the automatic apps: showing one (any way OBS shows an item: a Stream Deck source key, the
  item's own hotkeys, the eye) hides the automatic captures and stops the following until it is
  hidden. No new key type was added on purpose; the two hotkeys on the scene are extras. Before this
  the owner aimed a capture at the foreground window with a Stream Deck key and lost it as soon as a
  listed app was clicked into.
- **Standby Picture goes by the capture's own size** (`obs_source_get_base_width(parent)` is 0 when
  nothing is attached), never by how the picture looks: the owner agreed a black loading screen is
  not "nothing". For what comes before it in the filter list it must ask through `before_width`:
  asking the capture for its width comes straight back to this filter (it crashed the first build).
  The start image is its default picture, as the owner asked. It is switched off like any filter;
  no separate enable setting.
  It owns its size: while waiting, the picture's own shape (`own_shape`); with a capture, the size
  of what comes before it; and it always glides between sizes itself (`cur_w_`, `glide_`), never
  follows what comes before it directly. The first build filled the capture's last size and followed
  the filter before it: the owner's start image was cropped, jumped shape the moment an emulator was
  recognised, cut to the game, and stayed the game's shape afterwards.
  It must come after an Auto Frame and checks that twice a second (`order_check_`), not only when
  first added: before it, Auto Frame trimmed the picture as if it were a game (the same four
  complaints again, beta67). While it stands in, Auto Frame's `get_picture` reports no picture
  (`get_standing`), so Corners & Edges and the rest shape the whole picture. The capture is always
  drawn by way of a copy (`render_live_`), kept when the capture ends so the change back starts from
  the last frame: a capture that has ended draws nothing.
- **An animated start image plays** (2026-11-19; the owner: "standby images that are animated, like
  gifs, should be animated. currently it's not"). `tick_animated_image` (`src/common/start-image.*`)
  moves a `gs_image_file4_t` on by the video time while its user is showing, as OBS's Image source
  does, all under the graphics lock; the Start Image source (so every Standby filter, managed ones
  and stand-ins, whose picture is a private one, inc_showing'd while held) and Ambient Background's
  base and overlay images call it from their tick. A still file is untouched. The dock's thumbnail
  plays a `QMovie` (`play_picture`) whose frames take `thumb_full_`'s place, so the wheel zoom and
  pan hold. Tested in `[standby image: an animated GIF plays]` (`STAGEKIT_TEST_ONLY_STANDBY_GIF`,
  its own run in `run-tests.sh`; `out/test-anim.gif` from `make-test-image.py`). Not seen on Windows.
- **Standby Picture can stand in for a hidden source** (`when_hidden`, *Show when source is
  hidden*, off as it comes; beta139). The owner: "I need a way for the standby image to be displayed
  in place of any source I choose when it's hidden". A hidden scene item draws nothing, so each
  item showing the source, in every scene (not in groups yet), gets a twin item straight under it
  (`sync_stand_ins`, from the tick four times a second): locked, placed like the item while the
  item shows (`place_like`), visible exactly while the item is hidden, with the filter's item
  transition. The twin's source is private (`stagekit_stand_in`, `OBS_SOURCE_CAP_DISABLED`): it
  draws the source itself with `t_stand_in` up, and the Standby filter then draws its picture
  alone, so the picture has the source's size and every later filter. `get_standing` says
  standing while that flag is up, so Auto Frame's `get_picture` and Corners & Edges treat it as
  the whole picture. The twin knows its item by the item's id in its private settings
  (`stagekit_stand_in_for`); twins are taken out when the option or the filter goes, and a private
  source's items are not loaded back by OBS, so they are made again at each start. Anything that
  lists a scene's items will see them, as "<source> (standby)".
- **Nothing goes through every scene's items while OBS loads them** (`scenes_loaded()` in
  `src/common/loading.*`: true from two seconds after `FINISHED_LOADING` or
  `SCENE_COLLECTION_CHANGED` until `SCENE_COLLECTION_CHANGING` or shutdown; always true in the
  tests, which have no OBS window). While a collection loads, filters are already ticked but
  only some scenes have their items. Two faults came of acting then:
  - Stand-in items, made in a Standby filter's first tick (up to beta142), were in the scenes
    when another plugin went through them in its load step (`obs-quick-access-utility.dll`,
    `LinkSceneItem`), and it crashed on an item showing a private source: the owner's OBS would
    not start. Since beta143 it starts with that plugin on (the owner: "obs loads with quick
    access enabled"). Whether OBS crashed depended on how fast it loaded.
  - Shadow, Glow & Outline, not yet knowing how big its source is drawn, gave its room back to
    the items there were (as if drawn full size) and then took it again from all of them
    (`settle_items`). An item in a scene loaded later got the room twice: the owner's camera
    (*DSLR Component*) was 11 px larger after every restart in two scenes of three, exactly the
    room at that item's scale. The third scene hid it, because its Fit to Space put the item
    right each time; in the other two that filter's *Source* was empty. Fixed in beta144: the
    filter's tick returns before anything is adjusted until `scenes_loaded()`.
  A new filter that adds, removes or adjusts scene items from its tick asks `scenes_loaded()`
  first.
- **Fit to Space follows a renamed source** (`on_source_rename` in `src/placement/fit-item.cpp`,
  beta144: `item`, `keep_item`, `orig_item`). The owner's camera source had been renamed and
  two of its three filters still named the old one, so they did nothing. Other named references
  now follow the shared source rename handler. A registry of filters gone
  through from another thread (this rename, Scene Fit's, Scene Modes', Scene Transitions') reaches
  each filter's source through `OwnerRef` (`src/common/owner-ref.hpp`, a weak reference held for
  the filter's life), never `obs_source_get_ref` on the raw pointer: OBS frees the weak control at
  the last release and calls the filter's destroy later, on its destruction thread (valgrind, a
  rename right after a removal; `[fit: a rename right after ...]`, `STAGEKIT_TEST_ONLY_FIT_RENAME`).
- **The change between a source and its stand-in is one transition, the Standby filter's**
  (beta141). The owner: "the dslr standby works, but I want it to morph or perform transition
  that I choose. currently it seems to just slide": the slide was the item's own hide transition,
  set by another filter, and the stand-in only faded, up to a quarter second late. Now the filter
  has the fuller *Show/Hide transition* (`add_item_change_properties`, no source list) and sets
  it on the item and, the two ways swapped, on its twin (`apply_item_change_as_owner`), ahead of
  time. With Morph both transitions get a link "<source> ↔ <source> (standby)" on top of the
  links made in the filter, so the item Morph pairs them. The twin's visibility follows its item
  every tick (`pairs_`, from the last look), inside Morph's 0.1 s. `pairs_` knows each item
  and twin by its id in its scene (`Held`: a weak scene and two ids), **never by holding the
  item**: an item holds its source, so a filter that holds the items of the source it sits on
  keeps that source alive for good. Up to beta147 it did, the hold was only let go at the next
  look, and no look comes once a collection starts changing (`scenes_loaded()`): OBS logged "Not
  all sources were cleared ... - DSLR" and closed itself at every change of scene collection
  ("Source Cleanup Error"). A filter must never keep a reference to an item of its own source
  past one call. The tests can say a collection is changing (`stagekit_test_loaded`, a global
  proc). And while it is ticked
  nothing else sets those items' transitions: `item_transitions_owner` (`g_stood_in`; asked per
  item since the scene filters' groundwork, so an owner can own an item in one scene only) makes
  `set_item_transitions` and `apply_item_change` pass them over. A new filter that sets item
  transitions must go through those two calls. Seen in the tests with a fade and by the
  transitions set; a Morph between the two on screen has not been looked at on Windows.
- **Every StageKit filter takes its input afresh at each drawing** (Shadow, Glow & Outline and
  Corners & Edges since beta142; Blur, Zoom and Auto Frame since beta146, at the owner's word:
  "yes, make blur, zoom and auto frame safe too"; `draw_filter_input` in
  `src/common/filter-input.hpp`), not through
  `obs_source_process_filter_begin`. OBS's way fills a texture of the filter's that is only
  cleared in the filter's tick, so a source drawn twice in one frame comes out the same both
  times. A source and its stand-in are both on screen for the whole of a transition between
  them, and with a shadow or corners after the Standby filter both showed whichever was drawn
  first: the owner's "most of the transitions don't work. they just instantly switch in place
  ... the standby image flash then change when showing". Beta141's tests had no later filter.
  Two other ways were tried and cannot work: a copy of the stand-in's look made in the filter's
  tick or in OBS's tick callback either keeps the source's picture from the frame before or
  leaves its own in the later filters, and nothing a plugin can call clears that texture
  (`obs_source_video_tick` is not exported). So: **a new StageKit filter takes its input with
  `draw_filter_input`, never `obs_source_process_filter_begin`** (only that helper calls it,
  for a picture in a wide colour space). A filter of OBS's own or of another plugin
  after the Standby filter still has the fault; the README says to put those before it. While
  building this, three test runs in a row tested an old build, because the build had failed
  and its errors were filtered away: **check the build's exit code before a run.** The
  first of the two transition lists is called *No-signal transition* since then (the owner: "no
  signal transition is ok").
- **A filter skips with `skip_filter_input`, never `obs_source_skip_video_filter`**
  (`src/common/filter-input.hpp`, 2026-11-18). A filter taken off its source (the Filters window,
  on the window's thread) while the video thread draws it loses its parent part-way through the
  drawing, and libobs 30's skip reads `parent->info.output_flags` without looking: OBS crashed
  in Scene Shadow's and Scene Blur's render after they had already drawn and then gave up. The
  helper skips only while the filter still has a parent and a target, and otherwise draws
  nothing for that frame. It narrows the window to the moment between its check and OBS's read;
  it cannot close it (the parent is cleared without a lock a plugin can take). Tested in
  `[filters removed while they are drawn]` (`filter_remove_while_drawn_test`, alone:
  `STAGEKIT_TEST_ONLY_FILTER_REMOVE`, rounds per kind `STAGEKIT_TEST_REMOVE_ROUNDS`, 60 as it
  comes). `render_bare` in `src/dock/arrange.cpp` skips the same way.
- **Show in Scenes can take bring-along items with it** (`with_linked`, off by default): the
  `linked` item of every Move Source filter on a listed source, and of Move Scene Item filters that move it.
  The owner asked for it.
- **Link Visibility reaches into other scenes** (`elsewhere`, *Also in other scenes*): the sources
  listed are shown and hidden with the scene's linked items wherever they are, and a change to one
  of them in any scene comes back. For that the filter listens to every scene's `item_visible`
  (`watch_others`, found again every two seconds, each held weakly and let go in `unwatch`). The
  owner: "The link visibility filter only works with sources in the same scene ... one streamdeck
  button to affect them together". Show in Scenes does the same job as a switch on a key; this one
  follows whatever shows or hides an item.
- **Show in Scenes is a switch, not a trigger, and a command, not a hold** (beta174). Its on and
  off state is the shown and hidden state, so one Stream Deck Filter key toggles and shows which
  way it is. It acts when pressed and holds nothing afterwards: a switch that is off never stops
  Link Visibility (*Follow sources*) or Scene Modes from showing its source (a Standby stand-in
  never asked the switch; it still goes by `mode_holds_hidden` only).
  The owner: "show in scenes should not prevent any other filter from turning on or off a source
  later, at least thats how my logic works. for me the show in scenes was more of a control to
  turn a source on or off, not lock it down and prevent anything else from doing it". So a camera
  switched off with its switch comes back when a mode or a link shows it; to keep it off, hide it
  in that mode or take it out of the link. The other way round is unchanged: a press passes over
  an item a mode holds hidden (`mode_holds_hidden`), and *Follow what is shown* leaves such items
  out. Tested in `[show in scenes: a switch is a command, not a hold]`
  (`switch_is_command_test`, alone: `STAGEKIT_TEST_ONLY_SWITCH_COMMAND`). It acts on the `enable`
  signal only (never each tick, so a change by hand is kept) and ignores the state restored at load
  (`ready_`). The owner had a multi-action with a Source Visibility step per scene for this.
  Since beta147 a press is acted on in the filter's next tick (`press_`, the last of a frame), not
  on the thread that pressed: a Link Visibility acts on the same items from its tick, and two
  threads setting one item's transitions at once can each let go of the other's.
- **Nothing is changed while a scene is gone through** (beta199). `obs_scene_enum_items` holds
  the scene's video and audio mutexes for the whole walk, and `obs_enum_scenes` OBS's list of
  sources. Show in Scenes (`each_item`) and Link Visibility (`follow_elsewhere`) used to call
  `apply_item_change` and `set_item_visible` from inside the walk: transitions made and unmade,
  and `item_visible` sent to every listener, with those locks held. Both now find the items first
  (each held, with its scene) and change them after the walk, as Scene Modes' `plan` and `apply`
  always did; an item taken out of its scene meanwhile is passed over. Do the same in anything
  new, and never call `refresh_item` inside a walk either (see *A scene item's box is cached*).
  Not looked at here: Link Visibility's `watch_others` connects a signal handler inside
  `obs_enum_scenes`; the Standby stand-ins are still added and removed, and items shown and hidden
  by every filter, from a source's own tick (which OBS calls on its drawing thread with no lock of
  its own held, unlike a tick callback).
- **Show in Scenes' *Switch to scene*** (`go_to`, a scene name, empty as it comes; beta154). The
  owner: "Pressing the show button for any source that belongs to a specific scene automatically
  switches to that scene ... it must be universal to work with future scene collection designs".
  So it is a setting on any switch, naming any scene, not a rule about the trial scenes. It fires
  only on a press that shows the sources (turns the switch on, or off with *On means* hidden), in
  the tick after `apply()`, once `scenes_loaded()`; never on a press that hides them, a *Follow
  what is shown* correction (`correcting_`), the state restored at load (`ready_`), or *Do it now*
  (`kPressStay` in `press_`). It is skipped when
  the scene is gone, is a group, is already on screen, or when the scene on screen already holds
  one of the listed sources (or the filter's own source), in a group or hidden. The change is
  `obs_frontend_set_current_scene` (the preview in Studio Mode) from an `OBS_TASK_UI` task, which
  checks again there; the log says `switched to scene`. Test seam: the global procs
  `stagekit_test_scene_switch` (test mode, stands in for the scene on screen) and
  `stagekit_test_scene_switched` (the scenes asked for since the last call, `|`-joined). The real
  frontend path and Studio Mode have not run. The merge scripts set it: captures to Live, holding
  titles to Standby, column markers to Chat Live.
- **Show in Scenes' *Follow what is shown*** (`follow`, off as it comes; beta147): four times a
  second the switch is put the way its items are (`each_item`, the same items `apply` acts on,
  without bring-along items): on when all are shown, with `on_means` respected, left alone when
  there are none. The correction is `obs_source_set_enabled` from the tick with the thread noted in
  `correcting_`; `enabled_cb` passes over a signal from that thread, so correcting never shows or
  hides anything and a press from any other thread still acts. Do not make the guard a plain flag.
  It is for switches like the layout scenes' capture switches; on a switch whose source is hidden
  on purpose in some covered scene it reads off for good.
- **Link Visibility's *Lock hidden sources*** (`lock_hidden`, off as it comes; beta147): a listed
  item of the filter's own scene is locked while hidden and unlocked when shown, in the tick after
  the change, whoever made it; the hidden ones are locked when the option or the filter is switched
  on and once after loading (`sweep_due_`), never before `scenes_loaded()`. OBS's preview selects
  a hidden item on a click. Its own changes are known by the thread they are made on
  (`applying_`): a plain flag dropped a show made from another thread meanwhile, which left two
  captures shown and the new one locked.
- **A filter that shows or hides an item in a scene that may be out of view calls
  `set_item_visible`** (`src/common/item-transition.*`, beta147), after `set_item_transitions` or
  `apply_item_change`, never `obs_sceneitem_set_visible` itself. OBS starts the item's transition
  whether or not its scene is drawn, and only drawing ends it (`obs_transition_force_stop` alone
  does not clear it); left running, it makes the hidden source count as in use the moment that
  scene comes on, and a capture card set to let go of its device opens it and closes it again.
  Out of view the helper takes the item's transition off for that one change and puts it back
  after, so OBS starts none and the change is a cut. (Started and then stopped from outside, the
  first way, a Morph could not end the next change made in view.) And a change under way when its
  scene is left with a cut is never ended either: Link Visibility ends one left on a listed item
  twice a second (`end_stale_transition`: a show transition on a hidden item, or a hide on a shown
  one; only one that still holds a source: OBS can count a finished one as in use for good, and beta147 to beta153 ended that one twice a second all session). **Every change `set_item_visible` makes also ends the other way's
  transition if it still holds the source** (`end_held_change`, beta180): OBS stops it at a
  change but only says so. Shown and hidden again while away, an item carried a hide transition
  cut off earlier as one under way on a hidden item, which the scene counts in when it comes on
  and `end_stale_transition` takes for a change being made now. Link Visibility's half-second
  look caught it only while the item was shown in between (the chain test failed one run in
  twenty under load). This way's transition is never ended while it is off the item out of
  view: done so, OBS's counts went wrong for good. **libobs 30.0.2, on the test machine,
  miscounts by itself**: its `scene_enum_sources` leaves an item's own source out (`else if`)
  while the item's transition runs, but shows and hides count it, so a scene left part-way through
  a change leaves the source counted in use for good. 31.1.1 enumerates both. A test of "in use"
  after such a cut checks what the plugin leaves behind (an item transition counted in and holding
  the source) and `in_use` only from libobs 31 (`[capture scenes ...]`'s chain,
  `capture_chain_test`, alone with `STAGEKIT_TEST_ONLY_CAPTURE_CHAIN`). Found by driving the generated collection headless with the new build; the tests had
  waited for every change to end before the next step. Items a Standby filter owns are passed over. Link Visibility, Show
  in Scenes, Scene Modes and the capture hide (`hid_items_press`) go through it; Program Trigger,
  the two switchers' following, Show/Hide Animation and the stand-ins do not yet (the stand-ins through it broke the Standby
  transition tests, which draw a scene that is not on the output: to it, out of view). A Standby filter forgets the
  items it owns when it is taken off its source (`filter_remove`): kept by address, they made a
  source created later at the same address "owned", so its hides were never cuts. A source with sound is finished hiding in the scene's
  audio mix, so it may still be in use for one audio tick when the scene comes on; not measured.
  The tests had no sound until the layout section (`obs_reset_audio`), so no item transition ended
  in them: test that a fade is used by the source still being in use part-way.
- **One scene per layout** (Live and Chat Live; Full-Capture-Scene and Component-Capture-Scene
  until beta154) (beta147; the owner, 2026-11-16: "having two primary scenes for both
  component and full layouts that contain all the live sources is fine"). Each layout scene holds
  every capture, stacked, one shown, each with its own Fit to Space; a Link Visibility (only one,
  `lock_hidden`, Morph) per scene and a Show in Scenes (`follow`, the layout scenes listed, Morph)
  per capture. A layout change is still a change of scene with the Morph transition, untouched.
  Literally one scene was looked at and put aside: OBS will not transition a scene to itself, an
  item has one eye per scene (a layout change would bring back a camera switched off), and the
  owner's Morph would become several animations. A Morph from a private copy of the scene to the
  scene itself was shown to work in a headless test (not committed), not on Windows.
  `scripts/merge-capture-scenes.py` writes the trial collection (all fifteen old scenes kept, two
  added); removing the old scenes is a later step. Its plan (which old scene each item is copied
  from) is a table for this owner's collection, not a general tool. The changing of a capture in
  a layout scene is tested in both filter orders (`[layout scenes: changing the capture leaves the
  rest where it is]`, last in the test file because it turns sound on): camera and chat box move
  at most 0.2 px. A new test that changes visibility between frames should try both orders.
  **One holding scene** the same way (2026-11-17; the owner: "The start screen, Intermission,
  BRB, and Stream ending are all affectively the same design. Can this also be combine into a
  single scene"): `Standby` (Holding-Scene until beta154) holds Stream Start, Be Right Back, Stream Ending and (since beta153)
  Intermission as modes, each a title group plus extras; Link Visibility-Titles (only one) over
  the titles, one Link Visibility *Follow sources* (then called *Follow the first source*) per mode (first a *Together*, which a
  camera switch showing one member would flip), a Show in Scenes-Mode (`follow`) on each title.
  One Link Visibility reacts to another's change because each passes over only what it does on
  its own thread while acting (`applying_`). Written by `scripts/merge-holding-scenes.py`; the GBA
  layout is a second column mode of Chat Live, written by
  `scripts/merge-columns.py`, switched by two transparent marker sources (*Column: Chat*,
  *Column: GBA*) because every visible item of a column is worked by the camera or chat switch.
  Both driven headless with the plugin (every mode and column, camera and chat off and on, two
  keys at once, off screen, nothing hidden left in use).
- **Link Visibility's *Follow sources*** (mode 2, `LinkMode::Follow`, saved as 2; first *Follow the
  first source*, 2026-11-17, the owner: "can the intermission screen be merged with the other hold
  scenes? also the GBA scene?"; several leads since beta169, the owner, of five such filters on
  Component-Capture-Scene, one per capture, each followed by *Column: Chat*: "I have all these
  filters effectively just to make the Column chat follow all my main live sources. I think the
  follow first source option should be changed to a follow source option, where one or more
  sources can be added, then the linked sources can be added"). **Lead sources** (`leads`, a
  PickList) lead; `items` (shown as *Following sources* in this mode) follow, any lead among them
  left out. **With `leads` empty, the first entry of `items` is the one lead** (`split_follow`):
  every filter saved before keeps its meaning, and nothing rewrites its settings; the window's
  *Make the first a lead* (`take_first`, shown only then) moves it on a press. What the leads say
  is `leads_say_shown`: *Any lead is shown* (`lead_rule` 0, the default; append-only) is shown
  while one is, hidden once all are, so going from one capture to another, in either order within
  a frame, never hides the followers in between; *All leads are shown* (1) needs every lead found
  in the scene. Leads not in the scene are passed over; none there leads nothing. When that state
  changes (the tick compares it with the state last followed, `acted_lead_`; the state found at
  the first look after start, enable, loading or a change of the lists or the rule is taken as it
  is) the followers are shown, whatever a Show in Scenes switch on them says (a switch is a
  command, not a hold; see *Show in Scenes is a switch*), or hidden. While the leads say
  hidden, every tick, a follower shown by anything else is hidden again. A change to a follower
  moves nothing; changes from *Also in other scenes* are not followed in this mode, only the
  leads' state is sent there. Every listed source, leads too, is watched, locked by *Lock hidden
  sources* and offered under *Settings for*. Show in Scenes asks `mode_holds_hidden`
  (`src/common/holds-hidden.*`, which asks every registered kind; this one registers
  `link_visibility_holds_hidden`: every
  enabled mode-2 link of that scene that has the source among its followers has its leads saying
  hidden) and passes over such an item when showing, never when hiding, and leaves it out of
  *Follow what is shown*; `mode_settling` (here `link_visibility_settling`: a leads' state not yet followed) makes that look
  wait, or a camera switch read off for the tick between a mode change and its extras. Link
  Visibility keeps a registry of live instances (`g_links`) and copies what it needs out under
  it: no lock is held while another filter is asked. This is what lets the camera switch (every
  scene) live with modes holding camera views: the switch never shows a camera view a mode holds
  hidden. Tested
  in `[modes in one scene: follow the first source, and a camera switch]` (filters saved the old
  way), both filter orders, off screen too, and in `[link visibility: follow sources, several leads
  and their followers]` (alone: `STAGEKIT_TEST_ONLY_LINK_FOLLOW`; five leads, a chat follower, a
  capture changed by its Show in Scenes key with *Show only one* and Morph, two changes in one
  frame both ways through a tick callback, *All leads are shown*, a filter saved without leads, the
  window; both orders, on and off screen, with sound as in OBS, so it runs last). Up to beta169
  a follower a Show in Scenes switch had off (`show_in_scenes_holds_off`) was left hidden when
  the leads came on; the owner's DSLR, whose capture switch reads off while another capture is the
  main one, never came back with Intermission Text. Removed at the owner's word (see *Show in
  Scenes is a switch*). A Standby stand-in is not shown for an item a mode holds
  hidden (`stands_in` in `standby.cpp`): the owner's DSLR, in the Intermission mode, had its
  standby image over every other mode in the first build. A link that changes mode looks afresh
  (`acted_valid_`).
