# Ex.No.9 Exploration of Prompting Techniques for Video Generation

### Date: 07-12-2026
### Reg. No.: 212225040058

## Aim
To show how text-to-video tools can reproduce an existing video when the prompt describes it precisely. I pick out the key elements of the original video (subjects, colors, textures, lighting, background, composition, style, and also motion and camera movement) and use them to generate a video as close as possible to the original.

## Tools Used
- Runway Gen-3 / Google Veo / OpenAI Sora (any one text-to-video tool, used for generating the clips)
- The tools listed in the manual (DALL·E, Stable Diffusion, Midjourney) are image tools, so I used one of the video tools above for this experiment

**Video chosen:** a 10 second clip of a *sunset over a mountain valley with a river, with slow-moving clouds and a gently drifting camera.*

---

## 1. Analysis of the original video

**Original video:** *(insert video file / link here)*

| Element | What I observed |
|---|---|
| Subject | Mountain range, a winding river, a few pine trees, clouds |
| Colors | Golden-orange sky fading to pink and purple, dark blue-purple mountains |
| Textures | Smooth glassy water with small ripples, soft wispy clouds, rocky slopes |
| Lighting | Low sun near the horizon, warm backlight, light reflecting on the river |
| Background | Layered distant mountains in haze |
| Composition | River leading from the bottom towards the sun, mountains in the middle, sky in the top third |
| Motion | Clouds drifting slowly left to right, small ripples on the water, leaves moving slightly in the breeze |
| Camera | Slow forward drone-style push-in, steady, no shaking |
| Duration / format | About 10 seconds, 16:9, 24 fps |
| Audio | Soft wind and gentle ambient music (optional) |
| Style | Realistic, cinematic nature footage |

---

## 2. Prompts used

**Prompt 1: Basic**
> A sunset over a mountain range with a river.

**Prompt 2: Added details (colors, mood, time of day)**
> A sunset over dark purple mountains with a golden-orange sky, and a calm river in the valley reflecting the sky, with a few pine trees along the shore.

**Prompt 3: Style and motion added**
> A cinematic, realistic nature video of a sunset over dark purple mountains. Golden-orange sky fading to pink and purple. A calm river in the valley reflects the sky with small ripples. Clouds drift slowly across the sky. Pine trees sway gently in the breeze. Smooth, slow camera movement.

**Prompt 4: Final, fine-tuned**
> A 10 second cinematic, photorealistic drone-style shot at sunset in 16:9. The camera slowly moves forward at a steady pace, low above a winding river that starts at the bottom centre and leads towards the horizon. The river has a glassy surface with small gentle ripples reflecting a golden-orange sky. Layered dark purple mountains fade into haze in the distance. A few pine trees on the right shore sway slightly in the wind. Soft pastel pink and purple wispy clouds drift slowly from left to right. The sun sits low just above the mountains, giving warm backlight. No people, no text, no sudden camera shake. Calm and peaceful mood, natural colors, soft ambient wind sound.

---

## 3. Final generated video
**Final generated video:** *(insert generated video file / link for Prompt 4 here)*

---

## 4. Comparison report

| Aspect | Prompt 1 | Prompt 2 | Prompt 3 | Prompt 4 (final) |
|---|---|---|---|---|
| Subject match | Mountains and river, different layout | Closer, trees added | Close | Very close |
| Colors | Generic orange | Better, weak purple | Good | Very close to the original |
| Lighting | Flat | Warm | Warm with reflection | Warm backlight and reflection visible |
| Motion | Almost still or random movement | Slight movement | Clouds and water moving | Clouds, water and trees moving as in the original |
| Camera movement | Fixed or random zoom | Fixed | Slow movement | Steady forward movement |
| Composition | Random | Random | River not leading the eye | River leads towards the sun |
| Style | Looked animated | Mixed | Cinematic | Cinematic and realistic |
| Overall closeness | Low | Medium | Good | High |

**Similarities:** subject, color palette, mood, the reflection on the river and the slow camera movement.
**Differences:** exact cloud shapes, the shape of the mountain outline, and the speed of the ripples were slightly different. Some small flickering appeared on the water in a few frames.

**Adjustments made to the prompt:**
1. Prompt 2: added colors and objects.
2. Prompt 3: added the style word ("cinematic, realistic") and what moves in the scene.
3. Prompt 4: added the camera movement, duration, aspect ratio, exact object positions, and a "no people, no text, no shake" line to avoid unwanted things.

---

## 5. Observations
- Video prompts need everything an image prompt has, plus **motion, camera movement and duration**. Without these the model just guesses and often produces a nearly still picture.
- Saying *what* moves and *how* (for example "clouds drift slowly left to right") worked better than just saying "dynamic" or "lively".
- Describing the camera in simple terms (slow forward push-in, drone shot, steady) gave smoother results.
- A negative line ("no people, no text, no camera shake") reduced unwanted objects and jitter.
- Small details such as the exact look of clouds or individual trees cannot be copied exactly, and tiny flickers can appear between frames.
- Changing only one thing per attempt made it easier to see what each change did, and it also saved generation credits, since video generation is slow and limited.

## 6. Conclusion
By using detailed and well-crafted prompts, text-to-video models can reproduce a video quite closely. The quality of the generated video depends on how accurately the prompt describes the key elements of the original, including motion and camera movement. This experiment showed that refining and repeating the prompt gives better results than a single attempt. With practice, these tools can generate videos that closely match real-world footage, which is useful for creative and practical work.

## Result
The prompts for the video were written and refined, and the corresponding video was generated successfully.
