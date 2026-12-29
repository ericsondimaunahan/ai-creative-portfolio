# How We Study · Process breakdown and prompts
Ericson Dimaunahan · Portfolio Volume 02

## 2. Process breakdown

**What I used for this portfolio:** ChatGPT for concept development, scripts, illustration/motion direction, and production code; ChatGPT image generation for the four editorial stills; Python/Pillow and FFmpeg for the six animated MP4s, with illustrated fictional presenters in the three UGC-style pieces. I checked learning-science claims against published research and reviewed the files for readable text, crop, and playback. Grok, Gemini, Claude, and HeyGen were not used to make this portfolio; the examples below show how I would use them in future work.

**Time per asset:** These are planning estimates for one asset at a time, including a prompt or script, one revision, and a quality check. They are not a log of elapsed time; drafts and renders can run in parallel. They do not include setting up the gallery or any extra client revisions.

| # | Asset | Time estimate | Main work |
|---|---|---|---|
| 01 | Close the Notes | 3–6 min | Compose a visible recall cue; check the hands and crop. |
| 02 | Make It a Repeat | 3–6 min | Arrange three flashcard stacks as a visual timeline. |
| 03 | Show Your Work | 3–6 min | Direct a collaborative worked example; check hand positions and geometry. |
| 04 | Less on the Desk | 3–6 min | Simplify the desk and place the phone out of immediate reach. |
| 05 | Recall, Then Check | 8–15 min | Sequence recall, then reopen and correct; render and check caption timing. |
| 06 | Space It Out | 8–15 min | Animate a sample review calendar and label it as an example. |
| 07 | Mix the Problems | 8–15 min | Animate the switch to mixed familiar maths problems. |
| 08 | Explain the Why | 10–18 min | Design a fictional presenter, then stage the worked-example beats. |
| 09 | Make the First Step Smaller | 10–18 min | Animate a student introducing one small task and optional timer. |
| 10 | Keep a Mistake Log | 10–18 min | Stage an error, a correction, and a new practice attempt. |

**Production flow:** Brief → check sources → write the hook and one useful action → generate a still or lay out a storyboard → render → check facts, readability and framing → export original files and posters.

### Example portfolio prompts

**Still image · ChatGPT Image Generation · “Close the Notes”**

> Landscape 3:2 education editorial photography. Show the hands of an adult university student paused over a cream sheet with a navy notebook closed beside it. The scene should imply trying to remember without looking. Late afternoon side light, periwinkle and sand, diagonal composition, tactile grain. No readable text, logos, watermark, or identifiable face. Prioritize believable hands and a clean focal point.

**Motion storyboard · ChatGPT or Claude · “Recall, Then Check”**

> Create a 15-second, 9:16, sound-off storyboard for adult students. Use three beats: (1) read a short section, (2) close the notes and write what you remember, (3) reopen, check, and correct. Give each beat one visual action and at most 10 on-screen words. Keep captions inside the central safe area. No statistics, guaranteed results, or audio cues. Return timecode, visual, and caption for each beat.

**Fictional presenter script · HeyGen-ready · “Explain the Why”**

> Create a 15-second vertical study tip with a fictional adult student avatar, calm and conversational, centered medium shot. Use this exact script: “Don’t just copy the next line. Pick one worked example and ask: why does this step make sense? If you can’t explain it yet, that’s the part to look up.” Caption the script in English. Use no customer testimonial, real-person likeness, product claims, or background music.

## 3. Short answer: “If you were asked to create 20 ad variations in one day, how would you approach it using AI?”

I’d start with one brief: one audience, one offer, one CTA, and a list of claims I’m allowed to make. Then I’d use ChatGPT to build a 4 × 5 matrix: four hooks across five visual treatments. I’d ask Grok and Gemini for alternatives where the ideas feel repetitive and have Claude check the scripts against the brief. Once the copy is locked, I’d batch the avatar scenes in HeyGen and reuse the same 15-second vertical template for all 20. Before exporting, I’d review every cut for readable captions, accurate claims, branding, and the right CTA. I’d name the files by hook and treatment so we can see what worked.

### Copy-ready prompts for the 20-variation workflow

Replace bracketed fields once. Keep the same brief and approved claims across tools. Share only assets and brand information you have permission to upload.

**1. ChatGPT · Build the matrix**

> You are producing 20 vertical 15-second ads in one day. Brief: [product], [audience], [offer], [brand tone], [approved proof/claims], [CTA], [available footage and assets]. Create four hook angles and five visual treatments, then cross them into exactly 20 scripts labeled H1V1 to H4V5. Each script needs a 0–3 second hook, 3–11 second message or demo, and 11–15 second CTA. Keep the audience, offer, CTA, duration, and aspect ratio fixed. Return a table with ID, hook, treatment, visual order, on-screen text, and approved claim used. Mark any unsupported claim DELETE; never make up a testimonial or result.

**2. Grok · Push past repetitive hooks**

> Here are my four ad hooks: [paste]. Audience: [audience]. Approved claims and proof: [paste]. Give me two meaningfully different rewrites per hook, each under eight words. Write them as questions, observations, or clear problems, not hype. Don’t introduce stats, trends, testimonials, urgency, or facts not in the brief. Identify which rewrites make the same promise in different words.

**3. Gemini · Develop first-frame visuals**

> Using these approved brand references [upload or describe], propose five first-frame visual treatments for a 9:16, 15-second ad: creator close-up, product close-up, problem/solution split screen, typography-led frame, and hands-on demo. Keep the product/packaging and palette consistent. For each, give a short image-generation prompt, one focal point, and space for captions. No invented logos, reviews, results, or text printed on the product. Return five reusable prompts, not 20 unrelated concepts.

**4. Claude · Run a copy and claims check**

> Audit these 20 ads against the brief and approved claims [paste both]. For each ID, flag unsupported claims, repetitive hooks, lines unlikely to fit 15 seconds, spelling errors, mismatched CTA, and language that sounds like a fake testimonial. Return PASS or FIX, one reason, and your smallest suggested edit. Don’t add features, numbers, urgency, or promises. Preserve every variant ID.

**5. HeyGen · Render an avatar variation**

> Produce variant [H#V#] as a 9:16 vertical ad, target 15 seconds. Use [approved stock avatar or fictional presenter] in a centered medium shot with [approved voice and pronunciation]. Spoken script: [approved script verbatim]. Add readable English captions, leave room for interface overlays, and hold the exact CTA [CTA] on the final frame. No background music, invented dialogue, or customer-testimonial framing. Export as [ID].mp4.

**One-day schedule:** 45 min brief and claims · 75 min hooks, treatments, and scripts · 2.5 hr batch creation · 1.5 hr editing and exports · 1 hr full QA · 45 min buffer. Use the IDs to change one factor at a time when comparing any two variants: hold the treatment fixed to compare hooks, or hold the hook fixed to compare treatments.

