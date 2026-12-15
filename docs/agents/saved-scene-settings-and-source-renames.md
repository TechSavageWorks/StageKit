# Saved scene settings and source renames

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Saved scene settings and source renames

Scene Controller owns real native rule objects under one registered filter, never hidden OBS filters.
The full schema-1 definition is stored under controller. Preserve group/choice/view IDs across edits,
renames and reload; only allocate IDs for new records. The Views dock and StageKit View companion action
share that definition and actual state. A combined view must validate every selection before any work
is queued, stage all target modes before ticking any group, and keep unspecified groups unchanged.
Scene changes remain explicit for existing vendor, hotkey and Stream Deck commands. The Views panel's
visible scene-navigation option is on by default: a selected mode or view uses its explicit destination
or its own scene, including a selection that was already active. Follow groups expose rules rather than
selectable choices.

Embedded Scene Modes settings belong to their child group, not the controller's root source settings.
Import preserves complete native settings and original filters. Active imports leave the original as
a weak compatibility alias, including legacy key/hotkey state and the filter enabled switch. Removing
the controller restores the original runtime. Inactive imports keep their new group disabled. Never
run an original rule alongside its imported copy. External filters that have never been imported must
avoid new forwarding locks on their ordinary tick/visibility paths.

Reuse native group engines across ordinary inventory refreshes and edits so loading reconciliation does
not re-show manually hidden sources or restart saved placements. Explicitly retire removed engines before
releasing the controller: a legacy request can retain its weak forwarding target past removal. Release
strong source pins outside the shared mode registry lock. Reserve active imported filter ownership for
loaded/copied definitions as well as public edits. Queue replacement configuration atomically and order
source-setting publication so a tick cannot overwrite a newly accepted edit before OBS saves it.
Vendor snapshots and command preflight can run outside the video thread. Read item presence and eye
state inside retained scene-enumeration callbacks; recursive lookup returns a borrowed item after
unlocking, which can be removed before a later visibility read. Saved-view dock requests carry only
viewId, not the same ID again as choiceId; the backend rejects mixed targets before making changes.

A scene being destroyed still signals item_remove after the controller is gone, and its weak reference
can no longer reach it to disconnect: the scene signal handlers (structure, changed) act only while the
controller is still in the registry, under registry_mutex, which the destructor takes first.
Emit SceneControllerChanged and stagekit_scene_controller_changed only after releasing engine locks.
The event carries only controllerId; subscribers coalesce a later snapshot refresh. Native editing is
on the frontend thread. The dock's scene selector must never change Program as a browsing side effect.
Keep collection-specific dock selection and close drafts when the collection changes. Run the shared
scene-controller-test.hpp and real scene-controller-dock-test.hpp fixtures, including original key
compatibility, removal rollback and an actual OBS restart. Capture the Windows dock and editor for the
guide. Source renames use source_settings_renamed for nested generic/per-source transition settings and
scene_modes_rename_settings for mode membership and saved placements.

StageKit Views opens on one collection-wide control panel. Keep controller-management selectors on its
management page; ordinary operation must not require browsing them. Discover existing native controls
without requiring import, and preserve saved panel pins, labels, sections and order per collection.
Use stable controller/group/choice IDs, filter and source UUIDs, and owning scene-item identities.
Re-resolve a pressed catalog ID against current native state. Renaming cannot break a pin, and a
missing target must stay unavailable rather than binding to another source with the same name.
Imported originals remain resolvable for existing pins but are not duplicated on an automatic panel.
An explicitly customized empty panel is different from automatic discovery.

The manager lists a controller in its owning scene and in every scene covered by its groups, including
inherited Scene Modes share_scenes and explicit combined-view destinations. When browsing a covered
scene, show its applicable groups and views, retain the same controller/group identities where valid,
and identify the actual owner. Import and Remove still operate on that owner, never the browsed scene.
Show the selected group's effective Applies to scope. The owner is always included; additional scenes
remain explicit. Only an actual scope edit normalizes inherited Scene Modes scope into the draft.
Do not create per-scene copies, merge same-named groups or silently extend scope to the whole collection.

