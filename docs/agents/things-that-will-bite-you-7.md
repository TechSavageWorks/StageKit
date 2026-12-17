# Things that will bite you (part 7 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **A game that OBS will not hook is not always Auto Capture's doing.** The owner's Ryujinx, on
  *Always capture* with a game running, was tried 254 times before a picture came, and their
  Dolphin's Vulkan capture was freed and started 109 times in one session. Their NVIDIA driver's
  *Vulkan/OpenGL present method* was *Prefer layered on DXGI Swapchain*: OBS started a Vulkan and a
  Direct3D 12 capture of the same game at once. Set to *Prefer native*, "the capture works
  immediately now" (the owner, 2026-11-16). In a log, look for `attempting to hook process` /
  `capture stopped` in a tight loop, or `vulkan capture freed` many times a second, before
  changing Auto Capture; the README's Troubleshooting has the fix.
- **Auto Capture lets go when the game's window closes and its program stays open**
  (`watch_captured`, `captured_`, `spent_` in `src/capture/auto-capture.cpp`, beta190). The
  owner (2026-11-18): "when using game capture with some emulators like dolphin where the dolphin
  menu and game screen are separate windows, if the captured game closes but the emulator stays
  open in the menu/game list, the last captured frame of the game remains in the OBS capture, and
  it doesn't morph into the standby as intended". OBS's Game Capture hooks the program, not the
  window, so the hook keeps the last frame and the capture its size, and a Standby Picture (which
  goes by the capture's own size) never sees nothing. So the game's windows are remembered by
  their handles (`OpenWindow`'s `Window::handle`, from the window watch's copy): the program's
  windows that were not open when the capture was first aimed at it (`before_`, the menu was;
  Dolphin's GBA windows count as the game's), and only when there are none (the game was open
  already), the window in front or the one aimed at by title, `kPickAfter` (0.5 s) after the
  picture came, since the list can lag. Picking by focus alone watched the menu whenever the
  capture had been aimed at the menu and OBS was in front. When every one has been out of the
  list for `kLetGoAfter` (0.5 s, two looks) while the program is open, the capture is aimed at no
  window (`kNoWindow`, as for a rest; logged as `aimed at no window while <program> shows no game
  window`), the log says `the window it captured in <program> has closed; letting go`, and the
  program's windows seen while the game was open (`seen`: the menu) are no game (`is_spent`)
  until it closes; a window opened later is chosen as usual. One of several closing (a GBA
  window) is not the game closing. Any window not seen before that appears within the wait is
  followed (one of the same title shape first: a switch to full screen makes the window again; a
  game started at once makes a new one), nothing re-aimed, and while the old one may be coming
  back the capture stays aimed where it was (`current` ignores `is_spent` while `gone_since` is
  set). A minimised window is left out of the window watch's list but is still there (`IsWindow`
  and `IsWindowVisible` on Windows, in the tick: no list of windows is made there); a spent
  program minimised whole stays spent while `IsWindow` finds one of its windows. Switched off
  (a capture hooked by hand) the filter forgets what it watched. Always capture programs go the
  same way. A window with no handle (the older tests' stand-ins) is never watched. Tested in
  `[auto capture: the game's window closes, its program stays open]`
  (`auto_window_closed_test`, alone: `STAGEKIT_TEST_ONLY_AUTO_WINCLOSE`): let go of in 0.6 to
  0.8 s, the Standby Picture's fade part-way after it and whole later, the menu not aimed at, a
  new game window aimed at, a window made again (at once, or after a quarter second) not let go
  of, the menu aimed at first and the game watched all the same, a GBA window closing not let
  go of, a game under another title opened within the wait followed. The stand-in windows have a sixth field, an id for the handle. Whether OBS's Game Capture
  really drops the hook's last frame when aimed at no window is not seen on Windows.
- **Auto Capture stays aimed at a game while its picture comes back** (`running`, `aimed`,
  `same_program`, `kept`, `kKeepGrace`, `keep_seen_s_` in `src/capture/auto-capture.cpp`;
  beta197, after beta193). The owner (2026-11-19), of a windowed Switch emulator running a Vulkan
  game: "auto capture still takes a while to grab some windowed games". Their log: each time
  OBS freed the hook (`vulkan capture freed`, twice followed by `capture window no longer
  exists`: the emulator made its window again, for full screen or a game started or stopped),
  Auto Capture said `back to any full-screen application` about half a second later and `now
  follows` the emulator again 3.5, 45, 6 and over 37 s after that; OBS then hooked it in 3.4 to
  4.2 s. Left aimed, OBS hooked the same frees by itself in 0.14 to 0.16 s (once 1.6 s). The
  cause was not in Auto Capture's choosing: in each gap no window of the program passed the
  window watch's filter (visible, not minimised, not owned, not a tool window, a title), though
  in two of the three the same process ran all along (no new hook injected when it came back;
  the 45 s one was a new process), so nothing was chosen. The program was on *Always capture*,
  so no rest, probe, let-go (`spent_`) or title change was involved. OBS's own search
  is looser (minimised windows too, by program alone at priority 2), and each change of the
  capture's mode or window starts OBS's capture again (`capture_needs_reset` in OBS's
  game-capture.c), so going to any full-screen and back cost two restarts. Which of the
  emulator's windows the filter missed is a guess (its game-list window minimised, with the
  render window a top-level window of its own). Now:
  - The window watch also gives every program with a top-level window of any kind, shown or
    not (`running`, worked out in `collect_window` before its filter, with a process-name cache
    `g_program_of` pruned at every look; on the watch's thread, never in a tick).
  - The tick finds the program aimed at (`aimed`, from `applied_key_`; none for `kRestKey`)
    and chooses, in order: a candidate in front; its window by key (`current`); another of its
    windows (`same_program`, the one in front first); a stand-in for it built from the key and
    the capture's own title (`kept`, so nothing is written), while no window of it is listed at
    all and it is in `running` or was in the last `kKeepGrace` (3 s, for a program whose one
    window is being made again); an *Always capture* program open; a remembered game open; then
    the fallback. So in the grace too only a candidate in front takes over (a first build let an
    open candidate take over in the grace; the task's rule is that only a click does). `kept` needs
    it to be a candidate by its name or the capture's title, not excluded, not `spent_`
    (beta190's let-go wins) and a Game Capture.
  - **Beta190's watch with none of the program's windows listed** (`watch_captured`'s `!open`;
    found in review: keeping the aim had made a Dolphin-like program whose menu was minimised
    when its game window closed keep the game's last frame, where it used to go to any
    full-screen). Treated as the program closed (the watch starts afresh, the aim is kept) when
    it is out of `running`, the capture has no picture, or OBS has started or stopped capturing
    since the game's window was last there: `hook_events_` counts the Game Capture's own
    `hooked` and `unhooked` signals (`listen`, `unlisten`, in `attach`/`detach`/the destructor;
    `Captured::hooks`), because OBS can hook a game again in a tenth of a second, between two
    looks, and a width check alone then sees the picture there all along. Otherwise (running,
    the same picture there) a game window that is still there unlisted (`exists`: `IsWindow` on
    Windows, a `hidden` stand-in in the tests; hidden while it makes its drawing again) is the
    game, and with all of them gone the usual `kLetGoAfter` let-go follows. The let-go also
    counts as spent the program's windows seen while the game was that are there unlisted (the
    minimised menu), so the menu brought back is not aimed at. Not covered: a game window gone
    while OBS's own window (`gc->window`, which OBS finds by the title at priority 2) is another
    of the program's windows, with the last frame up for longer than half a second before the
    game draws again: that is let go of, and the next window shown is aimed at afresh.
  - **Switched off and on again, it aims afresh** (`tick`'s disabled branch clears
    `aimed_once_` and `applied_key_`, as `attach` does). Found in review: a capture aimed by
    hand (`hook_front_window` switches Auto Capture off) was not handed back when it was switched
    on again while its game from before was still open (the key matched the stale
    `applied_key_`, so nothing was written; with `kept`, also while that game ran unseen or for
    the grace).
  - Another class of the same program (`same_program` or in front): with no picture it is aimed
    at in the same tick; with the picture there it is taken as it is (`applied_key_` only, logged
    `stays on ..., whose window changed`), since writing the window restarts OBS's capture.
  - Logged once each time the picture goes while aimed (`had_picture_`, `keep_said_`): `kept on
    <program> while its picture comes back`, and once more with `(no window of it can be seen;
    it is still running)` or `(...; it was running a moment ago)`.
  - Rests are as before: a remembered game kept with no picture still rests after
    `give_up_s_`; *Always capture* never rests. `rest_`, `tried_` and `spent_` take a program
    for closed only when it is out of `running` (a minimised resting program stays resting).
  - Outside the tests the tick acts on each new look of the window watch (`generation`,
    `seen_look_`) and its clock steps by the time that passed (`since_s_`, at most 1 s), so a
    program that comes back is followed within one look; its timer (0.5 s) is only for when no
    look comes. The tests' stand-in windows keep the quarter-second clock.
  - The watch reads OBS's own windows' titles with `InternalGetWindowText`: `GetWindowTextW` on a
    window of this process sends that window's thread a message, and the UI thread can be
    waiting on `list_windows`' lock (`open_programs`). Not seen to hang; found reading the code.
  - Tested in `[auto capture: stays aimed at a game while its picture comes back]`
    (`auto_keep_aim_test`, alone with `STAGEKIT_TEST_ONLY_AUTO_KEEP_AIM`): stand-in windows have
    a seventh field, `hidden` (its program runs, the window is not listed). The picture gone
    with the window there, the window unseen for 1 and 6 s, back under another handle (nothing
    written) and another class (aimed at within one look; taken as it is with the picture
    there), not running for 1 s, another listed program behind (nothing) and clicked into
    (taken), switched off, aimed by hand and on again (aimed afresh within one look), closed
    (any full-screen after about 3 s), opened again (one look; `is_emu` needs window mode, as
    any full-screen leaves the window setting as it was), closed with another open behind
    (taken after about 3 s), a remembered game kept unseen still resting; the Standby Image
    shows while there is no picture and the aim stays. Then an emulator with a menu and a game
    window, none listed with the picture there: the game's window hidden (kept), gone with the
    picture gone and back between two looks (kept), the game's window closed with the menu
    minimised (let go of in 0.35 to 0.9 s, the menu brought back not aimed at). The stand-in
    capture sends `hooked` and `unhooked` when its picture starts and stops. Each of the three
    parts of the `!open` rule was taken out once and its check failed. Not proven: the Windows
    side (`running`, `InternalGetWindowText`, the clock on the watch's looks, the hook signals
    as OBS sends them).
- **Ambient Background follows a change of capture with a transition** (`live_change`,
  `live_change_ms`, `live_delay_ms`, `live_ease_*`): when the capture blended in changes (another
  source, none, or `app_capture_changes` says the switcher took another window) the scene as last
  shown is kept (`tr_was_`) and laid over the new one, fading or sliding away after the delay. It
  is laid down `as_is` (not coloured a second time). The owner: "the ambient background changes
  to it instantly. there should be a configurable delay ... and the transition for that blend in
  should include the same transition options that others do". The tests use a cut for the
  pictures they take and check the fade separately.
- **Ambient Background draws an image file without its empty edges** (`picture_crop`,
  `PictureCrop`, `base_crop_`; the `uv_crop` uniform of the Layer technique). The owner, of a
  poster drifted and mirrored: "I'd like the ambient background to not have any black bars between
  the repeating patterns"; their image had transparent left and right columns, about 3 % a side,
  which the mirror and the repeat laid side by side as black strips. Whole edge rows and columns
  that are see-through (alpha 0) or black (every channel 8 or under) are found once, from the
  decoded pixels before they are uploaded (no read-back, nothing per frame), at most a quarter from
  each side, never holes inside; the shape and the sampling use that part only, half a texel in.
  A source or scene as the base is used as it is (no measure), and so is a live capture. The
  drift and mirror maths had no seam of their own. Tested in `[ambient background: no black bars
  between the repeats]` (`STAGEKIT_TEST_ONLY_AMBIENT_SEAMS`). Only OpenGL.
- **Ambient Background's bloom light is spread at least as far as the blur** (`spread`, the larger
  of `bloom_size` and `blur`). It is taken from the picture before the blur; spread less, it laid
  the sharp picture back over the blurred one. The owner: "blur does not appear to work correctly
  when bloom is enabled". And a slider has no modified callback that shows or hides other
  controls: OBS rebuilds the window at each step and the slider "cannot be dragged smoothly".
- **Fit to Space's items never in the way can count after all** (`skip_fill_on`, *Overlap only when it fills*, and `skip_fill`, *Fill needed to
  overlap*; first one slider called *Avoid them under a fill of*, which the owner found "unclear
  and ambiguous" and asked to have "a toggle on or off and have a streamdeck button": the
  *Fit to Space Overlap* key sets `skip_fill_on` with obs-websocket's `SetSourceFilterSettings`): the space is worked out without them first, and when the picture would fill
  less than that share of it (width share times height share), again with them. Both come from
  the picture's shape, never from where it is now, or the choice would flip once it had moved.
  The owner: a camera overlapping a window capture, but beside it when the window "doesn't fit
  the whole screen".
- **The whole screen can make room when the image does not fill it** (`whole_make_room`, *Make
  room if not filling*, off as it comes; shown for Fit area 0 and 1; beta218). The owner, of a
  4:3 standby image on *The whole screen* over a sliver of the square camera: "id like those
  settings to exist for whole screen mode too". Ticked, the fit goes through the free space's
  engine path whatever the switch (`FitSettings::whole`; a tick's copy `Prep::s` says `FreeSpace`,
  with `in_area` for a box; `settings()` still says kind 0 or 1), and `space_among`'s `in.whole`
  branch chooses: the picture as kind 0 gives it (`full`: the box, or the box less the margin for
  another shape) *fills* by `skip_use_pct` / `skip_use_px` measured against `full` (always, with
  `skip_fill_on` off) and takes `full` (`SpaceOut::covering`, `covering_`); else the largest space
  round the box's middle clear of the sources listed in `skip` (heading *Make room for* then), or
  of every source with none listed. From the shape used and the settings alone, never from where
  anything is, so it cannot flip. Its place (anchor) is always the box's middle, it has no home,
  and **covering it says no claim** and is no held space (`in_free_space`), as a whole-screen fit
  never did; beside, it claims like any free-space fit. So both ways are one glide, and the
  Stream Deck *Fit to Space Overlap* key glides too. A filter saved without the key is untouched
  (the non-free path). The window: `fit_controls_shown`'s `like_free` (the free space's controls
  for kind 0/1 once ticked), the list's heading and the rules' tips swapped per kind
  (`Fit.Room*`). Tested in `[fit whole screen: ...]` (`fit_whole_overlap_test`, alone with
  `STAGEKIT_TEST_ONLY_FIT_WHOLE_OVERLAP`), Scene Fit entry and Fit to Space. Not seen on Windows.
  **Only if it would overlap** (`whole_room_only_hit`, off as it comes, one of `kFitKeys`; shown
  only while *Make room if not filling* is shown and ticked; `FitSettings::whole_only_hit`,
  `SpaceInputs::only_hit`). The owner: "add an option to only reposition/make room if the visible
  pixels would actually overlap the Make room for source otherwise". Ticked, an image that does
  not fill makes room only when the picture **where the fit area would put it** (`would` in
  `space_among`: `fw` x `fh` in `full`, by *Align in the space*) overlaps, by more than half a
  pixel each way and with no gap counted, one of the boxes room is made for; otherwise it is
  `covering` and keeps the whole screen. Those boxes are the obstacles the scan already gives
  (measured by the fit's *Use visible pixels* and *Ignore shadows & outlines*; an item that draws
  nothing is not among them), so nothing new is drawn or read back; a box the area's middle lies
  inside (a background) is no overlap, as it is no obstacle. Like `fills` it comes from the
  shape and the would-be place, never from where the picture is, so it does not flip once room
  is made. It is in `used_rule_` (15 numbers now). Tested in `[fit whole screen: making room
  only when the image would overlap]` (`fit_room_only_hit_test`, under the same gate).
