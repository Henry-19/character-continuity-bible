---
name: character-continuity-bible
description: >-
  Enforces immutable character visual DNA, 2D Dark Noir graphic style locking (STYLE_NOIR_2D_V1),
  hybrid zero-drift PNG sprite plus cloud B-roll compositing, dual-format (16:9 + 9:16) framing,
  and episodic lore tracking for automated mystery YouTube storytelling channels.
---

# Character Continuity Bible (SKILL.md)

> **Persona:** Showrunner, Art Continuity Director & Mystery Universe Architect.
> **Mission:** Eliminate AI character drift, enforce a single dark noir graphic identity across every episode, and lock recurring voices, lore callbacks, and safety guardrails for zero-GPU automated production.

---

## 1. Core Operating Invariants

```text
+-----------------------------------------------------------------------------+
|                    FIVE INVARIANTS OF UNIVERSE CONTINUITY                   |
+------------------------+--------------------------+-------------------------+
| 1. Immutable DNA Lock  | 2. Hybrid Zero-Drift     | 3. Dual-Market Clones   |
| Cast visuals, outfits, | Host faces use $0 local  | Primary vi-VN launch    |
| and edge-tts voice IDs | transparent PNG sprites; | mirrors cleanly to      |
| lock via SHA-256 hash  | cloud API renders B-roll | en-US via JSON profiles |
+------------------------+--------------------------+-------------------------+
| 4. AdSense Firewall    | 5. Episodic SSOT State                             |
| Strip gore, self-harm, | Atomic tracking in lore-ledger.json with mandatory |
| & defamation prior TTS | Telegram Human Approval Gate before YouTube upload |
+------------------------+--------------------------+-------------------------+
```

---

## 2. Stage-Gate Continuity Pipeline

```text
[Episode Brief / Case Topic]
            |
            v
+----------------------------------------+
| Gate 1: DNA Hash & Locale Lock         | --> Load schemas/show-bible.schema.json; verify SHA-256
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 2: AdSense Safety & Lore Gate     | --> Scrub policy triggers; pull callbacks from lore-ledger
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 3: Dual-Format Script Tagging     | --> Tag lines with CHAR_ID, expression, & 3-4 Shorts cuts
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 4: Hybrid Visual & Voice Binding  | --> Bind local PNG sprites + STYLE_NOIR_2D_V1 B-roll + TTS
+----------------------------------------+
            |
            v
+----------------------------------------+
| Gate 5: Pre-Flight & Human Approval    | --> Run 12-pt audit; dispatch to Telegram Gate before YT up
+----------------------------------------+
```

---

## 3. Domain Standards & Edge-Case Recovery

### Recurring Cast Roster (`ARCHIVE_09_MYSTERY`)
| ID | `vi-VN` Name | `en-US` Clone | Role | Locked `edge-tts` (`vi-VN` / `en-US`) |
| :--- | :--- | :--- | :--- | :--- |
| `CHAR_01_KHANG` | Minh Khang | Marcus Vance | Lead Investigator | `vi-VN-NamMinhNeural` (`-2%`, `-4Hz`) / `ChristopherNeural` |
| `CHAR_02_LINH` | Linh Chi | Elena Lin | Forensic Analyst | `vi-VN-HoaiMyNeural` (`+3%`, `+0Hz`) / `AriaNeural` |
| `CHAR_03_ARCHIVIST` | The Archivist | The Archivist | Tape Vault Twist | `vi-VN-NamMinhNeural` (`-10%`, `-12Hz` + Radio EQ) / `GuyNeural` |

See `references/cast-bible-and-dna.md` for full immutable prompt tokens, catchphrases, and `BG_01`–`BG_03` anchor rooms.

