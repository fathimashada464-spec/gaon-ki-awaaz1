# Gaon ki Awaaz (गाँव की आवाज़)

A voice-first Hindi reading coach prototype for children in government schools. A tutor character (default "Dadi", customisable to the class teacher's name, look and voice) reads a passage, listens to the child read it back, scores the reading, and practises the missed words. A teacher screen summarises progress.

Single file, no backend, no build step. Data stays in the browser's localStorage.

## Run it

1. Open `index.html` in **Chrome on Android** (or desktop Chrome). Speech recognition needs Chrome.
2. For microphone access, serve over HTTPS or localhost:
   ```
   python3 -m http.server 8000
   ```
   then open `http://localhost:8000`.
3. First launch: set up the teacher (name in Devanagari, voice, look or photo), then enter the class and student names **in Devanagari** (comma-separated), then press Save.
4. Default teacher PIN: `1234` (change `pin` in the stored data or code).

## Host free on GitHub Pages

Repo Settings > Pages > Deploy from branch > `main` / root. Open the HTTPS link on a phone.

## Test without a microphone

Long-press the logo in the header (not the opening screen) to open the simulate panel. Type a fake transcript (for example `आम मीठा है राम घर चल जल पी ले`), press Inject, and the next listening step uses it. Try: a perfect read, skipped words, `school` for `स्कूल`, empty text. The console logs every transcript.

## What is implemented

- **Customisable tutor:** set the teacher's name, a Madam (female) or Sir (male) voice with matching Hindi verb forms, an emoji look or an uploaded photo (cropped to a small circle and stored only in the browser), and a colour. Edit later from the teacher screen (✏️).
- **Oral test (📝 मौखिक परीक्षा):** a button on the home screen. After a child picks their name, the tutor asks 8 spoken questions matched to the child's level: 4 words to read, 2 to hear and repeat, 2 short questions about the passages. Answers are spoken, not typed. The tutor never says right or wrong during the test; a row of dots shows progress. If nothing is heard, the question is repeated once. Regional accents and English words are accepted the same way as in reading practice. Noisy rooms are flagged (🔇) and scored more leniently. The child sees stars and a score out of 8.
- **Test results for the teacher:** the teacher screen shows a test table (tests taken, last score, best score, and the weakest section: reading, listening or answering) and the spoken summary includes the class average and who needs help where.
- **Sound effects:** synthesised in the browser, no audio files: button clicks, mic-on chime, a tick for each correct word, a star fanfare, a gentle tone for a missed word. The 🔊 button in the header mutes them.

- Name step by voice or by tapping a picture, with fuzzy roster matching and yes/no confirmation
- Model reading, child reading with live green/orange word marking, silence prompts at 6s and 12s
- Sequence-alignment scoring that tolerates skipped and repeated words, regional variants and English words
- Level up after two reads at 90% or above, down after two under 60%
- Word practice (two tries per word), stars and encouragement
- Ambient noise check; noisy attempts are more lenient and excluded from level changes
- Low-confidence results ignored, microphone-denied screen
- Teacher screen behind a PIN, with a spoken Hindi summary grouped by problem sounds

## Known gaps

- The oral test question bank is small (about 8 words, 3 listen-and-repeat words and 3 questions per level). Extend `TESTBANK` in `index.html`.
- The test is for practice and teacher insight, not an official exam. Scores come from speech recognition, so spot-check with a human listener.

- 7 passages (3 / 2 / 2 per level), not 9. Add more in `PASS`.
- Dadi highlights line by line, not word by word.
- No automatic `en-IN` retry and no multi-voice interruption detection.
- Chrome's speech recognition needs the internet; true offline recognition is future work.
- Add another language by swapping `PASS`, `VARIANTS`, Dadi's lines and the `hi-IN` language codes.

## Before real classrooms

Test with real children and rural accents. If correct reading is scored as wrong, tune `matchLvl` and `VARIANTS` before anything else.