Existing Views panel pins for actively imported native controls dispatch the owning controller group
and read its complete scoped state. Preserve their legacy stable IDs and saved appearance, and still
validate the original filter, parent, type and source identity. Disabled or missing members must not
permit a partial scoped command. Inactive imports and removed groups retain the original fallback
behavior. This panel mapping does not change ordinary external native filter keys or hotkey scope.

The panel reads actual active and available state, never just the last button pressed. Coalesce
native change signals on the frontend, retain the visible-only fallback, and avoid rebuilding the
button widgets for state-only changes. Do not add per-frame inventories or render work. Close panel
drafts on collection changes and return to the control panel on collection load or OBS restart.
Keep the existing dock ID and manager object names. Exercise control-panel-test.hpp in the real OBS
frontend, including multi-scene controls, native visibility actions, pin identity and restart, and
capture the actual Windows panel and its editor for the guide.

List and Buttons are two presentations of the same saved panel. Preserve pins, labels, sections, icons,
order and deliberately empty panels when switching presentation or changing density. Compact list rows
use native row heights, and activating a row must work even when it is already current. Focus changes,
restored selection and state refreshes must not invoke a control. Avoid double dispatch through clicked
and activated signals. Keep section collapse and scroll state during state-only updates. Never derive
scene identities by splitting display names.

Panel editing uses explicit checkbox inclusion and bulk removal. Filtering available choices must not
remove hidden selections. Cancel preserves the saved panel, including its presentation settings. Store
custom icons as bounded embedded thumbnails so collection exports and restarts do not depend on the
original file. Reject invalid images without losing an existing icon, and decode icons only when their
appearance changes. Button sizing must include wrapped text and icons and retain the OBS theme cap fix.

The Views icon library reuses the companion's generic scene/source types and original unmarked artwork.
Run scripts/make-view-icon-library.py after changing the canonical type lists or selected picture paths;
its --check mode validates the committed catalog, Qt resource list and generated ViewIcons locale block.
The resource list references existing tracked PNGs rather than copying them. Include it only with Qt.
Compile this static icon QRC with source-specific AUTORCC_OPTIONS --format-version 1. Later resource
formats embed each input's checkout modification time, making independent Windows builds differ even
with /Brepro. The library only reads bytes and does not need resource timestamps. A controlled probe
of the complete QRC at two input mtimes produced identical format-1 output and decoded every PNG.
Keep the final Windows package DLL identical to the DLL exercised by the actual frontend test.
Keep normal bright key art, not status/on or status/off variants, so native active highlighting remains
the state indicator. The native plugin must not depend on an installed Stream Deck companion or an
external icon directory. Both library and Custom image choices save the same bounded iconPng thumbnail.
Search/category changes must clear a hidden selection, and Cancel must preserve the previous icon.
IconMode grid spacing does not enlarge the native item's painting rectangle. Give each thumbnail
item an explicit tile size hint and space for wrapped labels; inspect the actual Windows capture.

Panel section presets and customSections belong to the scene collection. Keep reusable custom names
separate from pins so removing their last control, clearing the panel or choosing automatic discovery
does not erase them. Seed an older panel's choices from its existing pin section strings. Editor drafts
own newly created names until Save; Cancel and collection changes discard them. Block both the section
combo and its line edit while showing a selection or mixed values. Do not register every prefix typed
into the field. Reset clears the selected pins' override without deleting a reusable name.
OBS data arrays retain objects, not primitive strings. Store customSections and collapsedSections using
value_list records and read them with values; otherwise the OBS save callback silently drops unused
custom names and collapsed list-section preferences. Keep both assertions across actual collection
reload and OBS restart.

Show in Scenes catalog captions identify the owning source. Append the filter name only when that source
has multiple Show in Scenes controls. Keep UUID identities and actions unchanged, and preserve explicit
panel button labels across source/filter renames and refreshed fallback names.

Nested group, mode and combined-view editors update the outer configuration draft. Their Done action
does not publish native settings. Keep Apply changes on the outer editor, a pending-change notice,
and atomic Cancel behavior. The outer editor opens from and saves against `scene_controller_definition`
(the newest accepted definition, queued or built), never a snapshot's `config`: between a save and the
controller's next tick the snapshot is older, and its own save read as a foreign change. Exercise scope through the actual Applies to editor, then reopen it after
applying. Scoped imported groups must be discoverable from each covered scene and accept choices with
their owning scene offscreen. Test both controller choices and original pins saved before import;
both apply to every covered scene without changing Program. Removing scope removes remote access.

