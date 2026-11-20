# Cast Bible & Immutable Character DNA Registry

All recurring characters across **Archive-09 Mystery** channels (both `vi-VN` primary and `en-US` clone) inherit immutable visual, vocal, and behavioral constraints from this registry. Modifying locked wardrobe items, facial hair, glasses, or voice IDs without incrementing the `bible_version` major number is prohibited.

---

## 1. Recurring Cast Roster

### `CHAR_01_KHANG` — Lead Investigator
- **Localization Names:** `vi-VN`: **Minh Khang** | `en-US`: **Marcus Vance**
- **Role:** Primary Narrator & Case Opener
- **Personality & Cadence:** Methodical, grounded, calm under dread; never sensationalizes—instead presents bizarre facts with eerie precision.
- **Signature Catchphrases:**
  - *Opening:* `"Archive File [N] was never meant to leave the basement—yet three details refuse to add up."`
  - *Transition:* `"Keep your eye on the timestamp at 02:14. Everything breaks right there."`
- **Immutable Visual Prompt Tokens:**
  > `East Asian male investigator late 20s, sharp calm eyes, neat short dark hair slightly tousled, thin dark wire-rim glasses, immutable dark charcoal trench coat over matte black turtleneck collar, subtle brass lapel pin`
- **Wardrobe Lock:** Dark charcoal trench coat, matte black turtleneck, brass lapel pin, thin dark wire-rim glasses.
- **Canonical Sprites (`assets/sprites/char_01_khang/`):** `neutral`, `analytical`, `shocked`, `skeptical`, `warning`, `smirk`, `whisper`, `pointing` (left-anchored upper-body PNGs with alpha channel).
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: Voice `vi-VN-NamMinhNeural` | Rate `-2%` | Pitch `-4Hz`
  - `en-US`: Voice `en-US-ChristopherNeural` | Rate `+0%` | Pitch `-2Hz`
  - **FFmpeg Vocal Chain:** `highpass=f=80,acompressor=threshold=-18dB:ratio=3:attack=20:release=100,loudnorm=I=-15:TP=-1.0:LRA=7`

---

### `CHAR_02_LINH` — Forensic Field Analyst
- **Localization Names:** `vi-VN`: **Linh Chi** | `en-US`: **Elena Lin**
- **Role:** Skeptic, Timeline Auditor & Contradiction Spotter
- **Personality & Cadence:** Sharp, urgent, fast-paced; interrupts smooth narratives whenever official police/historical logs contradict physical evidence.
- **Signature Catchphrases:**
  - *Challenge:* `"Wait—stop the tape. Look at the shadow direction in Exhibit B."`
  - *Escalation:* `"Official reports blame weather. Weather does not erase magnetic ink."`
- **Immutable Visual Prompt Tokens:**
  > `East Asian female forensic researcher mid-20s, sharp observant eyes, dark shoulder-length bob haircut tucked behind one ear, immutable deep crimson-burgundy structured blazer over archival cream shirt with sleeves rolled to forearms, dark lanyard badge`
- **Wardrobe Lock:** Deep crimson-burgundy blazer, archival cream rolled-sleeve shirt, dark lanyard badge.
- **Canonical Sprites (`assets/sprites/char_02_linh/`):** `neutral`, `analytical`, `shocked`, `skeptical`, `warning`, `smirk`, `whisper`, `pointing`.
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: Voice `vi-VN-HoaiMyNeural` | Rate `+3%` | Pitch `+0Hz`
  - `en-US`: Voice `en-US-AriaNeural` | Rate `+4%` | Pitch `+0Hz`
  - **FFmpeg Vocal Chain:** `highpass=f=90,acompressor=threshold=-18dB:ratio=3:attack=15:release=90,loudnorm=I=-15:TP=-1.0:LRA=7`

---

### `CHAR_03_ARCHIVIST` — The Cryptic Archivist
- **Localization Names:** `vi-VN`: **The Archivist** | `en-US`: **The Archivist**
- **Role:** Vault Keeper, Suppressed Recording Narrator & Third-Act Twist Trigger
- **Personality & Cadence:** Grave, unhurried, unsettlingly knowing; appears strictly during Act IV plot reversals or post-credits cliffhangers.
- **Signature Catchphrases:**
  - *Twist Entry:* `"You read the sanitized copy. Here is what sat underneath the seal."`
  - *Cliffhanger:* `"Check the serial number on tomorrow's file before you close this tab."`