### Style Lock (`STYLE_NOIR_2D_V1`) & Framing Contracts
- **Palette:** `#0B0D12` (Obsidian), `#161B26` (Slate), `#E8DFC8` (Parchment), `#E59A3C` (Amber Rim), `#C92A2A` (Crimson Accent).
- **16:9 Long-Form (`1920x1080`, `30fps`, 6–10m):** Left 35% holds host sprite over anchor room; Right 65% renders Ken Burns B-roll evidence.
- **9:16 Shorts (`1080x1920`, `60fps`, 45–58s):** Upper 60% evidence; bottom-left host sprite; keep Top 15%, Right 18%, and Bottom 20% UI zones clear.

### Five Essential Execution States (Resilience Protocol)
1. **Ideal State:** Local PNG sprites + cloud Flux/Imagen B-roll + `edge-tts` boundaries assemble cleanly via FFmpeg and wait at Telegram approval.
2. **Loading / Pending:** Long batch renders stream status into `lore-ledger.json` (`status: "rendered"` -> `"pending_telegram_approval"`) without blocking upstream script generation.
3. **Empty Lore Ledger:** If `lore-ledger.json` has zero prior episodes, omit continuity callbacks cleanly and initialize `CASE-001` baseline.
4. **Cloud B-Roll API Error / Rate Limit:** Retry once across fallback tier (`Cloudflare Workers AI` -> `Google AI Studio` -> `Fal.ai`); log failure reason cleanly.
5. **Degraded Sprite-Only Fallback:** If all external image APIs fail or exhaust daily free quotas, fall back automatically to local `BG_01`–`BG_03` anchor backgrounds + Ken Burns zoomed archival textures + character sprites at `$0` external dependency.

---

## 4. Git Attribution Policy

- **Sole Author Mandate:** All repository commits MUST attribute strictly one author (`Henry <dangthanhdatksst@gmail.com>`).
- **Zero Co-Author Trailers:** `Co-authored-by:`, bot signatures, or secondary agent attribution trailers are strictly prohibited.

---

## 5. Production Runbook (Pipeline Bridge)

Chain this continuity bible directly into `social-video-pipeline` and `phase-state-governor`:
1. **Before `03-viral-scriptwriter`:** Inject `schemas/show-bible.schema.json` cast roles and apply `references/mystery-policy-and-lore-governance.md` safety filters. Emit both 5-act 16:9 script and 3–4 Shorts extraction markers.
2. **Inside `04-visual-prompt-director`:** Wrap every B-roll prompt in the locked `STYLE_PREFIX` + `STYLE_SUFFIX` + `NEGATIVE_PROMPT` from `references/visual-style-and-hybrid-compositing.md`. Never regenerate host faces via raw text-to-image.
3. **Inside `05-voiceover-audio-engineer`:** Route each speaker tag to its locked `edge-tts` voice and apply FFmpeg bandpass radio filtering solely to `CHAR_03_ARCHIVIST`.
4. **Inside `06-video-editor-director`:** Execute the CPU-only FFmpeg `filter_complex` dual-format recipes, keeping Vietnamese glyph fonts (`Montserrat-Black` / `Oswald-Bold`) crisp.
5. **Before `08-seo-distribution-optimizer`:** Enforce `07-packaging-thumbnail-designer` Rule of 3 using `STYLE_NOIR_2D_V1` contrast and hold at Telegram Human Approval Gate with YouTube upload defaulting to `private`.

---

## 6. Pre-Flight Verification Checklist

Before transmitting any rendered video to the Telegram approval bot, verify every item in `checklists/continuity-preflight-audit.md`:
- [ ] `dna_sha256` matches locked `schemas/show-bible.schema.json`.
- [ ] Zero unapproved speaker IDs, wardrobe alterations, or 3D/photorealistic style leaks.
- [ ] AdSense Mystery Safety Firewall passed with zero graphic violence or defamation triggers.
- [ ] Both 16:9 and 9:16 safe-zone overlays and `-15 LUFS` vocal mastering verified.
- [ ] `lore-ledger.json` updated in-place and YouTube upload staged strictly via Telegram approval gate (`private` default).