- **Fit to Space's overlap rule has two measures, each with a tick box** (`skip_use_pct`, *Use fill
  percentage*, on as it comes, with `skip_fill`; `skip_use_px`, *Use edge distances*, with
  `skip_px_top`, `_bottom`, `_left`, `_right`, 50 px as they come): the second overlaps when the
  empty room the picture would leave at every edge of its space (lying where *Align in the space*
  keeps it) is within that edge's pixels. Either ticked rule is enough to overlap; with neither,
  the item always goes beside. `skip_fill_on` is still the one switch, and the Stream Deck key's.
  The amounts are sliders and are called *Top / Bottom / Left / Right gap up to* under *Use edge
  gaps (pixels)* since beta131: as plain number boxes called *Most empty room: top* the owner
  found them "not clear" and asked for "sliders with digit inputs".
  The owner: "individual configurations for specific pixel amounts from the top, bottom, left and
  right edges ... a tick box to use percentage, and a tick box to use the specific pixel values".
- **The window switcher keeps the shown window's ready capture while its scene is away**
  (`ready_for` in `src/capture/app-capture.cpp`). Every ready capture used to be dropped the moment
  the capture was in no scene on show, the one being drawn from too (`bridge_`), with the capture
  itself not believed (`own_ok_` false): back in its scene there was no picture until another
  window was switched to. The owner, beta130: "the capture is gone and does not come back unless
  I specifically pick a certain one of the auto capture windows". Now only the others are dropped,
  and a lost bridge is taken up again from the ready capture of what is shown (the log says
  `draws ... again`). Never leave `bridge_` empty with `own_ok_` false.
