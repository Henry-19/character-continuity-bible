# Character Continuity Bible (`ARCHIVE_09_MYSTERY`)

Production-grade Agent Skill and Show Bible locking **immutable character designs**, a unified **2D Graphic Novel / Dark Noir Comic** visual identity (`STYLE_NOIR_2D_V1`), **hybrid `$0` PNG sprite compositing**, **dual-format (16:9 + 9:16) framing**, and **episodic lore governance** for automated mystery storytelling YouTube channels.

---

## 1. Directory Structure

```text
character-continuity-bible/
├── SKILL.md                                           # Core agent instructions & stage-gates (<150 lines)
├── README.md                                          # Overview, provenance matrix, and setup guide
├── .gitignore                                         # Excludes API secrets, .mp4/.mp3 renders, Python cache
├── schemas/
│   ├── show-bible.schema.json                         # Machine-readable SSOT character, voice, & style manifest
│   └── lore-ledger.template.json                      # Episodic continuity & Telegram approval state template
├── references/
│   ├── cast-bible-and-dna.md                          # Character DNA cards, voice locks, & anchor rooms
│   ├── visual-style-and-hybrid-compositing.md         # STYLE_NOIR_2D_V1 spec & CPU FFmpeg 16:9 / 9:16 recipes
│   └── mystery-policy-and-lore-governance.md          # 5-Act blueprint, Shorts slicer, & AdSense safety firewall
├── checklists/
│   └── continuity-preflight-audit.md                  # 12-point pre-render & pre-publish quality rubric
└── assets/
    ├── reference-sheets/                              # Master 2D Dark Noir character concept & expression sheets
    │   ├── char_01_khang_sheet.png
    │   ├── char_02_linh_sheet.png
    │   └── char_03_archivist_sheet.png
    └── sprites/                                       # Alpha-cutout PNG sprites & anchor backgrounds for FFmpeg
        ├── char_01_khang/
        ├── char_02_linh/
        ├── char_03_archivist/
        └── backgrounds/
```

---

## 2. Synthesis Provenance Matrix

Forged under the **Meta-Skill Synthesizer** 4-stage lifecycle by unifying patterns from four foundation skills and mutating their blind spots:

| Foundation Skill / Repo | Extracted Pattern | Diagnosed Limitation | Synthesized Mutation Applied |
| :--- | :--- | :--- | :--- |
| **`social-video-pipeline`** | 9-stage creator pipeline (`03`–`08` script, visuals, audio, editing, packaging) | No persistent cast DNA, style hex lock, or character continuity across episodes | Injected `show-bible.schema.json`, `STYLE_NOIR_2D_V1`, and hybrid PNG sprite layering |
| **`phase-state-governor`** | Deterministic stage-gates, SSOT state sync, zero-junk hygiene | Software-engineering centric; lacked episodic storytelling & human publish gates | Adapted into `lore-ledger.template.json` + mandatory Telegram Approval Gate |
| **`llm-token-optimizer`** | Model tier routing & structured schema compression | No multimodal image-API budget optimization for zero-GPU hosts | Added compact DNA JSON tokens + Tier 0/1 free cloud B-roll fallback chain |
| **`meta-skill-synthesizer`** | Strict 100% English standard, `<250`-line `SKILL.md`, Sole Author policy | Meta-framework only without domain assets | Applied 12-point pre-ship audit and bundled 3 master noir character sheets |

---

## 3. Quick Start & Dual-Market Usage

### Primary Channel (`vi-VN` — Archive 09 Mystery)
1. **Cut Sprites Once:** Crop individual upper-body poses from `assets/reference-sheets/*.png` with transparent backgrounds into `assets/sprites/{char_id}/` using the naming contract `{char_id}_{expression}_{anchor}.png`.
2. **Generate Anchor Rooms:** Render the 3 anchor backgrounds (`BG_01`–`BG_03`) from `references/cast-bible-and-dna.md` once and save them to `assets/sprites/backgrounds/`.
3. **Run Episode Production:** Pass `schemas/show-bible.schema.json` into your script/render pipeline (`03-viral-scriptwriter` -> FFmpeg compositor -> Telegram approval bot -> YouTube API `private` upload).

### Cloning to English Global Channel (`en-US`)
Switch `active_locale` in `lore-ledger.json` from `"vi-VN"` to `"en-US"`. All character visual sprites, anchor rooms, and `STYLE_NOIR_2D_V1` B-roll assets remain **100% reusable**, while `edge-tts` automatically routes to `en-US-ChristopherNeural`, `en-US-AriaNeural`, and `en-US-GuyNeural`.
