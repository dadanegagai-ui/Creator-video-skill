# Creator-video-skill
Skill creator video
Don't sell this skill, because it's of public utility.
Skill here 👇👇👇

---
name: roblox-3d-videos
description: "Generate short 3D videos in classic Roblox style (blocky low-poly avatars, bright colors, cartoonish environments). Use when the user asks for Roblox-style 3D videos, blocky animations, or Roblox game clips."
type: workflow
lifecycle: active
---

# Roblox 3D Videos

Generate short family-friendly 3D videos in classic Roblox style: blocky low-poly characters, simple geometric avatars, bright saturated colors, plastic-like materials, and colorful low-poly environments.

## Workflow

1. **Clarify** (if needed): theme, character, length (prefer 5–10s), number of scenes. Keep everything family-friendly.

2. **Character reference** (for consistency):
   Generate one image of the main character using this prompt:
   ```
   Roblox style 3D character, blocky low-poly avatar, rectangular head with simple smile, cylindrical arms and legs, bright blue shirt, red pants, yellow skin tone, full body standing pose, plastic material, bright saturated colors, cartoonish lighting, clean white background, classic Roblox game aesthetic
   ```

3. **Plan scenes**: List 3–6 short, clear actions (run, jump, dance, explore, build, etc.).

4. **Generate clips**:
   - Prefer image-to-video, starting from the character reference.
   - Always include these style keywords in every prompt:
     `Roblox style, blocky low-poly 3D, simple geometric avatar, bright saturated colors, plastic materials, cartoonish lighting, classic Roblox game look`
   - Use clear motion descriptions and third-person game camera.

5. **Assemble** (when there are multiple clips):
   Concatenate them into one final video (use ffmpeg if available). Keep total length under ~30 seconds.

6. **Deliver**:
   Present the final video and briefly describe the scenes.

## Prompt Reference

| Element     | Keywords to include |
|-------------|---------------------|
| Character   | blocky Roblox avatar, rectangular head, cylindrical arms and legs, simple face, low-poly |
| Materials   | plastic, shiny, bright saturated colors |
| Environment | low-poly Roblox world, colorful blocks, classic Roblox textures |
| Camera      | third-person, dynamic game camera |
| Motion      | clear actions, lively, playful |

**Avoid**: photorealistic, realistic human, detailed textures, dark, gritty, anime.

## Example Prompts

**Character (image)**
```
Roblox style blocky 3D avatar, rectangular head with simple smile, cylindrical arms and legs, bright blue shirt, red pants, yellow skin, full body standing, plastic material, bright lighting, clean background, classic Roblox aesthetic
```

**Scene + Motion**
```
Roblox style 3D video of a blocky avatar with blue shirt and red pants running and jumping across colorful floating platforms, third-person camera following from behind, bright saturated colors, plastic materials, playful energetic motion, classic Roblox obby
```

## Tips

- Generate the character once and reuse the same reference across all scenes.
- Keep actions simple and exaggerated (Roblox style is readable and playful).
- Prefer bright, colorful, daytime environments.
- One short clip (5–8 seconds) is often better than many long ones.

---

Changelog:
- 2026-12-28: Initial single-file skill for Roblox-style 3D video generation.
