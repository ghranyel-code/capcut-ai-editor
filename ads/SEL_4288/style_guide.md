# Editing Style Guide: SEL_2834 (Hook A) → applied to SEL_4288

Reference: `SEL_2834_HOOK A.mp4`, 4:03, 1080×1920 vertical (the Drive copy is 360×640), 30 fps.
Measured from the actual file: scene-cut detection, frames sampled every second, and audio split into mid (voice) and side (music) channels.

---

## 1. Overall rhythm

| Metric | Value |
|---|---|
| Visual cuts | ~138 in 243 s, about one cut every **1.8 s** |
| Screen time | **A-roll 40%**, **full-screen B-roll 51%**, **picture-in-picture (PiP) B-roll 9%** |
| A-roll stretch | 2.8 s on average before cutting away |
| B-roll stretch | 3.6 s on average, made of 2–3 clips of about **1–1.5 s** each |
| Longest A-roll holds | ~5 s, only on "story" or "authority" lines (grandmother, "here is what most dog owners…", "there is one fountain…") |

The main rule is **literal B-roll**: almost every noun or claim gets its own clip that shows exactly that thing ("not the food" → spoon of food, "chlorine" → cloudy tap water, "heavy metals" → rusty metal sheet, "toilet" → dog at a toilet).

## 2. A-roll treatment
- Talking head, seated, Japanese room (shoji screens, scroll, ikebana), locked-off camera.
- **Jump cuts between two framings**: a wide shot (head to waist, ~100%) and a punch-in (~110–115%, head and chest). The framing changes on almost every cut, which hides the jump cuts.
- **Slow push-in** during the hook (a gentle zoom over the first ~3 s).
- No color grade, LUT, or film look. Natural, bright, slightly warm.

## 3. B-roll treatment

**Full-screen B-roll (the default)**
- Fills the 9:16 frame, with hard cuts and no transitions.
- Real UGC-style phone footage (bowls, sinks, dogs drinking or walking away), mixed with:
  - **3D/CGI medical renders**: kidneys turning dark/diseased, bacteria, biofilm on scratches, nasal cavity. These carry the scary claims.
  - **AI-generated "Japan" scenes**: the grandmother with Shiba Inus, the shelter with 60+ dogs, a bamboo water fountain. These carry the story.
- Simple **red highlight overlays** on the B-roll (a glowing red kidney drawn on a walking dog at "nobody notices").
- **Grayscale or desaturated** clips for sad beats (a sick dog on an IV at "past 12", a sad bulldog at "it is damaged").

**PiP B-roll (inset over the A-roll)**
- Square to 4:3 inset, **~55–65% of frame width**, centered horizontally and placed over the speaker's chest (roughly 45–75% down the frame). No border, no shadow, hard pop in and out.
- Used for: the hook, quick proof points ("17, 18", "some past 20"), and small asides ("it is clean", "sits still in a bowl", "toilet", "puddle", the "70% of kidney function" diagram).
- The caption sits **on top of** the PiP.

**Product section (from ~2:53, "It is called SELENE")**
- Almost all full-screen product B-roll: unboxing, the stainless body in hand, the spout running, the filter (used vs new side by side), dogs of different breeds drinking from it.
- Offer beats: "$70 off" → product beauty shot. "Five free gifts" → DentalBoost bottle and filter packs on a table.
- Ends on a dog drinking from the fountain under "before the sale ends".

## 4. Captions

| Property | Spec |
|---|---|
| Font | Montserrat **Bold / ExtraBold** (geometric sans) |
| Case | Reference: **all lowercase**, except proper nouns ("Japan", "I") and the brand in **ALL CAPS** ("SELENE"). **For SEL_4288, start every caption with a capital letter** ("Nobody notices", "Day after day") — see Loom notes below. Keep SELENE all caps. |
| Color | white, no outline, **soft dark drop shadow** |
| Size | small, ~4% of frame height (one line spans ~45–60% of frame width) |
| Position | horizontally centered, **~66–67% down the frame**, the same spot on A-roll, B-roll, and PiP |
| Chunking | **2–5 words** per caption, one line, wrapping to two only for long phrases |
| Timing | Synced to speech. The caption changes on phrase boundaries, often but not always together with a visual cut |
| Animation | None. Hard cut in and out, no word-by-word highlight, no bounce |
| Punctuation | None (except "17, 18", "24/7", "$70", "15 to 20%") |