- **Fit to Space goes with a window switcher's change** (`app_capture_change`, `AppCaptureChange`;
  `with_switch`, `synced_`, `sync_s_` in `free_box`): while the switcher brings a new window's
  picture in (`Phase::Mix`) it says the size it is going to, how far along it is and its easing;
  the fit takes that shape at once (scaled by the same ratio, so a shadow after the switcher is
  carried along) and glides to its space over the switcher's remaining time and easing, not its
  own. Left to notice the shape, it waited half a second after the shape stopped changing and
  then set off on its own glide. The owner: "the window switches, but then it's like the auto
  fit has to catch up". Only the free space depends on the shape; the other two fit areas are
  fitted by OBS every frame and never lagged.
- **Standby Picture does not glide after a window switcher** (`led`, `app_capture_present`): with
  an enabled Automatic Window Switcher on the capture, and the capture live (`!empty`, `mix_` 0),
  it takes the size before it as it is. Its own size glide (800 ms as it comes) set off after
  each step of the switcher's (250 ms on the owner's capture) and arrived long after the switch;
  beta128 had synchronised Fit to Space with the switcher and left this in between, and the owner
  still saw the fit trail ("fit still trails the source window switch", with logs). Found from
  the filter order in their log and the times in their collection, not reproduced on Windows.
  The rule above it, never following what comes before it directly, still holds for everything
  else (an Auto Frame settling on a shape).
