# Gemmy

Gemmy is a small one-shot llama.cpp CLI. It can answer a prompt directly, attach media files, or run constrained local worker tasks.

## LLM Model Selection

Gemmy has a small built-in model registry and persists your default choice.

Built-in models:

```text
gemma-4-12b      Gemma 4 12B IT QAT (no draft)
gemma-4-12b-mtp  Gemma 4 12B IT QAT + MTP draft (64K f16 tool/default)
gemma-4-26b-mtp  Gemma 4 26B A4B IT QAT + MTP draft (64K fast default)
gemma-4-26b-mtp-80k  Gemma 4 26B A4B IT QAT + MTP draft (80K fast override)
gemma-4-26b-mtp-q8  Gemma 4 26B A4B IT QAT + MTP draft (q8 creative/humanizer)
gemma-4-26b-mtp-q5  Gemma 4 26B A4B IT QAT + MTP draft (128K scriptwriter quality)
gemma-4-26b-mtp-256k  Gemma 4 26B A4B IT QAT + MTP draft (256K fit-managed context)
qwen3.6-27b-gianni-mtp  Qwen3.6 27B Gianni IQ4_XS pure + MTP (98K long context)
```

MTP presets use speculative decoding. The 12B MTP preset pairs `unsloth/gemma-4-12B-it-qat-GGUF:UD-Q4_K_XL` with the official `mtp-gemma-4-12B-it.gguf` drafter from the same repo. It uses 65,536 context with f16 target/draft KV and `--ubatch-size 1024`; local probes kept generation around 77 tok/s near a 57.8K filled prompt, while q8 target KV fell to about 57 tok/s at the same fill. The 26B MTP preset pairs `unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL` with the draft model from `Janvitos/gemma-4-26B-A4B-it-qat-assistant-MTP-Q8_0-GGUF`. Draft GGUFs must be present locally (downloaded via `huggingface-cli` or LM Studio) so llama-server can load them with `--model-draft`.

The Gemma 4 26B MTP presets use llama.cpp b9692 or newer. `gemma-4-26b-mtp` is the fast default with 65,536 context, q4 target/draft KV, fixed `-ngl 99`, and `--ctx-checkpoints 0`; local probes kept generation around 119 tok/s near a 58.8K filled prompt. `gemma-4-26b-mtp-80k` is the larger fast override with 81,920 context and `--ubatch-size 1024`; local probes kept generation around 111 tok/s near a 74.5K filled prompt. `gemma-4-26b-mtp-q8` is the creative/humanizer default with 73,728 context, q8 target KV, q4 draft KV, and `--ctx-checkpoints 0`; local probes kept generation around 95 tok/s near a 66.6K filled prompt. `gemma-4-26b-mtp-q5` remains available as a q5 comparison preset. `gemma-4-26b-mtp-256k` omits fixed `-ngl` so llama.cpp `--fit` can choose the offload plan, and uses q4 target/draft KV, `--kv-unified`, `--batch-size 1024`, and `--ubatch-size 256`.

The Qwen3.6 Gianni preset uses the local GGUF at `F:\Models\qwen3.6-27b-mtp-v2-gianni\qwen3.6-27b-IQ4_XS-pure-with-MTP-IQ4.gguf` with native single-file MTP, 98,304 context, `--parallel 1`, q5/q4 KV cache, and `--spec-draft-n-max 2`. Local benchmarks on the RTX 5060 Ti 16 GB path show about 37-42 tok/s at 64K-98K context.

Switch models for a single run:

```powershell
gemmy "Summarize this" --model gemma-4-26b-mtp
gemmy "Summarize this larger context" --model gemma-4-26b-mtp-80k
gemmy "Write this scene" --model gemma-4-26b-mtp-q8
gemmy "Summarize this giant context" --model gemma-4-26b-mtp-256k
gemmy "Summarize this large repo context" --model qwen3.6-27b-gianni-mtp
```

Persist the default for future runs:

```powershell
gemmy --set-default-model gemma-4-26b-mtp
# or
gemmy models --set-default gemma-4-26b-mtp
```

List available models:

```powershell
gemmy models
```

The default is saved to `%APPDATA%\gemmy\config.json`. Task subcommands (`image`, `thumbnail`) use the persisted default unless you override them with `--gemmy-model`:

```powershell
gemmy image "a cat" --gemmy-model gemma-4-26b-mtp
```

You can still pass a custom HF reference or local path to `--model` directly; it will be treated as a custom model with no draft support.

## Persistent Server

Start a keep-warm `llama-server.exe` with Gemmy's model presets and default args:

```powershell
gemmy server --model qwen3.6-27b-gianni-mtp
```

The server listens on `http://127.0.0.1:8080` by default and stays up until you stop it with Ctrl+C. Use the saved default model by omitting `--model`, or choose another port:

```powershell
gemmy server --port 8123
```

When a Gemmy-managed server is already running, GPU-heavy generation commands such as `image`, `video`, `tts`, and `audio` temporarily unload `llama-server.exe` for VRAM and then restore the same model/port afterward. The restore state is stored in `%APPDATA%\gemmy\server-state.json`; Gemmy only restores when that managed server was actually responding before the GPU handoff.

### Reasoning / Thinking Traces

