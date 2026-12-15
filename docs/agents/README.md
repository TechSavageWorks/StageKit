# Agent rules index

The detailed rules that used to live in [`AGENTS.md`](../../AGENTS.md), moved word for word on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole (at most 16,000 characters). Nothing was deleted and these rules still apply. Before you change a feature, search this folder for the feature, file or function you are touching and read what it says.

## Adding a rule

Give a new rule the next free number (rule 1 if `rules/` does not exist yet), put its full text in `rules/` (ten rules per file: `001-010.md`, `011-020.md` ..., each rule headed by `<a id="rule-N"></a>` and `## Rule N: <title>`) and add its line under "Numbered rules" below, in the same pull request. Numbers never change or get reused. To change a moved section, edit its file here. Add a short line to `AGENTS.md` only when every change needs the rule; CI fails when `AGENTS.md` grows past 16,000 characters (`docs/REPOSITORY_STANDARDS.md` section 5).

## Sections still in AGENTS.md

- [Standing release rules](../../AGENTS.md#standing-release-rules)
- [What StageKit is not](../../AGENTS.md#what-stagekit-is-not)
- [Build and test](../../AGENTS.md#build-and-test)
- [Conventions](../../AGENTS.md#conventions)
- [Branches and pull requests](../../AGENTS.md#branches-and-pull-requests)
- [Talking to the owner](../../AGENTS.md#talking-to-the-owner)
- [Cloud agent handoffs](../../AGENTS.md#cloud-agent-handoffs)

## Numbered rules

None yet.

## Moved sections

- [OBS filter and tool replacements](obs-filter-and-tool-replacements.md)
- [Countdown Timer placement](countdown-timer-placement.md)
- [Rendering work and performance comparisons](rendering-work-and-performance-comparisons.md)
- [Saved scene settings and source renames](saved-scene-settings-and-source-renames.md)
- [Checking setting names in the guide](checking-setting-names-in-the-guide.md)
- [Stream Deck controls and image settings](stream-deck-controls-and-image-settings.md)
- [Auto Frame and window transitions](auto-frame-and-window-transitions.md)
- [Additional materials and data patterns](additional-materials-and-data-patterns.md)
- [Dock and filter review (beta227)](dock-and-filter-review-beta227.md)
- [Names](names.md)
- [Folder map](folder-map.md)
- [Smart Key source filter](smart-key-source-filter.md)
- [Things that will bite you (part 1 of 11)](things-that-will-bite-you-1.md)
- [Things that will bite you (part 2 of 11)](things-that-will-bite-you-2.md)
- [Things that will bite you (part 3 of 11)](things-that-will-bite-you-3.md)
- [Things that will bite you (part 4 of 11)](things-that-will-bite-you-4.md)
- [Things that will bite you (part 5 of 11)](things-that-will-bite-you-5.md)
- [Things that will bite you (part 6 of 11)](things-that-will-bite-you-6.md)
- [Things that will bite you (part 7 of 11)](things-that-will-bite-you-7.md)
- [Things that will bite you (part 8 of 11)](things-that-will-bite-you-8.md)
- [Things that will bite you (part 9 of 11)](things-that-will-bite-you-9.md)
- [Things that will bite you (part 10 of 11)](things-that-will-bite-you-10.md)
- [Things that will bite you (part 11 of 11)](things-that-will-bite-you-11.md)

## Things that will bite you: what each part covers

[Part 1](things-that-will-bite-you-1.md):

- Fit behaviour is general and must work for any layout
- Shaders are only proven on OpenGL.
- OBS applies source settings on the next video tick.
- A disabled filter is not drawn.
- OBS finishes hiding a scene item after its `item_visible` signal returns.
- A scene item's box is cached and can be a 1x1 placeholder.
- The owner's emulators run full-screen at 2560x1440 with black bars
- Black bars and black game backgrounds look identical.
- Auto Frame measurement feedback is the measured image, not a saved or guessed ratio.
- Every list the user builds is a `PickList`
- Long control labels push every control to the right
- Every tooltip goes through `set_tip`
- A program can be named by part of its window's title wherever it is named by file.
- Built-in emulator shapes are a starting guess, never an order.
- The StageKit dock is five tabs
- StageKit keeps OBS's window layout
- The dock carries no explanatory paragraphs.
- The dock has no picture of the scene.
- The arrange tools measure what is drawn, not the box
- The preview's right-click menu is not an OBS API.
- Guides are child windows inside OBS's preview.
- The order items are selected in comes from OBS's own `item_select` signals
- Ignore shadows & outlines measures the source's own pixels
- Measuring draws on OBS's drawing thread and never waits long for it
- Everything that runs on a timer stops when OBS closes.
- A smoothed edge's faint last row of pixels is not picture
- Groups are items like any other.
- Each filter has its own measuring options; the dock's are the dock's.
- A brought-along item flips round the leader's picture
- Copy transform to all scenes
- The copy tools hand a copy over to its Fit to Space
- Snap on release and the resize limit glide into place
- Stop resizing at edges acts on release
- What shows of the fitted item is worked out from the side it is kept towards
- With "Use visible pixels", an item that draws nothing is not there
- Arrange options are global
- Fit to space is a one-press arrange tool, not a filter

[Part 2](things-that-will-bite-you-2.md):

- Edits made by a person go into OBS's undo list
- Slide to the next edge
- Move Source's "every scene" skips groups in `obs_enum_scenes`
- Dock keys are Move Source filters on the item's source
- Show Source in Use follows the app in use, and nothing else.
- Show Source in Use's captures switched to by hand
- Standby Picture goes by the capture's own size
- An animated start image plays
- Standby Picture can stand in for a hidden source
- Nothing goes through every scene's items while OBS loads them
- Fit to Space follows a renamed source
- The change between a source and its stand-in is one transition, the Standby filter's
- Every StageKit filter takes its input afresh at each drawing
- A filter skips with `skip_filter_input`, never `obs_source_skip_video_filter`
- Show in Scenes can take bring-along items with it
- Link Visibility reaches into other scenes
- Show in Scenes is a switch, not a trigger, and a command, not a hold
- Nothing is changed while a scene is gone through
- Show in Scenes' *Switch to scene
- Show in Scenes' *Follow what is shown
- Link Visibility's *Lock hidden sources
- **A filter that shows or hides an item in a scene that may be out of view calls
- One scene per layout
- Link Visibility's *Follow sources

[Part 3](things-that-will-bite-you-3.md):

- Anything that changes over time lets the user choose how.
- Show in Scenes has the fuller *Change with
- Move Source moves the source in every scene it is in, by default
- Shadow sizes are in screen pixels by default.
- A hidden item still says how big its source is drawn
- Shadow, Glow & Outline moves scene items on purpose.
- Shadow, Glow & Outline draws its picture through `Show`, not OBS's `Draw`
- Scene Shadow's canvas-edge rule (beta225)
- Corners & Edges must never change a source's size.
- Fit to Space's free space draws an item to look at it as seldom as can be
- Shadow, Glow & Outline's "Keep it on screen" only touches an item that is still
- Fit to Space has no "size it by hand".
- Ambient Background does not blend in a standby picture
- Every filter and source is registered through `register_timed`
- Fit to Space's free space takes the roomiest of the spaces that are as good as equal
- The dock's two measuring options show on the Place tab as well as the Arrange tab
- Fit to Space can leave the size alone
- A kept size is a size on the screen, not a scale of the source
- Fit to Space's kept size is read from the item on three occasions only
- Fit to Space never puts an item past the screen's edge, and does nothing on a group.
- Fit to Space's "Use visible pixels" counts for the fitted item too
- Two Fit to Space filters in one scene go by each other's destinations
- **A resized picture that has no use for more height was packed with a kept-size item above or
- A resized picture's box is its picture where another resized fit lies beyond it
- "Its sources did not settle in 4 passes"
- Space priority decides which fit makes room for which

[Part 4](things-that-will-bite-you-4.md):

- Fit to Space does nothing to a hidden item
- Fit to Space answers a change made in one step at once
- Fit to Space's *Keep it towards
- Fit to Space's *Same place in these scenes
- The dock's Bounds list and Auto-fit switch
- Fit to Space's kept size is saved
- A fit switched on takes the layout as it is: its home
- Align in the space is always obeyed, at home too
- An entry hidden when the filter is switched on is not taken as it is later
- Nothing is read back while a size changes
- A fit with no place yet waits for what shows of its item
- Fit to space on a source its own fit resizes fits it now
- A fit answers a move or a resize by hand a third of a second after the source is let go
- Morph draws the scenes' items itself

[Part 5](things-that-will-bite-you-5.md):

- Morph between two items of one scene is drawn by a layer, not by the items' transitions
- Fade and Zoom
- Make Room
- Blur goes to 1000
- Blur's "And live captures on screen" has a list it leaves alone
- The mosaic is one shader for the Blur filter and Ambient Background
- New shader code goes in `stagekit-looks.effect`, not in the older files.

[Part 6](things-that-will-bite-you-6.md):

- Temporal blur keeps what it drew last
- Ambient Background's Bloom
- The Copy tab locks and unlocks across scenes
- A filter is changed everywhere by copying one filter's settings
- Fit to Space's free space waits for a move to end.
- Fit to Space gives OBS the space, not the size.
- Trigger filters
- The list of open windows is kept by a thread of its own
- A capture can be hooked by hand
- A picture shape set by hand lasts for one game when asked to
- The hook can change over with a transition
- Capture App in Use is Show Source in Use with one capture
- Auto Capture leaves a program it cannot hook alone for a while, never for good

[Part 7](things-that-will-bite-you-7.md):

- A game that OBS will not hook is not always Auto Capture's doing.
- Auto Capture lets go when the game's window closes and its program stays open
- Auto Capture stays aimed at a game while its picture comes back
- Ambient Background follows a change of capture with a transition
- Ambient Background draws an image file without its empty edges
- Ambient Background's bloom light is spread at least as far as the blur
- Fit to Space's items never in the way can count after all
- The whole screen can make room when the image does not fill it
- Fit to Space's overlap rule has two measures, each with a tick box
- The window switcher keeps the shown window's ready capture while its scene is away
- Fit to Space goes with a window switcher's change
- Standby Picture does not glide after a window switcher
- A Switch Scene key's picture is the pack's own for that scene
- A Standby Picture can be shown over a running capture
- The capture hide shows only what it hid
- A Standby Image covers any source on purpose, and keys can ask for it
- Show in Scenes' *Show only what it hid
- Every key's list names its filter
- Every key's page starts with *Works with

[Part 8](things-that-will-bite-you-8.md):

- Auto Capture can show the capture's Standby Picture
- Ambient Background's patterns
- Ambient Background's Bloom has two styles
- Ambient Background's Darkest level
- Auto Capture keeps its capture shown
- A Move Source press looks at each source once
- Stream Deck key art has no words, and every option has its own picture and title.
- Every key chooses its image from type lists, not an Image list
- The Scene Mode key

[Part 9](things-that-will-bite-you-9.md):

- A key that switches something shows which way it is with a mark, not by brightness.
- A Stream Deck key keeps what OBS last told it
- Studio Mode long press is separate from its normal toggle/on/off action.
- The Switch Scene key
- The Stream and Record keys
- Device pictures and SVGs.
- Blur's *Never blur these* offers every source with a picture
- The Stream Deck plugin has never run in Stream Deck from here.
- The Update button lists what changed
- The updater installs only what it has checked.
- Auto Capture's Windows code is only compiled by CI and never run by the tests.
- The owner triggers camera moves from Stream Deck Filter keys on the camera source
- Deprecated libobs calls fail CI
- A key of `data/locale/en-US.ini` is used once.
- `.gitignore` is an allowlist.
- Colour is handled as raw (non-linear) values inside multi-pass pipelines; the final draw follows
- Every filter and source that draws is flagged `OBS_SOURCE_SRGB`.
- The scene filters share a groundwork; use it, do not copy it.
- Every scene filter's *Sources covered* starts with *All sources
- Scene Modes
- Scene Transitions

[Part 10](things-that-will-bite-you-10.md):

- Scene Fit and Fit to Space share one engine
- Fit to Space is idle off screen
- Scene Standby and Scene Corners keep a filter on each source; neither draws
- A managed Standby filter goes idle, never away by itself
- Stand-ins are per scene since Scene Standby
- Scene Corners leaves the background out by size alone
- Scene Corners' *Corners on
- Scene Shadow
- Scene Shadow's *Shadow from
- Scene Blur

[Part 11](things-that-will-bite-you-11.md):

- Outline corners, matching widths, the outline through Morph, the glow
- Outline designs
- Outline designs filled with a pattern
- Position X, Position Y and Rotation
- Outline design Ambient Background
- Frame time
