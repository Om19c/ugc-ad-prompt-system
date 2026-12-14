# UGC Ad Prompt System

A reusable prompt pipeline that turns a **brand brief** into a ready-to-shoot **UGC ad content pack**: hooks, scripts, CTAs and captions for Instagram Reels, YouTube Shorts and paid ads.

**Worked example:** Minimalist 10% Niacinamide Serum (D2C skincare, India). *Spec work for portfolio purposes; not affiliated with or endorsed by the brand.*

## Why UGC-style?
People scroll past polished ads and stop for something that looks like a friend's honest video. This system enforces that: first-person voice, specific details, one believable problem, one soft CTA.

## Pipeline
```
Brand Brief ──> 00 Master System Prompt (voice + rules)
            ├─> 01 Hook Generator      (20 hooks, 5 angles)
            ├─> 02 Script Generator    (Problem → Solution → CTA)
            ├─> 03 Platform Adapter    (Reels / Shorts / Paid)
            ├─> 04 CTA + Caption Pack
            └─> 05 QA Checklist        (authenticity + compliance)
```

## How to reuse for any brand
1. Copy `brand_briefs/_template.md`, fill it in for your real client or business.
2. Paste `prompts/00_master_system_prompt.md` as the system prompt (ChatGPT / Claude / Gemini).
3. Run prompts 01 to 05 in order, pasting the brief where `{{BRAND_BRIEF}}` appears.
4. Run 05 on the output, fix flags, then film.

## Repo structure
| Path | Purpose |
|---|---|
| `prompts/` | The 6 structured prompts |
| `brand_briefs/` | Template + filled example |
| `outputs/ugc_content_pack.md` | Deliverable: hooks, scripts, CTAs, captions |
| `social/` | Instagram and LinkedIn post drafts |

## Design decisions
- **Frameworks:** PAS (Problem-Agitate-Solve) and Before/After/Bridge rotated across scripts so variants test different psychology, not just different words.
- **Constraints over adjectives:** word counts, second-by-second timing and a banned-phrase list beat "make it sound natural".
- **Compliance built in:** no medical claims, no fake results, no invented stats (aligned with ASCI guidelines in India).
- **Honesty:** scripts are templates for a real creator to film from their own genuine experience, with disclosure when gifted or paid.

## Pricing idea (for pitching)
Pack of 5 scripts + 15 hooks + captions per product; monthly retainer for weekly refreshes (ad fatigue sets in fast).

## Second example: local business
`brand_briefs/kp_cafe_ravet.md` + `outputs/kp_cafe_ravet_ugc_pack.md` show the same system applied to a Ravet cafe with Hinglish tone and footfall CTAs.
