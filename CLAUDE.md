# Goal
My guitar practice site, online as its own GitHub project. Keep improving it
with me.

- Live: https://jojospahrep.github.io/guitar-practice/
- Repo: jojospahrep/guitar-practice (public). GitHub Pages serves main, root
  folder, so every push to main goes live.
- Do NOT edit, link from, or push to jojospahrep.github.io (my portfolio).

# How I like to work
- Brief, concise answers. Double-check claims and state assumptions.
- Minimal page, quick access to the tools. No long explanations on it.

# What the site is
One self-contained index.html: plain HTML/CSS/JS, no build step. The only
outside loads are Google Fonts and YouTube embeds. The look is
GarageBand-style: dark, blue LCD, coloured track lanes, moving playhead.
Tabs: Practice, Week, Fretboard, Log, About.

Daily blocks (30 min / 15 min):
- Two-finger warm-up 6 / 3: 30 s per finger pair. All 12 pairs in 30 min,
  6 rotating pairs in 15. Alternate two fingers on one string, wandering
  the neck. Not a scale.
- Speed ladder 6 / 3: chromatic 1-2-3-4, 50 to 160 bpm in 10s, 16th notes.
- Muting 3 / 2: funk strum on the G and B strings.
- Fretboard 5 / 3: pure memorisation, every day. One string, 12 random notes
  against a stopwatch, each note in both places on that string (12 frets
  apart), repeat. This replaced octave shapes, note of the day, the tap quiz
  and chord tones on ear days. Don't add them back.
- Focus 10 / 4: Mon/Thu triads, Tue/Fri ear and voicings, Wed/Sat
  arpeggios over Autumn Leaves, Sun review. 6-week progression.

Behaviour to keep:
- Space bar starts/pauses the timer, except while typing in a field.
- When a block's time is up, a chime plays and the timer and metronome stop.
  The next block is cued but never starts by itself; I press play or space.
- Play starts the metronome at the block's tempo: warm-up 90; ladder 2
  levels below my last logged best (minimum 50); muting 80, clicking on 2
  and 4; fretboard off; focus 60 on arpeggio days, otherwise off.
- Video windows sit in the exercise cards and never autoplay.

# My level and goals
- I already know all pentatonic shapes and major modes across the neck, and
  can work out easy major and minor songs by ear.
- Goals: fast, precise playing; chords by ear with more interesting
  voicings; solos with feel.
- This is only the "boring" practice. I removed songs, jamming and soloing
  on purpose because I do those for fun. Don't add them back.

# Sources
- Daniel Seriff, two-finger warm-up: https://youtu.be/J-vMFMHwpkQ
- Bernth, speed ladder: https://youtu.be/ngw-XyB4zZ4
- Kazuki, muting: https://youtu.be/EOhjEGo604g
- Brandon D'Eon, fretboard drill (from 1:29): https://youtu.be/7PMZWb6ZNJc
- Andrew Clarke, chords by ear: https://youtu.be/kmAK4tRmLec
- Lizzie Skevington, arpeggios: https://youtube.com/shorts/TK9VaZlZGUs
- Lizzie Skevington, topics: https://www.youtube.com/shorts/0H9T8gRdYig

Not from the videos: the 6-week steps, day order, block lengths and
fretboard diagrams are Claude's, and so is the string of the day (low E first,
one string a day). 16ths on the ladder are a guess.

# Code notes
- Tab icon: a guitar pick. favicon.svg is the source; favicon.png and
  apple-touch-icon.png (phone home screen) are exported from it.
- Main data near the top of the script: LEN (block minutes), ROT (focus by
  weekday, Sunday first), F (6-week content), PAIRS, LADDER.
- Diagrams: dg(), DIAG. Videos: VID (id, start second, label), vid().
  Block tempos: blockClick(). Card text: blocks().
- SITE=true marks this public version. window.claude code is for a separate
  private copy inside Claude and does nothing here.
- One-string drill: drills(), drawDrill(), drillGo(), state in DR. It shows in
  the Fretboard card and the Fretboard tab. Best times per string are in
  localStorage "gpd1-drill", separate from the log and not in the copy/paste
  code. The Fretboard tab keeps a chord-tone view for looking things up.
- Progress is in localStorage under "gpd1". Keep that key and its shape or
  I lose my log. The Log tab has a copy/paste code that moves progress
  between devices.

# Test results (2026-12-27, live site, Claude's built-in browser)
- YouTube: all 7 videos play, none autoplay, and each opens at its set start
  second. YouTube sometimes shows an ad first. Test over http(s), not
  file://, because embeds can fail there.
- Daniel's start was moved from 1:55 to 2:40, just before the on-screen
  pairs demo.
- Space bar: a clicked video would keep the keyboard, so the page takes it
  back within 0.3 s (not in fullscreen, or if the video was reached with
  Tab). Space then always runs the timer; pause a video by clicking it.
- Phone widths 360 and 375 px (emulated): no sideways overflow, all block
  names fit the header LCD, 15/30 min buttons are 44 px tall.
- iPhone 17 simulator (iOS 26.5 Safari): Practice tab layout, timer and
  tempo display work. A screen-lock test there was inconclusive.

Not tested yet:
- A real phone: metronome sound, and whether the timer keeps going when the
  screen locks.

# Possible next step (ask me first)
The public site doesn't sync between devices. Suggest a simple option if I
want it.
