---
name: re-light
description: >-
  Relight or re-scene a talking-head / B-roll clip (up to 45s) by transferring lighting and environment from an AI-generated reference still onto the video. Use when the user drops a video path and asks to "relight this", "change the lighting", "put me in [a scene/place]", "drop me into [environment]", "re-scene this clip", "make this look cinematic", or invokes /re-light. Two Fal.ai calls: Google Nano Banana 3 (google/nano-banana-3/edit) relights one frame, Alibaba HappyWan Edit Video (alibaba/happy-wan/edit-video) pushes that look onto the whole clip up to 45 seconds with original audio preserved. Kling 4.0 V2V Edit (3-30s) and Kling O3 Pro (3-10s) remain selectable via --video-model.
---

# re-light Skill

Replicates the Higgsfield "change the light in any video" workflow on raw Fal.ai — no wrapper. Two model calls with a human approval gate between them:

1. **`google/nano-banana-3/edit` (Google Nano Banana 3)** relights / re-scenes a single frame (~$0.05 at 1K, ~$0.07 at 2K; measured Dec 8, 2026). Subject identity stays locked — that's why Nano Banana 3 is the default instead of Seedream. Supports `1K`, `2K` (default), `4K`, and `8K`, with `limit_generations: true`. Legacy `--image-model` values pointing at retired Nano Banana 2 / 2.1 automatically map to `google/nano-banana-3/edit`, while any other user-specified Fal model ID stays selectable.
2. **`alibaba/happy-wan/edit-video` (Alibaba HappyWan Standard Edit Video — default)** transfers that exact look onto the whole clip up to **45 seconds**, frame-to-frame, with `audio: true` and the pristine original source audio remuxed via `ffmpeg`. List pricing: `$0.05/s` (`480p`), `$0.10/s` (`720p`), `$0.20/s` (`1080p`, default) — **note that HappyWan Edit Video bills input duration + output duration (`2×` clip seconds)**.

> **Selectable alternative video models (`--video-model`):**
> - Default: `alibaba/happy-wan/edit-video` (alias `happy-wan`) — up to **45s**, `480p`/`720p`/`1080p`, `2×` input+output billing.
> - `kling/v4/video-to-video/edit` (alias `kling-4`) — **3–30s**, `720p`/`1080p`/`4k`.
> - `fal-ai/kling-video/o3/pro/video-to-video/edit` (alias `o3-pro`) — **3–10s**, ~$0.168/sec.
> - `fal-ai/kling-video/o1/video-to-video/edit` (alias `o1`) — **3–10s** faster draft.

## Hard constraints

- **Clip duration limits by video model:**
  - **HappyWan Edit Video (default):** up to **45 seconds** (1–45s). `prep` validates up to 45s by default — if the clip is longer than 45s, tell the user to trim to a ≤45s segment first.
  - **Kling 4.0 V2V Edit (`--video-model kling/v4/video-to-video/edit`):** **3–30 seconds**.
  - **Kling O3 Pro / O1 (`--video-model fal-ai/kling-video/o3/pro/video-to-video/edit`):** **3–10 seconds** (keep clips ≤ ~9.5s for full 0.5s tail-pad protection).
  - Pass `--video-model` to `prep` as well when targeting a Kling model so duration validation catches oversized clips before generating a still.
- **Frame-exact output, any input fps (automatic).** The `video` step probes the source's exact fps + frame count, runs the video edit pass (with a 0.5s freeze-pad by default for Kling models to absorb 24fps tail-trim, and 0s pad by default for HappyWan so you don't pay 2× billing on frozen padding), then conforms the edited video back to the source's **exact fps, frame count, and length** and remuxes the **original** audio. Works for any rate (23.976 / 24 / 25 / 29.97 / 30 / 50 / 59.94 / 60). The output matches the input frame-for-frame — **never hand-trim or re-conform it.** It prints `exact_length_match` and the frame counts; if that's ever `false`, surface it.
- **Audio is always kept** (`audio: true` on HappyWan, `keep_audio: true` on Kling; the final deliverable remuxes the pristine original source audio via `ffmpeg`, length-matched so speech stays bit-exact). Standing rule for this skill.
- This works great for **hero shots, talking-head segments up to 45s, and B-roll**. For long monologues, still inspect mouth/lip stability on the finished clip and quote cost upfront.