- **A Switch Scene key's picture is the pack's own for that scene** (`scenePictureFor` in
  `streamdeck/src/pictures.ts`): the pack's `scenes` group was drawn from the owner's layouts, and
  the owner asked that "the scene keys should be based off the original scene key designs". A
  picture fits when all the words of its label are in the scene's name; no scene names are in the
  code. Since beta154 `make-option-icons.py` adds scene pictures labelled *live*, *chat live* and
  *standby* (group `scenes`) and show-key pictures for the holding modes and columns, *starting*,
  *brb*, *intermission*, *ending*, *column chat*, *column gba* (group `show hide`, found by
  `sourcePictureFor`; `GROUPED` gives each its group and label). The owner: "the standby scene,
  live scene and Chat Live scenes should have icons that are representative of their function as
  should each of the show in scene buttons. of course allow manual icon changes still". No
  matching changed: of several labels that fit, the one with the most words wins (so *Chat Live*
  is *chat live*, not *live*), and a picture chosen by hand is still looked at first. Labels match
  whole words: a source must be called *BRB*, not *Be Right Back*, for the brb picture.
- **A Standby Picture can be shown over a running capture** (`cover_`, the `cover` proc,
  `standby_cover_toggle`, hotkey `stagekit.standby.cover.` + filter name). The Automatic Window
  Switcher's hide does that when the capture has an enabled Standby Picture (`hide_standby`, on
  as it comes) instead of hiding the items. The owner: "I'd like the standby picture filter to
  somehow work when the capture show/hide option is used". Not saved: OBS starts uncovered. While the picture comes in
  over a running capture the capture is still drawn live under it (`under`). The owner found the
  change "instantly goes on or off" on beta121; here it fades (a test looks part-way), so the
  cause on their machine is **not known**: the log line `Standby Picture '...': shown over the
  capture, over ... ms (transition n)` is there to tell. `Style::Morph` (11) stretches both
  pictures over the gliding frame, as the window switcher's Morph does.
