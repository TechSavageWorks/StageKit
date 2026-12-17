# Things that will bite you (part 6 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **Temporal blur keeps what it drew last** (`tr_past_`, 16-bit float so a long trail fades all
  the way out) and moves it on once per frame however often the filter is drawn (`new_frame_`),
  by the time since it last did (`frame_seconds_`), so the trail's length does not depend on the
  frame rate. It starts afresh when the blur has been off or the size changes. The same in
  Ambient Background (`trail`).
- **Ambient Background's Bloom** (`bloom`, 0 is off) takes the bright parts of the picture as it
  is *before* the blur (`BloomBright`), spreads them with a `KawaseBlur` of their own and lays them
  over the blurred picture the way light adds up (`BloomAdd`), before the mosaic. The owner: "Add
  Bloom as a function in ambient background". Effect masks and a background source to blend over,
  which Composite Blur also has, were not asked for by name and are not built.
- **The Copy tab locks and unlocks across scenes** (`set_items_locked` in `src/dock/arrange.*`): the
  selected items' sources, the listed sources or every source; in all scenes, the listed scenes or
  this one. The owner asked for it so a locked copy can be freed for the copy tools, and as a
  "global lock sources toggle". It is not in OBS's undo list.
- **A filter is changed everywhere by copying one filter's settings** (`copy_filter_settings` in
  `src/dock/arrange.*`, *Copy a filter's settings* on the Copy tab), not by a second editor: the
  owner asked for "selecting a filter and changing its settings" for all sources, chosen sources or
  the sources of chosen scenes. OBS's own Filters window stays the editor; the dock pushes the
  result. `kOwnSettings` lists what each filter keeps for its own source (`item`, `adjusted_*`,
  `learned`, anchors and the like) and is never copied: add a filter's new self-written setting
  there. A filter belongs to a source, so "in a scene" means the sources shown in that scene.
- **Fit to Space's free space waits for a move to end.** It takes its new space in one glide once the
  other items have been still for 0.15 s. Beta74 had it chase a moving item, resizing the picture
  (and its shadow) on every frame of the move; the owner still saw dropped frames during moves.
- **Fit to Space gives OBS the space, not the size.** Its bounding box is the space the picture may take
  (plus a shadow's room at the fitted scale), with scale-to-inner-bounds and centre alignment, so OBS
  fits the picture every frame and a window being resized never lags. Do not go back to setting the
  item's scale or a box of the picture's exact size: both are one tick late.
- **Trigger filters** (Move Source, Move Scene Item, Layout) switch themselves off after running and ignore the enabled
  state restored at load (`ready_`), so they do not fire when OBS starts.
- **The list of open windows is kept by a thread of its own** (`WindowWatch` in
  `src/capture/auto-capture.cpp`); a filter's tick only takes a copy (`open_windows()`,
  `g_window_watch.latest()`). Looking at every window, and inside the program in front, takes from a
  few milliseconds to a third of a second; done on OBS's drawing thread four times a second it
  dropped frames all the time (the owner's log, beta76: Auto Capture ticks of 20 to 70 ms, Active
  App up to 361 ms). Never call `list_windows()` from a tick. The thread is stopped in
  `obs_module_unload`.