Gemmy defaults to `--reasoning off` on all internal llama-server starts so planning and chat stay deterministic. You can override this with `--reasoning` on most commands that start an LLM server:

```powershell
# One-shot chat with reasoning traces
gemmy "Explain quantum computing like I'm five" --reasoning

# Persistent server with reasoning enabled
gemmy server --reasoning

# Planning tasks with reasoning
gemmy image "a cyberpunk street market" --reasoning
gemmy thumbnail "moonlit ocean with text DEEP SLEEP" --reasoning
gemmy video "slow dolly through a neon alley" --reasoning
gemmy humanize --file draft.md --reasoning --model gemma-4-26b-mtp-q8
gemmy reel "artificial intelligence" --seconds 36 --scenes 8 --reasoning
```

When `--reasoning` is set, Gemmy strips the default `--reasoning off` from server args before starting llama-server, letting the model default to `auto`. In verbose mode, reasoning traces are printed to stderr. Note that reasoning may leak into structured tool output (JSON plans, scripts), so use it selectively.

Commands that do **not** support `--reasoning` (they do not start an LLM server):

```text
tts, audio, caption, image-video, kimodo, review-video, research
```

Commands that **do** support `--reasoning`:

```text
one-shot chat, server, image, thumbnail, video, reel, humanize
```

## Ask

```powershell
gemmy "Summarize this file" C:\path\to\file.wav
```

For normal chat, quotes are optional when you are not attaching files:

```powershell
gemmy do you know what tools you have access to?
```

Gemmy treats trailing arguments that exist on disk as file attachments and combines the earlier words into the prompt:

```powershell
gemmy summarize this audio C:\path\to\file.wav
gemmy what is in this image C:\path\to\image.png
```

Image attachments are sent to the multimodal Gemma model as actual image inputs, not text-only file paths. This is validated with `gemma-4-12b-mtp`; `gemma-4-26b-mtp` uses the same chat/file attachment path.

Normal chat also receives Gemmy's local tool registry as context, so it can answer questions about the `tts`, `image`, `thumbnail`, `video`, `reel`, `kimodo`, `caption`, `image-video`, `layer-scene`, `review-video`, and `humanize` commands accurately. Obvious generation requests are routed to the matching tool automatically:

```powershell
gemmy create a YouTube thumbnail for Deep Sleep Music
gemmy turn this sentence into text to speech
```

Use the explicit subcommands when you want full control over flags like output paths, seeds, dimensions, engines, or planning mode.

For multi-step work, use `gemmy agent`. It asks Gemma 4 12B to plan and control schema-valid Gemmy commands, and uses Gemma 4 26B as a specialist for creative, code, visual, or critique notes:

```powershell
gemmy agent "make a product ad package with generated art, narration, and music" --dry-run
gemmy agent "make a 12 second product spot for a neon soda can" --preset product-spot --auto-continue --review --out outputs\agent_runs\neon_can
gemmy agent "build a custom HyperFrames scene beyond the built-in image-video presets" --skill-preset hyperframes --dry-run
gemmy agent "make a layered faceless short from generated background and product assets" --skill-preset faceless-layer-scenes --dry-run
gemmy agent --resume outputs\agent_runs\neon_can\agent-state.json
```

The agent writes `agent-state.json`, `agent-report.md`, and per-step logs under the run directory. Child execution is constrained to Gemmy commands and validated against `gemmy capabilities --json`; model output is not run as shell script. It can repair/retry failed steps, continue from discovered artifacts with `--auto-continue`, bias planning through media presets, load external `SKILL.md` guidance with `--skill` / `--skills-dir` / `--skill-preset hyperframes` / `--skill-preset faceless-layer-scenes`, and run `--review` for video-review plus a sampled contact sheet passed to specialist critique. Product/ad multi-scene runs derive a continuity contract so hook templates, proof scenes, CTA typography, and final assembly keep the same product/style anchor and pass generated product media into custom HyperFrames scenes.

Plain-language routing uses saved tool defaults unless you mention an engine in the prompt:

For browser-rendered still-image motion, use `image-video`. Add `--focus-query`
to have LocateAnything aim the zoom/pan at a product, face, object, or title in
the image. The lower-level `hyperframes-motion` command keeps or inspects the
generated project. For LawDIS-powered faceless-content layered motion, use
`layer-scene`: it extracts foreground assets with `remove-bg --hq`, writes a
layer manifest, then renders a constrained HyperFrames scene with depth motion,
contact shadows, and optional caption text. For fully custom HyperFrames layouts/animation,
`hyperframes-code` asks Gemma 4 26B to author or edit a sandboxed `index.html`,
renders it, and rejects mostly black output:

```powershell
gemmy image-video outputs\krea_realtest_stack_strong.png --motion kenburns-left --seconds 4 --fps 30 --output outputs\hf_push.mp4
gemmy image-video outputs\product.png --motion push-in-deep --focus-query "the product" --seconds 4 --output outputs\product_focus.mp4
gemmy hyperframes-motion outputs\krea_realtest_stack_strong.png --motion pull-out --project-dir outputs\hf_pull_project --output outputs\hf_pull.mp4
gemmy layer-scene outputs\background.png --asset outputs\product.png --asset-prompt "the product" --preset still-image-animation --caption "hidden detail" --output outputs\layered_scene.mp4
gemmy hyperframes-code "4 second neon kinetic typography intro that says GEMMY BUILDS THE SCENE" --seconds 4 --output outputs\hf_custom.mp4
```