**Special title cards (replace the caption)**
- **Hook headline**: white rounded-rectangle box, black bold text with emojis on both ends: `⚠️STOP Giving Your Dog Water In A Bowl ⚠️`, Title Case, two lines, just above the PiP (~45% down). Shown **only for the first ~2.3 s** (the length of the hook sentence), then gone.
- **List markers**: `LIE#1`, `LIE#2`, `LIE#3` in large **red** heavy sans with a dark outline, centered mid-frame over the A-roll, shown ~0.7–1 s at the exact moment he says "Lie number one/two/three". The normal caption is hidden while it shows.

## 5. Music

Measured from the side channel (the voice is center-panned, so it drops out there):
- **One continuous bed** for the whole ad, never silent, sitting **~18–20 dB under the voice** (voice about −25 dB RMS, music floor about −43 dB). The ad as a whole is about −22.7 LUFS.
- Mood: soft tonal or ambient (sustained notes, no strong beat). It works as tension and emotion, not hype.
- **The arrangement follows the story structure**. The low end (bass/sub) switches on and off:

| Time | Script section | Music state |
|---|---|---|
| 0:00 – 0:07.5 | Hook ("Stop giving…", Japan 17 vs US 12) | **Full**, with bass |
| 0:07.5 – 1:14 | "The difference is…", 3 lies, grandmother story | **Light**: bass drops out right after "past 12" |
| 1:14 – 2:52 | "Something invisible happens" → biofilm → kidneys → Japan solution → bad fountains | **Full**, with bass. Brief dip ~2:17–2:30 ("70% kidney function" → "we solved this decades ago") |
| ~2:50 | "There is one fountain… built the right way" | Low **boom/impact** hit (~2:50), then the bass drops |
| 2:52 – 4:03 | SELENE reveal → features → offer → CTA | **Light**, with small low-end swells around 3:05 and 3:20–3:33 |

So: **full on the hook, thin on the story, full on the problem, thin on the solution**. The bass coming back at "something invisible happens" is the ad's tension moment.

## 6. Sound effects
- **Sparse, almost none.** Zoomed spectrograms at every LIE# card, the kidney renders, the SELENE reveal, and "$70 off" show no whooshes, pops, risers, or dings on cuts or title cards.
- The only clear non-voice event is the **low impact/boom just before the product reveal (~2:50)**.
- Takeaway: the voice and the cut rhythm carry the energy, not SFX. If you add any, keep them very subtle: a soft sub-hit on the reveal, maybe a faint tick on each LIE# card.
- *Caveat:* this is from spectral analysis, not from listening. A very quiet SFX buried under the voice could have been missed.

## 7. Voice audio
- The voice is center-panned, loud and clean (peaks about −2 dB), with no room reverb. Silences between words are tightly cut, keeping a natural but fast pace (about 3 words per second).

---

# Loom notes from the brief author (3:05 walkthrough of the SEL_4288 doc)

1. **Concept:** combines his winning ad with "a super winner" (SEL_2834). It's a longevity ad aimed at a new avatar found in the account: **flat-faced breed owners**. Use the **same avatar and voice** as the reference.
2. **Breed rule — "really important":** every B-roll uses only flat-faced breeds: **French bulldogs, Shih Tzus, bulldogs in general (American, English…), Boston Terriers.** Showing Labradors or German Shepherds while talking about Shih Tzus "doesn't resonate".
3. **Hooks = Shih Tzus only.** Shih Tzus are the main target, but the body shouldn't feel Shih-Tzu-only, so the **body can use any of the listed flat-faced breeds**.
4. **Everything else: copy the reference ad.** He assumes you've studied it and gives no other edit details.
5. **Captions: capitalize.** While pointing at "Day after day, / Year after year, / nobody notices," he changes "nobody" → "Nobody" and says it's "always better to have it capital". He means each line or caption starts with a capital letter, not ALL CAPS. That differs from the reference's all-lowercase captions, so his instruction wins for this ad.
6. Compliance was tricky on this script. Keep the softened wording exactly as written ("might be their water", "quiet stress on his kidneys"), and don't put the reference's stronger claims back into captions or text overlays (e.g. "17+ years", "70% of kidney function is gone", "killing their pets", "800× stronger").