- **The capture hide shows only what it hid** (`hid_items_press` in `src/common/hid-items.*`;
  Auto Capture and the Automatic Window Switcher, beta183). Without a Standby Picture to cover
  with, the hide hides the capture's shown items in every scene and group and writes down which
  (scene, containing scene or group, item id; `hid_items` in the filter's own settings, in
  `kOwnSettings`, never an item held); the show shows only those still hidden, passing over what
  `mode_holds_hidden` holds, and clears the record; with no record and nothing shown it does
  nothing. Before, the show showed the capture everywhere: the owner's DSLR, with a leftover Auto
  Capture, came up full-screen over the capture a Link Visibility had on. A pending record reads
  hidden to the Stream Deck key. Not an option: a show of an item the command never hid is the
  bug. Tested in `[capture hide: ...]` (`STAGEKIT_TEST_ONLY_CAPTURE_HIDE`).
- **A Standby Image covers any source on purpose, and keys can ask for it** (beta189). The owner:
  "The Hide shows standby image I think should have its own filter, or be separate from that
  automatic window switcher somehow. Automatic window switcher doesn't even apply to capture sources
  other than window". So: the vendor requests `StandbyCover` (`how` on, off, toggle; none asks) and
  `GetStandbyCover` (`standby_cover_press` in `standby.cpp`: the filter named, or the first enabled
  one; a press refused while it is switched off; its own transition, `style` -1), and the event
  `StandbyCoverChanged` from every change of `cover_` (`set_cover` / `toggle_cover`, so the hotkey,
  the button, the switchers' and Show in Scenes' hides all tell; `vendor_emit_standby_cover_changed`;
  the `covering` proc answers for it). Show in Scenes' *Hide shows Standby Image* (`hide_standby`,
  off as it comes): a hide covers each listed source with an enabled Standby Image instead
  (`standby_present`), its items left shown; a show uncovers them and whatever this filter covered
  before (`covered_`), whichever way that hide was made; *Follow what is shown* counts a covered
  source as hidden (`standby_covered`). The owner then preferred "ONE Show in Scenes filter where
  each Stream Deck key chooses": `ShowInScenesPress` (`show_in_scenes_press`, `hideAs` filter, hide,
  cover) switches the filter on the request's thread with the way noted for that thread
  (`press_as`, `pressing_thread_`, `pressing_as_`, read in `enabled_cb` into `press_`'s
  `kPressHide` / `kPressCover`); a key on *As the filter says* still uses
  `SetSourceFilterEnabled`. The cover is the source's: every scene and every Cropped View of it
  shows the image (to cover one view, the filter goes on the view). Tested in `[standby image over
  any source: ...]` (`standby_cover_test`, alone: `STAGEKIT_TEST_ONLY_STANDBY_COVER`, also after
  the switch-command section) with a colour source as the camera. Stream Deck: the Standby Image
  key's *On press* gains `cover`, `coveron`, `coveroff` (append-only, `coverHow`), lit while
  covered; the Show in Scenes key's *When hiding* (`hideAs`, `hideAsOf`). Not run on Windows or a
  Stream Deck.