For reusable word-timed captions on an existing MP4, use `caption`. If you
do not pass a transcript, Gemmy transcribes with Parakeet v2 first; if you
already have a Parakeet-style transcript JSON, pass it to skip ASR:

```powershell
gemmy caption outputs\scene.mp4 --output outputs\scene_captioned.mp4
gemmy caption outputs\scene.mp4 --transcript outputs\scene.transcript.json --style highlight --position lower --output outputs\scene_captioned.mp4
```

For controllable 3D human motion, use `kimodo`. It runs NVIDIA Kimodo SOMA
Rigplay v1.1, writes the raw Kimodo NPZ motion artifact, can export BVH, and
renders a five-skin solid SOMA preview MP4 by default so the motion can be
judged quickly. Use `--preview-style skeleton` for the diagnostic skeleton
preview, or a named skin such as `--preview-style green-data-runner` for one
clean production-oriented character clip:

```powershell
gemmy kimodo "A person walks forward, stops, and points at a screen." --duration 5 --output outputs\kimodo_walk.npz
gemmy kimodo "A person follows a curved path while presenting." --root-waypoint 0:0:0 --root-waypoint 90:1.0:0.8 --root-waypoint 180:0.0:1.6 --output outputs\kimodo_path.npz --bvh
```

For vertical Shorts/Reels motion templates, use `shorts-motion`:

```powershell
gemmy shorts-motion --list
gemmy shorts-motion kinetic-hook --set w1=WAIT --set w2="WATCH THIS" --output outputs\shorts_hook.mp4
gemmy shorts-motion result-first-hook --set resultNumber=42K --set resultUnit=views --output outputs\shorts_result.mp4
```

```powershell
gemmy tool-defaults
gemmy tool-defaults set image krea2
gemmy tool-defaults set tts ult-tts
gemmy tool-defaults set audio stable-audio-3-medium

gemmy use krea to make a moonlit forest portal
gemmy use ideogram to make a thumbnail that says DEEP SLEEP
gemmy use ult tts to narrate welcome to the channel
gemmy use stable audio medium to make a thunder sound effect
```

By default Gemmy starts a temporary `llama-server.exe`, sends one request, then shuts it down. To use an existing server:

```powershell
gemmy "Return JSON only" --server-url http://127.0.0.1:8080
```

## General Audio

`audio` is the general Stable Audio 3 surface for music, ambience, and sound effects.

```powershell
gemmy audio `
  "cinematic trailer hit with deep sub impact and metallic tail" `
  --mode sfx `
  --seconds 8 `
  --output C:\Projects\gemmy\outputs\trailer_hit.wav

gemmy audio `
  "45 second cyberpunk synthwave loop, 120 bpm, punchy drums" `
  --mode music `
  --seconds 45

gemmy audio `
  "forest rain ambience with distant thunder" `
  --mode ambience `
  --minutes 2
```

Mode defaults:

```text
sfx       8 seconds
music     60 seconds
ambience  120 seconds
```

Use `--dry-run-plan --plan-out <path>` to inspect the one-segment Stable Audio 3 plan without rendering.

### Backup Scripts

Gemmy keeps non-runtime snapshots of external inference code in `backup_scripts`. These are recovery/reference copies only; Gemmy still runs the canonical source projects.

```text
C:\Projects\gemmy\backup_scripts\stable-audio-3
C:\Projects\gemmy\backup_scripts\magenta-realtime
C:\Projects\gemmy\backup_scripts\ideogram4
C:\Projects\gemmy\backup_scripts\slot-studio-qwen-image-service
C:\Projects\gemmy\backup_scripts\zonos2
```

The backups intentionally include code, manifests, and key docs only; they do not include model weights, `.venv`, generated media, logs, or caches. See `C:\Projects\gemmy\backup_scripts\README.md` for refresh, compare, and restore commands.

## Research

`research` performs real web/source work and writes durable artifacts for scripts and Gemmy production projects. It ensures the Gemmy local server is ready for the selected `gemmy/...` OpenCode model, auto-starts it when needed, runs OpenCode with Exa `websearch`/`webfetch`, asks it to fetch sources before extracting claims, keeps source URLs, and writes a brief. If OpenCode fails or exits without the required artifacts, Gemmy falls back to direct DuckDuckGo HTML search plus source-page fetches and writes the same artifact contract from real web sources.

```powershell
gemmy research `
  "why sodium ion batteries matter for grid storage" `
  --format youtube-short `
  --out C:\Projects\gemmy\outputs\sodium_ion_short
