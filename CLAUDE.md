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
- Speed ladder 4 / 2: chromatic 1-2-3-4, 50 to 160 bpm in 10s, 16th notes.
- Muting 5 / 3: funk strum on the G and B strings.
- Fretboard 5 / 3: note of the day plus quiz, or chord tones on ear days.
- Focus 10 / 4: Mon/Thu triads, Tue/Fri ear and voicings, Wed/Sat
  arpeggios over Autumn Leaves, Sun review. 6-week progression.

Behaviour to keep:
- Space bar starts/pauses the timer, except while typing in a field.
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
- Brandon D'Eon, fretboard: https://youtu.be/QCVEy1K0xw4
- Andrew Clarke, chords by ear: https://youtu.be/kmAK4tRmLec
- Lizzie Skevington, arpeggios: https://youtube.com/shorts/TK9VaZlZGUs
- Lizzie Skevington, topics: https://www.youtube.com/shorts/0H9T8gRdYig

Not from the videos: the 6-week steps, day order, block lengths and
fretboard diagrams are Claude's. 16ths on the ladder and Daniel's 1:55 video
start are guesses.

# Code notes
- Main data near the top of the script: LEN (block minutes), ROT (focus by
  weekday, Sunday first), F (6-week content), PAIRS, LADDER.
- Diagrams: dg(), DIAG. Videos: VID (id, start second, label), vid().
  Block tempos: blockClick(). Card text: blocks().
- SITE=true marks this public version. window.claude code is for a separate
  private copy inside Claude and does nothing here.
- Progress is in localStorage under "gpd1". Keep that key and its shape or
  I lose my log. The Log tab has a copy/paste code that moves progress
  between devices.

# Test results (2026-12-27, live site, Claude's built-in browser)
- YouTube: all 7 videos play, none autoplay, and each opens at its set start
  second. YouTube sometimes shows an ad first. Test over http(s), not
  file://, because embeds can fail there.
- Daniel's 1:55 start is early: at 1:55 he is still talking. The on-screen
  pairs demo starts at about 2:42.

Known issues, not fixed yet:
- Space bar after clicking a video controls the video, not the timer.
  Clicking an empty part of the page gives it back to the timer.
- At 375 px wide the header LCD clips the start of "Warm-up 1-2".
- The 15/30 min buttons are only 26 px tall, small for a thumb.

Not tested yet:
- A real phone. Only phone emulation at 375 px: no sideways overflow on any
  tab. Still to check: metronome sound, and whether the timer keeps going
  when the screen locks.

# Possible next step (ask me first)
The public site doesn't sync between devices. Suggest a simple option if I
want it.
