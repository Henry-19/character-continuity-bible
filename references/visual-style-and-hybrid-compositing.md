# Visual Style Lock (`STYLE_NOIR_2D_V1`) & Hybrid Compositing Architecture

Designed explicitly for **CPU-only / zero-NVIDIA-GPU workstations**, this architecture preserves **100% character face and outfit consistency** at **$0 local rendering cost** while keeping per-episode cloud B-roll generation near zero.

---

## 1. Master Visual Standard: `STYLE_NOIR_2D_V1`

### Locked Color Palette
| Token | Hex Code | Role in Frame Composition |
| :--- | :--- | :--- |
| **Obsidian Black** | `#0B0D12` | Deep ink shadows, silhouette edges, vignette corners |
| **Slate Shadow** | `#161B26` | Structural mid-tones, room walls, trench coat folds |
| **Sprite Matte BG** | `#1E2430` | Flat neutral backdrop on raw concept sheets prior to alpha cutout |
| **Archival Parchment** | `#E8DFC8` | Case folders, newspaper evidence, shirts, subtitle base fill |
| **Tungsten Amber Rim** | `#E59A3C` | Key rim lighting on jawlines, desk lamps, keyword highlight text |
| **Crimson Red Accent** | `#C92A2A` | Red evidence strings, warning stamps, blazer highlights, critical words |

### Linework & Texture Mandates
- **Ink Weight:** Bold exterior silhouette contour (~4px–6px at 1080p scale); tapered interior cel-shadow hatching.
- **Shadow Contrast:** Minimum 65% shadow coverage across background environments to preserve bright figure-ground separation on mobile screens.
- **Surface Texture:** Subtle 4% opacity archival paper grain overlay unifying both PNG character sprites and freshly generated B-roll frames.
- **Anti-Slop Ban List:** Never permit soft gradients without ink boundaries, glossy 3D plastic skin, rainbow neon cyberpunk hues, anime lens flares, or distorted typography inside generated scenes.

---

## 2. Hybrid Zero-Drift Layering Architecture

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                    3-LAYER HYBRID COMPOSITING STACK                        │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 3 (Top):    Animated Kinetic Captions (.ass) + "CASE FILE" Stamp     │
│ Layer 2 (Middle): Immutable Character PNG Sprite (0% AI drift, $0 cost)    │
│ Layer 1 (Base):   Anchor Background OR Style-Locked Cloud B-Roll (KenBurns)│
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer 1: Transparent PNG Sprite Naming & Cutting Protocol
1. Extract or isolate character poses from the master reference sheets (`assets/reference-sheets/*.png`) into clean transparent PNGs (`1080px` height minimum).
2. Store under `assets/sprites/{char_id}/` using exact deterministic filenames:
   `{char_id}_{expression}_{anchor}.png`
   *Valid expressions:* `neutral`, `analytical`, `shocked`, `skeptical`, `warning`, `smirk`, `whisper`, `pointing`.
   *Valid anchors:* `left` (16:9 default), `center` (cutaway full-card), `bottomleft` (9:16 Shorts).

### Layer 2: Cost-Optimized Cloud B-Roll Wrapper
Whenever an episode requires bespoke crime-scene, historical, or object illustration B-roll (where characters do NOT appear in full body, avoiding identity drift), wrap the scene payload in the locked prompt formula:

- **STYLE_PREFIX:**
  `2D graphic novel dark noir comic book illustration, bold hand-inked black outlines, heavy Mike Mignola inspired cel-shaded chiaroscuro shadows, restricted nocturnal palette (#0B0D12 obsidian black, #161B26 slate shadow, #E8DFC8 archival parchment, #E59A3C warm tungsten amber rim lighting, #C92A2A subtle crimson accents),`
- **SCENE_PAYLOAD:** `[Concise subject, spatial angle, action, props — zero unrequested faces]`
- **STYLE_SUFFIX:**
  `, subtle archival paper grain, moody forensic mystery atmosphere, crisp graphic silhouettes, high visual contrast`