```

Outputs:

```text
<out>\research\sources.json
<out>\research\claims.json
<out>\research\notes.md
<out>\brief.md
```

Gemmy carries a repo-local `opencode.jsonc` that defines the `gemmy/gemma-4-12b-mtp` OpenAI-compatible provider against the local Gemmy server. `gemmy research` sets `OPENCODE_ENABLE_EXA=1` so OpenCode can use its hosted Exa search tool with no API key. The direct fallback is intentionally simpler than OpenCode research, but it preserves the `sources.json`, `claims.json`, `notes.md`, and `brief.md` contract so agent workflows can continue. If research auto-starts the server, it stops that server when the run finishes; use `--keep-server-warm` only when you want it left running.

## Extension Architecture

Gemmy should evolve as a small Rust orchestrator with typed task modules and external model workers, not as one growing `main.rs`. The current architecture notes and migration plan live here:

```text
C:\Projects\gemmy\docs\EXTENSION_ARCHITECTURE.md
```

List the current local task registry:

```powershell
gemmy tools
```

Current TTS targets are `tts.ult-tts`, `tts.dots-tts-soar`, `tts.zonos2`, and `tts.higgs-audio-v3`; ult-tts is the default.

Callable generation commands:

```powershell
# OpenCode + Exa/webfetch research pack with direct web fallback.
gemmy research `
  "why sodium ion batteries matter for grid storage" `
  --format youtube-short `
  --out C:\Projects\gemmy\outputs\sodium_ion_short

# Save a reusable voice profile once. The cached transcript is reused by ult-tts and Higgs.
gemmy tts `
  --save-profile samantha `
  --speaker-audio C:\Users\Steve\Downloads\her_prompt_trimmed.wav `
  --reference-text "Reference clip transcript"

# ult-tts narration TTS through repo-local Qwen3-TTS. Uses the known local default speaker reference when present.
# Speaker cloning supports --speaker-audio, saved Gemmy --profile, Resemble Enhance by default, and optional --best-of.
gemmy tts `
  "This is narration text." `
  --output C:\Projects\gemmy\outputs\narration.wav

# dots.tts SOAR narration TTS remains available explicitly. Speaker cloning auto-transcribes --speaker-audio with Parakeet v2 unless --reference-text is supplied.
# Gemmy rejects obviously truncated DOTS output and retries cloning with an expanded patch budget.
gemmy tts `
  "This is narration text." `
  --engine dots-tts-soar `
  --output C:\Projects\gemmy\outputs\dots_narration.wav

# Zonos2 narration TTS remains available explicitly. Uses the known local speaker reference by default when present.
gemmy tts `
  "This is narration text." `
  --engine zonos2 `
  --output C:\Projects\gemmy\outputs\zonos_narration.wav

# Higgs Audio v3 narration TTS through native CUDA inference at C:\Projects\gemmy\runtimes\higgs-audio-v3.
# Higgs accepts upstream inline control tokens and can reuse saved Gemmy profiles without retranscribing.
# Use only supported tags; unknown tags or natural-language stage directions can be spoken literally.
# Set GEMMY_HIGGS_NATIVE_ROOT if the checkout moves.
gemmy tts `
  "<|emotion:amusement|><|prosody:expressive_high|>This is narration text." `
  --engine higgs-audio-v3 `
  --profile samantha `
  --output C:\Projects\gemmy\outputs\higgs_narration.wav

# Krea 2 is the default image generation lane for normal text-to-image work.
gemmy image `
  "editorial product photograph of a cobalt glass hummingbird, faceted translucent blue glass body, polished chrome beak, suspended on a matte charcoal plinth, crisp commercial studio lighting, shallow depth of field, clean shadow, high-end catalog composition" `
  --output C:\Projects\gemmy\outputs\krea2.png

# Ideogram 4 image generation. Explicit Ideogram uses sd.cpp Q8 GGUF; the no-flags Q8 path uses TurboTime at 8 steps.
gemmy image `
  "premium cinematic glass cube on a dark reflective floor" `
  --engine ideogram4 `
  --output C:\Projects\gemmy\outputs\image.png

# Real transparent Ideogram PNG through Gemmy's protected custom sd.cpp binary.
# The planner uses Ideogram's exact transparent-background caption wording; the
# custom output pass writes an RGBA PNG with feathered, decontaminated edges.
gemmy image `
  "polished scarlet retro rocket game icon" `
  --engine ideogram4 `
  --transparent `
  --output C:\Projects\gemmy\outputs\rocket-transparent.png

# Ideogram dimensions must be multiples of 16, 256-2048 per side, aspect ratio up to 6:1.
# Useful native sizes: 1024x1024, 1536x1024, 1024x1536, 1920x1088, 2048x768, 1024x1792, 1600x400.
# Exact 6:1 panorama sizes: 1536x256, 1920x320, and 2016x336 (largest exact 6:1 size).
# Local official Ideogram refs live in docs\ideogram4\inference.md and docs\ideogram4\prompting.md.

# LocateAnything-3B standalone visual grounding. Writes JSON boxes plus an annotated image.
# NVIDIA licenses this checkpoint for non-commercial academic/non-profit research only.
gemmy locate `
  C:\path\to\source.png `
  "the two armored cats" `
  --task multi `
  --output C:\Projects\gemmy\outputs\cats.locate.json `
  --annotated-output C:\Projects\gemmy\outputs\cats.locate.png

# Enhance a manual or located bbox into Ideogram/Krea/LawDIS-ready region captions.
# Bboxes default to Ideogram [y_min,x_min,y_max,x_max] normalized 0-1000.
gemmy caption-region `
  C:\path\to\source.png `
  "hero subject" `
  --bbox 180,120,720,540 `
  --output C:\Projects\gemmy\outputs\hero-region.json