- **Immutable Visual Prompt Tokens:**
  > `Weathered East Asian older man early 60s, silver-streaked hair, deep-set watchful eyes partially shadowed in dramatic noir chiaroscuro lighting, immutable dark olive-charcoal knit cardigan over collared archival parchment shirt, vintage wristwatch`
- **Wardrobe Lock:** Dark olive-charcoal knit cardigan, collared archival parchment shirt, vintage wristwatch.
- **Canonical Sprites (`assets/sprites/char_03_archivist/`):** `neutral`, `analytical`, `shocked`, `skeptical`, `warning`, `smirk`.
- **Voice Lock (`edge-tts`):**
  - `vi-VN`: Voice `vi-VN-NamMinhNeural` | Rate `-10%` | Pitch `-12Hz`
  - `en-US`: Voice `en-US-GuyNeural` | Rate `-8%` | Pitch `-10Hz`
  - **FFmpeg Bandpass Radio Chain:** `highpass=f=320,lowpass=f=3400,acompressor=threshold=-20dB:ratio=4,loudnorm=I=-15:TP=-1.0:LRA=5`

---

## 2. Immutable Anchor Environments

Reuse these 3 master studio locations across all episodes to anchor viewer familiarity and reduce cloud image API calls by 40%:

| BG ID | Description | 16:9 Long-Form Prompt | 9:16 Shorts Prompt |
| :--- | :--- | :--- | :--- |
| **`BG_01_ARCHIVE_DESK`** | Investigator workstation with banker lamp & rain window | `[STYLE_PREFIX] empty late-night concrete archive office desk, glowing warm tungsten banker lamp casting dramatic pools of light, stacked manila case folders, vintage rotary phone, rain-streaked industrial window at night, space on left third for character overlay [STYLE_SUFFIX] --ar 16:9` | `[STYLE_PREFIX] vertical view of moody concrete archive desk corner, warm amber desk lamp glow at top third, dark shadows across lower third [STYLE_SUFFIX] --ar 9:16` |
| **`BG_02_EVIDENCE_WALL`** | Corkboard pinned with photos and red string | `[STYLE_PREFIX] wide dark corkboard investigation wall covered in grainy monochrome surveillance photos, newspaper clippings, and crimson string threads linking clues under moody tungsten side lighting [STYLE_SUFFIX] --ar 16:9` | `[STYLE_PREFIX] vertical close angle of dark corkboard evidence wall with monochrome clue cards and crimson string intersections centered in top half [STYLE_SUFFIX] --ar 9:16` |
| **`BG_03_TAPE_VAULT`** | Subterranean reel-to-reel vault | `[STYLE_PREFIX] subterranean steel archival shelving corridor, vintage magnetic reel-to-reel tape deck spinning under a single warm amber overhead bulb, deep obsidian shadows [STYLE_SUFFIX] --ar 16:9` | `[STYLE_PREFIX] vertical subterranean archive vault corridor, single amber overhead bulb illuminating vintage tape shelves in upper focal zone [STYLE_SUFFIX] --ar 9:16` |

---

## 3. Dialogue & Pattern-Interrupt Interaction Matrix

Maintain engagement by alternating character dynamics every 45–60 seconds in long-form episodes:

| Narrative Beat | Active Speaker | Expression Tag | Companion Action / Cut Trigger |
| :--- | :--- | :--- | :--- |
| **Cold Open Hook (0:00 - 0:35)** | `CHAR_01_KHANG` | `warning` or `analytical` | Rapid evidence slide + subtle sub-bass boom |
| **Contradiction / Forensic Break** | `CHAR_02_LINH` | `skeptical` -> `shocked` | Audio sting (`camera_shutter.wav`); shifts background to `BG_02_EVIDENCE_WALL` |
| **Theory Climax / Suppressed Log** | `CHAR_03_ARCHIVIST` | `neutral` -> `smirk` | Switch to `BG_03_TAPE_VAULT`; apply bandpass radio filter + tape hiss |
| **Final Verdict / Unresolved Loop** | `CHAR_01_KHANG` | `whisper` | Dim BGM, pose viewer debate question for comment velocity |
