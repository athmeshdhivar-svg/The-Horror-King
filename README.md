# The Horror King — Automatic Video Creator (starter integration)

## What is included
- `horror-king.html`: mobile-friendly creator module.
- Topic, duration, location, visual style and character notes.
- Gemini API integration (optional) to create Hindi narration, character bible, scene prompts, four 6–8 second video-shot prompts per scene, and YouTube title/description/tags.
- Download narration as TXT and structured scenes as JSON.
- Browser Hindi voice preview (device/browser voices; not a downloadable studio voice track).
- Master prompt copy mode if no API key is configured.

## Open it
1. Extract this ZIP on your phone or computer.
2. Open `horror-king.html` in a modern browser. If the browser blocks local-file API calls, serve the folder with any static web server (for example `npx vite --host 0.0.0.0` after adding it to your existing Vite project).
3. Enter a topic.
4. For direct AI generation, add a Google Gemini API key. The key is saved only in this browser's localStorage and sent to Google's API. Do not share the key.
5. Generate and download TXT / JSON.

## Important limitations
This is a first working creator module, not yet a full one-click MP4 renderer. It creates the story and production plan. Actual image/video generations require available provider models and API credits/quotas. The uploaded base repository has flattened/mixed paths and missing workspace folders, so this module is delivered separately rather than silently claiming the original repository builds. Next integration work: mount this module in the original navigation, connect generated shot prompts to the existing MuAPI `generateVideo` / `generateI2V` functions, add a job queue with retry/resume, and render clips + narration + audio into MP4 (e.g. FFmpeg server/desktop worker).