# Image + text -> Ideogram generation with grounded source composition.
# Gemmy gives its multimodal prompt planner the actual source image plus
# LocateAnything's Ideogram-native [y_min,x_min,y_max,x_max] layout evidence
# plus caption-region crop descriptions for stronger object desc fields.
# The image supplies pose, depth, overlap, scale, and scene composition.
# Grounded planning defaults to gemma-4-26b-mtp-q5; --gemmy-model overrides it.
gemmy image `
  "Reimagine the two subjects as polished brass clockwork guardians" `
  --engine ideogram4 `
  --grounding-image C:\path\to\source.png `
  --grounding-query "the two armored cats" `
  --grounding-task multi `
  --output C:\Projects\gemmy\outputs\grounded-generation.png

# Ideogram 4 legacy NF4/Python path. Use this for exact main/uncond/both LoRA targeting
# or Hugging Face LoRA specs.
gemmy image `
  "premium cinematic glass cube on a dark reflective floor" `
  --engine ideogram4 `
  --quantization nf4 `
  --lora jmanhype/Ektachrome-LoRA-v1-Ideogram-v4 `
  --lora-strength 0.6 `
  --output C:\Projects\gemmy\outputs\image-lora.png

# Ostris TurboTime shortcut on the sd.cpp Q8 path. Defaults to 4 steps,
# CFG 1, main-only/no unconditional branch. Pass --steps 8 or --steps 12 when useful.
gemmy image `
  "premium cinematic glass cube on a dark reflective floor" `
  --engine ideogram4 `
  --ostris-turbotime `
  --output C:\Projects\gemmy\outputs\image-turbotime.png

# Ostris unconditional LoRA. On sd.cpp this is a prompt/global LoRA tag and uses
# the slower unconditional branch. For exact Python branch replacement, add --quantization nf4.
gemmy image `
  "premium cinematic glass cube on a dark reflective floor" `
  --engine ideogram4 `
  --ostris-uncond-lora `
  --output C:\Projects\gemmy\outputs\image-uncond-lora.png

# LTX 2.3 video generation through native sd.cpp. Use it sparingly for slow
# camera motion, ambience, product reveals, and simple movement; fast action,
# walking crowds, sports, or complex human movement are not reliable one-pass
# targets on local hardware.
gemmy video `
  "cinematic macro shot of a luxury skeleton wristwatch on black velvet, gears turning, slow camera push in" `
  --preset ltx2-draft-good `
  --output C:\Projects\gemmy\outputs\watch_draft.avi

# Faster draft with CacheDIT. Use this for concept checks, not final review.
gemmy video `
  "rainy neon alley tracking shot, reflective pavement, slow forward camera movement" `
  --preset ltx2-draft-cache `
  --output C:\Projects\gemmy\outputs\alley_draft_cache.avi

# Final LTX 2.3 render. sd.cpp aligns 1280x720 to 1280x736 internally.
gemmy video `
  "cinematic macro shot of a luxury skeleton wristwatch on black velvet, gears turning, slow camera push in" `
  --preset ltx2-final `
  --output C:\Projects\gemmy\outputs\watch_final.avi

# Composite showcase reel: 26B writes the narration/script, 12B plans the tool
# steps, then Gemmy renders Ideogram stills, ult-tts narration, Stable Audio
# music, image-video motion clips, and the final MP4.
gemmy reel `
  "artificial intelligence" `
  --seconds 36 `
  --scenes 8 `
  --output C:\Projects\gemmy\outputs\ai_showcase_reel.mp4

# Mixed-media reel: Gemmy plans 5 Ideogram/image-video still scenes and 3 LTX
# generated video scenes, normalizes them, then assembles one final MP4.
gemmy reel `
  "artificial intelligence product launch with 5 pictures and 3 generated videos" `
  --seconds 36 `
  --scenes 8 `
  --images 5 `
  --videos 3 `
  --ltx-preset ltx2-draft-good `
  --output C:\Projects\gemmy\outputs\ai_mixed_reel.mp4

# Optional LTX MSR support. With --reference-image, Gemmy expands the image(s)
# into a Licon-style control-video guide and applies the verified Licon MSR LoRA.
gemmy video `
  "ancient rain-soaked village chase scene, two detailed characters, flowing robes, lantern reflections" `
  --preset ltx2-draft-fast `
  --msr-lora `
  --reference-image C:\Projects\gemmy\outputs\ideogram_sdcpp_gemmy_smoke.png `
  --output C:\Projects\gemmy\outputs\msr_lora_draft.avi

# Deterministic still-image to video. This is the reusable HyperFrames motion
# library: pan/zoom/hold/drift/float/Ken Burns motion from one image. Use
# --focus-query to locate a subject and aim the motion at it.
gemmy image-video `
  C:\Projects\gemmy\outputs\ideogram_sdcpp_gemmy_smoke.png `
  --motion kenburns-left `
  --seconds 5 `
  --width 1280 `
  --height 720 `
  --output C:\Projects\gemmy\outputs\ideogram_push_in.mp4

gemmy image-video `
  C:\Projects\gemmy\outputs\product.png `
  --motion push-in-deep `
  --focus-query "the product" `
  --seconds 4 `
  --output C:\Projects\gemmy\outputs\product_focus.mp4

# Other image-video motion presets:
# push-in, pull-out, pan-left, pan-right, pan-up, pan-down, drift, hold,
# gentle/deep/directional variants, float-up/down/left/right, hold-breathe,
# hold-soft-push, hold-soft-pull, kenburns-left/right/up/down.

