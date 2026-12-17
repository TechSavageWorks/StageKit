# Things that will bite you (part 4 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Fit to Space does nothing to a hidden item** (`hidden_` in `src/placement/fit-item.cpp`): no
  placing, anchor and kept size untouched, so the other filters take its room. Its room stays on
  record (`holds_room`, beta147): nothing goes by it while the item is hidden (claims are only asked
  for items that show), but it counts from the moment the item is shown, not from its filter's next
  tick. Cleared before, a capture just shown in a layout scene was taken for something firm for one
  frame when the Link Visibility and the camera's filter ticked before the capture's, and the camera
  and chat box jumped 27 px (test canvas). A showing item with no image yet holds that room too (or
  its saved bounding box if never fitted; `box_asked_`), so a display capture before its first
  frame does not send the column beside it to the middle of the screen; the room is forgotten when
  the filter is given another item or the item is placed by a tool. A generated collection must
  give each capture of a layout scene a bounding box the size of its space. Shown
  again it first only repeats its last claim for `kComingBack` (0.1 s), so whatever took its room
  makes way before it looks for its own space: looking at once, it found its place *inside* the
  other item and took that for something it sits on. The owner's camera, fitted while hidden, was
  put in the middle of the column the chat box had taken, came back on top of it, and neither
  moved again. Do not fit, measure or claim for a hidden item.
- **Fit to Space answers a change made in one step at once** (`stepped` in `free_box`): an item
  shown or hidden, or another filter's claim changing. Only something on its way (`moved`: a box
  that is not a claim and has changed) is waited for, 0.15 s after it stops. And a scene that has
  only just come into view is put right without a glide (`kArriving`, 0.25 s). The owner: "make
  the detection faster and not jumpy so the objects don't continue to adjust multiple times before
  settling". Waiting 0.15 s for every change, two filters answered each other a moment apart.
- **Fit to Space's *Keep it towards*** (`toward`, saved by number, append-only: middle, top,
  bottom, left, right, then the four corners): where an item lies in its space when it does not
  fill it. A kept-size item goes against that side (`kept_in`), a resized picture is aligned in
  OBS's bounding box (`obs_sceneitem_set_bounds_alignment`). Since beta203 nothing else wins over
  it (rule B above). The owner asked for "a directional bias or preferred direction ... prevent it
  from going in an undesirable direction". **Shown as OBS's nine squares** (the owner: "similar
  Alignment design as the built in bounds alignment for the transform menu"): the filters' list
  is in grid order, row by row from the top left, each with an arrow (`kTowardGrid` in
  `fit-engine.hpp` maps a cell to the saved number; OBS's filter window has no custom control),
  and the dock's Place tab has a real 3x3 grid of 12 px checkable `QToolButton`s beside Fit to
  space (`fitAlign0`..`8`, `show_fit_align`, `set_fit_align`): it shows the first selected
  source's fit (`fit_toward_for`) and sets every fit of that source (`fit_set_toward_for`, a
  Scene Fit's shared set in *Same for all sources*), or `ArrangeOptions::place_toward`
  (`stagekit.place.toward`) for a source with no fit, which `fit_to_space` then uses.
- **Fit to Space's *Same place in these scenes*** (`share_scenes`, a PickList, empty as it comes; `share_place` in
  `src/dock/arrange.*`, `fit_item_shared` in `src/placement/fit-item.*`): each time the filter's
  item has come to rest in a scene that is showing, the same source's copies in the scenes that
  are *not* showing get its transform, locked ones too. A filter of its own in such a scene leaves
  the item there until its scene comes into view, re-reads the kept size, and takes the sharing
  filter's *home* point (anchor) for its own, not the spot the item happens to be at: taken from
  the spot, a chat box that had moved up into a hidden camera's place would be "at home" inside
  the camera in the next scene. Scenes on screen are never written to, or two scenes showing at
  once would push each other for good. The owner: "links the same object between scenes ... so
  it's already there when scene switches and it's not jarring". It began (beta105) as a tick box
  for every other scene; the owner: "it should not be all scenes. because i have the same source
  on other scenes in which their position is supposed to be different". Now only the scenes
  listed get it, plus any scene whose own filter for the item lists this one (`share_partners`),
  so one list links two scenes both ways. The old `share` tick box is not read. Never share with
  a scene that is not named.
