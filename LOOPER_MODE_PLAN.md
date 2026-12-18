# 4-Track Looper Mode, overnight build log

> **Incomplete, not for use.** This branch holds an unfinished 4-track looper mode. It is kept for reference only and is replaced by a new looper in development. For working firmware, use the [Sound Update 1.0 release](https://github.com/wozlol/WNM-PGB1-firmware-multivoice-soundmodule-optimized/releases/tag/sound-update-1.0) on the main branch.

Working log for the looper mode build, kept honest as I go. Anything marked
DONE has been compiled against the release build. Nothing has been flashed
or heard, so bug hunting on hardware is the next step regardless of what is
marked done.

Reference: `/Users/woz/Projects/arpnmidi`, specifically
`arpnmidi os/arpnmidi_main_brain/src/four_track_looper.cpp` and `.h` for the
looper engine, treated as gospel for timing and edge cases per instruction.

## Spec, condensed

- New "Sequencer Mode" tab, second item in the root Menu (after Projects).
  Shows both choices side by side like the Projects icon tab: 4-Track Looper
  icon and label on the left, OG Sequencer icon (8x2 dot grid) and label on
  the right. A/B indicate and switch between them. Switching to Looper warns
  "Project sequences will be lost" and clears Steps/Patterns, because that
  RAM becomes the loop event pool.
- New Looper tab (5 columns: 4 loop tracks + AUT). Per track: icon
  (square/triangle/hollow circle/filled circle), bars 1-16, quantize
  off/8/16/32. AUT column: off/overdub/track/arm, defined in the spec.
  Left/right move columns, up/down change bars, A cycles quantize, B back.
- Step button, not held: LiveArp control surface. Buttons 1-6 pick arp style
  (retrigger turns it off), 7-8 toggle octave-down/octave-up range, standard
  division buttons 9-16. Chord track never arps, always plays held notes as
  a poly chord. Channel 10 (drums/samples) always arps in chord/trigger
  mode regardless of the global style, as an inseparable but independently
  divisible sidecar, so trap-style hat ratchets do not fight arp styles on
  other channels. Holding the current division and tapping another is a
  temporary override on channels 2,3,4,8,9,10 only, recorded into the loop
  as real CC/note data so the looped result keeps the ratchet.
- Step button, held: Stutter (1-8, arpnmidi's own divisions) and dub delay
  with 3 decaying repeats (9-16, standard divisions), global across tracks.
- Play/Edit/Song/Pattern/Copy button behavior changes, detailed below.
- Channel 10 special notes 36-50, detailed below.
- CC and pitch bend are recorded at a configurable resolution (new setting
  on the Live FX Preferences tab).
- Looper data and its settings persist with the project.

## RAM

Steps alone (not Patterns, see below) is the part of Project_Rec reused for
the loop pool. Its real size is 53248 bytes, read off a `-gnatR2` dump, not
the 34816 I first hand-counted from the field declarations (GNAT does not
bit-pack a record's own fields just because the record sits in a packed
array; only `with Pack` on the record itself does that, which Step_Rec
doesn't have). The `Steps_Storage_Bytes` constant in `wnm-project.ads` has
a `pragma Compile_Time_Error` next to it in the body checking it against
the real type, so if this number is ever wrong again the build fails
instead of the overlay quietly running past the end of Steps. Patterns is
left alone, small and not worth a second overlay.

SCRATCH_X and SCRATCH_Y (8K combined, shown as 0% used in every build
report) are NOT free: SCRATCH_X is core 1's entire stack, set directly in
`wnm_hal-synth_core.adb`'s `Stack_Pointer`, and SCRATCH_Y holds core 0's
stack per the stock linker script. The 0% in the build report is because
stack regions are not ordinary linker sections. Confirmed by reading the
linker script and the core 1 entry point, not guessed. Left alone.

The firmware had exactly 4 bytes of RAM to spare before tonight (258044
used of 258048 available). That is tight enough that even "the event pool
and its tiny bookkeeping all live in the Steps overlay, so it should cost
nothing" genuinely overflowed at first, by amounts from a few hundred bytes
down to as little as 4, through several rounds of fixes:

- Not just the event pool but ALL of `WNM.Looper`'s state (the per-track
  bookkeeping, the small held-note tables, every flag) is now inside one
  `Looper_Overlay` record on top of Steps. None of it meant anything
  outside Four_Track_Looper mode, so none of it should cost anything
  outside that mode either, and now it doesn't.
- The overlay is reached through a function that computes its address
  fresh on every call (`Overlay_Ptr`), not a package-level object with an
  `Address` aspect. The latter needs its own stored 4-byte pointer, and
  with only 4 bytes of slack to begin with, that pointer alone was the
  entire overflow in the final build. Confirmed by removing it and
  watching RAM return to exactly the pre-feature 258044.
- `Looper_Overlay` is declared `with Alignment => 1`. Without it, GNAT
  warned that the overlay (it has `UInt64` fields, wanting 8-byte
  alignment) was being pointed at Steps, which is only ever 1-byte
  aligned. This is an ARMv6-M core (Cortex-M0+), which faults on unaligned
  multi-byte access rather than tolerating it the way some ARM cores do.
  This was a real, live correctness bug caught by a compiler warning, not
  a guess, and is fixed, not just silenced.
- A `renames` for each field of the overlay was tried first, reasoning it
  would read everywhere in the body unchanged. Measured instead: each
  rename of a component of an `Import`/`Address` object costs its own
  stored address (another 4 bytes each, times roughly twenty names), which
  overflowed RAM by more than the consolidation was supposed to save.
  Every reference is `Overlay_Ptr.Field` instead; nothing is renamed.

Net effect: this whole engine, including its event pool (4300 events,
comfortably more than the reference engine's 3072), costs zero bytes of
permanent RAM over the pre-feature baseline. Verified by the build report,
not estimated.

## The step sequencer must not run at all in Looper mode

This was wrong in the first build of the Sequencer Mode tab, and it was a
real gap, not a hypothetical: the tab let you switch into Four_Track_Looper
mode, but nothing stopped WNM.Project.Step_Sequencer from continuing to
run, reading and writing Tracks/Patterns/Steps exactly as before, which in
that mode is the loop event pool's own storage. Decoding the pool's raw
bytes as Step_Rec enum values (Trigger_Kind, Note_Mode_Kind, ...) would hit
an out-of-range representation on close to the first LED refresh or
keypress and raise Constraint_Error. Found and fixed before any of this
reached hardware.

The fix is routing, not guards bolted onto Step_Sequencer's internals:
every place that currently calls into it was found (a handful of call
sites, all outside that package) and each now checks Sequencer_Mode before
calling, so in Four_Track_Looper mode the calls simply do not happen.
Step_Sequencer itself is untouched, with no awareness of Looper mode
anywhere inside it, exactly as it should be for two modes that are not
both live at once.

What is shared and was NOT touched: WNM.MIDI_Clock itself (BPM, start/
stop/continue, the tick) is the clock the whole transport runs on, and
Four_Track_Looper needs the exact same thing for its own quantize/bar
timing once it is wired in. Nothing about tempo or sync is mode-specific.

Found and routed:

- **The clock tick.** `WNM.MIDI_Clock`'s `Tick_Callback` pointed directly
  at `Step_Sequencer.MIDI_Clock_Tick`, which runs `Execute_Step` on every
  beat subdivision regardless of anything on screen. Re-pointed at a new
  `WNM.Project.MIDI_Clock_Tick_Dispatch`, which calls Step_Sequencer only
  in OG_Sequencer mode. In Looper mode this is `null` for now, since the
  Looper's own tick wiring is P4.
- **Keypad step entry (`On_Press`).** Writes `Step_Data.Note_Mode`/`.Note`/
  `.Trig` directly. Its one call site, in `wnm-ui.adb`, now only fires in
  OG_Sequencer mode.
- **The Copy feature.** Less obvious: Pattern_Button, Track_Button and
  Step_Button under the Func/Copy combo all start a copy that ends up
  writing `G_Project.Steps` (the one bound to Track_Button copies every
  step of every pattern for a track, not track engine settings, despite
  the name). All three gated at their call sites in `wnm-ui.adb`.
  Song_Button's copy (Song Parts, Chord Progressions) is untouched, it
  never reaches Steps.
- **Pattern_Menu and Step_Menu.** Both push screens
  (`wnm-gui-menu-pattern_settings.adb`, `wnm-gui-menu-step_settings.adb`)
  that read Steps through WNM.Project's "Step getters" (`Trigger`,
  `Note_Mode`, `Duration`, `Velocity`, `CC_Value`, ...). Opening either is
  now gated at the Pattern_Button/Step_Button handlers in `wnm-ui.adb`;
  pressing them in Looper mode just bounces back to the previous mode,
  same as if the screen had already been open. Track_Menu, Chord_Menu and
  Sample_Edit_Menu were checked too and confirmed to never touch Steps or
  Patterns, so they are untouched and still open normally in both modes.
- **LED drawing.** The least obvious of all of these, and the one most
  likely to actually fire, because it runs on every LED refresh rather
  than only on a deliberate button press: Track_Mode's and Step_Mode's LED
  code in `wnm-ui.adb` reads per-step trigger state (`Project.Set (Step =>
  ...)`) and per-track playhead state to light the step and trigger LEDs.
  Both call sites now check Sequencer_Mode directly and skip to a minimal
  safe fallback (just the track-select LED) in Looper mode, checked there
  directly rather than only relied on via the entry gates above, because
  `Current_Input_Mode` can already be Step_Mode or Track_Mode from before
  a mode switch and nothing resets it when Sequencer_Mode changes.

Swept for anything else by grepping the whole tree for every direct
`G_Project.Steps`/`G_Project.Patterns` reference and every caller of each
of WNM.Project's Step getters and WNM.Project.Step_Sequencer's public
subprograms: exactly the files above, nothing else found. Pattern_Mode's
LED code (chained-pattern display) reads `Patterns` (Has_Link), not Steps,
and Patterns itself is real, always-valid Pattern_Rec data in both modes
(only Steps is overlaid), so it is safe, just semantically stale in Looper
mode, a cosmetic gap for P6 rather than a safety one.

## Phase status

- [x] P1: Sequencer Mode setting, persisted, and the root menu tab.
      `Sequencer_Mode_Kind` (`OG_Sequencer`/`Four_Track_Looper`) lives on
      `Project_Rec`, saved/loaded as a new Global section token so it
      survives a reload (`wnm-project-storage.adb`). `Save` skips the
      Pattern and Sequence sections entirely while in Looper mode, since
      writing them would decode the loop pool's raw bytes as Step_Rec
      values, and an out-of-range enum representation in there would crash
      the save, not just produce garbage. `Load` always calls
      `Clear_Sequences` before reading a file, so a Looper-mode project
      (which has neither section) does not inherit whatever a previously
      loaded project left in that RAM.
      The tab itself is the second item in the root Menu, right after
      Projects: both icons shown side by side (the existing `loop_icon`,
      reused per the spec, and a new hand-generated 8x2 dot grid for "OG
      Sequencer"), a box around whichever is live. Left/Right still cycle
      root tabs as everywhere else; A requests Looper, B requests OG
      Sequencer, each confirming first (`Yes_No_Dialog`, same mechanism the
      existing DFU Mode item uses) if the side being abandoned holds real
      content. Compiles clean, builds, RAM unchanged from the pre-feature
      baseline (see RAM section above for how much chasing that took).
- [x] P2: `WNM.Looper` engine, ported from `four_track_looper.cpp`.
      `common/wnm-looper.ads/.adb`. Compiles clean. Pool_Size 4300 events
      (the reference engine's own pool is 3072), and the whole engine,
      pool and bookkeeping alike, costs zero permanent RAM (see RAM
      section). Not yet wired to anything outside the Sequencer Mode tab's
      Reset/Clear_All calls, and these pieces are stubbed or missing,
      flagged honestly:
      - `Set_Bars` stores the bar count but does not call `Resize_Track`
        itself (that needs a bars-to-microseconds conversion that depends
        on BPM, which lives in WNM.Project, so the caller does both steps).
      - No persistence functions yet (`Visit_Events`, `Restore_Event`,
        `Set_Restored_Track_State`, `Begin_Import`/`Import_Event`/
        `Finish_Import` from the reference engine): P10 still has to add
        these before loop content itself can survive a save/reload. Right
        now only the Sequencer_Mode flag survives a reload, not loop data.
- [x] P3: Looper tab UI (5 columns), wired to the engine. Not a separate
      pushed window (that costs its own ~10-byte singleton, which this
      firmware does not have): it is a third item on the root Menu
      (`Looper_Config`, right after Sequencer Mode), shown collapsed with
      the loop icon and "Press A to edit" until A is pressed, same
      convention the Live FX tab already uses for its Auto-Fill and
      Stutter Pattern screens. Once entered, Left/Right move between the 4
      track columns and the AUT column, Up/Down change the selected
      track's bar count (1-16), A cycles its quantize (Off/1-8/1-16/1-32)
      or the shared AUT setting on that column, B leaves the editor. Track
      icon is one of four hand-drawn glyphs (hollow square/filled
      triangle/hollow circle/filled circle) reflecting
      `WNM.Looper.Icon`'s live state. Compiles clean, RAM unchanged.
      `WNM.Looper.Img` added for `Quantize_Kind` and `Auto_Kind`, and
      `Auto_Next` alongside the existing `Quantize_Next`.
      Known gap carried from P2: `Up`/`Down` call `Set_Bars`, which does
      not yet resize a running engine, so changing bars here only takes
      effect for a track's next recording, not one already looping.
- [~] P4: Core record/playback wiring is real and end to end now, with a
      simplified interim control scheme standing in for the full button
      remap (P6):
      - `MIDI.Message` and `WNM.Looper.MIDI_Event` have the exact same
        wire-format representation clause (checked against the explicit
        `with Size => 3*8` and byte layout in `deps/midi/src/midi.ads`,
        not assumed), so converting between them
        (`WNM.Looper.To_Loop_Event`/`To_MIDI_Message`) is a plain
        `Unchecked_Conversion`, not a real transform.
      - `WNM.Project.Handle_MIDI`'s `Send_To_Synth` (the one path every
        live Note On/Off, CC and Pitch Bend already goes through) now also
        calls `WNM.Looper.Capture` after the channel rewrite, so a loop
        plays back on the same channel live playing just reached.
        `Capture` is already a no-op when nothing is armed or recording,
        so this costs nothing to call unconditionally rather than
        tracking that state a second time here.
      - `MIDI_Clock_Tick_Dispatch`'s Four_Track_Looper arm now calls
        `WNM.Looper.Tick`, with `Looper_Emit` (pushes the due event to the
        synth via `WNM.Coproc.Push_To_Synth`) and `Looper_Release` (stops
        whatever `Collect_Held_Notes` says is still sounding on that
        track) as the callbacks.
      - The Play button now calls a new `Project.Play_Pause_Dispatch`
        instead of `Step_Sequencer.Play_Pause` directly: always flips the
        shared clock, and in Looper mode also calls
        `WNM.Looper.Resume`/`Pause` to match (Resume falls back to Start
        on its own when there is nothing paused to resume).
      - The Rec button, interim mapping: arms/finishes a plain
        (non-overdub) take on `WNM.Looper.Selected_Track`, fixed to
        whatever bar count that track's column on the Looper tab is set
        to (`Project.Looper_Bars_To_Us`, Beats_Per_Bar at the current BPM,
        same definition the step sequencer's own Steps_Per_Bar uses).
        Landing on a track column in the Looper tab is what sets
        `Selected_Track` (there is no dedicated track-select button for
        this mode yet), a real bug caught before it shipped: Arm_Record
        was being called with Selected_Track as both the track to arm and
        the only thing that could ever change it, so recording was stuck
        on track 1 forever until this was wired.
      Genuinely testable now: Rec, play some notes, Rec again (or let the
      bar count run out), Play. Not yet done, honestly:
      - Overdub, auto-track, auto-arm (the AUT column does nothing yet),
        solo/mute, and the whole Play-button state machine from the spec
        (tap/hold/double-tap for overdub/stop/clear/undo/bpm) are P6.
      - `Set_Bars`/`Resize_Track` still are not connected (noted under
        P2/P3 already), so changing a track's bar count only affects its
        *next* recording, not one already looping.
      - Nothing captures at reduced CC/pitch-bend resolution yet (full
        resolution for now, a correctness-safe default, just not the
        final design).
- [~] P5: LiveArp engine core is real and wired, a deliberately smaller
      slice than the full spec (the rest is listed honestly below):
      - Lives in `wnm-looper.ads/.adb`, in the same file as the loop
        engine (not the reference engine, see the file's header comment
        for why: its state has to share the same Steps overlay, and a
        second, separately offset overlay was judged too easy to get
        subtly wrong without a device to test it on).
      - 7 styles (`Arp_Style_Kind`): Off, Chord (every held note together,
        retriggered each step, the spec's "trigger/chord"), Up, Down,
        Up/Down excluding repeated endpoints, Up/Down including them,
        Random (a plain LCG, not cryptographic, just enough to not repeat
        obviously over a few bars).
      - 8 divisions (`Arp_Division_Kind`) matching the spec's named list
        exactly, "T" ones computed as 2/3 the straight duration before
        them (`Division_Us`).
      - Octave-down/up toggles add a second note sounding together with
        whatever the style is already sounding, one octave away, clamped
        to the MIDI range rather than wrapping.
      - One independent instance per channel 1-8 (`Arp_Channel`), 6 notes
        of held-note capacity each (smaller than the loop engine's own 16,
        deliberately, to fit inside the overlay's remaining room).
      - `Arp_Tick`, driven from the same `MIDI_Clock_Tick_Dispatch` the
        loop player's own `Tick` already is (confirmed with you: shared
        clock, both modes use it), steps each channel whose division
        interval has elapsed, stopping whatever it was last sounding
        first.
      - Wired into `Send_To_Synth`: a Note On/Off on a channel with a
        style armed is captured into the held-note set instead of going
        straight to the synth, computed *after* the live channel rewrite
        (an earlier version of this checked the channel before the
        rewrite and so always tested the wrong one, caught before commit).
        Chord_Channel is excluded outright regardless of its own style
        setting, matching the spec's "Chord never arps".
      - The loop recording still captures the raw Note On/Off, not the
        arp's generated stream, so a loop plays back pre-arp and changing
        the arp setting later changes how a held note already in a loop
        plays: "the looper saves notes pre-livearp" per the spec. This
        falls out for free from where Capture already sits in
        Send_To_Synth, relative to where the new arp branch sits.
      - Interim testability, not the real UI: there is no button-matrix
        wiring from the spec yet (the 16-button grid, divisions, channel
        10, ratchet recording are all still P5 work below), so for
        tonight, tapping Step twice while in Looper mode cycles the
        selected track's arp style through all 7 in order. Clearly a
        placeholder, not the final interaction.
      Compiles clean, RAM unchanged (258044, the overlay grew by about
      300 bytes for this, 1036 of its original ~1336-byte slack remain).
      Explicitly NOT built, from the spec, left for later:
      - The 16-button grid itself (styles 1-6 with same-press-off,
        octave buttons 7-8, divisions 9-16), and everything about holding
        Step for the stutter/dub-delay surface instead.
      - Channel 10's independent sidecar division and all of its special
        notes 36-50.
      - Hold-current-division-then-tap-another temporary ratchet,
        recorded into the loop as real data on channels 2,3,4,8,9,10 only.
      - Persisting per-channel style/division/octave settings with the
        project (P10's Looper_Section does not touch these yet).

      Fixed after the above was first committed: immediate note-off the
      instant a channel's last held note releases, rather than ringing
      until the next division tick noticed the held set had emptied.
      Arp_Note_Off takes an optional Arp_Emit_Proc now (null keeps the old
      behavior); Send_To_Synth passes Arp_Emit, forward-declared near the
      top of wnm-project.adb since Handle_MIDI, which needs it, comes
      before Arp_Emit's own body in the file.
- [~] P6: Play and Edit are remapped. Song, Pattern and Copy are not.
      - Edit is the bottom-right button the firmware enum calls `Rec`.
        Tap toggles keyboard mode and it stays, hold is momentary like
        the Track button, hold Edit and press Play clears the selected
        loop track. `Edit_Button_State` in `wnm-ui.adb` tracks
        Held/Momentary/Was_Modifier, packed, so a hold used as a
        modifier does not also fire the tap action on release.
      - Play follows the full state table from the spec, decided inside
        `Play_Tap` in the engine rather than in the UI: cleared arms,
        armed unarms, stopped plays, playing toggles overdub,
        overdubbing stops overdubbing and keeps playing. A second tap
        within 350 ms acts on the state the first tap saw, giving stop
        while playing, clear while stopped, undo while cleared.
      - Holding Play still means BPM and volume on the arrows, and a
        hold no longer counts as a tap when released.
      - OG Sequencer keeps its original behavior on both buttons.
      - Not built: Song to mute/unmute with chainable blocks, Pattern to
        per-track stutter/dub-delay, and the Copy button decision.
- [x] P7: Stutter and dub delay, under a held Step button.
      - Stutter is ported from `rolling_history.cpp`'s RollingHistory and
        HistoryRepeater. Everything that sounds goes through
        `History_Push` into a 128-entry ring, pads 1-8 snapshot the last
        N microseconds and loop that window for as long as the pad is
        held, momentary. Divisions are the spec's eight
        (1, 1/2, 1/4, 2T, 1/8, 4T, 1/16, 1/32) in
        `Stutter_Division_Kind`.
      - The reference's replay cursor is kept rather than simplified
        away, and `History_Push` is frozen while a stutter runs, so a
        stutter cannot re-record its own output and drift.
      - Repeated Note Ons retrigger (off then on) instead of being
        skipped, matching the reference. Skipping them collapsed
        repeated drum hits, which an earlier version did.
      - Dub delay is modeled on `echo_engine.h`: pads 9-16 latch, three
        repeats per note at roughly 60/36/21% of the source velocity,
        on the standard divisions.
      - `Clear_Effects` silences anything either one left sounding, and
        `Looper_Silence_Effects` is called on a mode switch so an FX
        tail cannot outlive the mode it belongs to.
- [ ] P8: Channel 10 special notes 36-50.
- [ ] P9: Multi-select-while-holding-a-track-button, hat REL-while-held
      trick, chromatic-pulse-while-held trick.
- [x] P10: Persistence of loop event data and settings with the project.
      New `Looper_Section`/`Looper_Track` tokens in the storage format
      (`wnm-project-storage.ads/.adb`). Per track: length, stored length,
      generation, muted/solo/hidden, start offset, bars, quantize (the
      last two as self-describing ID/value pairs, `Looper_Track_Settings`,
      same forward-compatibility reasoning as every other settings
      section), then an event count and that many raw
      (at_us, status, data1, data2) quads, since an event has no fixed
      identifier to attach a settings ID to. The shared AUT setting is one
      raw value right after the section token.
      `WNM.Looper` gained the matching save/restore primitives
      (`Visit_Events`, `Track_Event_Count`, `Restore_Event`,
      `Set_Restored_Track_State`, plus plain getters for every field
      `Set_Restored_Track_State` doesn't cover going the other way), all
      direct ports of the reference engine's own API minus the live-import
      variants (`beginImport`/etc), which exist there for bringing in an
      external take while something may already be playing; loading from
      project storage happens before anything is playing, so the simpler
      pair is enough.
      `Save` writes the Looper section only in Four_Track_Looper mode
      (mirroring the existing Patterns/Steps guard), `Load` always calls
      `WNM.Looper.Reset` at the start of `Load_Looper` so restored content
      starts from a clean pool regardless of what was loaded before.
      Compiles clean, RAM at 258044 (8 bytes under the 258048 cap, same
      margin the firmware had before this whole project started).
      Not yet tested on hardware (nothing in this session has been). The
      one thing genuinely unverified by construction: whether a save
      immediately followed by a load reproduces the exact same engine
      state, since nothing can run the Ada code to check that tonight.

Each section below is updated as that phase is actually built. A phase with
no entry below has not been started: treat its line above as unchecked and
believe that over anything else.