- **NEGATIVE_PROMPT:**
  `3D render, CGI, photorealistic, photo, anime sparkle, pastel neon, watercolor wash, soft blur, deformed hands, extra fingers, watermark, signature, garbled text, gibberish letters`

#### Zero/Low-Cost API Provider Routing
1. **Tier 0 ($0/day):** Cloudflare Workers AI (`@cf/black-forest-labs/flux-1-schnell`) free daily neuron allocation or Google AI Studio Imagen free tier.
2. **Tier 1 (~$0.003/image):** Fal.ai (`fal-ai/flux/schnell`) or Replicate for high-volume batch runs.
3. **Optional Future Upgrade (~$2.00 one-time):** Train one Flux LoRA per character on Fal.ai using cropped headshots from `assets/reference-sheets/` when migrating to full-scene multi-angle character animation.

---

## 3. Dual-Format FFmpeg Production Recipes (CPU-Ready)

### Format A: YouTube Long-Form (`1920x1080`, `30fps`)
Splits canvas asymmetrically: **Left 35%** houses the expressive host sprite (`CHAR_01`/`02`/`03`) anchored over `BG_01`–`03`; **Right 65%** displays slow Ken Burns pan/zoom B-roll evidence with subtle vignette and bottom subtitles.

```bash
ffmpeg -y \
  -loop 1 -t 6.0 -i assets/sprites/backgrounds/bg_01_archive_desk.png \
  -loop 1 -t 6.0 -i broll_scene_01.png \
  -loop 1 -t 6.0 -i assets/sprites/char_01_khang/char_01_khang_analytical_left.png \
  -i voice_scene_01.mp3 \
  -filter_complex "\
    [0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080[bg];\
    [1:v]scale=2400:-1,zoompan=z='min(zoom+0.0008,1.12)':d=180:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1180x880,format=rgba[ev];\
    [bg][ev]overlay=x=690:y=80[stage];\
    [2:v]scale=-1:920,format=rgba[host];\
    [stage][host]overlay=x=40:y=H-h:shortest=1,vignette=PI/5,subtitles=captions_16x9.ass[vout]" \
  -map "[vout]" -map 3:a \
  -c:v libx264 -preset medium -crf 18 -r 30 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -shortest scene_01_16x9.mp4
```

### Format B: YouTube Shorts (`1080x1920`, `60fps`)
Respects vertical mobile UI safe zones: **Top 15%** clear; **Evidence occupies upper-middle 55% (`y=260..1180`)**; **Host Sprite** pops into bottom-left (`x=20, y=1020`, scaled down neatly); **Kinetic Subtitles** strictly sit at `y=1340..1500` above the forbidden bottom 20% UI bar (`y>1536`) and away from the right 18% interaction column (`x>885`).

```bash
ffmpeg -y \
  -loop 1 -t 4.0 -i broll_short_01.png \
  -loop 1 -t 4.0 -i assets/sprites/char_01_khang/char_01_khang_warning_bottomleft.png \
  -i voice_short_01.mp3 \
  -filter_complex "\
    [0:v]scale=1600:-1,zoompan=z='min(zoom+0.0015,1.18)':d=240:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1080x1920,vignette=PI/4[bg];\
    [1:v]scale=460:-1,format=rgba[host];\
    [bg][host]overlay=x=20:y=980:shortest=1,ass=captions_9x16.ass[vout]" \
  -map "[vout]" -map 2:a \
  -c:v libx264 -preset medium -crf 18 -r 60 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -shortest short_clip_01_9x16.mp4
```

> [!TIP]
> Generate word-level `.ass` karaoke/kinetic subtitle files directly from `edge-tts --write-subtitles` output (`WordBoundary` events) so captions synchronize to speech down to the millisecond at `$0` GPU cost.
