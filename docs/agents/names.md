# Names

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Names

The owner asked for names "to make more sense" and approved a table (2026-11-14, beta87). What a
user sees changed; ids, settings, folders and code names did not. Old name, then the name shown:
Ramp Blur: Blur. Ramp Zoom: Zoom. Send To: Move Source. Place Item: Move Scene Item. Layout: Apply
Layout. Fit Item: Fit to Space. Visibility Link: Link Visibility.
Picture Shape key: Aspect Ratio Preset. Stream Deck keys: Picture shape: Set Aspect Ratio. Hook
capture: Capture Front Window. Window switch: Next Manual Capture. Dock switch: Dock Option. Slide
to next edge: Slide to Edge. Blur everything: Blur All. A key's press is *On press*: *Toggle*,
*Switch on*, *Switch off*. The handoff's history and the code still use the old names; a filter
already on a source keeps the name it was given.

A second table, in OBS's own terms, was put to the owner and taken whole (2026-11-15, beta119: "use
all the recommended names you proposed"). **The rest of this file still uses the names from before
it.** Then and now: Capture App in Use: Automatic Window Switcher. Show Source in Use (first Follow
Active App): Automatic Source Switcher. Apps to capture: Windows to switch between. Follow the app
in use: Switch to the active window. Apps you switch to / Captures you switch to: Manual windows /
Manual sources. Switch to the next of these: Switch to next manual window. Back to following the
apps: Return to automatic. Keep the others ready: Keep other windows captured (Keep other sources
ready in the scene filter). Change with / Lasting, in every filter: Transition / Duration; Show
with / Hide with: Show transition / Hide transition. Hiding and showing it: Show/Hide transition.
Stream Deck keys: Next Manual Capture: Manual Window / Source. Capture Front Window: Capture Active
Window.

A third table, for control labels, was approved on 2026-11-15 (beta124) with two changes of the
owner's: *picture* becomes *image* and *item* becomes *source*, "to align with more
professional/technically accurate verbiage for OBS", and "the verbiage should be concise". Then
and now: Items never in the way: Ignored sources. Fit it in: Fit area. The free space around it:
Free space around source. Gap to edges and items: Gap. Glide to a new space over: Move duration.
Resize it to fit: Resize to fit. Keep it towards: Align in the space. Same place in these scenes:
Sync position to scenes. Tolerance: Size tolerance. Bring along: Linked source. Send it to:
Destination. Travel time: Duration. Comes in from / Time to come in / Time to leave: Direction /
Show duration / Hide duration. Ramp style / Ramp in time / Ramp out time: Blur transition /
Blur-in duration / Blur-out duration. Zoom in time / Zoom out time: Zoom-in duration / Zoom-out
duration. Blend in live capture: Live capture. Live capture amount: Live capture opacity. Bloom
from brightness: Bloom threshold. Picture shape: Aspect ratio. Saved shapes: Saved aspect
ratios. Hold a shape for: Keep aspect ratio for. Made from: Colour source (its *The picture
itself*: The image itself). Sizes as they look on screen: Sizes in screen pixels. Standby
Picture's Show or hide the picture now: Cover the capture now; To the capture / Back to the
picture: Duration: image to capture / capture to image; Picture keeps its shape: Keep image's
aspect ratio; Size glides too: Animate the size change. Window switcher's Hide to the Standby
Picture: Hide shows Standby Picture; Hide or show it now: Hide/show capture now. Dock: Send to:
Move to; When I let go of an item: On drop. Names of filters and keys were not part of it.

A fourth, at the owner's word (2026-11-16, beta135): "I would like Start image change throughout
the plugin and settings as Standby Image", and then "rename everything with the word picture to
image as previously requested". So *Start image* is shown as *Standby image*, and the word
*picture* is *image* in every string a user reads: `data/locale/en-US.ini` (values, never keys),
the README, and the Stream Deck plugin's wording (the *Image* list on every key, the *Standby
Image* key). That includes filter names: Standby Picture is shown as *Standby Image (StageKit)*.
Ids (`stagekit_standby`, `stagekit_start_image`, `SetPictureShape`), settings, pack file names and
the code are unchanged, and **the rest of this file still says picture and start image**. Write
*image* in any new string.

A fifth, at the owner's word (2026-11-18, beta182): "I want all scene filters in the plugin
referred to as scene filters, and likewise for source filters so they are easily distinguishable in
the list", in the form they chose, *Scene Filter: Fit to Space (StageKit)* and *Source Filter: Blur
(StageKit)*. Every StageKit filter's `*.Name` in `data/locale/en-US.ini` says one or the other
(values only; keys and ids unchanged). Scene filters: Move Scene Item, Show/Hide Animation, Match
Item, Link Visibility, Apply Layout, Fit to Space, Automatic Source Switcher, Scene Modes, Scene
Transitions, Scene Fit, Scene Standby, Scene Corners, Scene Shadow, Scene Blur. Source filters:
Blur, Zoom, Shadow, Glow & Outline, Corners & Edges, Auto Frame, Aspect Ratio Preset, Auto Capture,
Program Trigger (a scene is a source too), Automatic Window Switcher, Standby Image, Move Source,
Show in Scenes. Sources (Ambient Background, Cropped View, Standby Image) and transitions (Morph,
Fade and Zoom, Make Room) are not filters and keep their names. A filter already on a source keeps
the name it was given; the dock still names what it adds without the prefix (`add_effect`), and
the Stream Deck plugin knows a kind's own name now and before (`isOwnName`, `OLD_NAMES` in
`streamdeck/src/kinds.ts`). The rest of this file names filters without the prefix.

