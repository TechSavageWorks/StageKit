# Stream Deck controls and image settings

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Stream Deck controls and image settings

Register a dedicated scene-filter key in features.json and the icon generators. Keep older
action UUIDs registered even when hidden from the list. Group controls in the property
inspector by what the key does and by the image it displays. Manual capture steps are
filter-specific. The hotkey context is the filter's parent source or scene in OBS.

The Reset Stats key calls OBS's global OBSBasic.ResetStats hotkey through TriggerHotkeyByName with no contextName. Do not replace it with output restarts, keyboard injection or StageKit's internal timing reset. OBS creates the Stats widget even while its dock is hidden. The key's success mark means the request was accepted; disconnected or rejected requests show an alert. Keep its single-state action and the shared image controls.

After npm run pack, rerun python3 tools/make-plugin-files.py from streamdeck before committing. Elgato's pack command rewrites manifest.json without its generated final newline, even when no version override is supplied. Commit the generator's output so the reproducibility check stays clean.

The Countdown Timer dock shows the same deadline under its status (`countdownDeadline`, "Until 9:45 PM", with the date when not today) for date-and-time timers only; `deadline_text` in countdown-dock.cpp makes both the dock line and the vendor deadlineTime. The on-screen source never shows it (the owner). The Countdown Timer cycle key shows its selected mark and the saved deadline on separate title lines. Use TimerControl's deadlineTime text from the OBS host; never infer the hour from the Stream Deck computer. Native responses include deadlineMs and deadlineTime only for valid date-and-time timers, so switching to a duration cannot expose a stale saved date. Keep the mark-only fallback for older native plugins and the existing custom-title override. State refreshes and command responses share the same title formatter. Timing edits must notify connected keys after initialization, including while the timer is idle or paused.

OBS queues media commands for its video thread. In the countdown frontend fixture, wait for the source's media_stopped signal after the Fit to Space cleanup stop before checking later TimerChanged counts. An already-stopped media state does not prove that the queued stop has run, and its valid notification can otherwise be counted as a duplicate deadline edit.

The Studio Mode UUID remains obsstudio with its existing toggle/on/off settings. Its one-monitor off and two-monitor on drawings are separate picture records selected through showOnOff's optional offPicture argument. Do not combine them into a normal on/off pair: make-state-icons.py intentionally substitutes the on drawing for unique off drawings. Typed scene images use state-specific monitor badges. Preview to Program is the single-state studiotransition action and calls TriggerStudioModeTransition once with no data or transition overrides. OBS rejects it with Studio Mode off; do not enable Studio Mode as a side effect. Exercise the real frontend request and keep the unfinished 10-bit Studio Preview color diagnostic separate from this key implementation.