# LawDIS-powered layered still-image animation for faceless videos. This extracts
# foreground assets with remove-bg --hq, then composites them over a background
# with HyperFrames depth motion, shadows, and an optional caption.
gemmy layer-scene `
  C:\Projects\gemmy\outputs\faceless_background.png `
  --asset C:\Projects\gemmy\outputs\product_asset.png `
  --asset-prompt "the product" `
  --preset still-image-animation `
  --caption "HIDDEN DETAIL" `
  --seconds 5 `
  --output C:\Projects\gemmy\outputs\layered_scene.mp4

gemmy still-animation `
  C:\Projects\gemmy\outputs\room_background.png `
  --asset C:\Projects\gemmy\outputs\prop_one.png `
  --asset C:\Projects\gemmy\outputs\prop_two.png `
  --preset faceless-parallax `
  --micro-passes 2 `
  --output C:\Projects\gemmy\outputs\faceless_parallax.mp4

# Use 26B for custom HyperFrames HTML in a sandboxed project, then render/validate.
gemmy hyperframes-code `
  "4 second vertical kinetic typography hook: GEMMY BUILDS THE SCENE" `
  --seconds 4 `
  --project-dir outputs\hf_custom_project `
  --output outputs\hf_custom.mp4

# Vertical Shorts/Reels template pack. Uses known templates from
# C:\Projects\hyperframes\shorts-motion-pack and repeatable element text swaps.
gemmy shorts-motion `
  result-first-hook `
  --set resultNumber=42K `
  --set resultUnit=views `
  --set topLabel=PROOF `
  --output C:\Projects\gemmy\outputs\shorts_result_first.mp4

# Generate an exact 6:1 Ideogram panorama, then turn it into one continuous
# 61-second 1080x1920/30fps Shorts or TikTok pan with eased endpoints and no cuts.
gemmy image `
  "one continuous panoramic journey through an Art Deco city from dawn to night" `
  --engine ideogram4 `
  --width 2016 --height 336 `
  --steps 8 --guidance 1 --skip-uncond --ostris-turbotime `
  --output C:\Projects\gemmy\outputs\art_deco_panorama.png

gemmy image-video `
  C:\Projects\gemmy\outputs\art_deco_panorama.png `
  --motion shorts-pan-right `
  --output C:\Projects\gemmy\outputs\art_deco_short.mp4

# A 6:1 source spans 10 2/3 viewports at 9:16. Exactly ten viewports is
# 5.625:1; 1440x256 is the matching Ideogram size.

# Humanizer pass for scripts, docs, posts, or notes. The rewrite rules are local
# in docs\HUMANIZER_SKILL.md, so this does not need to fetch the upstream skill.
gemmy humanize `
  --file C:\Projects\gemmy\outputs\script_draft.md `
  --output C:\Projects\gemmy\outputs\script_humanized.md

gemmy humanize `
  "Great question! Here is a pivotal and comprehensive overview..." `
  --model gemma-4-26b-mtp-q5

# Marlin-2B video review. Default mode writes dense scene + timestamped event JSON.
gemmy review-video `
  C:\Projects\gemmy\outputs\watch_draft.avi `
  --output C:\Projects\gemmy\outputs\watch_draft.marlin.json

# Temporal grounding: find when a described event happens in the video.
gemmy review-video `
  C:\Projects\gemmy\outputs\watch_draft.avi `
  --find "the camera pushes toward the watch face" `
  --output C:\Projects\gemmy\outputs\watch_find.marlin.json

# Audio-aware review: run Parakeet v2 ASR first, then feed the transcript into Marlin.
gemmy review-video `
  C:\Users\Steve\Videos\tiktok-viral\final_v4.mp4 `
  --transcribe `
  --output C:\Projects\gemmy\outputs\final_v4.marlin.json

# Try Nemotron 3.5 ASR explicitly when multilingual coverage matters.
gemmy review-video `
  C:\Users\Steve\Videos\tiktok-viral\final_v4.mp4 `
  --transcribe `
  --asr-model nemotron `
  --asr-target-lang auto `
  --output C:\Projects\gemmy\outputs\final_v4.nemotron.marlin.json

# General Stable Audio 3 generation for SFX, music, and ambience.
gemmy audio `
  "cinematic trailer hit with deep sub impact and metallic tail" `
  --mode sfx `
  --seconds 8 `
  --output C:\Projects\gemmy\outputs\hit.wav

# Ideogram 4 YouTube thumbnail base art with premium bbox/text-aware JSON
# planning: one clear click-driving idea, phone-readable title text, strong
# subject hierarchy, clean title space, and deliberate object/text boxes.
gemmy thumbnail `
  "Thumbnail for Deep Sleep Music with moonlit ocean and text DEEP SLEEP" `
  --output C:\Projects\gemmy\outputs\thumbnail.png

# Krea 2 thumbnail lane using IdeoKrea for Ideogram-style structured prompting.
gemmy thumbnail `
  "AI automation thumbnail with text STOP WASTING TIME, shocked creator, glowing workflow dashboard" `
  --engine krea2 `
  --style-preset ideokrea `
  --output C:\Projects\gemmy\outputs\thumbnail-ideokrea.png

# Flux.2 Klein 9B is edit-only in Gemmy through sd.cpp Q8 GGUF.
# `--plan-in` preserves the exact edit text.
gemmy image `
  "Make the raccoon a dragon" `
  --engine flux2-klein-9b `
  --input-image C:\Users\Steve\Downloads\1000019881.jpg `
  --plan-in C:\Projects\gemmy\outputs\flux_edit_raccoon_dragon_plan.json `
  --output C:\Projects\gemmy\outputs\flux_edit_raccoon_dragon_warm.png `
  --seed 8

# Flux multi-reference editing. Repeat `--reference-image` for style, material,
# object, character, or scene references.
gemmy image `
  "Transform only the flowing orange fabric into reflective liquid chrome material using the reference image" `
  --engine flux2-klein-9b `
  --input-image C:\Projects\gemmy\outputs\flux_multiref\base_dancer.png `
  --reference-image C:\Projects\gemmy\outputs\flux_multiref\ref_chrome.png `
  --plan-in C:\Projects\gemmy\outputs\flux_multiref\edit_dancer_chrome.flux-plan.json `
  --output C:\Projects\gemmy\outputs\flux_multiref\edit_dancer_chrome.png `
  --seed 2301