A sixth, stage 1 of the whole-plugin review (2026-11-19; the owner, of the proposal: "make it so with
all your recommendations"; beta259). Words only: values in `data/locale/en-US.ini` and the README; no
key, id, setting or saved number changed, and **the rest of this file still uses the names from before
it**. The Stream Deck plugin's share waits for the review's stage 4. Then and now: *item* in every
label and tooltip: *source* (Item to move: Source to move; the dock's Item: Source; Items to show:
Sources to show; Linked items: Sources; These items: These sources; Only these items: Only these
sources; What is set on each item: Keep each source's own; filter names keep *Item*). Match Item's
Item in this scene / Line it up with: scene / item: Source / Line up with scene / Line up with
source. Edge distance (Move Source, Move Scene Item, the dock): Gap; Resize limit: Resize gap.
A saved spot / A spot on the screen: Saved position / Screen position; Save its current spot: Save
current position. Bring-along items too: Move's linked sources too. Corners & Edges' Outline (and
its width, colour, opacity): Border, also in Scene Corners; Sizes as seen on screen: Sizes in screen
pixels. Blur's Zoom (radial): Radial (zoom blur); Zoom centre X / Y and Zoom's Zoom in on: Centre X /
Centre Y. Auto Frame's Aspect ratio (the stretch): Display shape; its leftover *shape* words: *aspect
ratio* (4. Aspect ratio for each program, Start from usual ratios, Forget ratios seen before, Its
aspect ratio, Remember this ratio); Aspect Ratio Preset's Image is / Custom shape: Aspect ratio /
Custom ratio. Cover the capture now: Cover the source now. The Window Switcher's Transition /
Duration for a change of window: Switch transition / Switch duration (its hide keeps Transition /
Duration). In the Show/Hide transition group the two Durations: Show duration / Hide duration; All
sources (the usual): All sources. Morph's Other items: Unpaired: scene change; Unpaired sources:
Unpaired: show or hide; Unpaired: its settings: Unpaired transition; in that list Morph's own Fade /
Fade and zoom / Slide off the nearest edge: Morph: fade / Morph: fade and zoom / Morph: slide off
nearest edge; Make room's Nearest edge away from the morph: Away from the morph. Scene Fit's own
Ignored sources: Never fitted (Fit to Space's keeps the name); Sync to scenes: Sync position to
scenes; Settings / Each source its own / Same for all sources: Settings are / Each source's own /
Shared by all sources. Scene Blur's Sources to blur / Blur these: Sources covered / Chosen sources.
Cropped View's Show / Whatever is drawn / A square: Source / Visible pixels / 1:1 (square). Ambient
Background's Blur / Mosaic size: Blur strength / Cell size. Show in Scenes' empty Switch to scene:
Stay in this scene; (nothing) and (No mode): (none) and (no mode). The dock's Scene list's first
entry: (the scene being edited); its arrange tools are named as their hotkeys (Align left, Space out
across). Tools menu: Check for updates when OBS starts, Restore layout when a collection loads, Save
layout when OBS closes. **Hotkey descriptions follow one pattern**, "StageKit: <filter's name>:
<what it does>" (toggle, switch on, switch off, move, apply layout, set aspect ratio, cover or
uncover, switch to <mode>; Blur All: "StageKit: Blur All: toggle"); the hotkeys' ids, which the
Stream Deck plugin and saved bindings go by, are unchanged, and the global arrange hotkeys keep
"StageKit: <tool>" (the preview menu reads the text after the first ": "). A tooltip on a transition
list starts with *As the scene sets*.

Stage 2 of the review (beta259; windows only, no key, id, default or saved number changed): every
filter window ends with **one line of help** (`add_help_line` in `src/common/tooltip.hpp`, a word-wrapped
info line named `help`; Scene Fit's is its first line, because its sources' groups are added under
everything while the window is open), and a scene filter on a group starts with
`add_on_group_warning`. Controls made in a loop or elsewhere get tooltips by name with
`set_tips_where_missing`. A scene filter's window runs: applies to, *Sources covered*, lists, look,
timing, transition, buttons; a button that acts at once is last in its window or group; the fuller
*Show/Hide transition* group is last but the help, and **Morph's link controls are inside it**
(made again by `build` each time, so `show_links` and `obs_properties_get` find them there).
`add_own` copies a transition's controls from inside its groups too (Morph's own window has
headings now), never from `|alist`/`|tlist`, `unpaired|g`, `rule_group` or `links_group`. Groups
added hold no setting and are named so no setting key can clash: Fit to Space's are the prefix +
`g_where`, `g_size`, `g_share`, `g_measure`, `g_move` (`fit_add_controls`); a checkable group's name
is its bool's key (Scene Standby's `when_empty`). The lists StageKit draws its own transitions in
show Fade, Morph, Fade and zoom, Cut, slides, wipes, mapped to each filter's saved numbers.

The trial scenes were renamed at the owner's word (2026-11-17, beta154: "Full capture should be
called Live / Holding should be called standby / Component should be called Chat Live"):
Full-Capture-Scene is *Live*, Component-Capture-Scene *Chat Live*, Holding-Scene *Standby*. Those
are scene names the three merge scripts write, not ids; the scripts refuse a collection that still
has the old names.
