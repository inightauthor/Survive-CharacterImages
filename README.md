# SURVIVE! Character Images

A portrait library for character dialogue. Each character has their own folder under `characters/`.

## Standard emotes (11 portraits per character)

Use lowercase character folders and expression filenames, with PNG images:

| Filename | Expression |
| --- | --- |
| `base.png` | Default (may be happy or smiling) |
| `laughing.png` | Laughing |
| `blushing.png` | Blushing |
| `flirty.png` | Flirty or playful affection |
| `serious.png` | Serious |
| `angry.png` | Angry |
| `sad.png` | Sad |
| `surprised.png` | Surprised |
| `sleepy.png` | Sleepy, drowsy or just waking up |
| `combat.png` | Combat-ready portrait |
| `combat_damaged.png` | Combat portrait at 50% HP or less |

Example: `characters/lisa/laughing.png` or `characters/livy/base.png`.

Keep the same framing and proportions for each character's expressions. A base portrait is recommended before adding alternatives. Empty folders are placeholders, not actual images.

## Dialogue use

Use the exact raw URL of an uploaded image, for example:

https://raw.githubusercontent.com/inightauthor/Survive-CharacterImages/main/characters/lisa/base.png

Choose the expression appropriate to the dialogue. If it is not available, use the character's base portrait; if that is missing, use text only. Do not substitute an unrelated image. The original root-level `Lisa_Chat_base.png` is retained for compatibility.

`portraits.json` indexes the currently registered portraits. When uploading new images, add their paths to the corresponding character's `portraits` entry. Keep private campaign records out of this public repository.

## ChatGPT / Game Master guide

Read [CHATGPT_INSTRUCTIONS.md](CHATGPT_INSTRUCTIONS.md) for the tested 100-pixel side-by-side dialogue presentation, exact raw image URLs, expression and outfit selection, and fallback rules. The [portrait registry](portraits.json) lists registered files; verify new uploads before using them.

The base portrait may be happy or smiling; use the base portrait for ordinary happy expressions. Use `combat.png` for the standard combat portrait, with optional outfit-specific expression variants where available.

During combat, use `combat_damaged.png` when current HP is at or below 50% of maximum HP (including exactly 50%). Above 50%, use `combat.png`. If the damaged portrait is unavailable, fall back to the standard combat portrait, then the existing base/text-only fallback rules. This is a visual rule only and does not change combat mechanics.
