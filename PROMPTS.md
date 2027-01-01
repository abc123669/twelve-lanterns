# Prompts used to build Twelve Lanterns

Every prompt given to Astra 6.3, verbatim, in order. The directing
style is intentionally “wish-style”: state the goal and the picture
clearly, give only the constraints that matter, and leave the
implementation route to the model. Results are summarized after each
prompt; performance numbers are measured, not estimated.

## Prompt 1 — the whole game, in one wish (2027-01-01)

```text
我想要一个能在浏览器里直接打开玩的 3D 体素园林小世界，拿去参加
12 Days of Astra 比赛，评审看重技术含量，也会看它在 X 上受不受欢迎。

我脑子里的画面是这样的：月夜，一座中式园林，湖面倒映着月亮和灯笼，
一座拱桥跨过湖，山坡上有个亭子，竹林和梅花点缀在周围。玩家走进
这个世界，收集散落的 12 盏灯笼，集齐后去到山坡上的亭子，一局就
完成了，有计时、能重开。画面要暗、要精致、要有质感，不要大面积
的绿色，不要廉价霓虹感。

技术上我希望它显得"有东西"：整个世界程序化生成、零外部素材，
体素几何做合并和隐藏面剔除，重复元素用实例化，页面上能实时看到
FPS、三角形数、draw call 这些真实数字，还有一个面板能讲清它是怎么
生成的。电脑上 WASD 加鼠标玩，手机上也能玩，帧率不够时自动降质
而不是卡死。最后交付一个单文件 HTML，放到任何静态托管上就能跑，
控制台没有报错。

实现路线你自己决定，不用问我。做完告诉我：你用了什么方法、实测
FPS 和三角形数是多少、还有什么没做完或不确定的地方。
```

**What came back:** a complete, playable game in one file (~105 KB,
native WebGL 2 + GLSL, no Three.js). Procedural voxel garden with a
reflective lake, arched bridge, hilltop pavilion, bamboo and plum
trees; 12 collectible lanterns, timer, best time, pause/restart, map,
Chinese/English UI, mobile touch controls, four auto-quality tiers,
and a live tech panel. Measured on an RTX 2060 at 1920×1080, highest
quality: ~75 FPS average over a full playthrough, 26–28 draw calls.
Greedy meshing reduced 1,727,454 candidate faces to 55,392 (−96.8%).

## Prompt 2 — lighting, detail, a bigger garden (2027-01-01)

After playing the first build, the feedback was: lighting too flat,
detail too coarse up close, and the garden too small to feel like
searching. One more wish, with the current `index.html` attached:

```text
月下拾灯已经做出来了，整体方向是对的，但我玩下来觉得还不够好，
想请你再打磨一轮。我最在意三件事：

第一是光影。现在的夜色有点平，灯笼的光晕不够柔，湖面倒影和
真实光源对不齐，阴影也偏硬。我想要那种月光清冷、灯火温暖、
两者在湖面和石板路上交汇的质感，远处有雾气层次，近处能看到
光在不同材质上的细腻变化。画面要暗而精致，不要靠堆亮度。

第二是精细度。现在凑近看，建筑和植被还是粗糙，屋檐、桥栏、
梅枝、竹叶这些地方缺少细节。我希望走近时能看到值得停留的
东西：檐角的弧度、灯笼的纹理、石头的肌理、花瓣飘落的样子。
体素可以更细，细节可以更密，只要帧率守得住。

第三是地图。现在探索范围太小，几步就逛完了，12 盏灯笼找起来
没有"寻"的感觉。我想要一座真正能逛的园林：有曲径、有回廊、
有假山和水榭、有藏在竹林深处和湖心小岛上的角落，灯笼散布得
有层次，有的显眼、有的需要绕路才能发现。逛完一整圈应该有
"这园子比我想象的大"的感觉。

约束还是老样子：单文件 HTML、零外部素材、电脑手机都能玩、
帧率不够自动降质。2060 上 1080p 能跑到 60 帧上下我就满意。
实现路线你自己决定，不用问我。做完告诉我：地图比之前大了
多少、光影和细节具体改了什么、实测 FPS 和三角形数、文件
大小、还有什么没做完的地方。
```

**What came back:** the final build published in this repository
(~153 KB single file, up from ~105 KB), with reworked lighting,
finer detail and a larger garden to explore. This is the version
submitted to the 12 Days of Astra.
