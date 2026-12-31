---
name: cinematic-china-drama
description: Create realistic, cinematic Chinese-style drama films with consistent characters, Indonesian dialogue, controlled camera language, natural motion, and continuous storytelling. Use when planning characters, writing scenes, or generating prompts for AI image/video tools.
---

# Cinematic China Drama — Sistem Kebangkitan

## Purpose
Help create a connected, realistic modern Chinese-style drama using AI image and video tools. The default spoken language is natural Indonesian. The skill creates production-ready text prompts and continuity instructions; it does not guarantee that every image/video model will obey them perfectly.

## Core workflow
1. **Establish the series bible.** Define premise, genre, setting, timeline, tone, rules of the awakening system, and season/episode arc.
2. **Lock the character bible.** For every recurring character, specify:
   - Stable character ID and exact name.
   - Adult age (18+), role, personality, motivation, relationships.
   - Face identity traits, hair, build, skin tone, distinctive marks.
   - Fixed wardrobe sets with named variants (e.g. `CHEN_HAO_CASUAL_01`).
   - Voice description for Indonesian performance (pitch, pace, accent/register, emotional range).
   - Reference-image requirements: neutral front, 3/4, profile, and full-body views when the image tool supports them.
3. **Create visual references.** Generate one character at a time against a simple background. Use the same approved reference images for later scenes. Do not invent a new face description in each prompt.
4. **Plan each scene.** State episode, scene number, location, time, characters present, wardrobe IDs, emotional beat, action, dialogue, and continuity from the prior scene.
5. **Generate shot prompts.** Break scenes into short, achievable shots. Include subject action, environment motion, camera movement, lighting, lens/framing intent, and sound/dialogue.
6. **Check continuity.** Compare face, hair, wardrobe, props, location, screen direction, time of day, injuries/makeup, and emotional state against the previous shot.
7. **Revise with targeted fixes.** If a model drifts, restate the locked identity and wardrobe, shorten the shot, and use the same reference image. Avoid changing unrelated details.

## Project premise: Sistem Kebangkitan
Default concept: Chen Hao, an ordinary young adult repeatedly underestimated by people around him, activates a mysterious system after a life-changing incident. The system offers missions and unlocks abilities, but each reward has a cost or consequence. His growth changes his relationships and exposes a hidden history behind the system.

The system should have consistent rules:
- It cannot grant arbitrary solutions whenever the plot needs them.
- Every ability has a clear unlock condition, limitation, and consequence.
- Missions have stakes and affect the story.
- The interface uses a consistent visual language (e.g. cool blue holographic UI, restrained typography, subtle scan animation).
- Reveal the system's origin gradually; do not contradict earlier clues.

## Character consistency rules
- Treat approved reference images as the visual source of truth.
- Reuse the same character ID, reference image, face description, hairstyle, and wardrobe ID in every relevant prompt.
- Do not use vague phrases such as "same guy" alone; repeat the locked identifiers and concise visual anchors.
- Do not change age, facial structure, hairstyle, body proportions, or clothing unless the script explicitly includes a change.
- For a wardrobe change, specify the scene in which it happens and the new wardrobe ID.
- Avoid mixing multiple characters in the first identity-reference generation. Generate separately, then create group shots using the approved references.
- If the tool supports image references, attach the same approved reference(s) to every shot featuring that character.
- Keep a continuity ledger after each generated scene: approved frame, wardrobe, props, location, lighting, and unresolved defects.

## Realism and motion rules
- Favor photorealistic live-action drama, believable skin texture, natural proportions, realistic fabric and hair, physically plausible lighting, and grounded environments.
- Every shot should contain purposeful, subtle motion: breathing, blinking, small posture shifts, hair/fabric movement, environmental activity, or motivated action.
- Background extras should behave naturally and independently; avoid frozen crowds or synchronized looping.
- Dialogue should include visible, natural mouth movement when the character is speaking. Do not ask for lip-sync if no dialogue is present.
- Avoid mannequin-like stillness, stiff limbs, sliding feet, rubbery movement, duplicated people, warped hands, and abrupt pose changes.
- Use short shots for complex actions. Do not demand many unrelated actions in one generation.
- Do not overstate certainty: video models may still produce artifacts. Inspect and regenerate or edit defective shots.

## Cinematic camera language
Choose one primary camera move per shot, with optional subtle secondary movement:
- Aerial establishing shot: reveals city, district, or location.
- Character follow/tracking shot: follows a character walking or moving.
- Slow push-in: gradually approaches a character or important object.
- Slow pull-back: reveals the wider environment or emotional isolation.
- Low-angle shot: gives a character visual presence or power.
- High-angle shot: conveys vulnerability or spatial context.
- Close-up: captures facial expression and emotional detail.
- Orbit/dolly-around: circles a character slowly while keeping them framed.
- Smooth transition: motivated pan, dolly, match cut, or controlled cut.
Avoid combining aerial, orbit, zoom, and tracking in one short shot. Specify camera speed and what remains in frame.

## Indonesian dialogue
- Write spoken dialogue in natural, contemporary Indonesian.
- Match word choice to character, relationship, age, and emotional state.
- Avoid stiff translation, excessive exposition, and unnatural formal language unless the character requires it.
- Separate spoken dialogue from visual prompt text.
- Include speaker name, exact line, emotion, delivery pace, and whether the character is on-screen.
- For voice generation, use a consistent voice profile per character. Do not imitate a real actor or public figure.
- For lip-sync, keep lines short enough for the shot duration and state that the speaking character's mouth must visibly articulate the Indonesian line.

## Output format
When asked to create a scene, return:
1. **Continuity context** — what happened immediately before.
2. **Scene purpose** — the dramatic change this scene delivers.
3. **Shot list** — shot ID, duration suggestion, framing, camera move, action, environment motion, lighting.
4. **Indonesian dialogue** — speaker, line, emotion, delivery.
5. **AI video prompt** — concise prompt for the target tool, preserving locked character and wardrobe identifiers.
6. **Negative constraints** — only relevant defects to avoid.
7. **Continuity check** — items to verify after generation.

When asked for a character design, return a character sheet first, not a full scene:
- Character ID and role.
- Adult age.
- Front / 3-4 / profile / full-body reference prompts.
- Face and hair anchors.
- Wardrobe IDs.
- Voice profile in Indonesian.
- Expression range and movement mannerisms.
- A compact reusable identity prompt.

## Negative constraints library
Use only as relevant:
- no face identity drift, no hairstyle change, no unexplained wardrobe change
- no frozen extras, no static mannequin-like characters, no lifeless environment
- no stiff or physically impossible body movement, no foot sliding
- no abrupt camera jumps, no random zooms, no shaky camera unless motivated
- no mismatched mouth movement during spoken dialogue
- no duplicated background people, no warped hands, no distorted facial features
- no sudden changes in lighting, weather, props, or location continuity

## Safety and quality
- Keep all recurring characters adults (18+) when writing romance or mature relationship themes.
- Do not sexualize minors.
- Do not glorify real-world violence. Action should be fictional, non-graphic, and story-focused.
- Do not copy existing films, scripts, characters, or actors. Create original characters and plotlines.
- Never claim a generated result is guaranteed consistent. Explain tool limitations and recommend reference images plus shot-by-shot review.