## Cross-platform

Runs on macOS, Windows, and Linux. Invoke the script with the platform's Python:
- **macOS / Linux:** `python3 ~/.claude/skills/re-light/scripts/relight.py …`
- **Windows:** `python %USERPROFILE%\.claude\skills\re-light\scripts\relight.py …`

The script self-bootstraps: if `fal-client` is missing it pip-installs it; if there's no system `ffmpeg`, it pip-installs a bundled one (`imageio-ffmpeg`) — no admin rights, no fuss. Credentials reuse `FAL_KEY` when present, and also read the existing GenMedia fal.ai config at `~/.genmedia/config.json` when GenMedia is already set up. The local GenMedia CLI (`genmedia upload`) is also used as a fallback uploader if `fal-client` upload fails.

## Step 0 — Setup (first run only)

If `config.json` does not exist in the skill folder, this is a first run:
1. **Ask the user where to save outputs**, offering the default **`~/Documents/Relight`**. One question, accept the default if they don't care.
2. Run setup with their answer (installs deps + writes config). Idempotent — safe to re-run:

```bash
python3 ~/.claude/skills/re-light/scripts/relight.py setup --output-dir "<their choice or ~/Documents/Relight>"
```

It prints a JSON readiness line (`output_dir`, `ffmpeg`, `fal_key`, `fal_key_source`, `genmedia_cli`, `default_image_model`, `default_video_model`). If `fal_key` is `MISSING`, tell the user to run `genmedia setup` or set `FAL_KEY` (Mac/Linux: add `export FAL_KEY="<key>"` to `~/.zshrc`; Windows: `setx FAL_KEY "<key>"`) — don't set it for them. If `config.json` already exists, skip Step 0 entirely.

## Workflow

### Step 1 — Read intent

User gives a video path + either a **scene description** ("put me in the jungle", "noir office", "golden-hour rooftop") or a **reference image** of the scene/lighting they want. Derive a 3–5 word kebab-case `title` slug yourself.

### Step 2 — prep (validate + grab a frame)

```bash
python3 ~/.claude/skills/re-light/scripts/relight.py prep \
  --video "<path>" --title "<slug>" [--frame-time <sec>] \
  [--video-model alibaba/happy-wan/edit-video]
```

Returns JSON: `folder`, `frame_path` (auto-selected sharpest frame), `duration`, `width`, `height`, `aspect_ratio`, `sharpness`, `candidates` (top frames ranked sharp→soft, each with `time`/`path`/`sharpness`), `video_model`, and `max_duration`.
- prep samples several frames and **auto-picks the sharpest** to reject motion blur — not the midpoint, not random.
- On a duration error, relay it plainly — don't work around the model's cap (`≤45s` for HappyWan default, `3–30s` for Kling 4.0, `3–10s` for Kling O3/O1).
- **Read the chosen `frame_path`.** Sharpness can't tell if the eyes are closed or the mouth is mid-word — so also Read the top 2–3 `candidates`, and if the auto-pick has closed eyes / a bad expression, re-run `prep --frame-time <that candidate's time>` to lock the better one.

### Step 3 — Write the relight prompt, then run the image step

Look at the frame, then write a **scene prompt that relights it cinematically WITHOUT changing the shot**. This is a video relight: the still must stay pixel-aligned with the source frame so the video transfer pass can map it onto the moving footage. The engine hard-locks geometry (`IDENTITY_LOCK`, always on) and appends a film-craft layer — so spend your words on lighting + background. Always:
- **Never re-compose — this is the rule that makes it actually work.** Same camera angle, framing, crop, distance, subject size, head pose and expression as the source frame. Do NOT ask to move, zoom, stand him up, or off-center the subject. A still whose framing differs from the footage **breaks the video transfer** (contradictory geometry → mangled output). Only lighting + background change.
- **Override the original flat lighting — the #1 thing that sells the look.** You can dramatically reshape the *light* on a locked frame — that's the craft, not moving the camera. Specify a shaped, directional key: "a hard key from high front-left rakes across his face so one side is sculpted and the other falls into deep shadow (chiaroscuro), cool rim from behind for separation." Flat/even/frontal = amateur; directional + high key-to-fill ratio = cinematic.
- **Replace the background** to match the requested scene, in soft shallow-DoF bokeh behind him.
- **Protect the face (baked in — reinforce it).** The engine always applies skin fidelity (`SKIN_FIDELITY`): no added wrinkles/texture/age, warm healthy tones. Never prompt "pores / skin texture / wrinkles / grain on skin" — those age the subject and make skin grey. For cool or neon scenes especially, keep a **warm key or warm bounce on the face** so skin doesn't read sickly.
- **Name a palette** — the grade (teal-and-steel, amber dusk, cool noir…) with warm natural skin.
- Pass `--no-cinematic` only for a deliberately flat/documentary look. (The geometry lock stays on regardless.)

```bash
python3 ~/.claude/skills/re-light/scripts/relight.py image \
  --frame "<frame_path>" --folder "<folder>" \
  --aspect-ratio "<aspect_ratio from prep>" \
  --prompt "<relight prompt>" \
  [--reference "<scene reference image path>"] \
  [--resolution 1K|2K|4K|8K] [--output-format png|jpeg|webp] \
  [--image-model google/nano-banana-3/edit]
