# 美术来源与提示词

## 网络表情桌宠

[奶蛙](characters/internet-memes/milk-frog/)的美术目录保存 ImageGen 造型、H3 原片、实际提示词与播放校验。

## 动物 H3 动画（1.1.0）

拉布拉多、布偶猫、罗威纳各六段 512×512 透明循环 GIF，每段 56 个原生正序帧，工作状态为四足原地走路。制作以旧版绘本造型为参考，使用 MiniMax H3 原生参考图视频和 CPU 绿幕抠像。

- [拉布拉多](animals/labrador/h3/) · [布偶猫](animals/ragdoll/h3/) · [罗威纳](animals/rottweiler/h3/)

每个目录含原生视频、控制图、实际提示词、校验值与 Python 播放记录。

## 动物初版图集（1.0.0）

初版图集通过内置 `image_gen` 生成。拉布拉多和布偶猫制作于 2026-11-04，罗威纳制作于 2026-11-05。

- `animals/labrador/atlas.png`：拉布拉多原画，最终输出 `exec-f8df2109-3b03-4694-9353-838a50429ca1.png`。
- `animals/ragdoll/atlas.png`：布偶猫原画，最终输出 `exec-468684b0-842a-49d1-8f41-315586d87c0f.png`。
- `animals/rottweiler/atlas.png`：罗威纳原画，以本仓库拉布拉多图集为风格和布局参考，最终输出 `exec-9e431342-07dd-48b5-936e-96b8171177c3.png`。
- 三张图均为 1024×1536、4 列 6 行的 RGBA 动作图集。行顺序为 idle、thinking、working、waiting、done、error，每行四个真实姿态。
- 初版构建流程将图集拆帧、对齐落脚线，再安排播放时长并编码为 WebP。

罗威纳的完整生成提示词见 [设计记录](animals/rottweiler/PROMPT.md)。

## 拉布拉多设计提示词

Use case: stylized-concept. Asset type: production transparent sprite sheet for an Umeko desktop pet, a purebred yellow LABRADOR RETRIEVER DOG. Generate exactly ONE sprite atlas, portrait aspect ratio 2:3, preferably 1024 by 1536 pixels, arranged in a precise invisible regular grid of FOUR COLUMNS and SIX ROWS, 24 equally sized square cells. Each cell contains one full dog; absolutely no panel borders, grid lines, captions, text, symbols, backdrop, floor, cast shadow, watermark, collars or props. The entire background must be genuine transparent alpha. Keep every dog entirely within its own cell with generous transparent margins. The same single dog identity, same colors, same body scale and same ground baseline across all cells. Look: beautiful polished soft 2D storybook game art, restrained clean warm brown linework, soft cream-golden short dense coat, floppy rounded ears, chocolate brown eyes, black nose, broad friendly muzzle, healthy recognizable Labrador proportions and legs, four anatomically correct paws and one tapering tail. Appealing compact mascot proportions but not a giant head on stumpy legs. Designed to remain clear at a 180px desktop display size, detailed enough for 320px. Mild three-quarter view toward the right, consistent viewpoint. Read the sheet left to right; each ROW is a four-frame seamless animation, frame 1 and 4 close enough to loop smoothly. ROW 1 IDLE: dog sitting comfortably, attentive friendly expression, small breathing and a soft slow tail wag; row 2 THINKING: same sitting dog slowly tilts its head with curious ears, looking thoughtfully toward the user; row 3 WORKING: dog stands and walks purposefully in place toward the right, four distinct anatomically coherent walk-cycle poses with alternating paws, no forward displacement; row 4 WAITING: dog lies down calmly on its front paws, eyes shift gently and one ear twitches; row 5 DONE: happy dog in a playful bow then a tiny proud bounce, joyful open mouth, lively wagging tail, all paws and tail remain inside the cell; row 6 ERROR: dog sitting with ears lowered and a gentle concerned head tilt, small apologetic blink, expressive but not distressed. Give actual changes in paws/head/ears/tail between animation frames, not duplicates. Do not add detached bits or effects. Prioritize clean silhouettes, accurate paw counts, stable anatomy, breed identity and perfectly transparent empty space. This is an animal, not an anthropomorphic human.

