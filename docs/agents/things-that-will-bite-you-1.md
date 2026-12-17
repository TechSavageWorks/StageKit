# Things that will bite you (part 1 of 11)

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Things that will bite you

- **Fit behaviour is general and must work for any layout** (the owner, 2026-11-19: "b is the
  correct logic. these features need to work with any layout format in the future, and not be
  specific to mine"). Never shape a rule of Fit to Space, Scene Fit or the dock's Fit to space
  round one user's scene: a special case must be something a setting says. *Align in the space*
  (`toward`) always decides where a source lies in its space, kept at its size or resized,
  whatever lies beside it (rule B, see *Two Fit to Space filters in one scene*).

- **Shaders are only proven on OpenGL.** The tests run libobs with OpenGL. Windows uses Direct3D, which
  compiles `.effect` files when OBS loads the plugin. A build passing CI says nothing about that. Keep
  shader code to what both accept: `float(i)` casts, constant loop bounds with `break`, `SampleLevel`
  inside loops, no `inout` parameters.
- **OBS applies source settings on the next video tick.** Tests must wait a few frames after
  `obs_source_update` before rendering.
- **A disabled filter is not drawn.** Effects that animate out when switched off use `SwitchRamp`
  (`src/common/switch-ramp.*`): it re-enables the filter until the ramp ends. Reuse it; do not write a
  second copy. Blur still has its own older copy of this logic.
- **OBS finishes hiding a scene item after its `item_visible` signal returns.** Re-showing inside the
  handler leaves the item undrawn. Show/Hide Animation re-shows on the next tick instead.
- **A scene item's box is cached and can be a 1x1 placeholder.** An item never moved since it was added
  keeps that placeholder until its scene is drawn, and `obs_sceneitem_force_update_transform` only acts
  on items OBS has flagged. Call `refresh_item()` (`src/common/scene-util.hpp`) once before measuring at
  the start of an operation. Items inside groups use group coordinates: measure with `scene_box()` and
  convert with `item_space()`. **`refresh_item` makes OBS signal `item_transform` to every listener**
  (OBS's window, obs-websocket, other plugins), on the calling thread; only StageKit's own count of
  scene changes passes it over. So never call it while a scene is gone through
  (`obs_scene_enum_items`), from a tick callback (`obs_add_tick_callback`: OBS holds a lock round all
  of them) or while an item of the scene is drawn. Go by the box as it is there
  (`item_box(item, true)`, `scene_box(scene, item, true)`, `shown_of`): in a scene on screen OBS
  worked every item's place out as it drew the last frame. The item Morph does (beta199).
- **The owner's emulators run full-screen at 2560x1440 with black bars**; their old scenes differ only
  by crop (320 px a side for 4:3, 343 for SNES, 150 for GBA) inside one shared 1754.5x1268.5 box at
  30.5, 85.5. Auto Frame's automatic trim exists for this. It reads back a thin copy of the capture
  every 0.4 s, one direction at a time; keep that cost in mind before adding more readbacks.
- **Black bars and black game backgrounds look identical.** Auto Frame's automatic trim only trims more
  when the picture is seen to end in a straight line, the same distance in from both sides, and what is
  left is exactly a known console shape (`is_picture_shape`). Do not loosen that to a brightness-only
  or shape-only rule, and do not drop the held shape (`held_ratio_`) on a resolution change: the
  owner wants no resize when a window goes full-screen at the same shape. A shape is held only once
  the picture has been seen to fit it (`Bars::confirmed`); one taken from a black screen put a square
  crop on a widescreen game. A first sight may also be believed without straight edges when the
  picture *fits the capture* (`fitted`: both ends reached one way, the same distance in from both ends
  the other way, a real shape): the owner's dark modern games gave no straight edge for a long time.
  A shape a program has held is remembered (`learned`) and is where that program starts next time; it
  is a starting point like the built-in ones, never an order. Background: the owner hit
  it with Snes9x (Aladdin's title screen) and the picture resized repeatedly. The owner wants no manual steps when switching games; program rules and Picture
  Shape keys are the fallbacks.
- **Auto Frame measurement feedback is the measured image, not a saved or guessed ratio.** The owner
  asked for the result beside Measure the bars now and for Program or window and Its aspect ratio
  to fill from the actual capture. Prefer Automatic Window Switcher's shown window, then the
  capture's hooked window; a get_hooked reply saying false must not fall back to an old configured
  target. Prefer its title so two windows sharing one executable can have separate rules. Keep
  manual draft edits during automatic updates; filling the fields alone must not save. The rule
  editor stays available when explicit measurement changes trimming to Manual.
  Stream Deck's Measure Bars, Remember Aspect Ratio and Measure and Remember target an exact
  Auto Frame filter. The combined operation measures and saves inside that native filter for one
  capture generation; never implement it as a client-side Measure followed by Remember. Request
  IDs are unique across filter instances. Reject changed captures, failed or superseded requests
  and timeouts without saving an old result. The native command has a four-second limit, and the
  companion's five-second limit must also cover each awaited WebSocket reply. A polling-loop
  deadline alone cannot stop a reply that never arrives. Keep the existing thin readbacks and
  conservative bar detection. The frontend fixture uses actual OBS filter controls and vendor
  requests; its synthetic capture metadata changes immediately because OBS defers settings
  updates to the video tick. Internal last_w_ resets when a rule changes are not real image
  resizes: preserve the measured result when its actual source dimensions still match. Decoded
  fallback titles must also be included in rule matching, and saved names must stop at every
  delimiter accepted by the existing rules parser. OBS 32.2.2 closes the previous Filters dialog
  when opening another; frontend tests must not assume two such dialogs remain open.
- **Every list the user builds is a `PickList`** (`src/common/pick-list.*`): choose to add, one row per
  entry, each with its own remove button. The owner asked for one consistent control; do not add OBS's
  editable list or a comma-separated text box for a new list.
- **Long control labels push every control to the right** in OBS's filter window, which the owner
  rejected. Keep a label under about 26 characters and put the rest in a tooltip
  (`set_tip`, below).
- **Every tooltip goes through `set_tip`** (`src/common/tooltip.hpp`, beta182), never
  `obs_property_set_long_description` itself: OBS shows a long description as one line as wide as
  its text, and the owner found "all tooltips in the plugin are hard to read because they are just
  one really long line of text". `wrap_tip` breaks it at spaces to `kTipWidth` (64) characters,
  counted in UTF-8 characters, keeping the breaks already in it and never splitting a word. Tested
  in `[tooltips: ...]` (`tooltips_test`, run by `tests/run-tests.sh` as a run of its own with `STAGEKIT_TEST_ONLY_TOOLTIPS`), which also opens
  every StageKit kind's window (filters, sources, transitions, with their modified callbacks run
  once) and fails on a line over the limit. Stream Deck pages are left alone: a browser wraps a
  `title` tooltip itself.
- **A program can be named by part of its window's title wherever it is named by file.** The owner
  runs Dolphin (4:3) and PrimeHack, a build of it with the same `Dolphin.exe` (16:9): "some
  applications i have are the same exe name but they are different versions and need different
  rules". Auto Frame's saved shapes are looked for in the file name and the title, and the longest
  name that fits wins (`said`); its *Program or window* list offers the open windows' titles.
  Show Source in Use gives each of several captures of one program the window whose title starts
  most like the title the capture was aimed at (`is_for`). Auto Capture's two lists match the title
  too. Program Trigger had a title box already. What Auto Frame *learns* by itself is still kept by
  file name only; a saved shape for the title is how the two are told apart.
- **Built-in emulator shapes are a starting guess, never an order.** The owner's Snes9x shows 8:7; the
  first table said 64:49 and cropped the picture. `kKnownPrograms` only seeds the held shape; what is
  seen on screen corrects it. Only a shape the owner saved, or an Aspect Ratio Preset, is obeyed blindly.
- **The StageKit dock is five tabs** (`stagekitTabs`: Place, Arrange, Copy, Effects, and since
  beta152 a fifth tab (*Standby & Ambient* since beta153, the owner's choice of name; *Background* in beta152), which was the separate StageKit Background dock; the owner: "id like the
  stagekit Background dock to be added to the primary stagekit dock as a new tab") under the
  *Scene* and *Item* rows, with the status line below them. It was one column 1,460 px tall; the
  owner called it "ugly and messy" and asked for it "organized, and made visually appealing".
  A new control goes on the tab its job belongs to, not in a new box at the bottom. The line-up and
  order tools are drawings alone (`icon_only`, name and use in the tooltip; the line-up tools a block three across and four down since beta132, with *How the tools measure* beside it, as the owner laid it out: "align left to align right on top, then align top to align bottom under that row ... then how tools measure can fit to the right") and the
  Place arrows a block of 40 px squares with the tab's tick boxes beside them: the owner asked for
  "just icons with tooltips, making space for more functions" and found the three-dot update menu
  unreadable, so that became the word *Updates*; since beta132 it is not in the dock at all: the
  update notice (`updateBar`) is the dock's first row, shown only while a newer version is there,
  and the menu (`updateMenu`: version, check now, the two settings, *Update to … now*) hangs under
  *StageKit* in OBS's Tools menu (`obs_frontend_add_tools_menu_qaction`). The owner: "I need the
  updater to appear at the top, and only when there is an available update. otherwise it should be
  contained in the tools menu". A check asked for there answers in a message box when there is
  nothing newer. The four order tools are a block two by two (the two upward ones on top), each with a drawing of its own since beta137: an arrow to a line for all the way, an arrow past one sheet for one step; as two overlapping sheets the owner found them "too similar. they need to be completely distinguishable". A test fails if two of them are alike. The copy tools keep their words. The
  drawings (`tool_icon`) are in the theme's own text colour; no stylesheet is
  set, so OBS's themes keep styling it. Widgets on a tab that is not showing have no geometry: a
  test that measures positions must switch to that tab first.
- **StageKit keeps OBS's window layout** (`src/dock/window-layout.*`, beta138): `QMainWindow`'s
  `saveState` as base64 in `window-layout.json` in the module's config folder, with *Restore it
  when OBS starts* (`at_start`, on) and *Save it when OBS closes* (`at_exit`, off), all in the
  Tools menu's StageKit entry. It is brought back `kAfterLoadingMs` (1.5 s) after
  `OBS_FRONTEND_EVENT_FINISHED_LOADING` and after every `SCENE_COLLECTION_CHANGED`
  (`window_layout_restores_after`, beta149: OBS puts a collection's docks up again, and the owner
  found the layout "doesn't automatically restore after saving and switching to another
  collection"), and saved at `SCRIPTING_SHUTDOWN`, before OBS takes its
  window apart. The owner had dock-layout plugins and still lost the layout at every start: "I'd
  like stagekit to also have a tool to store my OBS dock and layout, and also auto load it at
  startup". **Why OBS lost their layout was not found**; this restores it afterwards whatever the
  cause. Only the docks' state is kept, not the main window's size and place, which OBS restores
  itself. **Docks that come up late are followed** (`LateDocks`, `window_layout_follow_late_docks`,
  beta259): Qt places a dock that does not exist yet nowhere, and the Stream Information dock
  (added once a service has signed in), Quick Access, Views and Timer docks could come up after
  the 1.5 s restore, so OBS put them where it puts a new dock (the owner: "my dock layout is not
  restoring at startup. I have to manually restore"). For `kLateDocksMs` (30 s) after each
  restore, a `QDockWidget` added to the main window brings the whole layout back once docks stop
  coming for `kLateSettleMs` (0.4 s), never while a mouse button is down. A dock the saved layout
  does not know stays where it was put. Tested in `[window layout: docks added late]`
  (`STAGEKIT_TEST_ONLY_WINDOW_LATE`, proc `stagekit_window_layout_late`). Not seen on Windows.
  **Save when OBS closes saves on the main window's Close event** (`CloseWatch`, installed at
  `FINISHED_LOADING`, beta264), never at `SCRIPTING_SHUTDOWN`: OBS sends that after it has saved its
  own DockState and taken its browser and service docks down, so the docks beside them had their
  room (the owner's file had the StageKit dock's group at position 0, the whole 1090 px column), and
  that collapsed layout was put back over OBS's correct one 1.5 s after every start and again for
  each late dock (the owner: "the stagekit dock keeps resizing after obs loads and ignores the
  stored window layout"). Every save writes `format` 2; the automatic restores
  (`window_layout_restore_auto`) refuse a file without it whose `at_exit` is on (written at
  shutdown by beta263 or earlier) and log it once; the menu's restore still takes it. Tested in
  `[window layout: saved as OBS closes, before its docks go]` (`STAGEKIT_TEST_ONLY_WINDOW_CLOSE`).
- **The dock carries no explanatory paragraphs.** The owner wants it clean: controls and short labels
  only. Put explanations in tooltips and the README.
- **The dock has no picture of the scene.** One was built (drag, wheel, zoom cross) and the owner
  rejected it: they select items in OBS's own preview, and the dock must act on that selection. The
  wheel-zoom they asked for belongs to the start image thumbnail and changes only that thumbnail in
  the dock: never an item, never the background in the scene.
- **The arrange tools measure what is drawn, not the box** (`src/dock/arrange.*`). They draw the
  item's source small and read it back to find the non-transparent part. That happens once per button
  press or drop, never per frame; keep it that way. OBS's own drag-snapping cannot be hooked, so "snap
  when I let go" watches the selected items and corrects after the mouse button is up.
- **The preview's right-click menu is not an OBS API.** `PreviewMenu` in `src/dock/stagekit-dock.cpp`
  watches for a context-menu event on the widget named `preview` and adds to the next menu that opens.
  If OBS renames that widget the menu entry silently disappears; the hotkeys and the dock still work.
- **Guides are child windows inside OBS's preview.** `src/dock/preview-guides.*` puts one thin,
  opaque native child window (`LineWindow`, `WA_NativeWindow`, parent: the widget named `preview`)
  per line, and repeats OBS's own sums (`preview_map`: a 10 px edge, then the canvas as large as fits)
  to find the canvas in it. That only holds for *Scale to Window*. Every design with windows *over*
  the preview failed on the owner's Windows machine: one see-through window (beta46 to beta49), then
  one separate tool window per line (beta50 to beta54), which the dock reported as on and the owner
  never saw. Do not go back to top-level windows. The mouse button is also read from Windows itself.
  Guides are off by default and lines are only shown while one is up; switching guides on flashes a
  frame round the canvas. Items are measured once when a drag starts, never while it goes on. The
  owner had OBS crash while moving items with guides and snap on, and not with both off (beta53).
  OBS names four widgets `preview` (the main one, and one each in the Filters, Properties and
  Interact windows); the main one is picked by its class, `OBSBasicPreview`. Child windows inside the
  preview attached to the wrong one were not seen (beta55); attached to the right one the owner saw
  them (beta56). `guides_report()` says what the guides did, for a log line or a message if they
  stop showing.
- **The order items are selected in comes from OBS's own `item_select` signals**
  (`track_selection_order` in `src/dock/arrange-tools.cpp`), on every scene and group. It used to be
  learned by polling one scene, which forgot it whenever the dock's *Scene* list showed another scene,
  so "last selected" became the top-most item. The dock's Arrange tools act on the scene being
  edited (`arrange_scene()`), not on the dock's *Scene* list, unless nothing is selected there.
- **Ignore shadows & outlines measures the source's own pixels** (`measure_item`): the source drawn
  with none of its filters (`render_bare`), placed where the Shadow, Glow & Outline room puts it, and
  then only where something is also drawn with the filters on, so what a filter takes away (a mask,
  trimmed edges) does not count. The owner asked for that: anything a filter draws (a Corners & Edges
  border, say) is left out. Draw bare with `render_bare`, never `obs_source_default_render`: that one
  is only right for plain sources, not for one that draws itself (a browser, a nested scene). A
  source that plays video frames (`OBS_SOURCE_ASYNC`: a camera, a video) is never drawn bare: the
  owner had crashes in exactly the versions that did (beta53 to beta55), cause unproven. When the
  filters change the size by more than that room (an Auto Frame) it falls back to what the first
  shadow draws from (`shadow_free`), then to cutting the room off the edges. Never cut the room off
  the edges first: a widget's picture often stops short of its own edges. Unticked, a shadow sized in
  screen pixels keeps its size while the item is resized, and `match_size` allows for that.
- **Measuring draws on OBS's drawing thread and never waits long for it** (`on_drawing_thread` in
  `src/dock/arrange.cpp`). Up to beta53 it drew sources from the window's thread while OBS drew them
  for the picture. Beta54 to beta56 handed the work to the drawing thread and waited without limit;
  the owner's OBS then froze for good while dragging with guides on (no crash file: a deadlock). Now
  the wait is `kPatienceMs`; after that the caller goes by boxes (a slide says *OBS was busy*) and the
  work, which holds its own references (`Held`), finishes later by itself. Never wait without a limit
  on another OBS thread from the window's thread, and never capture a caller's locals by reference
  in work handed over this way.
- **Everything that runs on a timer stops when OBS closes.** `register_dock` listens for
  `OBS_FRONTEND_EVENT_SCRIPTING_SHUTDOWN` (sent before OBS clears its scenes) and `EXIT`, calls
  `measuring_stop()`, deletes the guides and removes the preview menu's event filter; the docks'
  timers check `measuring_stopped()`. Before beta58 they all kept asking OBS about scenes and
  measuring while OBS took the scenes apart, and the owner's OBS often froze on close. Anything new
  that polls or listens for the whole session must stop there too.
- **A smoothed edge's faint last row of pixels is not picture** (`measure_drawn`): where every pixel
  in the outermost row or column is under half the one inside it, the picture ends one pixel further
  in. Counting it left a line of background along the screen's edge at an edge distance of 0.
- **Groups are items like any other.** A selected group is the dock's item and is moved, slid and
  copied by *Copy transform to all scenes* as one thing; only when the group itself is not selected do the
  tools look at what is selected inside it. Do not skip groups in a new tool.
- **Each filter has its own measuring options; the dock's are the dock's.** First every placing
  tool followed the dock's Arrange options (`as_arranged`; the owner: "i need the tools to respect
  all the settings"). Then, on beta70: "those options should only apply to the actively edited items
  ... the filters needs their own separate toggles". So Move Source, Move Scene Item and Fit to Space each have
  *Use visible pixels* and *Ignore shadows & outlines* (`visible_pixels`, `no_shadows`, both on by
  default; an old `as_arranged` unticked reads as boxes). The dock writes its own two options into
  the Move Source filters it drives. A new filter that places or sizes items gets the same two tick
  boxes; a new dock tool uses `arrange_options().how`.
- **A brought-along item flips round the leader's picture** (`plan()` in `src/placement/place-item.cpp`),
  measured without shadows, not round the leader's box: round the box, the camera's shadow added its
  width to the gap after a flip (the owner's screenshots, beta51).
- **Copy transform to all scenes** (first called *Same in every scene*, which the owner found
  ambiguous; `copy_to_every_scene` in `src/dock/arrange.*`, action `same_everywhere`) copies an item's transform
  to every copy of its source in the other scenes, converting position, scale and bounds through each
  copy's group (`item_space`), skipping locked copies and groups listed as scenes.
  *Copy transform to chosen scenes* (`same_chosen`) does the same for the scenes named in
  `ArrangeOptions::copy_scenes` only, a list built in the dock the PickList way (choose to add, a
  row each with a remove button) and saved with the collection. Both go to the sources named in
  `ArrangeOptions::copy_sources` instead when that list is not empty (the owner: "when not
  specifically set, it only applies to the same source in other scenes"); the transform is copied as
  it is, like OBS's Paste Transform, so a source of another size ends up another size. Name a tool for what it does, verb
  first; the owner asked for labels that say what happens.
- **The copy tools hand a copy over to its Fit to Space** (`fit_item_placed` in
  `src/placement/fit-item.*`, called from `copy_to_every_scene`): the filter takes the item where
  it was put (its space is looked for there, and a kept size is read from it) and does not put it
  back. Before, a copy in a scene with a Fit to Space was reverted at once, above all in scenes not
  on screen, where the filter only repeats its last placing; the owner found the copy tools worked
  only on copies "unlocked and selected manually in each affected scene". Anything else that places
  an item on purpose across scenes should call it too. *Also change locked copies* (`copy_locked`,
  off as it comes) lets both copy tools change locked copies, which stay locked.
- **Snap on release and the resize limit glide into place** (`step_glides` in
  `src/dock/stagekit-dock.cpp`): the correction is worked out at once (and that is what Undo holds),
  the item is put back where it was let go and travels from there over the dock's glide time and
  curve. Taking hold of an item again ends its glide where it is. The owner: "snap and resize should
  glide if able".
- **Stop resizing at edges acts on release** (`limit_resize` in `src/dock/arrange.*`, called from the
  dock's `watch_for_drop`). OBS's own resize drag cannot be hooked, and correcting an item while the
  mouse still holds it fights OBS's next mouse move, so the item is pulled back when the button is
  let go, like snap on release. Only sides that were pulled outward are limited, only by things that
  were ahead of them when the drag began, and an item that was only moved is left to snapping. The
  owner asked for the limit to hold *while* dragging; this is the nearest that works, and they were
  told so.
- **What shows of the fitted item is worked out from the side it is kept towards** (beta147,
  `obs_sceneitem_get_bounds_alignment` in Fit to Space's own-cut look). Taken for centred, a squarer
  window kept towards the left was seen as cut off on its right and was fitted to a space of
  another size. This also changes existing filters with *Align in the space* on a side and *Use
  visible pixels* (the owner's Window-Component filter is one).
- **With "Use visible pixels", an item that draws nothing is not there** (`measure_item_now`'s
  `nothing`). It is no obstacle to a slide or a resize and gives no line to snap to or guide to
  show. The owner's music widget shows nothing between songs and still stopped a resized window
  455 px short. Its box is still what a tool gets when asked to move that very item.
- **Arrange options are global** (`arrange_options()`), saved with the scene collection. The dock's
  controls only show and set them. Add a new tool to `ArrangeAction` and `kInfo` and it appears in the
  dock, the menu and the hotkeys at once.
- **Fit to space is a one-press arrange tool, not a filter** (`fit_to_space` in `src/dock/arrange.*`,
  `ArrangeAction::FitSpace`, `fit_space`; 2026-11-18, beta196). The owner: "i'd like a new arrange
  or place option to "fit" an object to the available space respecting existing rules like margins
  and gaps and use visible pixels, etc. I'd also like a shortcut button in the relevant tab to edit
  transform of the selected source." It uses Fit to Space's own `fit::FitScan` and
  `fit::free_space`. A selected source's own fit supplies its alignment, gap and measuring rules
  even while disabled. Without an entry, use the dock's Edge distance and measuring options and
  centre the image. The dock glides the result (`set_arrange_glide`,
  `glide_back`, owned by one dock: `set_arrange_glide(nullptr, this)` clears only its own), the
  hotkey path too while a dock is there. **An item is handed to its Fit to Space when its glide
  ends** (`ArrangeOutcome::placed`, `Glide::hand_over`; at once when nothing glides), never
  before: the filter reads the item's place and kept size when told, and told at the start it read
  the old, small place the glide starts from. **An item with a Shadow, Glow & Outline in screen pixels
  does not glide**: the shadow moves it as its room changes, by the size at the moment it looks,
  so a glide in between left the picture off its place (8 px in the test); a glide still adds what
  moved the item between two steps (`Glide::last`). With such a shadow counted (by boxes always,
  by visible pixels unless ignored) the place is set by the picture's, which the shadow keeps
  where it is when its room shrinks back a tick later. A *maximum size only* box has
  its scale changed with it. It sits on the Place tab with *Edit
  transform* (`editTransform`, OBS's `actionEditTransform` triggered, switched on for the press:
  OBS switches it off while its Edit menu last opened with nothing selected; the dock's item is
  selected alone first; off with a tooltip when the action is not found). Tested in `[dock: fit to space ...]` (`STAGEKIT_TEST_ONLY_FIT_TOOL`).
  **Protect other images during a dock fit.** The owner reported that a hidden mode, standby twins
  and invisible captures left large empty strips beside the game. Read the visible image on the
  graphics thread. Timed-out measurement jobs own their inputs and may only return measurements.
  Surface the timeout in the dock and stop before changing that item. Exclude private sources,
  all twins, the Morph layer and hidden items during collection. A recently hidden fit's last
  image may be reserved for two seconds unless a mode holds it hidden.
  An automatic fit takes what another fit places by that fit's claim without looking at it
  (beta200; see *Nothing is read back while a size changes*), so a capture with no image yet
  and a widget with nothing to show keep their room. A dock press requires a drawn image.
  Fitted obstacles use their published image claim. In `spaces_kept`, predict the neighboring
  image with `space_from` and `claim_from` and compare its position and size within 0.5 px (and,
  for a fit that resizes beside a kept-size one, what that one holds where it is put,
  `MovedBox::keeps`/`held`). A change of unused room alone is allowed. A home still being found
  is evaluated as it will settle. Round a shadow sized in screen pixels the item maps as its image
  (`MovedBox::keeps_outside`: what another fit sees of it outside the image keeps its size). An
  item the fit did not see when it worked its space out (`SpaceInputs::visible`: hidden then)
  makes the check **unknown**: it is left as it is (`Arrange.FitSpace.Unknown`). When one would
  change, the item is kept smaller: twenty sizes from the full result down to its size now (to
  half the full result when that is no larger). With an entry, every candidate uses its alignment.
  Without one the tool can try other positions. The status line names the affected source
  (`FitToSpaceNote`, `Arrange.FitSpace.Smaller` / `.Left`), also when the fitted spaces leave no
  room at all. **An item with a fit of its own**: one that is switched on and resizes it is
  told to fit it now (`fit_item_refit`, `Arrange.FitSpace.Refit`: "Fitted by %1."; see *Fit to
  space on a source its own fit resizes*; `Arrange.FitSpace.OwnFit` is said only when no fit
  could be told); one switched on that keeps it at its size in the whole scene or an area of its
  own puts it straight back, so it is left to it and said (`Arrange.FitSpace.OwnArea`); one that
  keeps its size in the free space and whose space is smaller than it is never made smaller, and
  said (`Arrange.FitSpace.KeepsSize`); one that keeps its size is put where that fit will put
  it once handed over (its
  anchor the new box's centre, the kept size scaled, with a home its home where it is put, as
  `FitEngine::placed` takes it, also when its home did not match the item before
  (`SpaceInputs::takes_home`: a window of another shape): `handed_over`; `fit::claim_from`, the
  code `publish_claim` itself calls), taken only when that fit then finds the same space round it
  and the result stays in the tool's space, and the other fits are checked against that claim,
  and against that home where it is put (`MovedBox::home`, `home_after`), not against the claim:
  a copy that does not keep the gap where it lands leaves its home for a claim elsewhere. **An
  item in a group a fit looks after is left as it is** (the group would change and be fitted
  again). Items already changed in the press are in the way where they now are. With *In every
  scene* each copy is checked in its own scene (`copy_keeps_fits`, `copy_to_every_scene`'s
  `allow`): a scene where it would change a fit (the copy's own fit taking it where it would) is
  left out, not shrunk there (the copies stay the item's transform), and named
  (`ArrangeOutcome::not_copied`); so is one with a shown fit not worked out yet, its scene not
  shown since OBS started (`not_known`, `Arrange.FitSpace.NotKnown`). Measured once per press;
  each try only works spaces out again. The global proc `stagekit_test_fit_predicts` (tests)
  says, per fit of a scene, whether what `held_spaces` gives, worked out again, is the claim the
  fit makes now, and whether it is at home. Items with no fit are obstacles by what shows, as
  before, and are never changed anyway. Its space is looked for round the item's middle and,
  when that lies on something in its way, round 25 points of what shows of it, the biggest
  picture taken (`best_space`, beta200: just off the sides of what covered its middle the
  space was often a sliver). What a press that found OBS busy had begun to look at is kept for
  the next press on that scene, five seconds at the most (`Begun`), so a large scene is not too
  much for every press alike. `fit_tool_test` cases 16 and 17 (beta200) recreate the owner's
  layout scene of 2026-11-19 with generic names (a game, a column of a letterboxed window, a
  capture card and a kept-size letterboxed window, the other layout's group and camera hidden
  by a mode, a stand-in that shows, two widgets that show nothing): with the Scene Fit off no
  column source shrinks and the game fills the room left of the column; with it on the game
  fills, the kept-size window keeps its size at the bottom right, and off and on again over
  that layout nothing moves; and an item grows into a fitted strip's spare room.