# Krea 2 through the replaceable upstream sd.cpp release binary.
# This is the default image engine. Default lane is Turbo Q8 GGUF + Qwen3-VL 4B Q4_K_M.
gemmy image `
  "editorial product photograph of a cobalt glass hummingbird" `
  --output C:\Projects\gemmy\outputs\krea2.png

# Krea 2 prompt-adherence enhancement defaults to 0.1; set 0 to disable.
gemmy image `
  "editorial product photograph of a cobalt glass hummingbird" `
  --engine krea2 `
  --krea2-enhance-strength 0.35 `
  --output C:\Projects\gemmy\outputs\krea2-enhanced.png

# Compare against the raw/base lane or the older BF16 Turbo lane.
gemmy image `
  "editorial product photograph of a cobalt glass hummingbird" `
  --engine krea2 `
  --krea2-checkpoint base-q8 `
  --output C:\Projects\gemmy\outputs\krea2-base-q8.png

gemmy image `
  "editorial product photograph of a cobalt glass hummingbird" `
  --engine krea2 `
  --krea2-checkpoint turbo-bf16 `
  --output C:\Projects\gemmy\outputs\krea2-turbo-bf16.png

# Repeat Krea 2 LoRAs; local files, HF repo specs, and CivitAI version links work.
# --lora-strength applies to each supplied LoRA.
gemmy image `
  "editorial product photograph of a cobalt glass hummingbird" `
  --engine krea2 `
  --lora F:\Models\krea-2-sdcpp\loras\krea2_coolblue.safetensors `
  --lora krea/Krea-2-LoRA-vintagetarot::vintagetarot.safetensors `
  --lora "https://civitai.red/models/2728234/krea2filterbypass?modelVersionId=3067151" `
  --lora-strength 0.8 `
  --output C:\Projects\gemmy\outputs\krea2-loras.png

# First-class background removal through RMBG-2.0.
gemmy remove-bg `
  C:\Projects\gemmy\outputs\krea2.png `
  --output C:\Projects\gemmy\outputs\krea2.nobg.png

# High-quality LawDIS background removal with target-aware macro segmentation.
gemmy remove-bg `
  C:\Projects\gemmy\outputs\krea2.png `
  --hq `
  --prompt "the cobalt glass hummingbird" `
  --mask-output C:\Projects\gemmy\outputs\krea2.lawdis-mask.png `
  --output C:\Projects\gemmy\outputs\krea2.lawdis.png

# Run an extra native LawDIS micro-refinement pass for crisper detailed edges.
gemmy remove-bg `
  C:\Projects\gemmy\outputs\krea2.png `
  --hq `
  --prompt "the cobalt glass hummingbird" `
  --micro-passes 2 `
  --output C:\Projects\gemmy\outputs\krea2.lawdis-sharp.png

# LawDIS HQ with LocateAnything boxes as micro-refinement windows.
gemmy remove-bg `
  C:\Projects\gemmy\outputs\krea2.png `
  --hq `
  --prompt "the cobalt glass hummingbird" `
  --locate-query "the cobalt glass hummingbird" `
  --window-output C:\Projects\gemmy\outputs\krea2.windows.png `
  --output C:\Projects\gemmy\outputs\krea2.lawdis-locate.png

# Optional LocateAnything-guided crop before RMBG segmentation.
gemmy remove-bg `
  C:\Projects\gemmy\outputs\krea2.png `
  --locate-query "the cobalt glass hummingbird" `
  --crop-padding 64 `
  --output C:\Projects\gemmy\outputs\krea2.subject.png
```

Flux edits are one-off sd.cpp runs; `--keep-service-warm` is a legacy no-op for this lane.

Validated multi-reference examples live in `C:\Projects\gemmy\outputs\flux_multiref`:

```text
edit_rider_to_horse.png
edit_winter_balloons.png
edit_dancer_chrome.png
edit_desert_forest_fusion.png
multiref_contact_sheet.png
```

Current status:

```text
research.web: OpenCode + Exa/webfetch real-source research with direct web fallback, claim extraction, source URL preservation, and brief/notes artifacts
tts.zonos2: tested end to end with audible-output validation
tts.ult-tts: default repo-local Qwen3-TTS runtime at C:\Projects\gemmy\runtimes\ult-tts, using Qwen/Qwen3-TTS-12Hz-1.7B-Base from F:\Models\huggingface, saved Gemmy voice profiles, Resemble Enhance by default, optional best-of-N, and Gemmy Parakeet v2 ASR for transcript/WER verification
tts.dots-tts-soar: wired to repo-local native Windows CUDA runtime at C:\Projects\gemmy\runtimes\dots-tts, using rednote-hilab/dots.tts-soar from F:\Models\huggingface, Parakeet v2 reference-text generation for cloning, a Gemmy-controlled 1500 patch budget, and truncated-output retry/validation
tts.higgs-audio-v3: wired to native CUDA inference at C:\Projects\gemmy\runtimes\higgs-audio-v3 with the model under models\higgsv3tts\higgs-audio-v3-tts-4b, saved Gemmy voice profiles, and inline control tokens for emotion/prosody/style/SFX
audio.stable-audio-3-medium: wired for general music, ambience, and SFX; dry-run planning tested
image.ideogram4: explicit sd.cpp Q8 GGUF path tested end to end on the replaceable upstream binary; default no-flags Q8 uses TurboTime at 8 steps; --transparent routes to the protected custom binary and produces verified RGBA PNGs; NF4 manual-offload remains available with --quantization nf4
vision.locate-anything-3b: NVIDIA LocateAnything-3B grounding tested on RTX 5060 Ti; standalone boxes/annotation and Ideogram grounded-prompt generation are wired (non-commercial research license)
vision.caption-region: bbox crop-caption enhancement for manual/LocateAnything regions; writes preserved-geometry JSON fragments and feeds grounded Ideogram plus LawDIS HQ locate-prompt targeting
thumbnail.ideogram4: default sd.cpp Q8 GGUF path uses premium YouTube thumbnail Ideogram-format JSON bboxes with phone-readable text and strong subject hierarchy; NF4 manual-offload remains available with --quantization nf4
thumbnail.krea2-ideokrea: optional Krea 2 thumbnail lane via --engine krea2 --style-preset ideokrea; applies Aitrepreneur/IdeoKrea and asks the planner for Ideogram-style structured prompting
image.flux2-klein-9b: edit-only lane wired through the replaceable upstream sd.cpp binary with Flux.2 Klein 9B Q8 GGUF, Qwen3 8B Q8 GGUF, and `-r` image references; text-to-image generation is intentionally routed to Ideogram 4 or Krea 2
image.krea2: default image generation path with Krea 2 Turbo Q8 GGUF + Qwen3-VL 4B Q4_K_M through the replaceable upstream sd.cpp binary; Base Q8 and BF16 Turbo remain available with --krea2-checkpoint
image.remove-bg: first-class background removal; RMBG-2.0 is fast/default, LawDIS is high-quality via --hq with optional target prompt, and LocateAnything can crop for RMBG or provide LawDIS micro-refinement windows
video.ltx2-sdcpp: native sd.cpp LTX 2.3 distilled video generation with draft/final presets; best reserved for slow/simple motion rather than fast action/crowds; Licon MSR LoRA and reference-image control-video guide tested
motion.kimodo-soma-rp: NVIDIA Kimodo SOMA Rigplay v1.1 motion generation through the repo-local runtime; writes raw NPZ motion, optional BVH, root-waypoint constraints, five-skin inspection previews, named single-skin character previews, and skeleton diagnostics
video.caption-hyperframes: reusable word-timed caption overlays for existing MP4s; uses Parakeet v2 ASR when no transcript is supplied, renders captions through HyperFrames, and preserves source audio during final mux/overlay
video.image-video-hyperframes: deterministic still-image to MP4 motion clips through HyperFrames, with reusable push/pull/pan/drift/float/hold/Ken Burns presets plus LocateAnything-backed --focus-query subject targeting
video.layer-scene-lawdis: LawDIS HQ foreground extraction plus constrained HyperFrames layer compositing for faceless still-image animation, scene inserts, product/proof layers, and parallax clips
video.hyperframes-code: Gemma 4 26B-authored sandboxed HyperFrames HTML scene generation/editing, rendered through HyperFrames with black-frame validation
video.shorts-motion-pack: constrained 1080x1920 Shorts/Reels HTML template/project rendering from C:\Projects\hyperframes\shorts-motion-pack
video.reel: composite image + LTX video + narration + music showcase workflow wired through Gemma 4 26B scriptwriting, Gemma 4 12B tool planning, Ideogram, ult-tts, Stable Audio, image-video, LTX 2.3, and ffmpeg assembly
video-review.marlin: wired through F:\Marlin-2B for dense captioning and temporal grounding; optional Parakeet v2 transcript context defaults on, with Nemotron 3.5 ASR available via --asr-model nemotron
writing.humanizer: local LLM rewrite pass using docs\HUMANIZER_SKILL.md
```

The replaceable upstream and protected custom sd.cpp binaries are intentionally separate. See `docs\SDCPP_BINARIES.md` before updating either one.

## Build

```powershell
cd C:\Projects\gemmy
cargo build --release
```