---

# Applying it to SEL_4288 (Shih Tzu version)

| SEL_4288 section | Do this (mirrors the reference) |
|---|---|
| **Hook A/B** ("STOP giving your Shih Tzu water in a bowl" / "In Japan, Shih Tzus stay playful…") | Headline box `⚠️STOP GIVING YOUR DOG WATER IN A BOWL ⚠️` for the first sentence only, over a **Shih Tzu PiP** (Shih Tzu sniffing or leaving its bowl). Music **full**. Slow push-in on the A-roll. |
| **Hook C** ("heavy breathing… panting… 'just a Shih Tzu thing'") | No headline box (per doc). Full-screen Shih Tzu B-roll of panting or loud breathing, then the PiP proof shots like the reference. |
| Japan seniors "run around like puppies" / America "slowing down before 8" | PiP of playful senior Shih Tzus → full-screen tired, sleepy Shih Tzu (**grayscale**). **Shih Tzu only** in the hook. |
| "Not the food. Not the breed. Not genetics." | Three ~1 s full-screen literal clips (flat-faced breeds from here on). |
| "It might be their water." | Bowl of still water → **music drops to light** (bass out). |
| "Three lies…" | `LIE#1`, `LIE#2`, `LIE#3` red cards on the A-roll exactly on each line. |
| New line: deep bowl forces a flat face underwater | Full-screen flat-faced dog (Frenchie, Pug-type, Shih Tzu) dunking its face in a deep bowl. Add a red highlight circle on the nose for emphasis, like the kidney overlay. |
| Grandmother story | AI-generated Japanese grandmother with **flat-faced dogs** (Shih Tzus), longer A-roll holds. |
| "Something invisible happens. Biofilm." | **Bring the bass back here.** Then CGI biofilm/bacteria renders and macro shots of scratches in bowls. |
| Smell, two sips, toilet, puddle | Same beats with flat-faced breeds; toilet and puddle as PiPs. |
| Kidneys, "pants constantly, breathing louder, slows down on walks" | CGI kidney render (red to dark). Panting bulldog or Shih Tzu, Boston Terrier slow on a walk, red kidney overlay on a walking dog. |
| Shelter in Japan (60 dogs) | AI shelter scene with flat-faced breeds playing like puppies. |
| Bad fountains, deep basins | Dirty plastic fountain, pump close-up, a flat-faced dog struggling with a deep basin. |
| "There is one fountain… built the right way" | Long A-roll hold → **low boom** → bass drops. |
| SELENE features (new: wide, shallow surface for flat faces) | Product B-roll; Shih Tzu or Frenchie lapping from the shallow surface (the money shot). Then the filter comparison and 24/7 flow. |
| Guarantee, $70 off, 5 gifts, free shipping, CTA | Same product and gift shots; end on a flat-faced dog drinking under "tap below before the sale ends". |

**B-roll breed rule (from the doc):** hooks use Shih Tzus only. Everything after uses only flat-faced breeds: French bulldog, Shih Tzu, English or American bulldog, Boston terrier. The reference used Goldens, Labs, and German Shepherds, so every reference B-roll beat needs a flat-faced substitute.

---

# B-roll sourcing rules (from the user, 2026-12-14)
- **Organic B-roll:** real clips as posted on YouTube, YouTube Shorts, TikTok, Instagram or Facebook.
- **No burned-in text or captions.** If a clip has text, crop it out (punch-in or reframe the 9:16 crop).
- **Dynamic:** every clip **1–3 s, never 3 s or more**, then cut to another clip. A long beat becomes 2–3 different clips.
- **Where to look:** the BROLLS BANK folder first (`D:\SIR LANZ\BROLLS BANK`), then online. Scientific or CGI shots get listed for the user to generate.
