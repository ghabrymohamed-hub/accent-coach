# Accent Coach

A pronunciation and speaking coach that runs in the browser. Take a 3-minute accent check (28 minimal-pair words and 5 short sentences), see which English sound contrasts don't come through clearly, then train them with listening and speaking drills, sentence practice and stress practice for tricky words.

Open it in Safari on iPhone, or in Chrome on Android or a computer: https://ghabrymohamed-hub.github.io/accent-coach/

Speech is turned into text by the browser's own speech recognition (Apple's in Safari, Google's in Chrome). Practice progress is stored only in the browser on the device.

## Live panel

Give a 1–3 minute talk to three simulated panel members (a chair, a risk and regulation reviewer and an investor). They can interrupt during the talk, then each asks a question and may follow up. A light next to the talk clock turns green, amber and red as time runs out. Afterwards the app measures overall pace, articulation rate (pace with pauses left out), share of time spent speaking, pauses and where they fell, filler words, hedges and pitch range, and builds a summary (measurements, transcript and coaching instructions) to paste into Claude for a full analysis.

During a session a small neural speech detector (Silero VAD, run in the browser with ONNX Runtime Web) tells speech from room noise every 32 ms. It decides when to cut audio for transcription, when an answer has ended, and where the pauses fell. Its files are in `vad/` (about 5 MB, downloaded once; licences in `vad/LICENSES.txt`). If they can't load, a simpler loudness-based detector is used and the summary says so.

The panel runs on Groq's free plan: transcription with Whisper (with word timings, to place each pause mid-sentence, at a comma or between sentences) and the panel's replies with an open model. Each user pastes their own free API key from console.groq.com/keys into Settings; the key is kept only in that browser's local storage and is never part of this repository. Speech sent to Groq should not include confidential information.
