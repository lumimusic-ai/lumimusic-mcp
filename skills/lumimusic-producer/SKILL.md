---
name: lumimusic-producer
description: End-to-end AI music production playbook for the LumiMusic Remote MCP server. Covers zero-credit songwriting, multi-model routing across V-series / Mureka / R-series, copyright-safe recovery, local audio workflows, stem splitting, and studio mastering.
---

# LumiMusic AI Music Producer Playbook

Use this skill whenever the user wants to compose songs, turn voice memos or reference audio into full productions, remix tracks, split stems, or master releases through the **LumiMusic MCP Server** (`https://mcp.lumimusic.ai/mcp`).

## 1. Session Bootstrap (Always First)

Before selecting a model, custom voice, or lossless export option, call `get_account_status`:
- Check `creditsBalance` and `plan` (Free vs Starter/Lite vs Pro vs Unlimited / active Credit Pack).
- Inspect `generationModels` to see which models are `unlocked`.
- Check `customVoices` (`voiceId`, `name`, `readyForMureka`) if the user asks to sing with their own voice profile.
- Check `downloadPermissions` so you set accurate expectations for MP3, stems, and lossless WAV/FLAC links.

## 2. Zero-Credit Songwriting & Style Tagging

Do NOT waste credits on vague one-sentence prompts when the user wants a polished song. Draft structured lyrics and English style tags directly in your reply first, then call `generate_music` with `customMode: true`:

- **Section metatags** on their own lines: `[Intro]`, `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Verse 2]`, `[Bridge]`, `[Drop]` / `[Guitar Solo]`, `[Outro]`.
- **Length**: 16–36 lines across 4–6 sections works best for a balanced 2.5–4 minute song.
- **Style formula (4–6 comma-separated English descriptors)**:
  1. Primary genre & era (e.g., `nostalgic 80s city pop`)
  2. Tempo & groove (e.g., `116 BPM, tight slap bass groove`) — omit numeric BPM on `remix_music` or when passing `referenceMusicId` / `referenceUploadId` unless the user explicitly asks to change tempo
  3. Core instruments (e.g., `Rhodes electric piano, shimmering chorus guitar, crisp drum machine`)
  4. Vocal character (e.g., `warm airy female vocal, intimate close-mic phrasing`) — omit vocal tags when `instrumental: true` or when using a custom `voiceId`
  5. Mix aesthetic (e.g., `wide stereo polish, clean modern master`)
- **Hard guardrails**:
  - Never include real artist, band, producer, or copyrighted song names anywhere in `prompt`, `style`, or `lyrics`. Translate references into concrete sonic traits.
  - Never put durations or timestamps (like `3 minutes` or `20s intro`) in text prompts. On `V5` / `V5_5` (`customMode: true`, no reference audio), use `durationMode: "set"` + `durationSeconds` (`10..360`).

## 3. Multi-Model Routing Strategy

| Model Family | Keys | Credits (2 songs) | Plan Gate | Best Used For |
| --- | --- | --- | --- | --- |
| **V-Series** | `V4_5ALL`, `V5`, `V5_5` | 10 cr | `V4_5ALL` Free+; `V5`/`V5_5` Starter+ | Best value, creative sliders (`styleWeight`, `weirdnessConstraint`, `audioWeight`, `variety`), target `durationSeconds` (`V5`/`V5_5`), word-level `timestamped_lyrics`, reference audio |
| **Mureka** | `M9`, `M9_5` | 10 cr (`M9`), 15 cr (`M9_5`) | `M9` Free+; `M9_5` Starter+ | Long-form melodies, multilingual vocals (EN/ZH/JA/KO/ES), **custom voices (`voiceId`)**, reference audio. Note: custom vocal lyrics must be `>= 50` characters |
| **R-Series** | `R1`, `R2` | 20 cr | `R1` Free+; `R2` Starter+ | Rich acoustic/cinematic realism and independent copyright-block fallback |

### Copyright-Block Recovery Protocol
If `wait_for_task` returns `errorCode: "content_copyright_detected"` or `"source_matches_existing_work"`:
1. Confirm `refunded: true` (credits are refunded automatically).
2. Scrub every artist, band, or copyrighted title reference into pure sonic descriptors.
3. Follow `recoveryHint.recommendedModels` to switch to an alternate provider family (e.g., V-series -> `R2`/`M9_5` or `R1`/`M9`).
4. If switching increases credit cost (`requiresUserConfirmationForCostIncrease: true`), briefly ask the user to confirm the new credit cost before resubmitting.

## 4. Async Polling Pattern

Creation, extension, remix, cover, vocal/instrumental layering, stem separation, and mastering tasks run asynchronously (typically 30–120s):
1. Submit the task tool and note the returned `taskId`.
2. Loop `wait_for_task(taskId=...)` (polls up to 20s per call) until `status` is `"completed"` or `"failed"`.
3. Present track titles, `musicId` (`"{taskId}_{audioIndex}"`), durations, web preview links, and available download links clearly.

## 5. Local & External Audio Pipelines

- **Library track**: pass `musicId` (`"{taskId}_{audioIndex}"`) directly.
- **External HTTPS URL**: call `prepare_audio_source(sourceUrl=...)` to get a validated `uploadId`.
- **Local file on disk**: call `prepare_audio_source()` (no `sourceUrl`) to mint a single-use HTTP `PUT` upload URL, upload the file (MP3/WAV/FLAC/OGG/WebM/M4A, `<= 20 MB`, `<= 8 min`), then pass the returned `uploadId` to:
  - `analyze_music` (2 cr, MP3/WAV/M4A `<= 15 MB`) -> extracts BPM, key, structure, and a recreation prompt.
  - `generate_music(referenceUploadId=...)` (MP3 only) -> creates original songs inspired by the reference.
  - `remix_music`, `extend_music`, `cover_with_voice`, `layer_vocals_or_instrumental`, `separate_audio`, or `master_and_export(action="master")`.

## 6. Post-Production & Release Pipeline

1. Organize keeper takes with `manage_workspaces` (`create_workspace`, `move_tracks`, `toggle_favorite`, `rename_track`).
2. Split stems with `separate_audio` (`separate_vocal` 2-stem / `split_four_stem` 4-stem at 10 cr; `split_stem` 12-stem at 50 cr on Starter+).
3. Finalize release masters with `master_and_export`:
   - `action="master"` (10 cr, genre preset or custom reference track; `mp3`, `wav`, or `flac`).
   - `action="export_wav"` (0 cr, Pro+/Credit Pack) + poll `wait_for_task(target="wav_export", musicId=...)`.
   - `action="timestamped_lyrics"` (0 cr, Starter+/Credit Pack, V-series vocal tracks) -> word-level timestamps + `.lrc` karaoke output.
