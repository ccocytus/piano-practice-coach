# Pupitre — piano practice coach

**Pupitre** is a browser app for learning the piano on your own. It connects to a digital piano over MIDI, gives you short exercises and checks every note you play right away. Each daily session covers note finding, chords, sight-reading and chord progressions, and the app gives more time to whichever skill is falling behind.

The interface is in French. Note names can be shown in French (Do Ré Mi), in English (C D E) or in both.

## Features

- **Daily session (15–60 min)**: pick any mix of the five themes (one, several or all). The time is shared between them, and the skill that lags behind gets a little more.
  - **Warm-up**: a note name appears, and you play it anywhere on the keyboard.
  - **Fingering**: finger patterns, positions and scales, with the finger number for each note.
  - **Chords**: a chord symbol appears (C, F♯m, G7…), with the hand and fingers to use. Hands alternate by default. Other modes: right hand only, left hand only, bass and chord (root in the left hand, chord in the right hand), and inversions, with the right note checked in the bass. When you make a mistake, the app tells you which note is wrong. A hint button shows the notes and the rule that builds the chord (for example, major = root, +4 semitones, +3 semitones).
  - **Sight-reading**: a note appears on a treble or bass staff, and you play that exact key, in the right octave.
  - **Progressions**: you play common chord loops (I–V–vi–IV, ii–V–I, i–VI–III–VII…). You can play them at your own pace, or in time with a metronome that speeds up when you play every bar right.
- **Adaptive practice**: the app shows the items you miss or play slowly more often. You reach the next level when every item of the current one is mastered. There are 3 levels for note finding, 6 for chords and 7 for reading, from white-key triads to seventh, sus and diminished chords, and from middle C to ledger lines and accidentals.
- **Left and right hand balance**: note finding, fingering, chords and reading all tell you which hand to use, and the app checks that you play in that hand's octave. By default it alternates the hands so both get the same amount of practice. You can also favour the left or the right hand. A meter shows the split.
- **Motivation**: XP and levels (from *Débutant* to *Virtuose*), a daily goal ring, your week drawn as seven piano keys, streaks, combo counters during exercises, 17 achievements and a recap at the end of each session.
- **Balanced progress**: the time given to each block of a session depends on how far each skill has come, so all five move forward together.
- **Fingering**: 8 levels of exercises, from the five-finger position to thumb crossings, scales and both hands together. Each card shows the finger to use (1 = thumb, 5 = little finger), and the keyboard highlights the zone where the hand goes. You can play freely or with a metronome, and hide the finger numbers to play from memory. The app hears notes, not fingers, so checking the fingers is up to you.
- **Songs**: real songs in their original key and at their original tempo, learned in layers: first the basic chords, then the real chords (add9, maj7, slash chords), then the melody from a sheet. Each song is split into sections you can practise on their own, freely or in time with a metronome that speeds up until you reach the song's tempo. The app stores chords and structure only. For the melody, it points to a sheet.
- **Theory lessons**: 12 short illustrated lessons, from finding notes on the keyboard and finger numbering to treble and bass clef, sharps and flats, major and minor chords, scales and degrees, minor keys, rhythm, seventh, sus and diminished chords. Each lesson has diagrams, audio examples and a short check. Before an exercise, the app suggests the lessons it relies on.
- **Practice away from the piano**: multiple-choice quizzes for your phone. They cover naming notes on a staff, finding the notes of a chord, finding chords from scale degrees in a key, translating note names between French and English, and telling major from minor by ear. A question type only appears once you have done the lesson it relies on. When you answer wrong, the explanation stays on screen and the timer pauses until you choose to continue.
- **Free practice**: a whole theme, one level or one specific exercise, with no timer.
- **Progress tracking**: your level in each skill, your streak of practice days and your minutes practised this week.
- **Microphone input**: no cable needed. The app listens to the piano through the microphone. It recognises single notes with pitch detection (McLeod pitch method). For chords, it compares the sound spectrum with the chord it expects, so wrong notes are caught. It works best in a quiet room, and it is less precise than MIDI for chords.
- **On-screen keyboard**: a touch keyboard you can use when no piano is connected.

## Navigation

Five tabs: **Aujourd’hui** (daily session, goal, hand balance), **Pratique** (free practice and quizzes), **Théorie** (lessons), **Morceaux** (songs) and **Progrès** (level, stats, achievements, settings).

## Requirements

- A browser that supports the [Web MIDI API](https://developer.mozilla.org/docs/Web/API/Web_MIDI_API): Chrome or Edge on a computer, or Chrome on Android.
  - On iPhone or iPad, Safari has no Web MIDI support. Open the app in a Web MIDI browser such as *MIDIWeb Browser* instead.
- A digital piano or keyboard with USB-MIDI (often a port labelled **USB to Host**) and a USB **data** cable, for example USB-B to USB-C. Most keyboards are class compliant, so you don't need to install a driver.
- No MIDI cable? Use the microphone mode in a browser that allows microphone access over HTTPS, such as Safari on iPhone.
- You can do without a piano: the on-screen keyboard and the quiz mode work in any modern browser.

## Getting started

The app is a single static file, `index.html`, so there is nothing to build or install.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser. Web MIDI only works on `localhost` or over HTTPS, so serve the file instead of opening it with `file://`.

To use it:

1. Plug the keyboard in and turn it on. The status pill turns green and shows **Piano connecté**.
2. Pick a session length and press **Commencer la séance**, or open one exercise under **Entraînement libre**.
3. New to music theory? Start with **Apprendre la théorie**.
4. Away from the piano, use **Révision sans piano**.

Any static host can serve the app, for example GitHub Pages, Netlify or a basic web server.

## How it works

- **Input**: MIDI note-on and note-off messages from every connected input, plus pointer events from the on-screen keyboard. The app treats a chord as played when the set of pitch classes you hold matches the target, so inversions and doubled notes count.
- **Spaced practice**: the app keeps a score for each item: an exponential moving average of your accuracy and of your response time. An item counts as mastered once it has at least 3 attempts, an accuracy above 75 % and a response time below the item's threshold.
- **Audio**: the Web Audio API plays the on-screen keyboard, the metronome and the ear-training chords.
- **Storage**: your progress lives in `localStorage`, in the browser you use. Nothing is sent anywhere. In **Réglages**, you can copy a backup code and paste it into another browser to move your progress.

## Project structure

```
index.html   the whole app: HTML, CSS and JavaScript, with no dependencies
README.md
```

Fonts come from Google Fonts (Outfit, Inter) and from jsDelivr (Noto Music, which draws the clef symbols).

## Roadmap

- More songs.
- More ear training: intervals and chord progressions.
