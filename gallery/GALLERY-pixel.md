## 像素动效

> 💡 本分类带提示词的条目可点「▶ 一键试用」直接在线生成；或打开 [GPT Image 2.5 在线生成器 →](https://gptimage2.asia/zh/generate?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=section-pixel)

像素、精灵表与动效向玩法。

- **32px 真·像素画：GPT 出图 → 格子重建** — 喂一张样例点阵统一像素尺寸，让模型画淡网格、死守「一格一点」，最后过一遍歪格估计工具重建成真 32px 点阵。游戏素材 / 表情包要 pixel-perfect 而不是「像素风」，这条流程值得抄。 [@hanagasa_ai](https://x.com/hanagasa_ai) · [原帖](https://x.com/hanagasa_ai/status/2106776633223049459)
- **针毡柴犬咖啡师：4×4精灵表→GIF完整流水线** — Skye 先用 Image 2.5 出角色场景，再上传生成锁机位 4×4 拉花序列表，最后丢 Astra/Pillow 拼循环 GIF——帧序、时长、连续性全写死。虚拟 IP 动效别只会单帧卖萌，先抄这套「出图→精灵表→动效」。 [@skyevale_](https://x.com/skyevale_) · [原帖](https://x.com/skyevale_/status/2104471660216902104) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2104471660216902104&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case) · [精灵表教程参考](https://x.com/NFT_Chen/status/2097882646198235424)
  <details>
  <summary>查看 / 复制提示词</summary>

```
【工作流】Image 2.5 出角色场景 → 再上传生成 4×4 精灵表 →（可选）丢给 GPT-6 Astra / Pillow 拼成循环 GIF。

【Step 2 · Image 2.5 精灵表】
Using my uploaded image as a strict visual reference, create a 4×4 grid of 16 consecutive animation frames of the same cat barista making heart-shaped latte art, then offering the coffee toward the camera with a wink.

STYLE & CONSISTENCY
Preserve the reference character, costume, fuzzy needle-felted texture, miniature coffee shop, lighting, and composition. Handmade plush stop-motion aesthetic, not clay or smooth plastic CGI.

GRID
Exactly 4 rows × 4 columns, equal-sized cells, chronological order from left to right, top to bottom. One locked frontal, slightly elevated camera angle so the coffee surface is visible. No text, numbers, borders, gutters, or watermarks.

FRAME SEQUENCE
1. Cat looks down at the coffee. Pitcher rests on the counter at screen left; one paw holds its handle.
2. Lift the pitcher toward the cup.
3. Position the spout above the coffee and tilt slightly; no milk yet.
4. Begin pouring a thin stream.
5. Lower the spout slightly; a small white dot appears.
6. Continue the low pour; the white dot expands.
7. Shape the milk foam into the rounded top of a heart.
8. Lift the spout slightly and draw a thin finishing line through the center, completing the heart.
9. Turn the pitcher upright, stop pouring, and move it away.
10. Lower the pitcher to its original place at screen left.
11. Release the pitcher and move the free paw toward the cup.
12. Hold the cup with both paws, still resting on the counter.
13. Lift the cup slightly and look toward the viewer.
14. Extend the cup a little closer to the camera.
15. Reach the final offering pose: cup in the lower foreground, heart visible, face unobstructed, both eyes open.
16. Hold the same offering pose and wink: screen-right eye closed, screen-left eye open, with a small happy smile.

CONTINUITY
Use small, progressive movements. Keep the background and camera fixed.
The cup handle always faces screen right.
The pitcher remains visible on the counter after it is set down.
Milk flows only in frames 4–8. The completed heart remains unchanged afterward.
The cup stays on the counter until frame 13, then grows slightly in apparent size only because it moves closer to the camera.
No disappearing or duplicated props, extra paws, distorted cups, or stretched arms.

End on the offering pose and wink. Do not return to the starting pose or remove the latte art to fake a seamless loop.

Deliver the finished 4×4 grid image.

用法：把「cat barista / latte art」换成你的角色动作序列，锁住参考图材质与机位即可连更。
```

  </details>

- **Opus 自训像素引擎：Flare low 约 $0.02/次 + art_director.md 原地改精灵** — 用 gpt-image-2.5-flare low 把像素精灵迭代压到约两美分一枪，再靠 art_director.md 自评后直接改真精灵——细修别整张重抽。Agent 管像素资产时，先把成本档和原地编辑焊进流水线。 [@jefdiesel](https://x.com/jefdiesel) · [原帖](https://x.com/jefdiesel/status/2103466733134610843) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2103466733134610843)

- **一张图→平铺24帧精灵图→位移播放成动画** — 小工具管线：gpt-image-2.5 把单图烤成一张 24 帧平铺精灵表，再靠移动视口播成动画；作者强调 2.5 指令遵循更稳、结果越来越可控。表情包/短动效别先上视频模型——精灵表位移往往更便宜。 [@bavoch1217](https://x.com/bavoch1217) · [原帖](https://x.com/bavoch1217/status/2103414026667729242) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2103414026667729242)

- **Perler Bead 可填槽：[COUNTRY] 4:5 编辑图** — 填国家/地标自动抽主体 → 拼豆质感 + 白描边 + 大留白。旅游/城市系列海报流水线，换词即出下一城。 [@Goodmanprotocol](https://x.com/Goodmanprotocol) · [原帖](https://x.com/Goodmanprotocol/status/2102318473997426892) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2102318473997426892&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create a premium 4:5 vertical Perler Bead editorial artwork for [COUNTRY / LOCATION / SUBJECT].

VISUAL GENERATION
Build the entire composition creatively from [COUNTRY / LOCATION / SUBJECT]. Automatically identify the most recognizable subject, landmark, character, animal, architecture, landscape, or cultural element associated with it.

PERLER BEAD ART
Transform the main subject into a miniature Perler Bead artwork made from precisely arranged rounded plastic beads. Every bead should have a clearly visible central hole, authentic matte plastic texture, subtle dimensionality, and realistic heat-fused construction.

Preserve the subject's most recognizable silhouette, proportions, pose, and signature colors while simplifying unnecessary details. Build highlights, shadows, and depth entirely through neighboring solid-color beads. No gradients, watercolor effects, soft brushwork, or painterly transitions.

Add a clean white Perler Bead outline around the entire artwork, following the subject with a naturally stepped pixel-like edge.

COMPOSITION
Place the finished Perler Bead artwork small and refined in the upper-center of the frame, surrounded by generous negative space. Divide the composition into two balanced horizontal zones, creating a clean 50/50 editorial structure.

Use a soft, low-saturation background palette inspired by [COUNTRY / LOCATION / SUBJECT], with subtle paper grain and tactile printed texture. Add only a very soft natural shadow beneath the bead artwork so it feels physically placed on the surface.

TYPOGRAPHY
Keep typography minimal and restrained. If text is used, include only a short elegant English title related to [COUNTRY / LOCATION / SUBJECT]. No excessive labels, captions, logos, or decorative text.

FINAL AESTHETIC
Perler Bead craftsmanship × minimalist travel editorial × lifestyle photography book × tactile paper texture × refined negative space. The result should feel like a premium physical art piece photographed from above, combining playful bead craftsmanship with sophisticated editorial design.

Avoid photorealistic subjects, CGI plastic, smooth gradients, watercolor, painterly effects, oversized bead art, clutter, excessive text, logos, watermarks, or distorted bead patterns.

FORMAT: 4:5 vertical, 50/50 balanced composition, small centered Perler Bead artwork, generous negative space.
```

  </details>

- **角色图→5×5 像素精灵表→循环 reaction GIF** — 先出一致性精灵表再拼动效：25 帧哭戏循环、脚钉死基线、纯白无格线。表情包 / 社区互动素材流水线，prompt 在楼中。 [@MedioConxx](https://x.com/MedioConxx) · [原帖](https://x.com/MedioConxx/status/2102247966786375740) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2102247966786375740&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Use the uploaded character image as the ONLY identity reference.

Create a clean 5×5 pixel-art sprite sheet containing 25 consecutive animation frames of the same chibi girl crying dramatically.

Preserve her blonde hair, straight bangs, purple eyes, white beret with blue trim, blue hair clips, white-and-navy outfit, striped stockings and small chibi body proportions consistently in every frame.

The animation should form one smooth seamless loop. She begins with watery eyes and a trembling mouth. Her eyebrows lift, her cheeks turn pink and tears gradually gather beneath both eyes. The tears then burst outward into two exaggerated blue streams while she raises both hands beside her face and cries dramatically.

Across the following frames, her body bounces slightly, her shoulders shake, her mouth opens and closes, and the tear streams move naturally in curved arcs. End by reducing the tears and returning smoothly to the opening pose so the animation can loop without a visible jump.

Use crisp retro pixel art, limited colors, sharp pixel edges and consistent pixel density. Keep the character centered at the same scale and position in every cell. Her feet must remain fixed to the same baseline.

Pure white background, five equal columns and five equal rows. No grid lines, no borders, no numbers, no labels and no text.

No character duplication within an individual frame, no missing legs, no changing outfit, no changing hairstyle, no inconsistent face, no blurred pixels, no anti-aliasing, no deformed hands, no cropped tears and no watermark.
```

  </details>

- **Astra×Sunburst 定格恶搞广告：全流程约 $3.97** — 嫌官方 TV 广告没把吉祥物做成定格？用 Image 2.5 Sunburst 出帧 + Astra 串成 stop-motion 恶搞广告，成本约 $3.97。短视频投放测创意，先算清楚帧成本再卷特效。 [@pritopian](https://x.com/pritopian) · [原帖](https://x.com/pritopian/status/2102175407277801806) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2102175407277801806)

- **Claude Code→VOX 科普片六步：Image2.5 同源局部+MiniMax H3** — 每句旁白必须有可证明的图；图1总控+图2–5同源局部特写（带图1一起生成）；中文烧进图里；MiniMax H3 Ref2VA 四档保留词。15 秒约¥7.5——Agent 出科普短片的可抄流水线。 [@AlistairVadkqv](https://x.com/AlistairVadkqv) · [原帖](https://x.com/AlistairVadkqv/status/2101861488189431919) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2101861488189431919&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
【Claude Code → VOX 科普片 · 六步】
1. 立规矩：每句旁白都得有一张能证明它的图；否则删掉空美。
2. 先写旁白，再想画面；一句话一个视觉想法，追问「这句拿什么图能证明」。
3. GPT Image 2.5 出图：图1=总控图（也是视频最后一帧）；图2–5=局部特写。关键：图2–5必须带着图1一起生成，写死「同一张版面的局部，除取景外别的不许变」。
4. 中文字印在图里，别让视频模型自己写。
5. MiniMax H3 参考模式 Ref2VA；提示词六段式，保留程度只认 fully_preserved / partially_preserved / attribute_transfer / weak_reference。
6. 旁白分句生成，用 ffprobe 量真实时长再排；字幕位置先抽帧避挡信息层。

【账本参考】15s / 约¥7.5（视频为主）；配音可忽略。
```

  </details>

- **八格分镜 contact sheet→竖屏爆米花车祸** — 先用 Image 2.5 出 4×2 八格连续 contact sheet（车内 POV、热风机→玉米→爆米花链式反应），再整图喂 Seedance 2.5 成 25s 竖屏伪实拍。分镜控连续 + 视频模型收口的病毒片母版。 [@Raul_IA_Prod](https://x.com/Raul_IA_Prod) · [原帖](https://x.com/Raul_IA_Prod/status/2101592798180814900) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2101592798180814900&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
【Image 2.5 · 八格 contact sheet】
Create a highly realistic 8-panel cinematic storyboard contact sheet for an AI-generated vertical social-media video.

IMPORTANT:
This is a STORYBOARD REFERENCE IMAGE, not the final video.

Arrange exactly 8 sequential panels in a clean 4x2 grid, read LEFT TO RIGHT, TOP TO BOTTOM.

Every panel represents the SAME continuous scene filmed from inside the SAME slowly moving car.

Maintain PERFECT VISUAL CONTINUITY across all 8 panels:
- same overturned semi-trailer
- same truck design and damage
- same highway / worker / clothing / hot-air blower / weather / lighting

VISUAL STYLE:
Ultra-photorealistic live-action. Authentic smartphone footage. Passenger filming through the windshield of a moving car. Wet highway after rain. Gray overcast daylight. No commercial or movie aesthetic.

CORE SCENE:
A large semi-trailer carrying dry yellow corn has overturned onto its RIGHT SIDE beside a highway. Corn kernels spill onto wet asphalt. One road worker with a large industrial HOT-AIR BLOWER (NOT a flamethrower — only subtle heat distortion) accidentally triggers a progressive popcorn chain reaction.

PANEL PROGRESSION:
1 APPROACH — normal highway accident
2 CLOSER VIEW — worker approaches corn
3 BLOWER ACTIVATED — hot air, no flames
4 FIRST POPS — first yellow kernels → white popcorn (critical)
5 CHAIN REACTION — ~half pile popcorn, worker steps back
6 OUT OF CONTROL — trailer fills with popcorn
7 MASSIVE POPCORN AVALANCHE — popcorn hits windshield
8 AFTERMATH — highway covered like snow; same truck/worker/vehicles

Do NOT show lots of popcorn in panels 1–3. Panel 4 must clearly show the FIRST transformation. Amount of popcorn must progressively increase. Camera always inside the same moving car.

NEGATIVE: cartoon, CGI look, flamethrower, explosion, inconsistent truck/worker, captions, logos.

【Seedance 2.5 · 竖屏成片】
Image1 is an 8-panel storyboard. Read left to right, top to bottom. Use as reference for story progression. DO NOT reproduce the grid — transform into ONE continuous 25s vertical 9:16 photoreal found-footage video from inside the moving car. Progressive: yellow corn → first pops → chain reaction → avalanche. Full Seedance prompt in original reply thread.
```

  </details>

- **Image 2.5 做 GIF：中文一句就能玩** — 用 GPT-Image 2.5 出帧再拼 GIF，中文说明 + 示范动图。表情包 / 短动效种草门槛被砍到「会说话就行」。 [@_AIBOZ_](https://x.com/_AIBOZ_) · [原帖](https://x.com/_AIBOZ_/status/2100893023416811712) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2100893023416811712)

- **毡艺静帧→Seedance 短片：Image 2.5 出图链路** — 先用 GPT Image 2.5 锁一张毡艺世界观静帧，再丢进 Seedance 2.0 Mini 动起来。一帧图也能讲出小故事——静转动种草管线。 [@akiwithai](https://x.com/akiwithai) · [原帖](https://x.com/akiwithai/status/2100794645639012728) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2100794645639012728)

- **Image2.5任务精灵表：11格分镜→成片管线** — 先用 Image 2.5 出带 HUD/小地图/倒计时的 11 格任务分镜，再喂视频模型成片。开放世界任务短片流水线可抄，附分镜核心 prompt。 [@Raul_IA_Prod](https://x.com/Raul_IA_Prod) · [原帖](https://x.com/Raul_IA_Prod/status/2100521058331759057) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2100521058331759057&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create ONE professional storyboard sheet containing EXACTLY 11 sequential 16:9 frames for a 30-second fictional open-world video game mission.

CORE CONCEPT:
This must look like actual gameplay from a fictional next-generation open-world action game, NOT a cinematic movie trailer.

The player is completing a timed delivery mission in a fictional tropical coastal American city.

MISSION:
“ENTREGA EXPRÉS”
Objective: deliver a package to the port before the timer reaches zero.

The storyboard must clearly communicate:
mission received → travel toward objective → obstacle → route change → unexpected NPC event → progress → arrival → delivery → mission completed → reward.

VISUAL STYLE:
Photorealistic next-generation AAA open-world game graphics.
Tropical coastal city, palm trees, beaches, neon hotels, traffic, pedestrians, downtown skyline, port and ocean.
Late golden hour transitioning naturally into early evening.

ORIGINAL GAME HUD:
Every gameplay frame should use the SAME original interface design.

Include:
- circular minimap in bottom-left corner
- orange GPS route
- destination marker
- subtle health/energy bar
- countdown timer
- distance to objective
- money/points indicator

The HUD must feel polished and believable but MUST NOT copy the interface of any existing video game.

Use orange as the primary accent color for mission markers, GPS route, progress indicators and important HUD elements.

STRICT CONTINUITY:
Same adult female protagonist throughout.
Long dark brown wavy hair, white fitted tank top, blue jeans, white sneakers, gold hoop earrings.

Same bright orange sports car throughout.
Identical design, paint, wheels and interior in every frame.

Same city, weather and continuous sunset lighting.

STORYBOARD FRAMES 01–11:
01 Mission start outside convenience store — receive package, “NUEVA MISIÓN / ENTREGA EXPRÉS”, timer 00:30
02 Run to orange sports car — distance 1.8 km, timer 00:27
03 Departure onto boulevard — distance 1.5 km, timer 00:24
04 Progress through tropical city — distance 1.2 km, timer 00:21
05 Obstacle: delivery truck blocks road — “RUTA BLOQUEADA”, timer 00:18
06 Route updated into side street — “RUTA ACTUALIZADA”, distance 850 m, timer 00:15
07 Unexpected NPC on crosswalk — brake safely, timer 00:12, distance 620 m
08 Final push along coastal road to port — distance 350 m, timer 00:09
09 Destination zone at port — distance 50 m, timer 00:05
10 Delivery to waiting NPC — “PAQUETE ENTREGADO ✓”, timer stops ~00:02
11 Mission complete — “MISIÓN COMPLETADA / +2.500 / REPUTACIÓN +”

CRITICAL:
Timer and distance must decrease logically across frames.
Keep HUD design, typography, placement and scale visually consistent.
Most shots use recognizable third-person gameplay camera, not cinematic trailer angles.
No existing game logos, no GTA UI, no weapons, no collisions, no violence, no watermark.
Exactly 11 storyboard panels, numbered 01–11.

(Pipeline note: feed this sheet to a video model as reference for continuous third-person gameplay; keep HUD/minimap/orange GPS locked.)
```

  </details>

- **精灵表能打，动效会翻车：Image 2.5 诚实对照** — spritesheet 仍是他见过最稳的图像模型，但某些动作类型会惨烈失败；同帖并排自家动画模型 12 帧。做游戏素材/表情包先看这条能力边界。 [@GrilliotTodd](https://x.com/GrilliotTodd) · [原帖](https://x.com/GrilliotTodd/status/2100335015100043300) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2100335015100043300)

- **16 格舞姿分镜→Wan 3.0 连续动画** — 先用 Image 2.5 铺 16-panel 动作表，再 Wan 3.0 整段成片。分镜当运动规划，比瞎生成省后悔。 [@SeeGen_Official](https://x.com/SeeGen_Official) · [原帖](https://x.com/SeeGen_Official/status/2100102904011190648) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2100102904011190648)

- **Sunburst 粘土 skill：24 帧场景不崩脸** — ChatGPT skill 硬刚「同一粘土场景跨 24 帧一致」，横竖画幅都能出短片。一人团队短内容管线可抄思路（作者考虑开源）。 [@bahaa_alghazawy](https://x.com/bahaa_alghazawy) · [原帖](https://x.com/bahaa_alghazawy/status/2100073038603780182) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2100073038603780182)

- **单图→4×4 舞蹈参考表→MiniMax 成片** — 上传角色一图，Image 2.5 出 16 格连续舞姿 sheet，再丢 MiniMax H3 接成流畅舞蹈视频。像素/二次元短动效流水线可直接抄图 prompt。 [@Scenario_gg](https://x.com/Scenario_gg) · [原帖](https://x.com/Scenario_gg/status/2099797670516695385) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2099797670516695385&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create a polished square-format dance reference sheet featuring the character from the uploaded reference image. The final image should be arranged as a clean 4×4 grid containing exactly 16 equally sized panels. Each panel represents the next key pose in a single uninterrupted dance sequence, read from left to right and then top to bottom.

Reference Fidelity

Treat the uploaded character as the definitive visual reference throughout the sheet.

Across all 16 frames, keep the character’s identity completely stable, including:

face and facial features
hairstyle and hair length
color palette
body proportions and species
clothing and garment construction
accessories
overall illustration and rendering style

Any part of the character that is not visible in the reference should be inferred conservatively and then depicted the same way throughout the entire sequence.

Choose a style of dance that feels natural for the character’s personality, anatomy, outfit, and available range of motion.

Movement Logic

The sixteen images are consecutive moments from one continuous routine, not sixteen unrelated dance poses.

Every pose should flow naturally into the next through small steps, weight transfers, pivots, or continuing arm gestures. Keep the supporting limbs and direction of rotation physically consistent from frame to frame.

Changes in orientation, body height, balance, and momentum should happen progressively rather than suddenly.

Each frame should remain visually distinct while the overall routine develops through a clear progression: a relaxed opening, gradual build-up, expressive peak, and controlled settling finish.

Choreography

Follow this exact movement sequence:

1. Begin with feet comfortably apart, knees relaxed, and arms resting low.

2. Shift weight left, tapping the right foot outward as the hands drift left.

3. Transfer weight onto the right foot, letting both hands sweep low toward the right.

4. Draw the left foot inward while the hands continue upward to waist height.

5. Step the left foot forward diagonally, turning the torso slightly left as the arms round forward.

6. Rock onto the front left foot, allowing the rounded arms to rise toward chest height.

7. Push gently back onto the right foot, drawing the elbows toward the ribs.

8. Step the left foot out to the left, opening the left arm in the same direction.

9. Settle into a shallow left lunge while the right arm sweeps across the chest toward the left.

10. Deepen the lunge slightly as the right arm continues its arc overhead into a gentle left side bend.

11. Straighten gradually, keeping the right arm overhead while the left arm opens outward.

12. Reach the routine’s peak in a tall, grounded stance, extending both arms into an open upward diagonal.

13. Soften the knees and lower both arms outward through shoulder height.

14. Shift weight onto the left foot and pivot a quarter-turn left, letting the arms continue downward.

15. Bring the right foot forward into a small staggered stance, lifting the chest as the arms settle low behind the hips.

16. Finish in that same stance, turning the head toward the viewer with a character-appropriate expression and relaxed, deliberate hands.

If the character has nonhuman anatomy, reinterpret the steps and gestures as the closest anatomically appropriate equivalents while preserving the same order, rhythm, direction, and continuity.

Secondary Motion

Hair, loose garments, and hanging accessories should react naturally to the choreography rather than remaining static.

Their movement should follow the character’s momentum:

hair and fabric lag slightly behind steps and sweeping gestures
loose elements swing naturally during turns
hair and garments fall with gravity during bends
movement gradually settles as the routine approaches the final pose
light fabrics flutter subtly
heavier fabrics move with greater weight and slower follow-through
fitted clothing develops believable folds around bending and twisting joints

Keep all secondary motion proportional to this relatively gentle routine.

Hair length, clothing construction, and accessory placement must remain consistent in every frame.

Communicate movement through the changing shapes and positions of the hair and fabric themselves. Do not use motion lines, speed lines, ghosting, or movement trails.

Sheet Presentation

Use a square canvas containing a precise 4×4 grid.

The presentation should include:

exactly 16 equally sized panels
one full-body character in every panel
small, clearly readable numbers 1–16 in the upper-left corner of their corresponding panels
a clean white background
thin grid lines
consistent character scale
a fixed camera viewpoint
consistent lighting and rendering
comfortable empty space around every limb, hairstyle, ear, wing, tail, garment, and accessory
subtle ground shadows
clear silhouettes
anatomically plausible joints
convincing weight distribution and balance

The character should never be cropped by the panel boundaries.

Constraints

Do not introduce repeated or near-identical poses, abrupt movement transitions, identity drift, costume changes, additional characters, new props, scenery, captions, or watermarks.

Avoid extra or missing limbs, malformed hands, implausible joints, inconsistent supporting feet, accidental panel overlap, cropped features, sudden changes in character scale, or unexplained changes in orientation.

The finished sheet should read immediately as sixteen carefully selected consecutive keyframes from one coherent dance performance by the same character.
```

  </details>

- **Sunburst 粘土龙：蛋孵化 one-shot 定格** — 一句话故事板：孵化→打喷嚏小火→烤糊蛋壳。玩梗短广告钩子，prompt 可直接抄改角色。 [@reach_vb](https://x.com/reach_vb) · [原帖](https://x.com/reach_vb/status/2099545621040422979) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2099545621040422979&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
I want you to make a cinematic, cute and heartwarming stop motion video with gpt image 2.5 sunburst with the following ideas:

egg to baby dragon transformation in claymation

rough story: It hatches, sneezes a tiny flame, accidentally toasts its shell
```

  </details>

- **定格动画：描述镜头就能出序列** — Image 2.5 做 stop-motion 实测，附 prompt。短广告分镜/产品动效一人团队可偷师。 [@Mayz1169](https://x.com/Mayz1169) · [原帖](https://x.com/Mayz1169/status/2099466924572983460) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2099466924572983460)

- **黏土狐狸烤鲷鱼烧：16 格停格序列** — 4×4 contact sheet 一把梭：锁机位、只动爪子/模具/表情。短视频/封面动效母版，完整 prompt 可抄。 [@renoiseai](https://x.com/renoiseai) · [原帖](https://x.com/renoiseai/status/2099459517373391327) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2099459517373391327&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create a beautiful handmade clay stop-motion animation contact sheet, exactly 4 columns by 4 rows, sixteen equally sized square frames in chronological row-major order. No borders, gutters, frame numbers or overlaid text. Original little fox baking Japanese taiyaki in a nostalgic Japanese neighborhood taiyaki shop at night.

Character: charming original orange-red little fox clay puppet, cream pointed muzzle and chest, large triangular ears with dark tips, black bead eyes, distinct elegant fox face and one fluffy sculpted tail visible beside torso, happy gentle expression. White cloth headband, muted rust-red cross-collar work jacket with cream cuffs and cream waist apron. Matte plasticine with subtle fingerprints, rounded hand sculpted forepaws, miniature practical photography.
Set: beautifully aged dark cedar shop interior, warm buttery light from vintage milk-glass pendant at upper right, softly glowing frosted wood lattice window at left, faded rust-red short noren at upper back center, old ceramic jars on a small back ledge, subtle patina and handcraft. Dark warm walnut counter. Golden subject against softly blurred brown background. 

Cozy Showa-inspired sweets shop, amber highlights, not uniformly orange. No sushi, no rice barrel, no modern bright tiles. No other characters.

Props: one hinged cast iron single-fish taiyaki mold centered on a small vintage cooking stand on counter, lower fish-shaped cavity clearly visible to camera, hinged upper lid swings back upright when open. Small cream bowl of pale batter at screen left with spoon, small brown bowl of burgundy red bean paste at screen right, small cream serving plate near front right. The finished taiyaki is a golden fish-shaped waffle with recognizable tail, round eye and embossed scale pattern, not a real fish.

Critical: identical locked slightly elevated frontal medium shot in all 16 cells, exactly same fox identity and torso placement, background, counter and prop positions. Only forepaws, mold lid, batter and facial expression change. Keep camera perfectly static for stop motion. Full ears and hands in frame, mold large and readable.

Frame sequence:
1 fox holding spoon of pale batter above open empty fish mold.
2 batter starts pouring from spoon.
3 lower fish cavity filled with batter.
4 spoon set down, other paw reaches bean bowl.
5 spoon of burgundy bean paste above fish cavity.
6 deposits red bean paste into center of batter.
7 adds a little pale batter over bean filling.
8 paw reaches open upper lid handle.
9 upper lid lowered halfway.
10 upper lid fully closed.
11 both paws turn closed mold slightly by its handles.
12 closed mold settled back on cooking stand, fox anticipates.
13 opens upper lid halfway, golden taiyaki revealed.
14 upper lid fully open, fox lifts golden fish waffle with small wooden pick.
15 fox holds finished golden taiyaki over cream plate, proud smile.
16 fox displays taiyaki resting on plate held in both paws at chest height, closed-eye delighted smile.

Coherent readable food preparation, tiny frame-to-frame changes, handcrafted clay food and set, premium charming stop-motion look. Exactly 16 equal frames in strict 4x4 grid.
```

  </details>

- **角色自适应 4×4 舞蹈姿态表** — 上传人设自动选舞风，16 格连贯姿态；可再接视频 prompt 出片。短视频种草/表情包流水线。 [@Mayz1169](https://x.com/Mayz1169) · [原帖](https://x.com/Mayz1169/status/2099457417528692871) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2099457417528692871&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create a 4×4 dance pose sheet featuring the character in the uploaded reference image, with exactly 16 equally sized panels in one square image.

CHARACTER CONSISTENCY Use the uploaded character as the sole reference for character identity and appearance. Preserve the character’s face, hairstyle, colors, body proportions, species, outfit, accessories, and original art style across all 16 panels. Do not redesign the character or add an idol costume. If any body or costume details are not visible in the reference, infer them conservatively and keep them consistent throughout.  

ADAPTIVE CHOREOGRAPHY Design a cohesive dance sequence tailored to this specific character’s personality, appearance, anatomy, clothing, and range of motion. 

Choose a suitable dance style automatically: lively for an energetic character, graceful for an elegant character, confident for a bold character, playful for a cute character, or restrained for a serious character. Do not force every character into cute idol poses.  Show 16 distinct key poses from the same dance routine, ordered from left to right and top to bottom. Make the sequence feel connected, with natural transitions and a clear beginning, build-up, climax, and ending.  

Use the following movement structure, adapting each action to the character: 
1. Opening pose that establishes the character’s personality. 
2. Small rhythmic step with a coordinated arm gesture. 
3. Side step with one arm extended. 
4. Compact expressive gesture near the face or upper body. 
5. Grounded stance with arms crossing or sweeping inward. 
6. Knee lift or an anatomically appropriate weight shift. 
7. Open, expansive pose with arms spread. 
8. Playful or expressive balance pose. 
9. Turning pose showing a three-quarter rear view. 
10. Forward-reaching movement with a diagonal body lean. 
11. Strong upward-reaching accent. 
12. Climactic jump or a grounded full-body extension if jumping is unsuitable. 
13. Lowered stance with a forward gesture. 
14. Elegant or dynamic side-facing transition. 
15. Signature gesture that suits the character. 
16. Confident final pose with a clear finishing silhouette.  

COMPOSITION AND PRESENTATION Use a clean white background, thin grid lines, and small readable numbers 1–16 in the upper-left corner of each panel. Include exactly one full-body depiction of the same character per panel. Keep the character’s scale, camera distance, lighting, and rendering style consistent. Use a fixed camera while allowing the character to turn naturally.  Keep the entire character, including hair, ears, horns, wings, tail, hands, feet, and accessories, inside each panel with comfortable margins. Allow room for extended limbs and jumps. Add subtle ground shadows. Show natural secondary movement in hair, fabric, and accessories.  Every pose must have a clear silhouette, convincing balance, anatomically plausible joints, and expressive body language. Adapt all movements to nonhuman anatomy when applicable.  

AVOID Repeated or nearly identical poses, character identity drift, costume changes, inconsistent proportions, extra or missing limbs, malformed hands, cropped body parts, overlapping panels, additional characters, motion trails, background scenery, props not present in the reference, speech bubbles, captions, and watermarks.  

Final output: one polished square image containing a clearly organized 4×4 grid of 16 distinct, character-appropriate dance poses.
```

  </details>

- **角色→4×4 偶像舞姿表→GIF** — 像素猫示例：先锁人设再压 16 格连贯舞姿，Ima Studio 可直接拼 GIF。表情包/短动效流水线，舞姿表 prompt 可抄。 [@ImaStudio_ai](https://x.com/ImaStudio_ai) · [原帖](https://x.com/ImaStudio_ai/status/2099445897457446934) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2099445897457446934&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Use the provided character image as the exact reference. Create a clean 4×4 pose sheet with exactly 16 full-body dance poses of the same character, arranged left to right, top to bottom. Keep the character fully consistent in every panel: same design, outfit, colors, and shading. Preserve the same pixel-art style, chibi proportions, sprite scale, outline, colors, and shading.
Make 16 clearly different but smoothly connectable cute idol dance poses, including: neutral pose, wink, side sway, raised arm, hands-near-cheeks, walking step, slight lean, side turn, crouch, side kick, both paws raised, shy pose, back/three-quarter turn, forward kick, low diagonal lean, and final raised-paw wink pose. The whole sequence should feel like one continuous dance.
Each panel must contain only one complete full-body character with enough margin around ears, feet, and tail. Use a plain white background with thin black grid dividers and small black numbers 1–16 in the top-left of each panel. No extra characters, extra limbs, missing parts, costume changes, hairstyle changes, props, watermark, or text other than the panel numbers.
```

  </details>

- **飞吻 4×4 序列帧：没跑过不出厂** — Line 表情包向 16 格实测入库；「爱你哦」白底 1:1 通挂，飞吻循环连贯性偏弱也写进评测。反营销滤镜的真·合集。 [@zouyanjian](https://x.com/zouyanjian) · [原帖](https://x.com/zouyanjian/status/2099422284666884445) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2099422284666884445) · [repo](https://github.com/SmartStudio/baize-prompts/blob/main/prompts/image-gen/GPTImage25-Line%E8%A1%A8%E6%83%85%E5%8C%85%E5%BA%8F%E5%88%97%E5%B8%A7.md)

- **粘土定格 GIF：胖青蛙 DJ 一次出循环** — 24 帧塑料泥质感，金链耳机全入画，再把精灵表转 GIF。短视频贴纸 / 表情包流水线，抄走就能量产。 [@MrDasOnX](https://x.com/MrDasOnX) · [原帖](https://x.com/MrDasOnX/status/2098360111597244532) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2098360111597244532&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Create a 24-frame clay stop-motion loop of a chubby green frog DJing. Handmade plasticine texture, tiny gold chain, oversized black headphones, one hand on the turntable. The frog bobs its head, scratches the record, throws both arms up, spins once, and loops back. Square 1:1, solid off-white background, full character always visible, no cropped limbs/headphones/tables, no frame leakage, only a subtle horizontal ground shadow. Slightly choppy handcrafted motion, not smooth CGI.

2) Turn sprites into GIFs.
```

  </details>

- **舞蹈分镜预测法 → Seedance 细指令成片** — Image 2.5 出舞蹈分镜用「预测法」留自由度，Seedance 再写细指令。零到一舞蹈短视频，应用面比单支舞宽。 [@FantasistaAI](https://x.com/FantasistaAI) · [原帖](https://x.com/FantasistaAI/status/2098348945562878436) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098348945562878436)

- **LINE 动态贴纸全链路：2.5→Seedance→ClaudeCode** — 角色图→24 姿绿幕→Seedance 动起来→ClaudeCode 转申请素材。动态贴纸从零到上架的一条龙。 [@emi4900](https://x.com/emi4900) · [原帖](https://x.com/emi4900/status/2098346806900146176) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098346806900146176)

- **一张角色图 → 16 格 chibi 贴纸 + GIF** — 锁发型服装→16 表情英文短 caption→白底 GIF。聊天贴纸量产管线，prompt 完整可抄。 [@renoiseai](https://x.com/renoiseai) · [原帖](https://x.com/renoiseai/status/2098329229490581950) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2098329229490581950&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
Use the uploaded image as the character reference. Create a personalized set of 16 chibi reaction stickers, then export a white-background animated GIF that cycles through them.

CHARACTER ADAPTATION
Study the character’s hairstyle, hair color, facial features, clothing, accessories, signature colors, and overall visual mood. Preserve these recognizable details in every sticker.

Infer a suitable personality from the visual design—for example: elegant and witty, cool and reserved, cheerful and energetic, mysterious and mischievous, or gentle and shy. Treat this as a creative interpretation, not established character lore. If I provide personality details, prioritize them.

STYLE
Use expressive big-head chibi anime illustrations with glossy eyes, soft cel shading, clean lines, and a polished chat-sticker finish. Add thick white die-cut borders with a subtle light-gray outer outline.
Use mostly chest-up compositions with clearly visible gestures.
Keep the character design consistent across all 16 stickers.
Use a solid pure-white background (#FFFFFF).

EXPRESSIONS AND ENGLISH CAPTIONS
Create 16 distinct combinations of expressions, gestures, and short English captions tailored to this character’s personality.

Cover a useful mix of everyday reactions:
greeting, curiosity, confidence, gratitude, affection, embarrassment, excitement, skepticism, refusal, frustration, surprise, encouragement, teasing, celebration, tiredness, and farewell.

Adapt these reactions to the character rather than using a generic caption set. A proud character might respond with dry wit; a gentle character might use warmer wording.

Write original, natural English captions, preferably 1–4 words each. Make them readable, expressive, and useful in real conversations. Avoid repetitive wording, forced slang, and invented backstory.

Place each caption above its character in large, playful, readable lettering. Choose text colors and small decorative symbols that complement the character’s palette. Keep decorations restrained.

LAYOUT
Arrange exactly 16 complete stickers in 2 rows of 8 equal-sized cells.
Read left to right across the first row, then the second.
Keep the entire caption, character, hands, hair, accessories, and sticker border inside each cell with generous white margins.
No overlap, clipped elements, visible grid lines, frame numbers, logos, or watermarks.

GIF AND FILE EXPORT
Deliver:
1. One PNG sheet containing all 16 stickers.
2. All 16 individual stickers as separate PNG files in a ZIP.
3. One animated GIF cycling through the 16 stickers in order, holding each sticker for approximately 1.2 seconds and looping continuously.

For the GIF:
Use identical canvas dimensions and consistent positioning.
Keep captions fully visible and avoid accidental jitter.
Every frame must have an opaque pure-white background.
Explicitly disable transparency and preserve pure white in the GIF palette.
This is a sticker slideshow, not a continuous character-motion animation.
```

  </details>

- **静帧 + 配音 → Seedance，换人设不重剪** — 2.5 出首帧、配音另做，丢进 Seedance 2.5 成片后再换角色——同一套剪辑不用重来。短视频人设 A/B 测的正经流水线。 [@meetshukla_](https://x.com/meetshukla_) · [原帖](https://x.com/meetshukla_/status/2098280866459861176) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098280866459861176)

- **2.5 静帧 → Seedance 粤语麻将短片** — Image 2.5 出参考帧 + Seedance 2.5 配粤语旁白。噪点还在，但遵从度与审美上去了——方言短视频可抄这条管线。 [@creator_kachun](https://x.com/creator_kachun) · [原帖](https://x.com/creator_kachun/status/2098266658205004027) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098266658205004027)

- **舞蹈参考图 → Seedance 动画** — 2.5 先出舞蹈参考姿，再丢 Seedance 2.5 动起来。短视频角色舞素材流水线，prompt 在回复栏。 [@renoiseaijp](https://x.com/renoiseaijp) · [原帖](https://x.com/renoiseaijp/status/2098255433249288323) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098255433249288323)

- **纯 Images 2.5 直接出 GIF（没用 Astra）** — 角色动起来的轻量玩法，社媒素材试水不绑视频管线。动效入口比想象更低。 [@MNesuka](https://x.com/MNesuka) · [原帖](https://x.com/MNesuka/status/2098165367944458488) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098165367944458488)

- **GIF 配方写死：1:1 · 16 帧 · 12fps** — API max+4K 出精灵表再动起来。短营销动图模板，别再猜帧数。 [@Voxyz_ai](https://x.com/Voxyz_ai) · [原帖](https://x.com/Voxyz_ai/status/2098063955096633467) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098063955096633467)

- **任意梗图 → 5×5 像素精灵表 prompt** — 把 meme / 角色图压成 5×5 sprite sheet，prompt 可抄。表情包/游戏素材量产另一条路。 [@Mayz1169](https://x.com/Mayz1169) · [原帖](https://x.com/Mayz1169/status/2098049016596729942) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098049016596729942)

- **开源翻页动画：手绘起始帧 → 连贯序列** — OSS flipbook：起始帧进 GPT-image 2.5 出序列，原画忠度比别家稳。附可玩 demo + 流程拆解。 [@hot_town](https://x.com/hot_town) · [原帖](https://x.com/hot_town/status/2098038563094806955) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098038563094806955)

- **16-bit 犯罪短片：Flare + MiniMax 流水线** — Flare 出图 + MiniMax H3 Max 出片 + CapCut：像素风不当游戏贴图，硬做电影叙事。一人团队内容形态参考。 [@Danzeronero](https://x.com/Danzeronero) · [原帖](https://x.com/Danzeronero/status/2098014623803052533) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098014623803052533)

- **手绘草稿直接出 GIF（中文 prompt）** — Sketch 草稿 → GPT Image 2.5 → 动图，中文提示词齐活。营销 demo / 教程最省事的一条。 [@xiaohua_888](https://x.com/xiaohua_888) · [原帖](https://x.com/xiaohua_888/status/2098005078422835608) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098005078422835608)

- **4×4 像素精灵表（prompt 在评论）** — GPT Image 2.5 出完整 sprite sheet，评论区有 prompt。游戏资产/表情包管线一眼能抄。 [@MUsman7808](https://x.com/MUsman7808) · [原帖](https://x.com/MUsman7808/status/2098002527170277885) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2098002527170277885)

- **单图 → 16 姿势 → Seedance 舞蹈片** — Image 2.5 出 16 pose，再丢 Seedance 做成舞蹈序列，prompt 在帖里。角色 UGC / 短视频素材流水线可直接抄。 [@renoiseai](https://x.com/renoiseai) · [原帖](https://x.com/renoiseai/status/2097958941070430477) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097958941070430477)

- **96 帧鹈鹕骑车定格动画** — Images 2.5 逐帧生 96 张拼成 8 秒定格。不靠视频模型也能出片，短视频选题很香。 [@yunxi0623](https://x.com/yunxi0623) · [原帖](https://x.com/yunxi0623/status/2097926023069519960) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097926023069519960)

- **角色 → 4×4 战斗精灵表 → GIF** — Seedream 出人设，Image 2.5 压透明 4×4 精灵表，再拆帧成 GIF。游戏素材/小红书动图流水线可抄。 [@AI_VideoLab](https://x.com/AI_VideoLab) · [原帖](https://x.com/AI_VideoLab/status/2097924471655162025) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097924471655162025)

- **4×4 combat sprite → 干净 GIF** — 在 AIReel 上用 Image 2.5 把精灵表直接变成可播 GIF，prompt 在帖里。游戏素材流水线可参考。 [@AIReelofficial](https://x.com/AIReelofficial) · [原帖](https://x.com/AIReelofficial/status/2097902132682715547) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097902132682715547)

- **4×4像素战斗图→GIF** — 上传角色图生成 16 帧 Sprite Sheet，拆格播放就成像素 GIF。攻击/跳跃/翻滚全包，小游戏预告与表情包一锅端。 [@derek_wall90176](https://x.com/derek_wall90176) · [原帖](https://x.com/derek_wall90176/status/2097863751471157498) · [▶ 一键试用](https://gptimage2.asia/zh/generate?case=2097863751471157498&utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case)
  <details>
  <summary>查看 / 复制提示词</summary>

```
上传图1作为角色身份与服装的唯一参考。

将图1角色转化为高质量2D像素游戏角色，生成一张正方形、4×4等分排列、共16帧的连续动作Sprite Sheet。

每格尺寸完全一致。画面按从左到右、从上到下的顺序播放。

严格保留角色的脸型、发型、体型、服装配色、标志性配件与武器结构。16帧使用相同的像素比例、角色尺寸、朝向和色板。

角色完成一次【挥剑攻击／跳跃／翻滚／施法／扑击】动作。

第1至3帧为待机与蓄力；第4至7帧为重心移动和动作展开；第8至10帧完成主要攻击与力量释放；第11至13帧表现惯性和收势；第14至16帧回到待机状态。第16帧与第1帧能够自然衔接。

相邻帧只改变完成动作所需的关节、轮廓、衣摆、头发和武器位置。动作方向、受力关系和运动轨迹保持连续。

所有格子保持相同机位、角色缩放、脚底基线和画面中心。角色完整显示，不裁切头部、武器、尾巴或特效。

背景优先使用透明通道。透明背景不稳定时，改用统一纯色背景，方便后期抠图。不要生成场景、地面纹理、格线、编号和文字。

采用清晰硬边像素、有限色板和统一像素密度。禁止模糊边缘、抗锯齿、半写实渲染、重复帧、跳帧、角色变形、服装变化、武器增减、视角切换和每格重新构图。
```

  </details>

- **任意角色→4×4战斗像素精灵表** — 角色参考压成 combat sprite sheet（测了炭治郎），prompt 在 thread；游戏素材 / meme 模板一键量产。 [@andytng28](https://x.com/andytng28) · [原帖](https://x.com/andytng28/status/2097701567042609236) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097701567042609236)

- **定格动画：一帧 12 姿态** — 单图塞满关键姿势，停格流程可抄。 [@Lucas_IA_](https://x.com/Lucas_IA_) · [原帖](https://x.com/Lucas_IA_/status/2097640115409469657) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097640115409469657)

- **黑猫 vs 老鼠 Sprite 循环** — 循环动作帧，角色动画 demo。 [@Agonyframe](https://x.com/Agonyframe) · [原帖](https://x.com/Agonyframe/status/2097639113415631121) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097639113415631121)

- **像素对战 GIF** — 像素战斗动画向，适合小游戏预告。 [@Re7_AI](https://x.com/Re7_AI) · [原帖](https://x.com/Re7_AI/status/2097595058757500947) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097595058757500947)

- **4×4 Sprite Sheet** — 一图导出精灵表，游戏原型直接用。 [@HitPawCreators](https://x.com/HitPawCreators) · [原帖](https://x.com/HitPawCreators/status/2097584582367527358) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097584582367527358)

- **定格 vs Nano Banana** — 停格质感横向对比，选型参考。 [@ekcheungAI](https://x.com/ekcheungAI) · [原帖](https://x.com/ekcheungAI/status/2097565834931548309) · [在线试用](https://gptimage2.asia/zh/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image25&utm_content=case#case-2097565834931548309)