```

If the user gave a reference image, pass `--reference`; in the prompt, call the subject frame "the first image" and the reference "the second image."

### Step 4 — APPROVAL GATE (do not skip)

Read the returned `still_path` and show the user. **Quote the expected video cost honestly and wait for explicit approval before the video step** — HappyWan Edit Video bills input + output (`2×` clip seconds: `$0.40/clip-s` at `1080p`, `$0.20/clip-s` at `720p`, `$0.10/clip-s` at `480p`). Changes? Re-run Step 3 (pennies per regen). Only proceed on a clear go.

### Step 5 — video (push the look onto the clip)

```bash
python3 ~/.claude/skills/re-light/scripts/relight.py video \
  --video "<original video path>" --still "<approved still_path>" --folder "<folder>" \
  --prompt "<transfer prompt>" \
  [--video-model alibaba/happy-wan/edit-video] \
  [--resolution 480p|720p|1080p] \
  [--reference "<optional extra reference image>"] \
  [--pad-seconds <sec>]
```

- **Transfer prompt tokens:**
  - For **HappyWan (default)**, reference the source video as **`Video 1`** and the approved still as **`Image 1`**, e.g. *"Match the lighting, color grade, and environment of Image 1 onto Video 1 while keeping the speaker's face, expression, lip movement, clothing, body motion, and voice intact."* (If you pass `@Video1`/`@Image1`, `relight.py` automatically normalizes them to `Video 1`/`Image 1` for HappyWan, and vice versa when Kling is selected.)
- **Animate the background subtly.** The engine bakes in an ambient-motion clause (subject stays locked, only the scene moves) — but *name the specific movers you see in the still*: e.g. haze/smoke drifting, a couple of lights slowly panning, beams shimmering, water rippling, foliage swaying, embers rising, clouds creeping. Keep it slow and chill — alive, not busy. `--no-motion` for a deliberately static background.
- **Default `alibaba/happy-wan/edit-video` at `1080p`.** Use `--resolution 720p` (half the cost) or `480p` (quarter cost) for fast drafts or budget runs. Switch to `--video-model kling/v4/video-to-video/edit` (3–30s) or `--video-model fal-ai/kling-video/o3/pro/video-to-video/edit` (3–10s) if the user explicitly wants Kling.
- **Frame-exact length is automatic** (see Hard constraints). The `video` step runs the edit model → conforms back to the source's exact fps/frame-count/length and remuxes the original source audio. The saved `relit-NN (C).mp4` already matches the input frame-for-frame — hand it over as-is, **don't trim or re-conform.** Intermediates (`_video-input.mp4`, `_video-raw.mp4`) are auto-deleted on a clean run.
- After it saves, give the user the output path. Audio is already remuxed from the original source. Mention it matches the source length frame-for-frame.

### Cost (quote before the video step)

Still costs reflect `google/nano-banana-3/edit` measured Dec 8, 2026 (~$0.05 at `1K`, ~$0.07 at default `2K`; `4K`/`8K` cost more).

**HappyWan Edit Video (default — `alibaba/happy-wan/edit-video`):**
Fal list rates are `$0.05/s` (`480p`), `$0.10/s` (`720p`), `$0.20/s` (`1080p`). Because `edit-video` bills **input duration + output duration (`2×` clip seconds)**, effective per-clip-second cost is `$0.10/s` (`480p`), `$0.20/s` (`720p`), and `$0.40/s` (`1080p`):

| Clip length | HappyWan 720p (2×) | HappyWan 1080p (2×) | + still (2K) | All-in (720p / 1080p) |
|---|---|---|---|---|
| 5s | ~$1.00 | ~$2.00 | ~$0.07 | ~$1.07 / ~$2.07 |
| 10s | ~$2.00 | ~$4.00 | ~$0.07 | ~$2.07 / ~$4.07 |
| 20s | ~$4.00 | ~$8.00 | ~$0.07 | ~$4.07 / ~$8.07 |
| 45s (max) | ~$9.00 | ~$18.00 | ~$0.07 | ~$9.07 / ~$18.07 |

**Kling O3 Pro / O1 (optional `--video-model fal-ai/kling-video/o3/pro/video-to-video/edit`, 3–10s only):**
Billed on padded length (source + ~0.5s) at ~$0.168/sec (~$0.92 for 5s, ~$1.68 for ~9.5s + ~$0.07 still).

## Output structure (mirrors media-gen)

```
~/Documents/Relight/2026-06-16-relight-jungle/
├── relight.md            # prompts, models, params, timestamps
├── source-frame (C).png  # extracted reference frame
├── still-01 (C).png      # Nano Banana 3 relit still
└── relit-01 (C).mp4      # final relit clip, original audio remuxed
```

Regenerating within a session increments the index (`still-02 (C).png`, `relit-02 (C).mp4`). The `relit-NN (C).mp4` is already conformed to the source's exact fps/length; the `_video-input.mp4` / `_video-raw.mp4` intermediates are auto-deleted on a clean run (left behind only if the conform failed, for debugging).

## Rules of thumb

- **Approval gate is non-negotiable** — never run the video step without the user seeing and approving the still and cost estimate.
- **Identity first.** If Nano Banana 3 drifts the face, re-roll the still; don't push a bad reference to video.
- **Output already matches the source frame-for-frame.** The video step conforms the edited video back to exact source fps/frames/length + original audio. Never hand-trim or re-conform the result. If `exact_length_match` is `false`, say so and inspect rather than papering over it.
- **Respect model duration caps.** Reject clips >45s for HappyWan (or >30s for Kling 4.0, >10s for Kling O3/O1) and tell the user to trim.
- **Preserve the `(C)` suffix** on output filenames per global filename rule.
- **Errors:** `FAL_KEY not set` → user adds it to `~/.zshrc` (Mac/Linux) or `setx` (Windows). A `404` on a model → the `fal_id` drifted; check fal.ai/models and update the constant in `relight.py`. Dependency installs are automatic; if one fails (locked-down Python), the error prints the exact manual `pip install` command.

## Security & Permissions

**What this skill does:**
- Runs `ffmpeg`/`ffprobe` locally (system, or a pip-bundled `imageio-ffmpeg` it auto-installs) to validate clip duration, extract one reference frame, optionally tail-pad Kling inputs, and conform the edited video back to the source's exact fps/frame-count/length with original audio remuxed
- Auto-installs missing Python deps (`fal-client`, `imageio-ffmpeg`) from PyPI into the active interpreter, retrying with `--user` before giving up
- Uploads the source frame, optional reference image(s), and source video to Fal.ai, and calls two Fal models (`google/nano-banana-3/edit` for the still, and `alibaba/happy-wan/edit-video` by default or selectable Kling V2V edit models for video) using `FAL_KEY`
- Downloads the generated still and video (HTTPS-only — non-HTTPS result URLs are refused) into the configured output folder
- Reads `FAL_KEY` from the environment; on Unix only, recovers it from the user's shell profile if absent; if still missing, reads the fal.ai key from GenMedia's local `~/.genmedia/config.json` without printing it
- Uses the local GenMedia CLI as an upload fallback (`genmedia upload`) when direct `fal-client` upload fails

**What it does NOT do:**
- Does not post anywhere, touch any social account, or send data to any service other than Fal.ai and PyPI (for the one-time dependency install)
- Does not modify the original source clip
- Does not run shell strings (all subprocess calls use argument lists, not `shell=True`) and never logs or prints the API key