## 拉布拉多透明背景修正提示词

Use case: background-extraction. Edit target: the attached Labrador sprite atlas. Remove ALL the cream paper background, ambient haze and any shadows between the dogs. Make every empty pixel fully TRANSPARENT (alpha exactly 0), and each actual dog fully opaque with clean antialiased fur edges. This must be a genuine transparent PNG sprite atlas for overlaying on arbitrary desktop colors, not an image of a white sheet or a checkerboard. Preserve every one of the 24 dogs, their precise pose, drawing, anatomy, color, size and pixel location. Preserve the FOUR column by SIX row layout and 1024x1536 canvas. Do not crop, rearrange, add, remove or redraw the dogs. No background color, no paper texture, no vignette, no floor shadow, no glow. ONLY remove the background. The dogs are already approved artwork; leave them identical.

## 布偶猫设计提示词

Use case: stylized-concept. Asset type: production transparent sprite atlas for an Umeko desktop pet, one purebred seal BICOLOR RAGDOLL CAT. Create a precise portrait atlas 1024 x 1536, FOUR COLUMNS x SIX ROWS of equal 256-square invisible cells, 24 full-cat sprites, one cat per cell, no text or dividers. Background must be perfectly empty alpha=0 transparency. Absolutely no paper, cream canvas, grey canvas, backdrop, shadows, haze, glow or vignette; the cat itself fully opaque and its fur edges clean. Pretty polished 2D illustrated game sprite with soft cel shading and delicate restrained brown outlines, matching a premium Labrador desktop-pet collection. This same cat in every frame: gorgeous sapphire blue almond eyes, seal-brown ears and cheek mask, symmetrical white inverted V on forehead and nose, pale pink nose, creamy white chest and body, white paws, long fluffy seal-brown plume tail, fluffy medium-long fur, healthy elegant Ragdoll proportions, four normal feline paws, no stumpy legs, not an oversized sphere, animal not humanoid. Keep coat markings and viewpoint consistent, mild three-quarter right-facing view with expressive eyes. Same scale and floor baseline in all cells with at least 18px transparent margin, full ears/paws/tail always inside each own cell. No accessories or props. Each row is a four-frame animation read left to right. Row 1 IDLE: sitting gracefully, soft breathing, tail tip slowly swishes, a gentle blink. Row 2 THINKING: seated inquisitive head tilt, tiny ear turns, bright focused blue eyes. Row 3 WORKING: purposeful walk in place toward the right, four anatomically coherent poses, alternating four paws, body stays centered, tail lifted softly; no forward displacement. Row 4 WAITING: relaxed sphinx-like lie down with both front paws visible, slow blink and tiny tail-tip twitch. Row 5 DONE: rises proudly and makes a small playful stretch, happy relaxed expression and a curling lifted tail. Row 6 ERROR: sitting, ears tilted slightly sideways and a mild concerned head dip, then an apologetic blink; not frightened or injured. Real pose differences between adjacent frames, stable identity, natural joints and paw counts. Each four-frame sequence must be pleasant to loop; first/last poses close. No speech bubbles or effects. Output one sprite sheet only on genuinely zero-alpha transparent empty background.

## 布偶猫最终留白修正提示词

Edit target: the exact 24 Ragdoll cat sprites in this four-column, six-row transparent atlas. Correct the sprite layout only. UNIFORMLY SCALE EVERY CAT TO 80% of its current size, including fluffy tails and ears. Keep each cat centered in its own equal 256x256 cell. Align its lowest paw to y=230 within each cell. This leaves at least 24 pixels of completely empty transparent margin above every ear, on both sides and below all paws and tails. Preserve the existing six rows of four poses: idle, thinking, walking, resting, proud/stretching, concerned. Preserve the same blue eyes, beautiful face, coat markings, illustrated style and natural four-paw anatomy. Do not crop or cut anything off. No ear or tail or other part may touch or cross a cell boundary. Maintain the exact 1024x1536 canvas and regular 4x6 grid, no visible grid. True empty alpha=0 background, no shadow or paper. NO TEXT. This is the same cat, smaller with more surrounding transparent padding; do not enlarge the head or change body proportions.
