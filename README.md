# BOADX Voice

A tiny voice agent that runs entirely in your browser. Open the page on your phone, tap the mic, talk in Arabic or English, and it answers out loud.

No server, no build step, no database. One file: `index.html`.

## Use it

1. Open the live link (GitHub Pages) on your phone.
2. Tap **إعدادات / Settings** once, pick the provider, and paste your own API key:
   - **Gemini** (default, has a free tier): https://aistudio.google.com/apikey
   - **OpenAI**: https://platform.openai.com/api-keys
3. Tap the mic and talk. It stops recording when you stop talking, sends the audio, and speaks the answer with the phone's voice.

Add it to your home screen for a full-screen app feel (Chrome: menu → Add to Home screen; Safari: Share → Add to Home Screen).

## Talking over it

- **Barge-in is on by default.** While it is speaking, the mic stays open. Start talking and it stops mid-sentence and listens to you instead. Turn it off in settings if your phone's speaker echoes into the mic.
- Tapping the mic while it speaks also stops it and starts listening immediately.
- Replies are kept short on purpose, because they are spoken.

## The assistant's behaviour

The system prompt is written for you, not generic: it knows you build websites, online stores and brand logos for clients (BOADX), that you work in Egyptian Arabic, and it is told to keep answers short, engage with your idea instead of just agreeing, say plainly when something is wrong or won't work, and always end with one concrete next step.

## How the key is handled

- You type the key; it is saved only in this browser's `localStorage`.
- Gemini keys are sent only to `generativelanguage.googleapis.com`, OpenAI keys only to `api.openai.com`.
- It is never in the code, never in this repo, never through any server of ours.

## What it uses

- **Speech in:** `getUserMedia` + `MediaRecorder`, converted to 16 kHz mono WAV in the page.
- **Gemini path:** `generateContent` with the audio inline (`gemini-4-hydrogen`, free tier). Returns `{heard, reply}` so you see what it understood.
- **OpenAI path:** `gpt-transcribe` for the transcript, then the Responses API (`gpt-6.1-terra` by default, editable in settings) for the answer.
- **Speech out:** the browser's `speechSynthesis`, picking an Arabic voice when the answer is Arabic.

## Notes

- Needs HTTPS (GitHub Pages gives you that) for microphone access.
- Free tier limits apply to a Gemini key; OpenAI keys are paid usage. If you hit a limit the app says so in plain language.
- Settings → **اختبار الاتصال** (test connection) checks the key, and **التشخيص** (diagnostics) shows what your browser supports (mic, recorder, voices).
- Barge-in depends on the phone's echo cancellation. If it cuts you off when you are not talking, turn it off in settings.
