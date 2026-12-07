# Hifz Teacher

An AI Quran memorization teacher: it listens while you recite, says "لا" when you slip, gives the next word as a hint, and runs daily lessons (review, fix weak ayahs, learn new ones).

Listening uses **Quran AI**: the Quran-trained speech model `tarteel-ai/whisper-base-ar-quran` (ONNX export `iqbalaesthetic/Basira`), run on-device with transformers.js. It downloads once (~100 MB) and works in any browser; audio never leaves the device.

Single-page app: `index.html`. Deployed on Netlify from this repo (every push to main goes live).
