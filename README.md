# Piano practice

A piano teacher in the browser. Mai, the teacher in the app, plans each day, gives the reason for every lesson, listens to the piano over MIDI, corrects what she hears and comes back to it later. Behind her are 192 lessons, 105 explained ideas of music theory and practice, a chord trainer, sight-reading pages, games, and easy versions of every song.

Open it at https://ltvhung.github.io/piano-practice/ in English or Vietnamese (the button is on the Today page).

On an iPad, use the MIDIWeb Browser app to connect a Bluetooth MIDI piano.

## What is inside

- **Today:** a plan for the day with a reason for each part, nine skills the teacher keeps an ear on, and her advice on what to practise and which song you are ready for. She works by fixed rules, in your browser; nothing you play is sent anywhere.
- **Lessons:** 32 units with 192 lessons in five stages. Each one explains why it works, lets you find out and build things yourself, and asks you again days later. A check at the end of every unit.
- **Practice:** 42 chords, a backing builder (key, chord loop, left and right hand), scales in every major and minor key, broken chords, Hanon 1 to 20, twelve levels of sight-reading pages that never repeat, and six games.
- **Songs:** the song library and your own MIDI files, with a look inside each song: key, chord loop, repeats and the hardest bars. Every song can be shown in two ways: falling notes, or sheet music with a marker that shows where you are. The two buttons at the top of the song screen switch between them, also while the music plays. The speed can be changed at any time, from 25 to 150 percent; tap the percent for a slider.
- **Notebook:** every idea you have learned, answers to common questions, and a search.

**Two languages.** The whole app, every lesson included, is in English and Vietnamese. In Vietnamese, Mai speaks with her own computer-made voice: about 14,900 short sound files in the `voice` folder, loaded one by one when she needs them. You can choose how she addresses you, how loud, how fast and how lively she is, and whether she tells jokes. She says the lines she needs often in several different ways (`VAR` in the code holds them). If you can't hear her, open "Mai's voice and mood" and run the sound test: on an iPad, Silent Mode or a low volume is the usual reason.

Progress is saved in the browser you use. The lesson texts and exercises were written for this app; traditional tunes, Bach, Mozart, Beethoven, Chopin, Joplin and Hanon are in the public domain.

## Songs

- The songs that come with the app are either in the public domain or were written for it.
- The "hits" shelf holds only names. Those songs are under copyright, so each person adds their own MIDI file, which stays on their device.

## Credits

- 3D hand shape: [MakeHuman](https://github.com/makehumancommunity/makehuman), released under CC0. Skin, light and movement were made for this app.
- Font: Be Vietnam Pro, SIL Open Font License.
- Music symbols: [Bravura](https://github.com/steinbergmedia/bravura) by Steinberg, SIL Open Font License.
- Mai's Vietnamese voice: made with [Piper](https://github.com/rhasspy/piper) through [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and the vi_VN-vais1000 voice, which was trained on the [VAIS-1000](https://ieee-dataport.org/documents/vais-1000-vietnamese-speech-synthesis-corpus) speech corpus, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The recordings were made a little higher and slower for this app.
