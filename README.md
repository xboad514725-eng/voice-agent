# BOADX Voice

A voice agent that runs entirely in your browser. Open the page on your phone, tap the mic, talk in Arabic or English, and it answers out loud, with real tools behind it.

No server, no build step, no database. One file: `index.html`.

## Use it

1. Open the live link (GitHub Pages) on your phone.
2. Tap **إعدادات / Settings** once, pick the provider, and paste your own API key:
   - **Gemini** (default, has a free tier): https://aistudio.google.com/apikey
   - **OpenAI**: https://platform.openai.com/api-keys
3. Tap the mic and talk. It stops recording when you stop talking, sends the audio, and speaks the answer with the phone's voice.

Add it to your home screen for a full-screen app feel (Chrome: menu → Add to Home screen; Safari: Share → Add to Home Screen).

## It is an agent, not a chat toy

**Tools (Gemini, free of charge):**
- **Code execution** — it writes Python and runs it inside Google's sandbox, then answers with the real result. The reply shows a `شغّلت كود` chip when it did.
- **URL context** — send it a link and it reads the page before answering, instead of guessing. Shows a `قرأت لينك` chip.
- **Web search** (optional, may need a paid key) — Google Search grounding on Gemini, or `web_search` on OpenAI.

**Working rules in the system prompt**, condensed from what the public engineering-skill packs actually change in behaviour (spec first, one question, small steps, prove it by running it, review yourself):
1. Pin the goal in one sentence, then act.
2. If one missing fact would change the answer, ask exactly one sharp question and stop.
3. For a build or a fix: a three-step plan in one sentence, then the first step. Smallest thing that works, no extras.
4. When code is involved, run it before saying it works, and say what it printed.
5. Read links with the tool instead of guessing.
6. Debug from the smallest reproduction.
7. Review the answer before speaking: name the thing most likely to break and how to check it.
8. Say plainly when something is wrong, then give the fix. Never claim something you did not do.


## Two versions

- **Light** — the condensed rules only, a few thousand characters. Fastest, made for the phone: https://xboad514725-eng.github.io/voice-agent/?v=light
- **Full** — the same app, but `skills.md` (the complete text of the 17 packs below, ~426 KB) is loaded and put in the system prompt as reference: https://xboad514725-eng.github.io/voice-agent/?v=full

Switch inside Settings → **النسخة**. The full version sends the whole pack with every request, so each turn costs more tokens and takes longer; the app shows the seconds next to each reply so you can compare.

## Which skill packs are in `skills.md` (17 packs, ~426 KB, complete text)

- obra/superpowers — README, brainstorming, writing-plans
- mattpocock/skills — README, to-spec, grilling, tdd, implement, code-review
- multica-ai/andrej-karpathy-skills — CLAUDE.md (the four principles)
- affaan-m/ECC — README, blueprint, council
- DietrichGebert/ponytail — ponytail, ponytail-review
- nextlevelbuilder/ui-ux-pro-max-skill — ui-ux-pro-max, design, ui-styling, design-system, brand
- Leonxlnx/taste-skill — taste-skill, taste-copywriting
- JuliusBrussee/caveman — skills/caveman (terse answers, facts kept)
- KnowifyLab/Understand-Anything — skills/understand
- tt-a1i/archify — archify/SKILL.md
- heygen-com/hyperframes — skills/hyperframes
- paperclipai/paperclip — skills/paperclip
- anthropics/skills — README
- addyosmani/agent-skills — README
- rohitg00/ai-engineering-from-scratch — method extract only (the repo is a curriculum)
- anthropics/skills — skills/pptx (presentations)
- obra/superpowers — verification-before-completion (evidence before claims)
- trailofbits/skills — fp-check, c-review (security)
- thedotmack/claude-mem — method extract only (the plugin needs a local DB and hooks)

Where a pack needs a runtime the browser cannot give it (ui-ux-pro-max's Python scripts, archify's HTML renderer, hyperframes' Node video pipeline, Understand-Anything's indexer, paperclip's server, caveman's CLI proxy), only its method is in the prompt. The tool part is not available in this app.

## Memory between sessions

The last 24 turns are saved in this browser (`localStorage`) and come back when you reopen the page, so it does not ask you to repeat yourself. Settings → **مسح المحادثة المحفوظة** wipes it. Nothing leaves the phone.

## Talking over it

- **Barge-in is on by default.** While it speaks, the mic stays open; start talking and it stops mid-sentence and listens. Turn it off in settings if your speaker echoes into the mic.
- Tapping the mic while it speaks also stops it and starts listening.

## How the key is handled

- You type the key; it is saved only in this browser's `localStorage`.
- Gemini keys go only to `generativelanguage.googleapis.com`, OpenAI keys only to `api.openai.com`.
- Never in the code, never in this repo, never through any server of ours.

## What it uses

- **Speech in:** `getUserMedia` + `MediaRecorder`, converted to 16 kHz mono WAV in the page.
- **Gemini path:** `generateContent` with the audio inline (`gemini-4-hydrogen`, free tier), `code_execution` + `url_context` tools. Returns `{heard, reply}` so you see what it understood.
- **OpenAI path:** `gpt-transcribe` for the transcript, then the Responses API (`gpt-6.1-terra` by default, editable in settings) for the answer.
- **Speech out:** the browser's `speechSynthesis`, picking an Arabic voice when the answer is Arabic.

## Notes

- Needs HTTPS (GitHub Pages gives you that) for microphone access.
- Free tier limits apply to a Gemini key; OpenAI keys are paid usage. If you hit a limit the app says so in plain language.
- Settings → **اختبار الاتصال** (test connection) checks the key, **التشخيص** (diagnostics) shows what your browser supports.
- If a tool is not available for your key or model, the request falls back to a plain answer instead of failing.
- Barge-in depends on the phone's echo cancellation. If it cuts you off when you are not talking, turn it off.