- **The dock's Bounds list and Auto-fit switch** (Place tab, `boundsType`, `autoFit`,
  `autoFitSources`; `set_bounds_type`, `auto_fit_state`, `set_auto_fit` in
  `src/dock/arrange-tools.*`). Bounds keeps each item's size and place on screen (from no bounds,
  bounds = its size; back to Automatic, the scale OBS used in the bounds) and is one undo step;
  a fitted item's status says its filter may set the bounds again. Auto-fit switches the scene's
  Fit to Space and Scene Fit filters, or with *Selected only* (`auto_fit_sources`, an Arrange
  option) the selected sources' own Fit to Space and their Scene Fit entry: `fit|<source>|enabled`
  (on unless set, always the source's own, deliberately not in `kFitKeys`: *Take over* would copy a
  Fit to Space's missing key as off). An entry that is off has no engine at all (`build`), so no
  placing and no claim. Tested in `[dock: bounds type and auto-fit]`
  (`STAGEKIT_TEST_ONLY_DOCK_BOUNDS`); not seen in OBS on Windows.
- **Fit to Space's kept size is saved** (`keep_item`, `keep_w`, `keep_h` and the rest, written
  whenever the size is read) and is what a filter starts from when OBS loads it (`first_update_`,
  `load_keep_`). Before, a filter created with *Resize it to fit* unticked looked like one that
  had just been unticked and went back to the size from before the filter was first added: the
  owner's chat box, set by hand to
  the camera's width, was "slightly larger" after every restart. A size is also only read off an
  item whose source has kept its size for half a second: while OBS loads, a group or a shadowed
  source is not yet the size it will be.