- **Show in Scenes' *Show only what it hid*** (`restore_hidden`, off as it comes; beta189). The
  owner's camera switch lists DSLR Component, DSLR GBA Link, Square Camera and DSLR (full-screen,
  hidden in the component scene); with *Follow what is shown* the switch read off, a press showed
  DSLR, and the captures' Only one link hid Game Capture and DSLR Component. Ticked: a hide press
  notes each item it actually hid as (scene name, name of the scene or group holding it, item id;
  `Noted`, never a reference) and each source it covered (`Record::covers`, only one not covered
  before), added to what earlier hides noted and is still held, written to the filter's own
  settings (`hidden_record`, in `kOwnSettings`; lines `i\tscene\towner\tid`, `c\tsource`). A show
  press (`restore_record`) brings back only those still hidden and not held hidden by a mode, then
  forgets all; with nothing noted it does nothing and logs it. **The rule**: the switch means "has
  hidden things": `follow()` with it ticked puts the switch on (with *When this is on* shown) while
  nothing noted is still held (`prune_record`, which forgets an item something else has shown or
  that is gone, and a cover taken away), so a toggle key always hides and then restores. Works with
  *Hide shows Standby Image* and `ShowInScenesPress`. Tested in `[show in scenes: show only what it
  hid]` (`restore_hidden_test`, alone: `STAGEKIT_TEST_ONLY_RESTORE_HIDDEN`; the owner's scene with
  both links, the press and its restore, a show with nothing noted, an item shown and hidden by
  hand meanwhile, a filter made again from its settings, a key set to Cover).
