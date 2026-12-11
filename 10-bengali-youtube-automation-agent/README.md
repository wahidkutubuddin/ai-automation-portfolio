# Bengali YouTube Automation Agent

Turns one Bengali topic into a short documentary-style video using two connected n8n workflows. The final video is uploaded to YouTube as **Private**, and a human reviewer decides whether it goes Public.

Ostad, Module 10 assignment.

## What it does

**Part 1: generation**
- Topic → script (GPT-4.1) → five scene groups
- Five images (GPT-Image-2, 1024×1536)
- Five Kling 4.0 Flash video tasks (720p, 6 s each)
- Bengali narration (ElevenLabs, `eleven_v4`), saved to Google Drive
- Sends a job (task IDs, scene data, title, description, audio URL) to Part 2 by HTTP POST

**Part 2: processing and review**
- Polls Kling task status, downloads and backs up the five clips
- Normalizes each clip to 720×1280, square pixels, 30 fps
- Concatenates clips in scene order, adds narration, saves the rendered MP4
- Checks duration (accepts 27–30 s) and adjusts if needed
- Uploads to YouTube as Private, then emails a reviewer
- Only an explicit approval (`approved === true`) reaches the Public update node. Declining, or not responding, leaves the video Private.

## Evidence

| File | What it shows |
|---|---|
| `screenshots/01-part1-workflow.png` | Part 1 canvas |
| `screenshots/02-part1-execution.png` | Part 1 execution |
| `screenshots/03-part2-workflow.png` | Part 2 canvas |
| `screenshots/04-youtube-private-upload.png` | Private upload |

Sensitive values (account IDs, reviewer address, balances, endpoints) are redacted in the screenshots.

## Tested and not tested

- **Tested:** a full run to Private upload, the approval email, and a Decline response. Part 2 finished successfully and the video stayed Private.
- **Not tested:** the Approve → Public path. It is configured but has not been run.
- **Known limitation:** the final narration's last word ("করেন") is cut off in the assembled video. The cause is probably the `-shortest` flag in the audio mux, but this has not been confirmed. The planned fix is to measure the audio before assembly and adjust the full narration rather than cutting it.

## Model and setup choices

- **Video:** Kling 4.0 Flash instead of Kling 4.0, chosen for cost.
- **Narration:** ElevenLabs `eleven_v4` instead of `eleven_v2`. The v2 output sounded Hindi-like for Bengali text.
- **Assembly:** Upload-Post FFmpeg jobs. The fal route was planned but did not complete, so it is not part of the tested result.

## Setup

1. Import each JSON file into a fresh n8n instance.
2. Re-select credentials. None are stored in the files.
3. Set your own Drive folders, reviewer email, and the Part 2 production webhook URL.
4. Publish Part 2 first, then confirm Part 1 posts to its production URL.
5. Never run the Public update node directly.

The ElevenLabs key was removed from the workflow JSON and replaced with `<ELEVENLABS_API_KEY>`. Add your own key as an n8n credential.

## Files

- `workflows/part1-generation.json`: sanitized export
- `workflows/part2-processing-review.json`: sanitized export
- `docs/project-description.md`: Bengali and English summary