- **A capture can be hooked by hand** (`hook_front_window` in `src/capture/auto-capture.cpp`, the
  `HookFront` vendor request, the Stream Deck plugin's *Capture Front Window* key). The owner: "i want to be
  able to press a button to hook a window for capture or a game manually. the built in obs plugin
  does not have that". It aims the capture at the window in front (from the window watch) and
  switches an Auto Capture on that source off, or that would aim it elsewhere a quarter second
  later; switching the Auto Capture on again is how it is handed back. OBS itself in front is
  refused. **It hands itself back when the program closes** (beta204; the owner's Game Capture,
  hooked by hand on an emulator, stayed aimed at the closed program for days with its Auto
  Capture saved off: "make the hand hook change"): the hook writes the program into the Auto
  Capture's own settings (`hand_hooked`, lower case, in `kOwnSettings`), and the filter's tick,
  which OBS calls while it is switched off, looks for it four times a second (`hand_watch`, the
  window watch's `running`, never `list_windows()`); once no window of it is open (seen open
  before, or unseen for `kHandGrace`, 5 s, after `scenes_loaded()`: a record saved over a
  restart) it switches itself on, clears the record and logs `Auto Capture: '<capture>' back to
  following games: <exe> closed`. Switched on any other way, the record is cleared; hooked again,
  it is replaced. One switched off by the user (no record) is never switched on, and a hook
  leaves it off without a record. Tested in `[hook by hand: ...]` (`hook_back_test`, alone with
  `STAGEKIT_TEST_ONLY_HOOK_BACK`); not seen on Windows. Its Windows side has not run in the tests (they give it a stand-in window).
- **A picture shape set by hand lasts for one game when asked to** (`force_until_gone` in Auto
  Frame, `SetPictureShape`, the *Set Aspect Ratio* key). The owner: "it should maintain that ratio for
  the active or hooked game until its over". It is dropped once the capture has had a picture since
  the shape was set and then nothing for `kNewSession`; set before a game starts, it waits for it.
  The Aspect Ratio Preset filter still sets a shape that stays.
- **The hook can change over with a transition** (`hook_front_window`'s `transition`): the items
  showing the capture are hidden with it, the capture is aimed while out of sight, and they are
  shown again, on a thread that holds what it uses and is joined at unload. The owner asked for
  "configurable transition options" on the hook key.
- **Capture App in Use is Show Source in Use with one capture** (`src/capture/app-capture.cpp`,
  id `stagekit_app_capture`). The owner: "I'd like to have a single Window capture, and a new
  filter added that can have multiple apps associated with the Window capture and effectively
  emulate my current process and visibility functionality ... but with only a single window
  capture source." Keep its rules the same as the scene filter's: an app that opens is taken,
  the app clicked into is taken with *Follow the app in use*, anything else in front changes
  nothing, and the one used before comes back when the captured app closes. It acts on those
  events only. What is its own:
  - One capture cannot show two windows, so the filter draws the change: it copies the capture's
    picture every frame (`last_`), keeps it while the capture has none (`Phase::Wait` after
    aiming, `Phase::Lost` when the picture goes without warning) and brings the new one in over
    it (`Phase::Mix`), in the style chosen. It reports the kept size meanwhile. A capture goes on
    showing its old window for a moment after being aimed: the new picture is believed once the
    capture has been seen empty, or after `kSettle`.
  - Standby Picture goes by the capture's own size, so it is told (`app_capture_holding`), or it
    would stand in for that moment. A new filter that stands in for a capture must ask too.
  - It keeps itself before a Standby Picture and an Auto Frame, looked at twice a second
    (`keep_first`). Moving to the top once when added (beta116) did not hold on the owner's
    machine: their screenshot had it third, after the Standby Picture. Cause not found.
  - **The other open apps are captured in the background** (`ready`, *Keep the others ready*, on
    as it comes; `keep_ready`): a private capture like the parent for each other open entry of
    the two lists, kept showing while the parent is. On a switch the filter draws that capture at
    once (`bridge_`) while the parent is being aimed, and goes back to the parent's own picture
    once it has the window. The owner, of beta116, which waited for the one capture every time:
    "switches between apps much slower than the show source in use filter ... a long pause".
    (This entry is beta116's; since beta119 the parent is no longer aimed at a switch, below.)
  - **What the capture shows is the switcher's to say, not the capture's settings**
    (`app_capture_shown_window`, `AppCaptureShown`, beta197). Since beta119 the parent stays
    aimed at an earlier window while a ready capture is drawn, so its `window` setting (and its
    `get_hooked`) name the wrong program. Auto Frame read them: the owner (2026-11-19), of a
    browser shown: Auto Frame said "Capturing Dolphin.exe. Aspect ratio: 4:3, from your saved
    shapes", "says capturing dolphin, but it's a web browser", and cut the browser to 4:3. The
    call gives the program and title of the window chosen for `current_` (`shown_entry_`,
    `shown_exe_`, `shown_title_`: set in `aim` and when the first look adopts the parent's aim,
    the title kept up to date by window handle at each look), `any` false while nothing is
    shown (`unsafe_`, or nothing chosen with the capture's own image not believed), and returns
    false (go by the capture itself) when the switcher has no say: nothing chosen since OBS
    started or it was switched on, with the capture's own image passed on as it is (lists
    nothing, not looked yet, not on Windows), or switched off. While a closed window's last
    image is held (`Phase::Lost`, `kLostFor`) it still names that window (`shown_*` outlive
    `current_`), so its shape stays on the held image. **Switching the filter off forgets what it
    showed** (`current_`, `shown_handle_`, `shown_*`, in the off branch of `tick`): it passes the
    capture's own image on then, and a `current_` kept named the window last drawn by way of a
    ready capture over the capture's own after it was switched on again with nothing in front.
    Auto Frame's `captured` asks it first, for its saved shapes (by program and by
    title), learned shapes, held shape, status line and the program offered first in its list;
    a change of the switcher's count (`app_capture_changes`) makes it look before the next
    image is drawn, as a new size does, so a switch is a change of program exactly as a re-aimed
    capture was. Anything new that goes by the program a capture shows must ask this first. The
    readers of the parent's own `window` that stay: the switcher's own (its first look, the
    title re-aim, `settle_aim`: about where the capture itself is aimed), Auto Capture's (its
    own Game Capture), and Show Source in Use's `program_of` (which app each listed capture is
    *for*, a choice made in setting it up; a capture with a switcher is not one of those).
    Tested in `[auto frame: goes by the window the window switcher shows]`
    (`auto_frame_switcher_test`, alone with `STAGEKIT_TEST_ONLY_AUTO_FRAME_SWITCHER`; a stand-in
    kind `stagekit_test_af_window` drawn by the program it is aimed at).
  - *Apps you switch to* (`by_hand`) are held by hand (`held_`): the *next* command takes the next
    one that is open, and after the last, or with *back*, the apps are followed again. Nothing is
    followed while one is held. The owner: "manually switch to and from a specific app, like a
    browser page". *Hide* hides and shows the capture's items in every scene with the item
    transition chosen. The three commands are hotkeys on the capture named
    `stagekit.active.next.` / `.back.` / `.hide.` + the filter's name, the same beginning as Show
    Source in Use's, so the Stream Deck *Next Manual Capture* key serves both.
  - The reported size glides from the last picture's to the new one's for every style but a cut:
    taking the new size at once (beta117, all but Morph) made the item jump on screen before the
    picture changed. *Morph* (`Style::Morph`) stretches both pictures over the gliding frame; the
    others fit each inside it. It is not the item Morph, which needs two items.
  - A ready capture that is being drawn (`holding()`) is never stopped. Up to beta117 the capture
    of the app switched to was dropped in the same tick as the switch, being "the current one"
    now; the owner's log had `Window Capture (<app>)` re-made at every switch and they saw the
    picture drop out and come back.
  - **The Capture Front Window key goes through the filter** (`app_capture_hold`, called first in
    `hook_front_window`): the window is held (`held_`), its program is added to `by_hand`, and
    the filter stays on. Switched off instead (beta116, beta117), the picture vanished at once and
    there was no way back to that window. From following the apps, *next* goes to the app held
    last (`last_held_`), so with one hand-picked window the key is a toggle.
  - Entries are a program's file name or part of a window's title (`answers`); a title entry aims
    the capture by title (`priority` 1), a program entry by executable.
    A title entry is aimed again when its window's title has changed **and the capture has no
    picture** (the ready capture in `keep_ready` after 0.3 s, the capture itself in `ready_for`,
    beta136): OBS finds a window aimed by title by its whole title only. Never aim a capture that
    still has its picture because a title changed: it holds its window, and a title with a frame
    rate in it changes every second. The owner's Dolphin GBA windows are "GBA1 | Volume 100%" or
    "GBA1 | Muted"; their old scene had two captures for each window. *Ignored windows* (`ignore`,
    a PickList; checked first in `match`) are never taken, by program or part of a title: the
    owner asked "can exclusions be added?". The lists offer the first
    part of a title with " | " or " - " in it. **One capture per window** is the answer to "two
    windows in one scene": the owner asked whether one capture could show two, was told no, and
    the scene they showed places the two windows apart.
  - The Capture Front Window key switches it off, as it does an Auto Capture; switching it on
    hands the capture back (it takes the app in front or the last one used).
  - **Game area only** (`game_area`, off as it comes; beta193). The owner, of emulators
    (Ryujinx, eden, nxemu, Dolphin) in a Window Capture with *Client area* ticked: "I don't want
    it to grab the window toolbars and such of the game window", "i'm not manually cropping
    anything". The emulator's own menu, tool and status bars are inside the client area. **How
    it is found** (`find_game_area` in `auto-capture.cpp`, on the window watch's thread, only
    for handles asked for in the last 5 s with `game_area_want`, which the switcher does for
    every window of its two lists at each look): the largest visible child window
    (`EnumChildWindows`, all depths) of at least two fifths of the client area that leaves
    some of it out (one that fills it is a frame), skipping controls (`control_class`: the
    common controls' classes, and any class with statusbar, toolbar, menubar, rebar, tooltip,
    richedit or scrollbar in it, and Chromium's page window, `Chrome_RenderWidgetHostHWND` and
    `Intermediate D3D Window`, so a browser or an Electron app keeps its tabs and bars). Measured with `GetWindowRect` mapped into the client with
    `MapWindowPoints`, both in OBS's own DPI terms. It is published in the snapshot as
    `OpenWindow::game_area` (`GameArea`, client pixels with the client size; `looked` says it
    was looked for). Qt render widgets (eden and yuzu forks, Dolphin), Avalonia's native host
    (Ryujinx) are expected to be such children; **none of it has run on Windows or a real
    emulator**: the tests give stand-in windows an area (`set_test_windows`' fifth field,
    `x,y,w,h,cw,ch` or `none`). A single-surface app gives none and is shown whole (the log
    says `no game area found in <program>: shown whole`; found: `game area of <program>:
    child <class>, WxH at x,y in a WxH client`, once per program). Looking at the image
    instead was left out on purpose. **How it is applied**: the switcher draws its live
    picture through copies already; `copy_live` draws only the cut part (`LiveBox`, from
    `live_box`) and the cut size is the filter's size, so Standby, Auto Frame and Fit to Space
    see the game's shape. Nothing is written to the item or the capture. The cut is kept as
    shares of the client (`Cut`), and used only when the picture has the client area's shape;
    a picture of another shape keeps the cut for up to a second (`kMismatchNs`,
    `mismatch_since_`: a window resized or maximised has its new image before the window watch
    has its new client size), and only after that is shown whole (*Client area* unticked),
    logged once per window switched to. A switch takes the new window's
    cut at once (`cut_at_once_locked` in `aim`; the change between the two pictures glides the
    size); within one window a new cut is taken once it has stayed 0.3 s (`kAreaSteadyNs`) and
    is more than 3 px off (`near_cut`), and glided to over the switcher's duration and easing
    (`cut_t_`); that glide is reported to Fit to Space through `app_capture_change` like a
    change of window (`change()`, its id `changes_ | cut_seq_ << 40`, so Ambient Background,
    which plays its change at each `changes_`, plays none). Unticking glides back to the whole
    picture the same way. While the cut glides, `copy_live` makes its copy's texture again each
    frame (its size changes): a fraction of a second, only when the area changes, accepted.
    Tested in `[window switcher: game area only]` (`game_area_test`, alone with
    `STAGEKIT_TEST_ONLY_GAME_AREA`; a stand-in kind `stagekit_test_window` drawing red menus
    round a green game, by the program it is aimed at).
  - **Nothing is started, aimed or stopped at a switch** (beta119). Every open entry of the two
    lists has its ready capture from the moment its app opens, the one being shown too, and a
    switch only changes which is drawn (`bridge_`); the capture itself is left where it was
    (`own_ok_` false: its own picture is not shown, or the wrong window would flash up when the
    ready capture goes). Up to beta118 each switch started one capture, aimed the parent and
    stopped a third. The owner: "a significant increase in frame times and FPS drop when
    transitioning"; OBS's profiler in their log had `tick_sources` at up to 135 ms with drawing
    under 10 ms and no StageKit tick over 7 ms: it was the captures starting. The parent is aimed
    only when there is no ready capture with a picture yet, so its settings do not say what is
    shown: ask `app_capture_shown_window` (above).
  - **Ready captures are shared, and none is kept of the capture's own window** (after beta202). The
    owner's log: `tick_sources` at a median of 3 to 3.9 ms with their Dolphin GBA windows open,
    each window captured once per switcher that lists it and once more by the parent. Now one
    private ready capture per window (its handle, else program, class and title), way of aiming
    and kind and settings of the parent less what aiming writes (`ready_target` plus the options) serves every
    switcher (`g_pool`, `ready_take` / `ready_give` in `app-capture.cpp`): the pool holds it only
    weakly with a count of users; each switcher holds it and keeps it showing itself, so it goes
    when the last one lets go (filter destroyed, a change of collection, shutdown) and nothing is
    held past that. Only the switcher that made it aims it. And `ready_for` keeps no ready capture
    of the window the parent is on (on show, `capture_on`: aimed at it the way a ready capture
    would be, with a picture; never a pinned window, never while `unsafe_`, never the shown
    window while `own_ok_` is false, never one whose ready capture is `bridge_`); a switch to it
    (`aim`, `own_there`) leaves the parent alone and mixes its own picture in at once. Another
    ordinary capture of the same window elsewhere in the collection is not looked for: drawing
    from it would bring its filters along. Tested in `[window switcher: ready captures shared
    ...]` (`ready_share_test`, alone with `STAGEKIT_TEST_ONLY_READY_SHARE`;
    `stagekit_test_ready_pool`, a global proc).
  - **Changed parent capture options reach prepared windows.** Compare the non-aim settings
    snapshot on every window poll, using the same snapshot for the pool key and creation.
    Never update a shared pooled capture in place. Keep its active image until a separately
    acquired replacement has dimensions, then publish the active entry and bridge together.
    Start replacements on the selected capture's aim, preserve the manual selection, and
    release reverted or superseded candidates. When aliases share a capture, retain the
    bridge while any active entry still owns it. The capture-settings-test.hpp renderer
    covers method/cursor changes, delayed readiness, isolation, cancellation, supersession,
    rejoining the original pool entry and cleanup. It does not verify application-specific
    secondary-window capture, which remains the underlying OBS capture method's behavior.
  - *Captured window* (`picked`, by number, append-only: 0 *Wait until switched to*, as it
    comes; 1 *Switch at selection*): what the Capture Active Window key does through the filter.
    Waiting, the window's program joins `by_hand` and becomes `last_held_`, so it is captured in
    the background and the toggle goes to it, but `held_` is not set and nothing is aimed. The
    owner: "select a browser or other windows for capture in the background while using my
    autoswitch apps, but then use the switch to manually captured window when i want".
  - **A picked window is that window** (`pinned_name`: "program — title", `pins_`: entry to
    window handle, `OpenWindow::handle`). The owner, with two browser profiles: "i close one, it
    defaults to the other one and may show private info on stream ... this needs to have a global
    solution that works with any app". Two causes: entries were programs, and OBS's Window
    Capture, aimed by executable, takes another window of the program by itself when its window
    closes (`window_rating` in OBS's window-helpers.c: priority 2 matches any window of the
    executable, priority 1 only an exact title). So a pinned entry is matched by the window's
    handle once seen (by program and whole title before that, and only when one window answers),
    aimed by title (ready captures too, re-aimed when the title has changed), and taken off the
    list when its window closes. And the window shown is watched (`shown_handle_`): when it
    closes, the capture's own picture and bridge are not believed (`unsafe_`, `own_ok_` false)
    until `aim` is called for a window chosen here; with nowhere to go the Standby Picture is
    shown (`guard_cover_`). Program entries are still aimed by executable: aimed by title, a
    window whose title changes all the time (an emulator's frame rate) would never be found.
    Windows side not run here: the tests give stand-in windows ids.
    Picked windows are cleared (`clear` command, hotkey `stagekit.active.clear.` + name, the
    Stream Deck step `clear`; `clear_picked`, on as it comes, drops them when the filter is
    first loaded, `loaded_`): the owner did not want them "retained in the next session".
    **Clearing goes through both lists** (`clear_picked_in`: `apps` and `by_hand`, all four
    paths; beta188), and a picked automatic entry being shown is let go of as a closed window
    is (`drop_shown`: no last frame kept, the next automatic window or the Standby Image).
    `is_pinned` needs a program's file name (`.exe`) before the dash: Firefox's titles have the
    same " — " in them ("Page — Profile — Mozilla Firefox"), and up to beta186 such a title
    chosen from a list was taken for a picked window (it answered nothing, so an ignored
    Firefox title ignored nothing, and Clear would have removed it).
  - **Nothing unlisted is drawn, and the capture is never left aimed where OBS could wander**
    (beta188). The owner, 2026-11-18: "window capture is capturing a window i've not manually
    selected and i can't clear it": their lists held two closed apps and an ignored Firefox
    title, and the Window Capture, last aimed by executable at firefox.exe (a window of another
    profile had been picked), took the Work profile's window by itself at the next start; the
    switcher drew it. Now, whenever nothing is shown (`current` empty after a look), the
    capture's own picture and bridge are not believed (`unsafe_`, `own_ok_` false, Standby
    cover); and after every look `settle_aim` aims the capture at no window
    (`aim_capture_at_nothing`, Auto Capture's `kNoWindow`) when its own aim is by program at a
    program not listed by name, by title at a title no entry answers (a picked entry: its
    program), or at an ignored window. A window of a listed program is aimed as before. The
    status line says *Capturing nothing* (`AppCapture.Status.Nothing`) and goes by what the
    filter shows, not where the capture is aimed. With both lists empty the filter still does
    nothing at all. Tested in `[window switcher: picked windows cleared from both lists, nothing
    unlisted drawn]` (`clear_picked_test`, alone: `STAGEKIT_TEST_ONLY_CLEAR_PICKED`), the
    owner's chain at load and within a session. A capture parked at no window while a ready
    capture is drawn reads `stagekit-no-window.exe` as its program (Auto Frame goes by that).
  - *Auto-switch manual windows* (`hand_follow`, on as it comes): while one is held, the same
    rules as automatic mode among `by_hand` only (clicked into, just opened via
    `hand_was_open_`, the one before via `hand_recent_` when the held one closes); without it a
    held window stays until let go. The owner: "when in manual window mode, it follow the same
    behavior as the auto mode, but only for the manually selected windows ... it should be able
    to be toggled with a switch in the settings".
  - *Toggle manual / automatic* (`toggle`, hotkey `stagekit.active.toggle.` + name, also on the
    scene filter): back from a held window, else on to the one held last. The owner: "the
    capture front window can be used to select the manual capture, and then the toggle can be
    used to switch".
  - The capture drawn from (`bridge_`) and the change to it (`phase_`) are set under one lock in
    `aim`, and coming back from a manual window never takes what the capture itself is aimed at
    for what is showing (`released`). Either way the new window's picture was up at a stroke
    before its size had begun to change: the owner's "the image of the next capture appears to
    instantly appear, then the morphing and window size changes happen".
  - None of the Windows side has run in the tests: they feed it stand-in windows
    (`set_test_windows`) and a colour source for the capture. How a real Window Capture behaves
    while it is re-aimed (how long it is empty, whether it flashes the old window) is unknown here.
- **Auto Capture leaves a program it cannot hook alone for a while, never for good** (`rest_`,
  `unhooked_s_`, `give_up_s_` 10 s, in `src/capture/auto-capture.cpp`). Up to beta134 such a
  program went on the saved *Never capture* list. The owner's Dolphin, open with no game running,
  gives a Game Capture no picture either: their log had it put on the list three times in one
  session, each time after they had taken it off ("Dolphin keeps getting added to the never
  capture"). Now it is rested in memory only: tried again when its window's title changes (a game
  was started; three such tries at most), when it is clicked into again (`away`), or after a wait
  of 20 s that grows by half each time to a minute at most, for the full time each try (until
  beta191; now looks, below); a picture
  or the program closing ends it. (Beta135 and 136 tried for half the time, 5 s, with waits up to
  5 minutes: the owner's Ryujinx, whose title never changes and whose first picture took 7 s, was
  given up on three times running and they reported "auto capture is not capturing a game". Its
  log also showed OBS hooking it the moment a game drew: an emulator's menu gives no picture.) The
  status says *Aimed at ..., which shows no image yet* (`waiting_for_picture`) instead of *Now
  capturing* over an empty capture. **A rest is a rest** (2026-11-18, beta184; the owner's logs:
  `attempting to hook process: Dolphin.exe` / `capture stopped` about every 0.42 s, 78 times in
  90 s, and every rest of Dolphin ended 0.27 s after it began, "its window's title changed"). Two
  faults: the capture stayed aimed at the resting program whenever nothing else was chosen (with
  *any full-screen application* as the fallback it would hook a full-screen emulator too), and any
  window of the program with another title ended the rest at once (Dolphin's frame rate, a GBA
  window's "Volume 100%" / "Muted", the GBA windows' titles against the main one's). Now, with
  nothing else to capture while a program rests, a Game Capture is aimed at no window
  (`kNoWindow`, window mode, key `kRestKey`; logged once a rest), and aimed at the program again
  when the rest ends. In beta184 a rest kept the titles of all the program's windows (`titles`, by
  `title_shape`: lower case, digits out) and every title seen in its first `give_up_s_`; only a
  title not among them after that ended it, 3 times while the program stayed open
  (`title_tries`; replaced in beta191, below). Clicking back in counts only when no
  window of the program was in front (`rest_in_front`; in beta184 also not in that first
  stretch). Tested in
  `[auto capture: a program rests for real ...]` (`auto_rest_test`, alone with
  `STAGEKIT_TEST_ONLY_AUTO_REST`; the Ryujinx case, a picture at 0.7 of the patience on the first
  try, and a game started during a rest picked up by a look). `set_test_windows` looks at once, and each look moves the filter's clock on 0.25 s: a test
  that sets windows often passes `keep_clock`. A program put on *Never capture* while it rests
  is no longer rested (`rest_.erase`), so the full-screen fallback comes back. The Windows side
  (whether OBS's Game Capture really logs nothing for a window that is not there) is believed
  from OBS's source, not seen. **A rest looks in on the program** (beta191; the owner, the same
  day: "game capture is taking quite a while to hook windowed games and emulators, but i don't
  want the overhead processing of OBS to go up"). Beta184's rests were 20 to 60 s of nothing, and
  a game started in an emulator's menu waited for the end of one. Now a rest aims the capture at
  the program for `kProbeFor` (1 s, two or three of OBS's hook tries at the 0.42 s the owner's log
  showed) every `kProbeEvery` (5 s from the end of the last look; `probe_at`, `gap`; after
  `kQuickProbes` (12) empty looks the gap grows by half each time to `kProbeEveryMost`, 15 s), then
  back to no window in the same tick. A picture during a look ends the rest and the capture stays
  (logged `has a picture ... looked in on while it rested`); looks are not logged, and *aimed at no
  window* is logged once a rest (`rest_said_`). A look is not a game for *No game: Standby Image*
  (`probing`), or the image would come and go every few seconds. A title change or a click back
  in ends a rest at once, at any moment of it (beta184's quiet first `give_up_s_` is gone), and that
  try gets the whole patience, so the Ryujinx case (a picture 7 s after aiming) still holds on a
  first try; a look's 1 s does not. A title counts only once (`Tried`, per program while it is
  open, a picture or not): every `title_shape` the program showed while the capture was aimed at
  it, so Dolphin's frame rate and its GBA window's *Volume* / *Muted* end a rest once at most, and
  `kTitleTries` (8) rests ended by a title while it stays open is the backstop. Measured in
  `auto_rest_test`: aimed at the resting program 9.6 s in a minute (beta183: all of it; beta184:
  none), a game started 1.7 s into a rest picked up after 3.7 s, just after a look after 5.4 s.
  How many hook tries OBS really makes in a 1 s look, at the owner's hook rate, is not seen.
  **Do not write to the user's lists from the tick again.** What follows is why the giving up exists at all: aimed at a
  program for that long with no picture, the program was given up on and the log says so. OBS's Game Capture tries to hook about
  five times a second for as long as it is aimed, each try some 20 ms on the drawing thread. The
  owner's 3D modelling program had been taken for a game (it loads a graphics engine): 3,404
  tries in twelve minutes, `tick_sources` late in 7 % of frames in every log from beta114 on, and
  they saw "choppiness during the animations". It was first put down to the window switcher's
  captures (beta119); the tell was a 19-second session with no switch at all and the same 7 %.
  **Read OBS's own profiler lines and count repeated lines in a log before blaming new code.**
  Programs an Automatic Window Switcher lists are never candidates (`app_capture_lists`). A
  program on *Always capture* is never given up on.