Panel scene navigation belongs in the native queued command, after successful validation and application.
An explicit mode or view destination takes priority over the parent scene. Studio Mode changes Preview.
Keep ordinary source toggles, direct Link Visibility and Show in Scenes behavior unchanged. Turning the
panel option off restores existing native destination rules. A queued panel destination uses stable
scene identity and must not attach to a same-name replacement. Exercise repeated selection from another
scene, explicit destinations, the option off, Studio Preview, both layouts, icons, size and real restart.
The panel's operational Scene selector is separate from the manager's browsing-only selector. Populate
it in OBS Scenes dock order, synchronize from actual Program/Preview state with signals blocked, and
dispatch only a user activation. Direct scene pins use UUID identity and stay opt-in for the automatic
panel. Coalesce Preview and Studio Mode events along with the existing scene refresh events.

OBS accepts standalone video-filter settings before deferring its update callback. A panel mode press
binds the destination from accepted source settings and keeps FIFO order while waiting for that update;
execution still compares the applied definition's UUID before changing items. Controller-owned engines
use their own settings. In the actual Qt file
chooser fixture, selectFile after opening can leave the filename field and selectedFiles empty. Enter
the path in the dialog's real filename field, verify the selected file, then accept; do not bypass the
production accepted callback or weaken embedded-icon and restart assertions.

Import all applies only to supported Scene Modes and Link Visibility filters on the controller's own
scene. Retain discovered filters, deep-clone the prospective definition, preserve complete settings
and enabled states, then validate and publish the complete batch once. Skip imports already in this
controller and active ownership elsewhere. An invalid batch cannot publish a partial import. Reuse
the single-import definition builder so migration semantics do not diverge.

Deleting an actively imported original must preserve its controller group and stable choices. OBS can
retain the detached filter for Undo; treat that detached original as absent, while still rejecting a
wrong-type or reparented original and a new import of a detached filter. Exercise both retained and
fully released originals plus a controller source-record reload. Existing filter-targeted keys still
require the original or must be retargeted to the controller. Show in Scenes is not imported by this
path; its panel button still uses the real filter.

Queue frontend Link Visibility presses on OBS's video task queue so runtime_press cannot race tick's
applying marker or transition state. Retain and revalidate the filter, parent and member identities,
and enter graphics for native item-transition resource work. Accepted is not the same as applied;
the panel must continue displaying actual native state.

Use explicit const QJsonValue values when range-iterating QJsonArray in the dock. Its iterator can yield
a temporary value or proxy, and Clang rejects a deduced const-reference binding under the macOS warning
policy. Keep references for containers whose iterators return actual elements.
Avoid local identifiers named signals or slots in Qt translation units; Qt expands those words as
macros. Use handler for an OBS signal handler pointer.
Custom wrapped QPushButton size hints cover the whole button. Set WA_LayoutUsesWidgetRect so the native
style's layout-item margins do not alter that rectangle. Keep the explicit minimum height and Preferred
vertical policy so wrapped labels can determine their row height. OBS themes can impose a maximum
button height below that minimum: Qt centers the smaller maximum rectangle, then expands the widget
to its minimum, making it protrude from a correctly sized section. After normal QPushButton processing
of Polish and StyleChange, clear that inherited height cap with QWIDGETSIZE_MAX. Preserve native theme
painting. Assert containment and maximumHeight >= heightForWidth at normal and resized dock widths,
and inspect the actual Windows capture after responsive layout changes.

After changing a whole-scene Scene Blur area's settings, the shadow-reuse fixture
must wait for the complete no-consumer frame before asserting exact pixels and
zero reuse/retention. OBS may accept the update before the old render state
retires. Readiness needs unchanged prepared/pass counts and matching pixels,
not merely one preparation per scene; never relax the final pixel or pass
checks to hide an actual reuse defect.

