# Things that will bite you (part 9 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you
- **A key that switches something shows which way it is with a mark, not by brightness.** The
  owner: "the options that have an on and an off or toggle must represent that current status on
  the key with the image ... right now, the stagekit blur button just flashed". The pack's own on
  and off pictures differ only in brightness; `tools/make-state-icons.py` writes marked copies
  (`imgs/pack/<palette>/status/on|off/`, a green dot on, a red "no" sign in the same corner
  off, 256 colours; the off picture is brought to most of the on picture's brightness,
  `OFF_BRIGHTNESS`, and partly greyed: dimmed with a red slash across it, up to beta149, the
  owner found the off keys "very dark and virtually impossible to recognize"). Since beta151 an
  off picture used by one key picture only is drawn from that key's *on* picture: the pack's own
  off picture of a hidden source is an empty screen, and the owner's capture keys "all look
  virtually identical ... how can i know which is which to turn on". Only an off picture several
  on pictures share (the blur types') is kept as drawn) and `stateFile`/`showOnOff` (`src/actions/shared.ts`) set both states' pictures and
  the state. Every two-state action has `DisableAutomaticStates` in the manifest
  (`make-plugin-files.py`): Stream Deck flipped the key on each press before the plugin put it
  back, the flash. *Manual Window / Source* has two states and asks OBS with the
  `GetSwitcherState` vendor request, following the `SwitcherChanged` event
  (`vendor_switch_state`, reported by the two switchers and Auto Capture): *Toggle* is on while
  a manual window is shown, *Hide* while the capture is shown (`shown_nowhere`). A new key with
  two states goes through `showOnOff`.
- **A Stream Deck key keeps what OBS last told it** (`remembered` in `streamdeck/src/seen.ts`: the
  filter's kind, on or off, and the few settings an image or a name depends on, in the key's own
  settings under `seen`, with what it was for). Without an answer from OBS (closed, the connection
  lost, or just started: obs-websocket connects before the scenes are loaded) the filter, move and
  Capture Active Window keys showed the plain image and *Switch*, *Move* or *Capture Game*, and
  nothing made them look again. The owner: "Some keys on streamdeck default back to the wrong
  image, and do not take on the correct name". `obs.ts` also says `changed` 2, 6 and 15 s after
  connecting and, once per half second at most, when inputs come and go or the collection
  changes. **Raise `VERSION` in `tools/make-plugin-files.py` whenever anything under
  `streamdeck/` changes**: with the same number Stream Deck may keep the copy it has (beta135
  changed its wording without a new number, and the owner's keys still said *Picture* afterwards).
- **Studio Mode long press is separate from its normal toggle/on/off action.** The owner asked for
  holding the Studio key to change Program, with a configurable action. In companion 0.40,
  Long press defaults to Preview to Program after 800 ms; Nothing disables it and Hold time
  accepts 300 to 5000 ms. Reuse HoldPress. A short press acts on release when a hold is configured;
  a completed hold sends only TriggerStudioModeTransition, never toggles Studio Mode first, and
  does not act again on release. Keep OBS's current transition and require Studio Mode to be on.
  The other ordinary OBS controls still act immediately on key down.
- **The Switch Scene key** (`src/actions/scene.ts`, UUID `.scene`) uses obs-websocket's own scene
  requests, nothing of the OBS plugin: `SetCurrentProgramScene`, or `SetCurrentPreviewScene` in
  Studio Mode; a transition named in the key is set first with `SetCurrentSceneTransition`, which
  makes it OBS's current one (obs-websocket has no transition for one switch). Lit while its scene
  is on (`CurrentProgramSceneChanged` and the preview's). The owner asked for "streamdeck key ...
  for scene switching".
- **The Stream and Record keys** (`src/actions/output.ts`, one `OutputKey` class, UUIDs `.stream`
  and `.record`, beta168; `src/live.ts`, `src/animate.ts`, `src/hold.ts`). The owner: "Id like
  animated stream Start buttons and stream Record buttons. both should be able to be set to
  toggle, start, pause or stop, and have animations that are relevant, and match the existing
  color themes", then "the new keys also need a long press setting". Like the Switch Scene key
  they use obs-websocket's own requests and events, nothing of the OBS plugin: `ToggleStream`,
  `StartStream`, `StopStream`; `ToggleRecord`, `StartRecord`, `StopRecord`, `TogglePauseRecord`,
  `PauseRecord`, `ResumeRecord` (`requestFor`); state from `GetStreamStatus` / `GetRecordStatus`
  and `StreamStateChanged` / `RecordStateChanged` (`stateOfEvent`: starting, live or recording,
  reconnecting, paused, stopping, idle). **A stream cannot be paused** (OBS has no such thing and
  obs-websocket no request): the Stream key offers no Pause, and its tooltip and the README say
  why. Do not fake one. Settings: `press`, `longPress` (`none` as it comes, and unset reads the
  same), `holdMs` (800, 300 to 5000), `animate`, `showTime`, `sceneType` (with its Layout list),
  `palette`. On (second state, green mark) while the output runs (`isOn`: not idle or starting).
  `seen.type` keeps the last state; with OBS gone the key shows it still.
  - **Art**: `tools/make-live-icons.py` draws every frame (`FRAMES`: stream idle 1, starting 8,
    live 8, reconnecting 8, stopping 8; record idle 1, starting 8, recording 8, paused 12,
    stopping 8; 70 frames) in the pack's framed screen, in every palette, as
    `imgs/pack/<palette>/live/<key>-<state>-<n>.png` with marked copies under `status/on|off/live/`
    (its own call of make-state-icons.py's `marked`), lists them in `src/pack.json` (group `live`)
    and writes `src/live.json` (the frame counts and each palette's accent, which the TypeScript
    reads: one source). The record dot is red (`RED`) in every palette; waves, the ring of light
    and pause bars are the accent (the strongest colour of the pack's key frame; mono's ink).
    make-option-icons.py's word-stripper skips `live/`. SVGs: make-svgs.py's `live_pictures`.
    Run it after make-option-icons.py and make-state-icons.py (a later make-state-icons.py
    re-marks the frames from the 256-colour plain ones: harmless). A Scene type shows the type
    with a still badge (`stream-on|off`, `record-on|off|paused` in make-badges.py's `OWN`).
  - **Animation is frames by `setImage`**, not an animated GIF: the SDK's `setImage` documents
    file paths, base64 data with a mime type "(e.g. PNG, JPEG, etc.)" and SVG; GIF is only named
    for the manifest's state images, so a GIF through `setImage` is not known to animate. Frames
    are file paths (a Layout's inset composes data URLs once, cached). One `Animator` timer for
    every key, a frame each `FRAME_MS` (125 ms), at most 12 keys a tick taken in turn; a key plays
    only between willAppear and willDisappear and only in a moving state with *Animate* on; a
    resting key (held for a long press) holds still.
  - **Long press** (`HoldPress` in `src/hold.ts`, any key may use it; only these two do). With
    *Long press* on Nothing the press acts on key down at once, as before; set, the choice is made
    on key up (short) or when the hold time is reached (long, once, and the key up after does
    nothing). While held a bar fills under the picture (`withHoldBar` in `src/compose.ts`,
    `HOLD_BAR`, the palette's accent, ten steps, cached) and the animation rests.
  - Titles (`outputTitle`): the press's name, the state or the time (counted on locally each
    second and re-read from OBS every ten), and *Hold: Stop* when a long press is set; three
    lines at most, a two-line name shortened. Tested in `tests/output.test.ts` against a
    stand-in server that streams and records. Not run on a Stream Deck, nor against a real OBS.
- **Device pictures and SVGs.** `DEVICES` in `tools/make-option-icons.py` (group `devices`; the
  owner: "icons available for things like generic capture cards, external capture cards"), and
  `tools/make-svgs.py` writes `streamdeck/svg/`: every picture drawn here as editable SVG, through
  `tools/svgdraw.py`, a stand-in for Pillow's `ImageDraw` that writes shapes, so the SVG and PNG
  come from the same code. Run it after changing a drawing. The original pack's own SVGs, sent by
  the owner ("pack the svgs in the repository/ all of them is fine"), are under
  `streamdeck/svg/pack/<palette>/<group>/` (1,572 files, 42 MB): copied as they came, written by
  no tool here, and not what the plugin's PNGs are made from.
  The word-stripper in `make-option-icons.py` skips `options/` and `status/`: run over the marked
  copies, it took their dot and slash for words.
- **Blur's *Never blur these* offers every source with a picture**, not only the capture kinds,
  and a Cropped View listed there keeps the source it shows clear too (the blur sits on that
  source). The owner could not find their camera: "this list should show all sources".
  And *And live captures on screen* finds a capture that is on screen only through a Cropped View
  (`find_live`, beta133; into a scene or group the view shows as well): the owner's *Square
  Camera* "is actually not blurring at all even with it not included in the exclusion list".
  The blur goes on the capture, which the view draws with its filters.
- **The Stream Deck plugin has never run in Stream Deck from here.** This session has no Stream Deck
  and cannot reach docs.elgato.com; it was written from the SDK's npm packages (`@elgato/streamdeck`,
  the project template in `@elgato/cli`) and their type definitions. Proven here: it type-checks,
  builds, passes `streamdeck validate`, packs, and its link to OBS works against a stand-in
  WebSocket server (`streamdeck/tests/obs.test.ts`). Not proven: the settings pages (the lists come
  from the plugin through sdpi-components' `datasource`; the filter list is refreshed when the
  source changes; the connection fields use `global`), and how the keys look. Its keys act on OBS
  through plain obs-websocket requests (`SetSourceFilterEnabled`), so they need nothing new in the
  OBS plugin. Its key pictures are the owner's icon pack, published with the owner's say-so
  ("its fine for the icon pack to be publishes", mono as the default colour): 144 px copies under
  `imgs/pack/<colour>/`, written with `src/pack.json` by `tools/import-icons.py` from the pack's
  folder, which is not in the repository (nor is the program that draws it; the session that
  made the pack has both, and added the "hook game" and "hook window" pictures to it for beta81). A key left on
  *Automatic* gets its picture from the filter's kind and settings (`automatic()` in
  `src/pictures.ts`); keep that by kind and setting, never by the owner's source names. Since
  beta134 a filter key first takes the pack's own picture of the source it is on, where the words
  of a picture's label are all in the source's name (`sourcePictureFor`: the pack's *show hide*,
  *shadow by source*, *standby by source* and *blur <type>* groups), and a Show in Scenes key then
  the picture of what the source is (its name's source type, then `inputPicture`, by OBS input
  kind; `obs.inputKind` follows a Cropped View to what it shows), before the filter's general
  picture (`chooseFor`). A key's type lists, when set, come before all of these (see *Every key
  chooses its image from type lists*). The owner:
  "the show in scenes key set to square camera should either set to the correct icon relative to
  a camera source, or at least have another option". Matching is by words; still no source names
  in the code. The
  Stream Deck shows one key per feature (`src/features.json`: the owner asked for "a key for each
  of the major functions", not "one filter key with a ton of filters"), each choosing from one
  list (`target`, source and filter in one setting). The manifest, the settings pages and the
  default key pictures are written by `tools/make-plugin-files.py` from that table: add a feature
  there and run it, do not edit `manifest.json` or `ui/*.html` by hand. The first two catch-all
  keys (`.switch`, `.move`) stay registered and hidden so keys made with them keep working. The
  palette is each key's own setting (`palette`): the first build had one colour for all keys and
  the owner asked for it per key and for the word *Palette*. A *Dock Option* key and a *Slide to Edge* key go
  through the `SetOption`, `GetOptions` and `Slide` vendor requests; the slide is the dock's own
  (`set_slide_handler`), run on the window's thread, so it needs the dock. An *Arrange tool* key presses the
  tool's OBS hotkey by name (`stagekit.arrange.<tool>`, the names in `kInfo`): renaming one there
  breaks the key. *Blur All* uses the `BlurAll` and `ListBlurFilters` vendor requests.
  `com.techsavage1989.stagekit` and the action UUIDs under it must never change once
  the owner has keys on their decks: Stream Deck ties saved keys to them.
- **The Update button lists what changed** (`notes_of`, `read_changes`, `order_changes` in
  `src/update/updater.*`; `show_changes` in the dock; beta185). The owner: "id like future
  updaters to show the recent changes clearly at a high level when pressing the update button".
  The release bodies come with the list of releases the updater already reads (every page, no
  request per release); every release after `STAGEKIT_RELEASE` up to the one offered, drafts
  left out, pre-releases in whatever the betas setting, newest first, at most `kMostChanges`
  (15) and then "and N earlier". Each shows the body's first paragraph (the notes' **line 3
  summary**) and the bold leads of the bullets under *New*, *Changed* and *Fixed*, at most
  `kMostPoints` (4), a bullet without a bold lead by its first sentence; never *Good to know*,
  nested bullets or anything from `### Checksums` (or the *still being built* line) on. Markdown
  marks are taken out. *What's new* opens the same list with a Close button; the release page is
  a button in both. So **a release's notes must start with a one-line summary on line 3, and each
  bullet of New, Changed and Fixed with a short bold lead that reads alone**: that is what users
  see before installing. Tested in `[updates: what changed since your version]`
  (`STAGEKIT_TEST_ONLY_UPDATES`), which also prints the list made from the real beta179 to 181.
- **The updater installs only what it has checked.** `newest_release` takes a release only if it
  has a Windows installer *and* the notes carry that file's SHA-256 (the release workflow writes
  them); `install_script` downloads, compares the hash, and only then closes OBS. Keep that order
  and never offer a file without a checksum. Every page of releases is read (`kReleasesPath`,
  a hundred to a page) and the highest version taken: GitHub does not list them newest first as it
  says, and a build that read only the first 20 (beta83 to beta100) told the owner beta99 was the
  newest when beta100 was 33rd in the list. A release appears minutes before its Windows files
  (they are published in stages); such a release is passed over until they are up. The build
  knows which release it is from the newest notes file at configure time (`STAGEKIT_RELEASE`): the
  plugin's version number alone is the same for every pre-release. The download and install are a
  PowerShell script because the DLL cannot be replaced while OBS runs. The helper is started with
  `CREATE_NO_WINDOW` alone: with `DETACHED_PROCESS` (beta83 to beta85) the owner pressed *Update*
  and nothing followed. It writes its steps to `%TEMP%\StageKitUpdate\update.log`, and the dock says
  so when the helper ends while OBS is still open (`update_state`). None of the Windows side
  (WinHTTP, the script, the installer's silent run) has run in the tests; they cover the choosing,
  the ordering and the script's text.
- **Auto Capture's Windows code is only compiled by CI and never run by the tests.** The tests feed it
  stand-in windows through its `set_test_windows` call. The owner wants no list of games to maintain:
  detection is by loaded modules (graphics engine plus controller support, or full-screen), with a
  *Never capture* list for mistakes. Do not make a program list the default again.
- **The owner triggers camera moves from Stream Deck Filter keys on the camera source**, not from the
  dock's buttons. Move Source exists for that; keep its controls complete without the dock.
- **Deprecated libobs calls fail CI** (warnings are errors). Avoid `obs_sceneitem_get_info`; use the
  individual position, scale, rotation and bounds calls.
- **A key of `data/locale/en-US.ini` is used once.** The window layout's menu and Apply Layout
  both used `Layout.Save` (up to beta148), and OBS keeps one of the two texts for both. The
  window layout's strings are `WindowLayout.*` since beta149. Check for a repeated key when adding
  one.
- **`.gitignore` is an allowlist.** A new top-level file or folder is ignored until it is added there
  and to `scripts/root-allowlist.txt`.
- Colour is handled as raw (non-linear) values inside multi-pass pipelines; the final draw follows
  `gs_get_linear_srgb()`. Blur instead blurs in linear light through sRGB views.
- **Every filter and source that draws is flagged `OBS_SOURCE_SRGB`.** Without it OBS forces
  `gs_get_linear_srgb()` off for that filter, and where a window has a wide-colour (16-bit float)
  surface the filter writes ordinary values into linear light: the picture is pale. The owner saw
  that in the Filters window, on a standard display with HDR off, for Shadow, Glow & Outline and
  Auto Frame, the two that lacked the flag. The tests draw each filter onto such a surface
  (`render_shown`); add a new filter to that list.
- **The scene filters share a groundwork; use it, do not copy it.** Their ids are in
  `src/common/scene-filter-ids.hpp`, so Morph (`draws_nothing`, which lists the five that draw
  nothing) and the copy tools never wait for a filter's own files. A drawing scene filter Morph
  should still take apart says so with `morph_accept_drawing_filter`. `kOwnSettings` goes by the
  last `|`-separated part of a setting's name (`fit|Cam|anchor_x` is `anchor_x`), and lists
  `mode_now`, `mode_before`, `managed` and `managed_by`. A PickList's heading can be made at run
  time (`title_text`). `pick_list_on_change` stays the fuller *Change with*'s, rebuilt into it
  each time a window is built; a kind's own callback is `pick_list_on_change_for`, called after
  it. `item_transitions_owner` is asked per item. Whether a mode not showing holds an item hidden
  is `mode_holds_hidden` / `mode_settling` (`holds_hidden_register` adds a kind's answers; Link
  Visibility's and Scene Modes' are there); Show in Scenes, Standby and Scene Modes ask it. *Switch to scene* is
  `go_to_scene` (`src/common/go-to-scene.*`, with `stay_in`; Show in Scenes passes none), and its
  test procs are added by `go_to_scene_add_test_calls`. Each scene filter has a block of its own,
  between `==== scene-filters:<unit> ====` and `==== end scene-filters:<unit> ====` lines, in
  `src/plugin-main.cpp` (includes and registration), `CMakeLists.txt`, `data/locale/en-US.ini`,
  `tests/ambient-test.cpp`, `docs/USER_GUIDE.md` (and the README's Development section) and here; write only inside your own. `tests/run-tests.sh`
  stops on a locale key used twice and on a failed build.
<!-- ==== scene-filters:all-sources ==== -->
- **Every scene filter's *Sources covered* starts with *All sources*** (2026-11-17; the owner: "the
  scene filters must have an all sources option"). The saved numbers are append-only and the list
  shows *All sources* first whatever its number: Scene Transitions `cover` (0 All sources, 1 Chosen
  sources), Scene Fit `which` (0 Chosen sources, its *Fitted sources*; 1 All sources), Scene Standby
  `which` (0 Every capture, 1 Chosen sources, 2 All sources), Scene Corners `which` (0 All but the
  background, 1 Chosen sources, 2 All sources), Scene Shadow `which` (0 All sources, 1 Chosen
  sources, listed in `shadow_sources`). **No default was changed**: OBS saves no value left on its
  default, so a filter saved before reads the default, and a new default would change it. A new
  filter therefore starts where an old one was: All sources for Transitions and Shadow, Every
  capture, All but the background, and Chosen sources for Fit (fitting every source the moment the
  filter is added would move and resize the whole scene). *All sources* is the items straight in
  the scene, a group counting as one (Standby opens groups instead and covers no group or nested
  scene: a scene is never empty), never the Morph layer, a stand-in or a private source, less
  *Ignored sources* (`skip`; Transitions' `except`, Shadow's `shadow_skip`), counted afresh at each
  look so a source added later joins. Scene Fit's unlisted entries (`unlisted_sources`, the window
  and the tick both use it; counted every `kLookForSources`, 0.5 s) come after the listed ones,
  top of the scene first, with `fit_entry_defaults` and a group under *Settings for* like a listed
  one. Left out there: `skip`, a source an enabled Fit to Space or another enabled Scene Fit lists,
  everything when an earlier enabled Scene Fit of the scene has All sources (two would fight), a
  source with no size yet (until it has one), and one covering nine tenths of the canvas
  (`screen_share`) unless `fit|<name>|orig_item` names it: fitted once, it stays (the key is saved,
  so it holds over a restart; a game fitted to the screen less a 30 px gap covers 0.91 of it and
  would otherwise drop out at the next load). A source not fitted yet whose box centre lies inside
  a fitted entry's box (`pos` + bounds) waits too: its place inside that space would make the
  engine take the same space for it (what the place lies inside is not in the way) and the two
  overlapped for good; meanwhile it is an obstacle, the other makes room, and it joins once its
  place is clear. And with All sources every entry is `set_claims_firm`: in `FitEngine::solve` a
  place lying inside another fit's claim (`said_`) is first moved to the nearest point clear of
  it (the gap beyond its edge, on the screen) before `free_space` is asked. Without it a newcomer
  and the chat box in the test, each resized, ended in one shared space for good, each place
  inside the other's claim. Only an All-sources Scene Fit sets it, so Fit to Space and a Scene
  Fit on Chosen sources solve as before. A claim of a fit ranked above this one (Space priority,
  `above_`) is passed over by that step and left to `free_space`'s `firm` sides. A full-screen source is no obstacle anyway
  (`free_space` passes over what the place lies inside). A rename moves an unlisted source's
  `fit|<name>|` keys too. **Scene Modes has no All sources, on purpose**: a source in no mode is
  never touched, and a mode of every source (or of every source in no other mode) would hide the
  background, the overlays and every source added later whenever another mode came on.
<!-- ==== end scene-filters:all-sources ==== -->
<!-- ==== scene-filters:modes ==== -->
- **Scene Modes** (`stagekit_scene_modes`, `src/placement/scene-modes.*`; beta155). The owner:
  "scene modes should not have specific names built in. instead scene modes should be able to be
  made manually and customized", with templates to start from. A mode is known by an **id**
  (`m1`, `m2`, ..., from `mode_seq`; never reused, never renamed): settings `modes` (the ids in
  order), `mode|<id>|name`, `mode|<id>|type` (a string id, the Stream Deck Source type's: up to
  beta176 `game`, `window`, `art_app`, `code_editor`, `browser`, `camera`, `capture_card`,
  `display`, `phone`, `tablet`, `chat`, `music`, `alerts`, `title`, `image`, `video`, `starting`,
  `brb`, `intermission`, `ending`; since beta182 every source type of the Scene Mode key's list,
  `handheld` and the rest, in the key's order (the owner: "handheld is not an option"); ""
  Automatic; ids never change or go), `mode|<id>|go_to`, `mode|<id>|sources`;
  `mode_now` and `mode_before` (ids, written by the filter under its lock, in `kOwnSettings`).
  Hotkeys `stagekit.mode.<filter>.<id>`, `.next`, `.none` (shown with the mode's name), and the
  vendor requests `ListSceneModes`, `GetSceneMode`, `SetSceneMode` (an id, or a name) and the event
  `SceneModeChanged`, so a rename breaks no key. The rules: hides before shows in one tick; a
  source in the old and the new mode is not touched; a source in no mode never; a press is queued
  and acted on in the tick; nothing is polled (it listens to `item_visible` on its scene and on
  *Same modes in scenes*, and hides again a member of a mode not on that something else showed);
  a show is passed over when `link_visibility_holds_hidden` or another Scene Modes covering that
  scene holds it (never for a Show in Scenes switch that is off: a switch is a command); registered with `holds_hidden_register`, so Show in
  Scenes and Standby's `stands_in` ask it. At the first look after `scenes_loaded()` a scene that
  disagrees with `mode_now` is put right with a cut (and logged); presses made before are kept.
  "Mode now" in the window is a press that never changes scene; *Switch to scene* goes through
  `go_to_scene` with `stay_in` = its own scene and *Same modes in scenes*. Items inside groups are
  shown and hidden, but a group's own `item_visible` is not listened to (an inner item shown by
  hand is not put back). The window's mode groups and everything below them are taken off and
  added again in place (`rebuild`, everything after the `add_mode` button) on *Add mode* (one row
  since the review's stage 2: `template`, `new_mode`, `add_mode`), *Move up* and *Remove
  mode*; a rename only changes the heading and the *Mode now* list. A mode's PickList is nested in
  its group, and its setting has bars in it: `pick-list.cpp`'s `parse` takes the last bar
  followed by `a`/`t` and a part (`list`, `pick`, `none`, `row|n`), not the first bar. The tests
  reach the vendor requests through the `stagekit_vendor_call` and `stagekit_vendor_events` procs
  (`vendor_api_add_test_calls`); obs-websocket is not there.
  **Hide when on and Leave when shown** (beta177; the owner's two transparent markers *Column:
  Chat* and *Column: GBA* existed only for a Link Visibility *Show only one* between the
  full-screen DSLR and the GBA column; offered a per-mode rule: "option 2 please", then "showing
  DSLR switch back to the Chat mode"). `mode|<id>|hide` (a PickList): when the mode comes on (any
  press, and only on a change of mode, never at the look after loading), these sources are hidden
  in the covered scenes in `plan`, with the mode's own hides (`Work::extra`: through
  `apply_item_change` + `set_item_visible`, never locked by *Lock hidden sources*). They are not
  members: never shown again, never put back, nothing else. A mode's own sources win over its
  hide list. `mode|<id>|leave_on` (a PickList) and `mode|<id>|leave_to` ("" the mode before, as it
  comes; `none` (`kLeaveNone`), only with `allow_none`; or a mode id): `visible_cb` (not while
  loading, never for the filter's own changes, `applying_`) queues a `How::Leave` press carrying
  the mode on (`from`) and the source (`spare`) when a source of the current mode's `leave_on` is
  shown, and does not queue it for `put_back`. `act` drops it unless `from` is still the mode on;
  the change never hides `spare` (not by the new mode's hide list, not as a member of a mode not
  on) and logs that it was spared. A leave changes no scene. Both lists follow a rename; *Remove
  mode* points a `leave_to` naming it back at the mode before. Tested in `[scene modes: hide when
  on, leave when shown]` (`modes_hide_test`, at the end of the Scene Modes section; alone with
  `STAGEKIT_TEST_ONLY_MODES_HIDE`): on and off screen, a Link Visibility before and after, by
  hand, the loop case, a filter saved without the keys, the window (rebuild, rename, *The mode
  before*).
  **Placed in this mode** (2026-11-19; the owner: "my amuse component aligns with the chat box in
  chat mode, but in GBA mode, it's misaligned and not the same width as the GBA link sources"):
  `mode|<id>|place` (a PickList; need not be members), `mode|<id>|place_save` (a button: each
  listed item's own transform, first item per source per scene, in the filter's scene and *Same
  modes in scenes*, written as the object `mode|<id>|xf`: scene name -> source name -> `Xf`;
  writes settings only, no `rebuild`), `mode|<id>|place_ms` (300 as it comes, set as a default in
  `update`) and `mode|<id>|place_ease_*`. `start_places` runs on a change of mode in `act` (any
  press, after the shows and hides) and at the put-right after loading (at once); glides
  (`glides_`, by holder scene or group name and item id, never an item held) step in the tick,
  start from where the item is, replace one under way for that item, are cleared while off or
  loading; at once in a scene not showing or for a hidden item. Locked items move. At the end,
  `fit_item_placed(holder, source)`. Not own settings: they name sources, like the mode's lists.
  Renames follow (scene and source keys of `xf`); *Remove mode* erases them. **Settings for**
  (`mode_for`, a mode id; 2026-11-19, the owner: "a settings for selector, similar to scene fit"):
  only that mode's group is visible (`show_chosen_mode`, visibility only, so safe in OBS's first
  round of modified callbacks); empty or gone reads the mode on, else the first; *Add mode* and a
  template choose the new one, *Remove mode* the one before. Tested in `[scene modes: placed in
  this mode]` (`mode_place_test`, alone with `STAGEKIT_TEST_ONLY_MODE_PLACE`).
<!-- ==== end scene-filters:modes ==== -->
<!-- ==== scene-filters:transitions ==== -->
- **Scene Transitions** (`src/placement/scene-transitions.*`, `stagekit_scene_transitions`; the owner
  was promised "one place to set how every source in the scene shows and hides, instead of a
  transition setting inside each filter") writes OBS's own item transitions, **only from its tick,
  only on events** (created, switched on, settings changed, `item_add`, a covered item's
  `item_visible`, a nearest-edge item still for 0.25 s after `item_transform`), only once
  `scenes_loaded()`, and only where `item_change_matches` says the item differs: a collection
  loaded again writes nothing (a test saves and loads a scene and counts writes through the
  `stagekit_scene_transitions_writes` proc). A source just added, and a scene just met, are looked
  at only `kAddedNs` (0.1 s) later (beta: the next after 169): OBS adds a scene's items and sets each
  item's saved transitions after, so acting at once now and then wrote one it was about to load (the
  test *a scene loaded again ... is written nothing* failed about one run in five). It passes over owned items
  (`item_transitions_owned`), private sources (stand-ins, the item Morph's layer), *Ignored
  sources* (`except`; *Leave these alone* before), items an enabled Show/Hide Animation names and, unless `in_groups`, items in groups.
  Items are known by id in their scene or group (`Key`), never held. The first enabled one in a
  scene's filter list is the one used. **`kTransitionScene` ("As the scene sets") is resolved
  only in `resolve_item_change`** (`src/common/item-transition.*`), through the lookup the filter
  registers (`item_transitions_scene`); `set_item_transitions`, `apply_item_change` and
  `apply_item_change_as_owner` all go through it, so a filter that sets item transitions through
  them gets the choice for free, with a fade of the way's own duration where the scene sets
  nothing. It is the default of `item_transition_defaults` and `item_change_defaults` since
  beta155: settings left on the old default (fade) read it, which changes nothing in a scene
  without a Scene Transitions. After another filter's own choice the scene's transitions are put
  back once that change's duration + 100 ms has passed (from `item_visible`), never part-way; a
  full pass skips an item with such a wait pending. A Standby must resolve *before* it swaps a
  change for its twin (the twin, a private source, is never covered and would get the fallback).
  Never write item transitions into a generated collection: this filter writes them at the first
  load. A mode change of Scene Modes is tested here on *As the scene sets* (the scene's way in
  view, a cut out of view); pairing two captures in the item Morph on a mode change is not tested.
  **A scene being destroyed cannot be reached through a weak reference**, yet it signals every item
  it removes after its filters are gone: `filter_remove` lets go by the pointer it was given
  (`detach(parent)`), and each signal handler checks under `g_mutex` that its filter is still in
  `g_all` (`live`). Before the integration a removed scene's `item_remove` reached a freed filter
  and OBS hung at shutdown (seen in the tests). A new filter that listens to its scene's or groups'
  signals must do the same.
  **Override other filters** (`override_others`, a bool, off as it comes; beta179). The owner, with
  Link Visibility and Show in Scenes set to Morph of their own: "none of the other transitions seem
  to do anything. only morph works at all". Those filters' own choice wins for their change, and
  the scene's is only put back after; they can be set to *As the scene sets*, or this is ticked.
  Then the scene's choice (the usual one, or a listed source's own) replaces whatever was asked,
  in the one place every filter goes through: `resolve_item_change` (and so `apply_item_change`,
  `item_change_matches`) and `set_item_transitions` (`overridden` in
  `src/common/item-transition.cpp`). The lookup (`SceneLookup`) says `overrides` beside its answer;
  `covers` already leaves out private sources, the item Morph's layer, ignored and animated
  sources and, without *Sources in groups*, grouped ones; an owned item (Standby,
  `item_transitions_owner`) is never overridden. While no filter has it ticked
  (`item_transitions_scene_overrides`, a count) a change with no *As the scene sets* in it is not
  looked up at all, as before. The put-back finds the item as it should be and writes nothing.
  Scene Modes' put-right after loading is a cut through `cut_item_transitions`, which is never
  overridden. **The list's heading follows *Sources covered*** (`title_text`, `cover_changed`):
  *Sources with own settings* with All sources, *Chosen sources* with Chosen sources, each with
  its own tip; the owner, of the one tip for both: "this tooltip makes no sense." **Morph's own
  choices** (*Unpaired sources* and its transition's settings, *Morph the main image*, *Use
  visible pixels*, *Ignore shadows & outlines*, easing, *Linked sources*) were already in its
  window through the fuller *Change with*; a test now shows them there and their values on the
  items' Morph transitions. Tested in `[scene transitions: override other filters, the list's
  wording, Morph's choices]` (`scene_trans_override_test`, alone:
  `STAGEKIT_TEST_ONLY_SCENE_TRANS_OVERRIDE`).
<!-- ==== end scene-filters:transitions ==== -->
<!-- ==== scene-filters:fit ==== -->
