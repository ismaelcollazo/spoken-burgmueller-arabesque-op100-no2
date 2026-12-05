# Audit Receipt — Listening Player for the Spoken Edition

**Result: ALL CHECKS PASSED.**

This is the public form of the check record for the edition's
listening player: what the player does, what was checked, and the
results. The checks were completed on December 5, 2026.

## What the player does

The player plays the spoken edition from one page, start to
finish, without the listener ever opening a file:

- **Sections.** A list of 36 entries — Introduction, Measures
  1–33, Closing summary, and the complete recording of the whole
  piece. Any section can be picked and played on its own;
  playback advances from section to section on its own; and
  Previous / Next controls move through the sections from
  anywhere in the piece, including to and from the whole-piece
  recording.
- **Speed control.** Playback speed steps from 0.5× to 2×; the
  current speed is always shown in text.
- **Seek and resume.** A seek slider moves within a section, and
  the player remembers the listener's place and offers to resume
  there.
- **Read-along.** The current section's narration text is shown
  in a panel, with the sentence being spoken highlighted and
  kept in view. Text size can be enlarged (three sizes, up to
  extra large), and the panel can be switched to light text on a
  dark background. In whole-piece playback the panel follows the
  recording section by section.
- **Accessibility.** Every control is a standard labeled control,
  fully operable by keyboard, with visible focus outlines.
  Section changes and speed changes are announced to screen
  readers, and the section now playing is marked for assistive
  technology. Text and control contrast meets WCAG AA (body text
  17.4:1; read-along panel 18.9:1 in its standard form and 21:1
  in its dark form; highlighted sentence 14.6:1).
- **Voice commands** for hands-free control are also provided.

## What was checked

Every control was exercised in automated browser checks — 20
checks in all, all passed, with no page errors:

- Picking sections from the list, Play/Pause, and automatic
  advance from one section to the next all work; the section
  announced, the section shown as now playing, and the recording
  actually loaded agree in every case.
- Previous and Next were exercised from the middle of the piece
  (Measure 12 → 13 → 12 → 11) and at both ends of the piece,
  including around the whole-piece recording.
- Every one of the 36 recordings was confirmed to actually
  start playing in the browser (all 36 reached the playable
  state with no error).
- Speed changes were measured at the playhead, not just set:
  at 0.5× the recording advanced at half speed, and at 1.25× at
  one-and-a-quarter speed.
- Seeking landed where the slider was set.
- The read-along text was compared against the verified
  narration: an exact match for all 35 sections, with the
  highlight following the audio and staying in view; in
  whole-piece playback the panel followed a seek into the
  correct section (Measure 20). The section recordings total
  1,177.12 seconds and the complete recording runs 1,177.12
  seconds — it is the exact joining of the sections — so in
  whole-piece playback the panel's section boundaries map onto
  the complete recording one-to-one (the player's proportional
  scaling factor is 0.99999).
- Resume: a saved position was restored at the right section
  and the right place after the page was reloaded.
- A complete keyboard-only walk covered every control and the
  section list (52 stops) with focus never lost; on section
  changes, focus stays where the listener put it — the change
  is announced, and the listener is never sent back to the top
  of the page.
- The voice-command parser was exercised directly: "measure
  20", "measure twenty three", and "measure thirty three" each
  loaded the right measure, an out-of-range measure number was
  refused, and the closing-summary and whole-piece commands
  loaded their recordings.

## Named limits

- Voice-command *recognition* (a microphone and a speech
  service) could not be exercised in the automated checks and
  is not certified by this receipt; the command controls are
  present and the parser's behavior was verified as above.
- This player has not yet had a live VoiceOver pass by the
  producer on his own device; that pass is his to make, and
  this receipt does not claim it. (The player is the same
  design the producer verified live with VoiceOver on the first
  spoken edition.)
- Touch operation beyond standard controls was not separately
  checked; the player uses only standard controls.

## Delivered file

| File | SHA-256 |
|---|---|
| player.html | d1d2eb09e8502382bded29f7ac83fac504131ce16ecbcf027ac2569c1188f070 |