The Views button slider must support list-row scale (24 pixels) as well as large
tiles (112 pixels). Preserve the existing labeled-button layout by default. Image-only
mode makes each control exactly square; its icon is centered and uses most of the
square while retaining the native checked/disabled style. For controls with no
assigned image, show readable initials and keep the full name in the tooltip and
accessible name. Images are bounded and embedded as before. Reflow by actual
viewport width with no horizontal scrollbar, permitting more than six small
square buttons per row when space allows. The selected mode and size belong to
the scene collection and survive List/Buttons changes, collection switches and a
real OBS restart. Exercise the physical button actions at the 24-pixel size and
capture the actual Windows image-only presentation for the guide.
Image-only tiles draw their name as a Stream Deck-style title (beta262; the owner: "in icon mode,
the button label should be positioned in the black area, similar to streamdeck. in fact, it should
be configurable"): panel-wide `iconTitle` ("bottom" when absent, "top", "middle", "hidden") and
`iconTitleSize` ("medium" when absent, "small", "large") in the panel config, and a per-pin
`titlePosition` override that is part of the appearance (so a change rebuilds). Light text with a
dark outline over art, at most two lines, the font shrunk down to 8 px before a word is broken; no
title under 32 px. A button without art shows the title, or initials when hidden.
The panel's settings live in `viewsPanelSettings`, hidden until the bottom bar's
`viewsPanelSettingsToggle` (⚙) opens it, above the bar with the Scene selector (the owner: "the
controls take too much vertical space"; "settings ... at the bottom"). Object names are unchanged;
the fixture opens the settings (`open_panel_settings`) before it drives them and closes them for
the guide captures.

The native control catalog's available value is the panel's readiness gate. The frontend collection
event arrives before scenes_loaded allows a complete catalog; never enable Edit panel solely from
the dock's loaded flag or the presence of saved fallback buttons. Check a fresh catalog before opening
an editor. While loaded and not yet ready, the dock looks again every 250 ms rather than
waiting for its 2 s fallback refresh, which could miss a fixture's 4 s wait. Collection and restart fixtures wait for that same ready state, and distinguish an empty
available inventory from an intentionally empty customized board.

The Ubuntu CI package build and Linux native/frontend job use the checksum-pinned official OBS 32.2.2
Ubuntu 24.04 package rather than an unversioned PPA install. An unavailable PPA can leave apt using
Ubuntu OBS 30 without the required SDK. Verify the package before installing and check its actual SDK
version. The official package uses /usr/local; the native job's CI-only aliases for the two existing
headless module/data paths must target those real directories and must never overwrite a different
existing installation. Local developer builds retain their existing dependency path.

The official OBS package omits shlibs metadata. Keep CPack's automatic dependency discovery enabled and
supplement its dependencies with the verified OBS package version for the pinned CI build. Exercise
actual DEB packaging on pull requests and inspect its OBS, libc and Qt dependencies before release;
a passing tar archive build does not validate the Debian package metadata.

The countdown fixture's public spacing scene, and the standalone LINK_FOLLOW settings and legacy fixtures and its nested capture-hide fixture must remove
their scenes from the modern OBS main canvas before releasing them. Otherwise canvas ownership retains
their sources until after module unload. Keep the weak-reference release assertions and pump deferred UI
work during teardown, as in the existing MORPH_HOLDS and MAKE_ROOM fixtures.

Run the REVIEW_CONTROLS test when changing saved defaults, Apply Layout framing, Morph scene rules
or shared transition controls. OBS calls load after creating sources from a saved collection, including
a filter with empty settings. Keep the original choice for those filters. Keep the Move Scene Item
source and Stream Deck action IDs registered for existing setups.

For Show in Scenes, resolve show and hide separately for each targeted item. An inherited
transition uses the covering Scene Transitions rule, then the transition the Sources eye
would play for that direction. Exercise the actual Stream Deck request, filter toggle,
manually operated items and saved restore rules in the OBS frontend camera test.
Keep directional Move links scoped to the press that changed visibility. For linked Make Room
items, use the primary's edge and the complete linked set's travel bounds. Test with an
ordinary OBS source near a different edge, including restore and the switch with links disabled.