- **A fit switched on takes the layout as it is: its home** (`FitEngine::switched_on`, `home_`,
  `home_space_`, `home_box`, `home_from_item`, `at_home_`; beta194). The owner, 2026-11-18:
  "when I set up some layouts as desired, for example my Dolphin-GBA Link layout, manually
  positioning and sizing things with the fit to filter disabled, then enable the filter, even with
  resize to fit enabled, everything changes size." Causes: the first tick on went on from the
  last session (`have_keep_` and the size kept from before, the round-2 untick restoring a stale
  kept size or the one from before the filter when *Resize to fit* was unticked while off,
  anchors and claims from the old layout; a filter loaded off read its saved size and anchor),
  and a resized item was always
  given the largest picture its space holds, never the size it had. Now an off-to-on edge seen by
  the tick (`was_off_`, Fit to Space in `FitEngine::tick`, Scene Fit for all entries in its
  tick; never `!scenes_loaded()`) drops all that: anchor from the item with no wait, the kept size
  read off the item, no glide, and a **home**: the box the whole picture has now (before
  *Use visible pixels* cuts it, so a shadow's room or a later look changes nothing) and, found
  over the next 0.5 s on screen (`home_settling_`), the free space round its place with every
  other fit's item at *its* home (`Claim::home`, `Obstacle::home`). In `solve`, while that space
  is the same again (3 px, `kHomeSlack`) and the picture at home keeps the gap (same slack) to
  what counts and the screen's edges, the item is *at home*. For Resize-on the image that fills
  the room, with the other sources at their home positions, must also be within the entry's
  size tolerance of the home width and height; an undersized home fills the room (beta198).
  **What being at home does changed in beta200: see *Align in the space is always obeyed*.**
  Up to beta198 an item at home went exactly to its home box. Keep reference sizes as image
  dimensions in scene pixels (see *A kept size is a size on the screen*). Save the home
  (position and dimensions,
  `home_space_*`, `home_cut_*`, in `kOwnSettings` and Scene Fit's `kFitKeys`, renamed with the
  source), so a filter loaded on goes by them; `home_cut_*` stands for what shows until the item
  is looked at (else a window's empty margins were its home for half a second and the column
  left home). A filter that was never off has no home and fits as before. Also: what shows of
  the fitted item is now measured when its box hangs past the screen's edge (the source is drawn
  by itself; it was never looked at, and a window letterboxed beyond the gap kept its margins).
  The review of it found more, fixed before release: the space round a home is found only once
  what shows of the item has been looked at and its shape counted, and again from the start while
  another fit's home changes (`home_settle_`, `ready` in `motion`, `homes_changed` in `observe`:
  switched on with nothing measured yet, after OBS started with the filter off, every home space
  came out a window's margins too small and every item left home); a fit that takes its space
  first counts where it is, not at its home (`above_`: else it grew over the lower fits at their
  homes); the home is read off OBS's own drawing transform (`home_from_item`: OBS places a picture
  in its bounding box by whole pixels, and the item moved by up to a pixel the first time its box
  became the picture's); a kept-size item at home was not pulled the full gap in (`apply`,
  `publish_claim`: a home within the 3 px slack of the edge moved; since beta200 it lies by its
  alignment, the gap inside the edge, at home too); during a window switcher's
  change `home_box` goes by the shape it is changing to (`switching_`: the new window was squeezed
  into the old one's home box); at home a picture of another shape is handed the space round it as
  away from home (`found`, `reshaping`: only when it no longer fits its home, so what shows of it
  being measured again changes nothing on screen); the shadow filter's own move of an item when its
  room changes is not taken for a move by hand (`set_k_`: the shift and box growth are added to
  `set_x_`, `set_bw_` and the rest, else an item grown into a hidden neighbour's room took the
  grown place for its home); and a Scene Fit with *All sources* counts its sources at the first
  tick on (`count_now_` while off), so a source added meanwhile gets a home with the rest. Tested
  in `[fit: switching it on keeps a hand-made layout]` (`fit_enable_test`, alone with
  `STAGEKIT_TEST_ONLY_FIT_ENABLE`): also a filter made switched off (never ticked on), a shadow in
  screen pixels on a column window, a game set to *Takes space first* growing as a neighbour is
  hidden, and *All sources* with a source added while off. (Since beta200 the layout it is
  switched on over is one made with the gaps and by each source's alignment, laid out by another
  fit that is taken off again: a layout that does not follow the alignment is put right.)
- **Align in the space is always obeyed, at home too** (`space_from`, `claim_box`, `apply` in
  `src/placement/fit-engine.cpp`; beta200). The owner, 2026-11-19: "align in the space is not
  being respected. chat box is not centering". From beta194 to beta198 an item at home went
  exactly to its home box, so a source laid out by hand stayed where it was put whatever *Align
  in the space* said: a chat box group with *Resize to fit* off and *The middle* sat at the
  bottom of its space. Now **a home is the space an entry belongs to and the size it was given
  by hand, never a place**:
  - *Resize to fit* off: its size kept, in its space by its alignment, the gap inside the
    screen's edges, exactly as away from home (`kept_in_room`).
  - *Resize to fit* on: at home it keeps the size it has there, by its alignment in the space
    it has **now**, while the picture that fills that space is within the Size tolerance of the
    home size (`fill`, `slack` in `space_from`; judged on the space it has now as well as on the
    one round its home, because a neighbour kept at its size may lie elsewhere than at its
    home). Otherwise it fills its space, also while its home is still settling.
  - So **switching the filter on can move a source to where its alignment puts it** (the README
    and the release notes say so). A layout made with the gaps and by the alignments is left
    exactly as it is.
  - It glides there: the glide starts from where the item is (`rebase`, `part_on_screen`:
    the box what is fitted of it has on the screen, read off OBS's drawing transform), at
    switch-on, after a tool and after a move or resize by hand. Up to beta198 nothing glided
    from home to home (`was_home && at_home_`) and an item let go of jumped (`have_cur_ =
    false`). `rebased_` makes `solve` set off also when the goal is the old one (more than a
    pixel away).
  - The owner decided the case left open here (packing against a resized picture, the far firm
    side) for rule B in beta203: see *Two Fit to Space filters in one scene*.
  Tested in `fit_keep_size_test` (*The middle* centred, *The bottom right* at the bottom right,
  a resized picture 4 px smaller kept and aligned, one 153 px smaller filled) and in
  `fit_enable_test`.
- **An entry hidden when the filter is switched on is not taken as it is later** (`not_taken`
  in `prepare`; beta200). `take_home_` used to stay pending through the hidden and no-image
  early returns: when a mode showed the item, maybe minutes later, it was taken as switched on
  then, its kept size read off whatever was shown and its home taken there. Now the switch is
  used up at once for a hidden item, one in a hidden group and one with no image; it keeps the
  size and home it had, and the log says `switched on while '<source>' is hidden; it keeps the
  size and home it had`. Tested in `fit_keep_size_test`.
- **Nothing is read back while a size changes** (`FitScan::obstacles`, `FitScan::look`, the own
  look in `FitEngine::prepare`; beta200). beta198 added three read-backs against the rule
  above (*never ... one that runs while things animate*), and the owner reported higher frame
  times:
  - `obstacles` looked again at any gathered item whose source's width or height had changed:
    a draw and read-back on every tick for as long as a size changed (a window switcher's
    glide, a Standby Image's 800 ms, an Auto Frame settling, a text that changes). **Now an
    item is looked at when first met and again only when its source comes to have a size or to
    have none**; between, what shows of it keeps its place in its box and a glance says when it
    does not. The size is asked once a tick (`Gathered::sized`), not once for each fit and pass.
  - **An automatic fit takes what another fit places by that fit's claim, without a look**
    (`automatic && claimed`, as before beta198): beta198 drew every fitted neighbour first and
    left out one that drew nothing unless its source was 0x0, so an empty widget's or a starting
    browser source's room was taken by the sources beside it. The beta147 rule holds again: **a
    showing fitted neighbour with no image keeps its room.** Only a dock press (`mine` null,
    `by_drawing`) looks at fitted sources and leaves out what draws nothing.
  - `look` measured by visible pixels whatever the fit's own *Use visible pixels*: a fit that
    goes by boxes now draws nothing again.
  - A source kept at its size looked at **itself** on every tick while its size changed
    (`need_image`). Now only an item not yet touched (switched on, the size before the filter
    not noted, no size kept yet, or the dock's press) is looked at without the half second, and
    never twice within half a second (`own_last_look_`). A picture only made larger or smaller,
    the same shape, keeps the parts seen (`scaled`), so a letterboxed window does not pulse
    while its size glides.
  Counted for the tests: `stagekit_test_looks` gives `fit_obstacle` and `fit_own`
  (`Look::FitObstacle`, `Look::FitOwn` in `src/common/timing.*`). `fit_keep_size_test` changes
  two sources' sizes on every frame for a second and wants 0 of each.
  **Stand-ins:** since beta198 no visible Standby stand-in, private source or Morph layer is in
  the way of any fit (`FitScan::gather`; before, only a Scene Fit's own entries' twins were left
  out). That was announced in beta198's notes and is left so.
- **A fit with no place yet waits for what shows of its item** (`own_known_`, `as_is_`,
  `unplaced_for_` at the end of `prepare`; beta200). A filter loaded with no home saved, a
  capture whose first image has only just come and an item a filter was only just given were
  fitted with a letterboxed window's empty margins for the half second until they were looked
  at; the claim reached into the gap beside it, a resized neighbour made room and never took it
  back (two resized fits side by side are at rest at any split of the room between them).
  Meanwhile one taken as it is (new, switched on, placed by a tool) says nothing and the others
  go by what shows of it; one hidden or without an image until now holds its bounding box
  (`holds_room`). **Never for longer than `kOwnWait` (1.5 s)**: a source whose size never stays
  put for half a second is never looked at, and is then placed as it is. Likewise a size to keep
  is read after `kKeepWait` (3 s) at the latest, as a scale.
- **Fit to space on a source its own fit resizes fits it now** (`fit_item_refit` in
  `src/placement/fit-item.*`, `FitEngine::refit`, `engines_refit`; beta200). The owner,
  2026-11-19, with the Scene Fit on and the game resized small by hand: "if I manually resize a
  source then click the fit to space button, it doesn't seem to work when scene fit is on, but
  it does eventually fit automatically. generally the scene fit takes a while to respond but it
  does eventually. the button doesn't seem to work while scene fit is on". The press only said
  *Left to ...*. Now the fit is told (`refit_`, under its mutex; taken up at its next tick,
  `pending()` so an off-screen fit is not skipped): it drops a resize or move by hand it is
  following (`hand_on_`, `moving_`), forgets its home (which would keep a size made by hand
  within the Size tolerance), takes its anchor where the item is, looks at the item if what
  shows of it is not known (one look a press), and glides from where the item is to where it
  fills its space by its alignment. The status line says *Fitted by <filter>.* alone (no
  *Changed 0 item(s).*). Nothing else is touched by the press: the other sources do what that
  fit has them do anyway. **Undo does not cover it**: the fit, not the press, moves the source,
  over its own glide, and an undone size would be fitted again at once; the tooltip says so. A
  *Resize to fit* off entry is placed by the tool by its alignment, as before. Tested in
  `fit_tool_test` case 18 (`STAGEKIT_TEST_ONLY_FIT_TOOL`): made small by hand and pressed, it
  sets off within the next frames, is seen part of the way, fills its space again, the source
  beside it never moves, and a press on one that already fills moves nothing. **Compare where
  the picture is drawn, not the raw transform, in such a test**: a fit gives OBS the picture's
  own box at home and the whole space it may take otherwise, the picture in the same place.
- **A fit answers a move or a resize by hand a third of a second after the source is let go**
  (`held`, `still_for_`, `still_from_hold_`, `hand_on_`, `rebase` in
  `src/placement/fit-engine.cpp`; beta200; the owner's "takes a while to respond" above). The
  waits between letting go and the fit acting, as they were in beta198 for a *Resize to fit* on
  entry with a home: the box still for `kHandStill` (0.3 s); **then**, when the drag had also
  moved its position, the place still for 0.4 s (`motion` was not reached while the first wait
  ran); then the home taken there settling for `kHomeSettle` (0.5 s, begun again by the second
  wait), the goal being the hand size meanwhile; then the glide (300 ms as it comes). 0.8 to
  1.2 s before anything moved. Not in the path: the 0.15 s wait for *other* items that move
  (`observe`), the own look (half a second after the *source* changes size, which a resize of
  the item does not), glances, the off-screen skipping, the 0.1 s coming back after a hide, and
  the second the source must have kept its size before a resize by hand is believed at all
  (waited for `kKeepWait`, 3 s, at the most once the mouse is let go, `hand_wait_`: a source
  whose size changes more often, a growing text or a window switcher stepping, left the fit
  stuck for as long as that lasted). Now:
  - The place's rest is counted in `prepare` (`still_for_`), so the two waits run together.
  - With the mouse button seen held on the selected item (`mouse_held_any_thread` in
    `src/dock/preview-guides.*`: `GetAsyncKeyState` on Windows, only while a window of OBS's
    is in front (the button is reported wherever the mouse is: held in a game, it held a
    selected item's fit for as long as it was down), what the tests say with
    `stagekit_test_mouse_down`, never Qt's state off the window's thread; elsewhere it says no
    and only rest tells) nothing is done however long the item is held still, and both waits
    count from letting go. A drag is at rest `kHandStill` after that: the dock's own correction
    on letting go (snap, *Stop resizing at edges*; its timer is 120 ms) begins within it. A move
    by a key or a filter keeps its 0.4 s.
  - The home's settling no longer holds the goal (see *Align in the space is always obeyed*),
    and the entry's claim never becomes the small hand size, so the neighbours do not move. (In
    beta198 it was the hand size for that half second and more: a resized neighbour that could
    use the room grew into it, and the entry then had less to fill.)
  - The glide starts from where the item was let go (`rebase`).
  - A resized entry without a home is watched while the mouse holds it too (before, the fit put
    its box back on every frame of the drag).
  **Not shortened:** `kComingBack`, the 0.15 s for other items on their way, and everything two
  fits answer each other by (claims, what a kept-size fit holds, the passes): those are what
  keep two fits from chasing. The settling that no longer holds the goal was a wait for the
  measuring of the home's space, not against chasing: entries go by each other's claims
  meanwhile, as every fit without a home always has. Tested in `fit_tool_test` case 19: held
  0.7 s with the button down nothing is touched; let go, it sets off about 330 ms later (0.9 s
  allowed), its first step a pixel or so from where it was let go, and ends filling its space,
  with a home, without one, and moved only; the source beside it never moves. Against beta198's
  plugin 13 of the checks of cases 13, 16, 18 and 19 fail (beta198's own timing was read from
  its code, not measured: case 19 starts from what case 18 leaves, which beta198 leaves small).
  **`solve` glides only when the picture has somewhere to go** (`there`): after a `rebase`,
  `cur_` is where what is fitted shows now, and it is compared with where the fit will show it
  in the goal (`claim_box`), not with the goal's box, which for a resized source is the whole
  space. Compared with the box, a second press of Fit to space set off a glide of the box round
  a picture that did not move.
- **Morph draws the scenes' items itself** (`src/transition/morph.cpp`). OBS gives a transition
  its two scenes as finished pictures; Morph instead draws each item the way a scene does
  (`obs_sceneitem_get_draw_transform`, the source drawn straight on, or through a picture of its own
  when it is cropped), at a place part-way between the two scenes for an item whose source is in
  both. The owner asked whether a morph between scenes was possible and then to "work on the morph
  transitions". What that means for anything touching it:
  - Before the first frame, after the last and with only one scene it must call
    `obs_transition_video_render_direct`: that call is also what ends a transition. Drawing by
    itself all the way, the transition never stops.
  - Its size is its scenes': OBS's own window never calls `obs_transition_set_size`, and
    `obs_transition_get_size` then says 0 by 0. The first build (beta108) went by that alone,
    skipped the morph for want of a size, and the owner saw "instantly switches scenes with no
    animation". The tests had given the transition a size by hand; they no longer do, and one
    runs it by the clock as OBS does. Test a transition the way OBS's window drives it.
  - A scene with an enabled filter that draws cannot be taken apart (`plain_scene`); the change is
    then a cross-fade and the log says which filter. Filters that draw nothing are listed in
    `draws_nothing`: add a new StageKit scene filter there, or scenes carrying it lose the morph.
  - Runs of items that are in one scene only are drawn into two full-screen pictures and mixed in
    one pass (`Mix`): faded over each other, two backgrounds add up to less than a whole picture
    half-way, a dark dip.
  - The plan (which items go together, and the order) holds scene items by reference and is let go
    through `changed()` on the drawing thread, never from the thread a transition is started on.
  - **The main image may fill the screen when it has a background under it** (`largest` in
    `plan`, `Part::main`). A source of 98 % of the screen or more was never offered to *Morph the
    main image* (a background is cross-faded), so the owner's Standby image did not change into
    Live's game capture, full-screen over the shared Ambient Background, while it did into Chat
    Live's smaller one. Now such a source is the main image when something under it in its scene
    covers nine tenths of the screen; with nothing under it it is still its scene's background
    (two different wallpapers cross-fade). The pair counts for Make room's middle
    (`find_room_centres`) however large; whether it casts follows the Scene Shadow's flags as
    before (in Live the game is background by the nine-tenths run, so its line fades out on the
    way). The log says `Morph: 'A' changes into 'B' (the scenes' main images)`.
  - *Linked sources* (`links`, lines of "A ↔ B" in a PickList, made with two boxes and a button)
    are matched after sources that are the same and before the main picture; a link holds by way
    of other links too (`linked`). The owner: "link my different camera sources to each other
    across scenes ... multiple links should be able to be configured".
  - Like every shader here, `stagekit-morph.effect` has only run on OpenGL; without it the
    transition cuts.
  - **Rules for two scenes** (`rules`, a PickList of "From → To" lines, either side *(any scene)*;
    each rule's settings under `rule|<line>|style`, `others`, `pair_main`, `ease_curve`,
    `ease_mode`, `both`; made in the `rule_*` controls and saved with a button, like the links):
    `for_change` gives the settings for the change going on (`active_`), the most exact rule
    first. Style 1 is a cross-fade, 2 a cut. The owner: "specific overrides for transitions for
    specific scenes transitioning between specific scenes". The duration is OBS's and is not
    overridden. `pick_list_on_change` is a chain, not one slot: the fuller *Change with*
    installs its rebuild there each time a window is built, and a kind that needs a control
    rebuilt in place registers `pick_list_on_change_for(<its id>, ...)`, which runs after it.
    Never replace the first: *Settings for* stops rebuilding.
  - An item's place is worked out by Morph, not by OBS, while it draws (`look`): OBS does it when
    a scene is drawn, from the size the source has then, and neither scene is drawn during a
    morph. `look` does it when an item is first met and again whenever its source changes size.
    Worked out once at the start (up to beta112), a display capture in a bounding box, which has
    no size until it has started again, had no place for the whole change: the owner's "capture
    source doesn't appear until the transition animations completes, and it's abrupt". Reach an
    item through `look`, never `shown_of` alone. The log says `had no picture for the first ...
    ms` for a source that started late.
  - **Two different sources change into each other by what shows of them** (`visible_pixels`,
    *Use visible pixels*, on as it comes; `seen_crop`, `part_quad` in `morph-paint.*`, beta145),
    in the scene Morph and the item Morph alike. The owner: "the morph transition effect should
    morph objects based on visible pixels, not bounding box". Each item's crop is drawn in to
    the smallest part holding all that is not see-through, both parts are drawn as pictures of
    their own and mixed on one quad that goes from the one part's place to the other's. It is
    found from a 256 px copy read back at once, **once per item per change** (kept in `seen_`,
    let go by `forget_sizes` and at each new item change): never per frame. (Read back in the
    frame it is drawn in, it makes the graphics card finish all it was given first: a stall of
    its own in the first frame of a change between two different sources. Noted in beta199 and
    left: read two frames later, the change would begin by the boxes and jump to the parts.) The same source in
    both scenes is not looked at; its box is the same part of it either way.
    *Ignore shadows & outlines* (`no_shadows`, on as it comes; the owner: "add ignore shadows,
    strokes/glow, etc") matches the pictures without the room their Shadow, Glow & Outline
    filters take (`without_room`, from `shadow_room`: no drawing bare, so cameras are safe).
    The effects are still drawn: `match_parts` gives each side the matched part and the same
    share of it all round, as much as the larger effect needs, so both can still be mixed on one
    quad (a part may reach past its source; `cropped` draws nothing there). Only StageKit's own
    filter is known by its room; another plugin's glow counts as picture.
    A shadow filter that had never changed its room since it was made (default sizes, or one
    from before the room was kept track of) had no `adjusted_*` in its settings, and
    `shadow_room` took it for none: it is written down in that case too since beta145.
  - Not followed during the change: an item's blending mode, its show and hide transition, a crop
    to the bounding box, and a shadow's size in screen pixels (`shown_scale` goes by one scene at
    a time, so it may jump at the start). None has been asked for.