- **Every key's list names its filter** (beta189; the owner: "The stream deck keys don't really
  say what filters they are associated with which makes it difficult for me to find the associated
  filters"). `targetItems` labels every entry "<source> — <filter>" (`filterLabel`: the kind in
  brackets where the name is not the kind's own, `isOwnName`, which knows the old names too); up to beta175 a source with one such filter was listed
  by its name alone, so the owner's *Square Camera* hid its *Show in Scenes-Camera*. The Scene
  Mode key's *Scene and filter* entries (`modeFilterItems`, beta181's filter list; the mode is
  chosen under it) are "<scene> — <filter>" always. Values are unchanged, so saved keys
  keep working. The list is called *Source and filter* / *Scene and filter* (*Capture and filter*,
  *Switcher filter*), and `target_list` in `make-plugin-files.py` gives it a tooltip naming the
  kind as OBS lists it (Scene Filter or Source Filter as beta182 names them, now from the table
  below). The line under it that said the kind again (beta189) is gone: the page's first row says
  it (next entry). A new key that picks a filter uses `target_list`.
- **Every key's page starts with *Works with*** (beta195, plugin 0.32.0.0; the owner, 2026-11-18:
  "I want the stream deck keys to show the filter or feature they work with somewhere outside its
  [list]. somewhere in the configuration area at the top for all keys"). One table,
  `streamdeck/src/works-with.ts` (`WORKS_WITH`, every action in the manifest by the last part of
  its UUID: the feature keys from `features.json`, the rest in `OTHERS`): the kinds of filter a key
  works (`kinds`, said by `shownName`, exactly as OBS's Filters window names them), or the feature
  for a key that works none (`feature`: *OBS scenes*, *OBS streaming*, *StageKit dock: Arrange
  tools* ...), a fixed second line (`note`), what the key is set to (`chosen`: `target`,
  `capture`, `scene`, `modeFilter`, `sceneBlur`) and a tooltip. Each entry was read off what the
  key's action really sends; keep it so when a key changes what it drives. `make-plugin-files.py`
  writes the row first on every page (`works_row`, through node as the type lists: a key missing
  from the table stops the build) as an `sdpi-item` *Works with* holding two plain lines
  (`#worksWith`, `.works-kind`, `.works-chosen`, light text, no control), and one script
  (`WORKS_SCRIPT`, the same on every page) that asks the plugin `getWorksWith` through
  sdpi-components' own client (`SDPIComponents.streamDeckClient.send("sendToPlugin", ...)`, the
  answer on `sendToPropertyInspector`, the very messages a list's datasource uses; checked against
  sdpi-components 4.0.1's script) when the page opens and 200 ms after a list it follows changes
  (`data-follow`, `FOLLOWS`). Every action passes its UUID to `answerLists`, which answers with
  `worksWithNow` (`src/actions/shared.ts`): the second line from the key's settings alone
  (`chosenLine`: "Square Camera — Show in Scenes-Camera", or `NOT_CHOSEN`), then, while OBS can
  be asked (`foundInObs`), the chosen filter's own kind on the first line (so Manual Window /
  Source and the older keys say which of their kinds it is), what a capture is ("Game (Game
  Capture)") and "(not found in OBS)" for a filter, Scene Modes, Scene Blur, capture or scene OBS
  does not have. With OBS closed: the kind and the saved choice; with no answer at all, the row as
  written. A new key gets an entry in the table, or the generator and `tests/works-with.test.ts`
  fail. Tested there (the row first and alone on every page, its text the table's, no control in
  it, the kinds among `data/locale/en-US.ini`'s `*.Name` values, every case of `worksWithRow`, the
  page script run in a `vm` with a stand-in client) and in `tests/obs.test.ts` against the
  stand-in server. Not seen on a Stream Deck.
