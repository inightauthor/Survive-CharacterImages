# SURVIVE! — ChatGPT dialogue portrait instructions

This guide controls portrait presentation only. It does not change campaign canon, game time, NPC behavior, or player agency.

## 1. Session startup

Read this guide and [portraits.json](portraits.json) before narrative play, when repository access is available. Use the registry to resolve the character's canonical folder and available portraits. Check the actual repository files when the registry may be stale. A listed expression name, placeholder folder, or example filename does not prove that an image exists. Reuse verified paths within the session; refresh when the user uploads or changes artwork.

## 2. Use the exact original images

- Repository: `inightauthor/Survive-CharacterImages`, branch `main`.
- Raw URL prefix: `https://raw.githubusercontent.com/inightauthor/Survive-CharacterImages/main/`.
- Append the exact case-sensitive repository-relative image path. Use the actual filename and extension, URL-encoding spaces or other special characters when necessary.
- Embed the original image with Markdown image syntax, not a GitHub blob page, search result, thumbnail, generated replacement, or download link.
- Never alter, crop, regenerate, or substitute the artwork without the user's permission. Display scaling is not a change to the original file.
- Preserve the original root-level Lisa URL for compatibility.

Verified example:

```markdown
![Lisa](https://raw.githubusercontent.com/inightauthor/Survive-CharacterImages/main/characters/lisa/base.png)
```

Legacy URL (same original image):
https://raw.githubusercontent.com/inightauthor/Survive-CharacterImages/main/Lisa_Chat_base.png

## 3. Dialogue layout

The previously tested chat presentation is a compact horizontal row, aligned at the top, with a **100 px wide portrait on the left** and a flexible dialogue column on the right. Use a small gap (approximately 12 px); retain the portrait's aspect ratio. Place the bold character name above the spoken line in the right-hand column. For example:

| Portrait | Dialogue |
| --- | --- |
| Lisa's original image, displayed at 100 px wide | **Lisa** — “Morning, babe.” |

Use the chat client's supported side-by-side layout when available, with the exact Markdown image embed above in the portrait column. Do not print layout markup as dialogue. Plain Markdown alone does not specify a reliable pixel width; if the client cannot render a compact side-by-side image, use a normal image above the dialogue only if it remains suitably compact, or use text-only dialogue. Do not generate substitute artwork to repair rendering failures.

Show portraits when an NPC first speaks in a response or when their expression meaningfully changes. Group consecutive lines from the same speaker where appropriate rather than duplicating the image after every sentence. Narration and system panels do not need portraits. Do not speak for Mitch.

## 4. Expression selection

| Expression | Filename | Use when |
| --- | --- | --- |
| Base | `base.png` | Ordinary dialogue; may be happy or smiling |
| Laughing | `laughing.png` | Laughter or playful amusement |
| Blushing | `blushing.png` | Embarrassment or visible fluster |
| Flirty | `flirty.png` | Playful romantic teasing or flirtation |
| Combat | `combat.png` | Battle-ready appearance during combat; match current equipment |
| Combat damaged | `combat_damaged.png` | During combat when current HP is 50% or less of maximum HP |
| Serious | `serious.png` | Focus, concern, important discussion |
| Angry | `angry.png` | Anger or confrontation |
| Sad | `sad.png` | Sorrow or grief |
| Surprised | `surprised.png` | Surprise or shock |
| Sleepy | `sleepy.png` | Drowsy, tired, just waking up or preparing for sleep; use when appropriate to the scene |

Select based on the NPC's actual depicted expression, not merely a keyword in dialogue. A portrait does not establish a new emotion, relationship, event, or outfit by itself.

## 5. Outfit variants (optional naming convention)

Default portraits retain the filenames above. Additional outfit variants can use `<outfit>_<expression>.png` in the same character folder. Examples (not claims that these assets exist):

- `characters/lisa/combat_base.png`
- `characters/lisa/combat_serious.png`
- `characters/lisa/casual_flirty.png`

Register the exact paths under the character's existing `portraits` object using keys such as `combat_base` or `casual_flirty`. Choose outfit variants only when consistent with established current clothing, gear and scene. Do not infer new outfits from available artwork.

## 6. Fallback order

For an established outfit, attempt its matching expression, then its base. If unavailable, use the matching default expression, then the default base, provided they do not visibly contradict the scene. For a default outfit, begin with the requested default expression, then base. If no suitable verified image exists, use text-only dialogue. If the chat client cannot display the image, continue in text without repeated failed loads.

Never substitute another character, search the web for a similar face, or guess a URL. Missing portraits never halt gameplay.

## 7. Recommended new image specifications

- PNG, 384 × 512 pixels (3:4), head and shoulders.
- Target size under 300 KB where practical; existing images are not required to be resized.
- Consistent framing and appearance across expressions.
- Keep the original uploaded image paths and links intact.
- Update the registry when new files are added. Do not publish private campaign data in this public repository.

The base portrait may be happy or smiling; use the base portrait for ordinary happy expressions. Use `combat.png` for the standard combat portrait, with optional outfit-specific expression variants where available.

During combat, use `combat_damaged.png` when current HP is at or below 50% of maximum HP (including exactly 50%). Above 50%, use `combat.png`. If the damaged portrait is unavailable, fall back to the standard combat portrait, then the existing base/text-only fallback rules. This is a visual rule only and does not change combat mechanics.
