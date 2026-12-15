# Little Pin Board

A relaxing pin-board game with customizable patterns and physics-based interactions, built upon
and adapted from Anomaly's open-source OpenCode Rune project.

把 OpenCode（Rune）里那个「新会话彩蛋」的 3D 图钉板，搬成一个可以直接挂网址、谁点开都能玩一玩的网页。
不需要构建、不需要服务器、没有后端：整站就是 `index.html` 一个文件。

原版源码：<https://github.com/anomalyco/opencode-rune>，`features/egg/src/pins/`、`features/egg/src/sound/web.rs`（MIT）。

![浅色主题](shots/board-light.png)

| 陶黑主题 | 弹球 |
| --- | --- |
| ![陶黑主题](shots/board-dark.png) | ![弹球](shots/ball.png) |

---

## 打开方式

**0. 在线玩**

启用 GitHub Pages（Settings → Pages → Source 选 `main` / `root`）后，`https://<你的用户名>.github.io/little-pin-board/` 就能直接玩。

**1. 直接双击（最快）**

打开仓库里的 `index.html` 即可。整个游戏在本地运行，上传的图片不会离开浏览器。

**2. 本地起个服务（想用 http:// 打开、或给同一 WiFi 的人玩）**

```powershell
cd little-pin-board
python -m http.server 8080
```

然后访问 <http://localhost:8080>。同一局域网的人访问 `http://<你的内网IP>:8080` 也能玩。

**3. 换别的地方托管（都可以）**

这个仓库就是一个完整静态站，三选一：

- **GitHub Pages**：新建仓库 → 上传 `index.html` → Settings → Pages → Source 选 `main` / `root`，一分钟出地址。
- **Netlify Drop**：<https://app.netlify.com/drop>，把文件夹拖进去，立刻拿到 `https://xxx.netlify.app`。
- **Cloudflare Pages**：Create project → Direct upload → 拖文件夹。

不需要数据库、不需要环境变量、不需要任何密钥。

---

## 怎么玩

| 操作 | 效果 |
| --- | --- |
| 鼠标悬停 | 整块板朝指针倾斜，指针附近一圈图钉下沉、提亮 |
| 单击 | 在落点炸开一个圆，方块带着旋转飞出去 |
| 按住拖动 | 沿拖动路径连续补刀，拉出一条「犁」过的痕迹 |
| 松手 | 飞出去的方块按下方的「掉落」设置处理：默认直接坠出画面，取消勾选则堆在底边；约 2 秒后自动按列依次弹回原位 |
| 上传图片 / 拖图片进窗口 | 图片被像素化成方块图案（PNG 透明区不生成方块） |
| 弹球 | 把整块图案当砖块墙，底部出现挡板和一个球；球速恒定（无重力、碰撞不损失能量），左下角圆点是命，漏接一次少一条，丢完或打光结束 |

面板参数：

- **密度**：自定义图案的横向格数（14–140，上限受总格数 20000 保护）。
- **间距**：方块之间的缝（8%–46%），越大越粒粒分明。
- **冲击范围**：单击炸开的半径，默认 24，与原版一致。
- **力度**：初速度，默认 560，与原版一致。
- **打掉后直接掉下去**：勾选（默认）时被击落的方块直接坠出画面，不在底边堆积；取消则按原版落在底边框上堆成塔。
- **主题**：浅色（米白纸面 + 墨色方块）/ 深色（**陶黑** `#191510`，带一点米的暖黑，不是纯黑）。选择存在 localStorage。
- **重置方块 / 默认**：回到默认的「CHILL」字样。

---

## 和原版的对应关系

本实现是把原版 Rust 按 1:1 移植，不是「凭手感重写」：

| 原版文件 | 本文件里的部分 | 说明 |
| --- | --- | --- |
| `pins/mod.rs` | `Pins` 构造 / `Pointer` 状态机 / 常量 | 78×14 网格、`REST_TILT = [0.42, 0.7]`、reveal 0.75s |
| `pins/machine.rs` | `board` 状态与 `drag_knock_due` / `should_reassemble` | 拖拽每 1.2×pitch 补一次刀；2s / 6s 两档回位 |
| `pins/physics.rs` | `knock` / `unstack` / `settle` / `step` | 重力 2400、反弹系数 0.34、落点挑邻居桶随机沉降 |
| `pins/draw.rs` | `DRAW` | 每个方块 = 平行四边形 quad，对角线画家排序 |
| `pins.wgsl` | `drawGL()` 的 GLSL + `paint()` 回退 | WebGL2 走同一套解析抗锯齿；没有 WebGL2 时才用 Canvas2D 填充 |
| `sound/web.rs` | `Sound` | Web Audio 图，节点级照搬：噪声 buffer 带通 → 包络 → panner → 卷积房间 → 限幅 |
| `rng.rs` | `Rng` / `draw64` | xorshift64*，与 `Fork::X64` 同算法 |
| `draw.rs::Colors` | `makeColors` | 16 档明暗 × 5 层色阶，撞击时向品牌橙提亮；色板由 `PAPER` + 墨色两处决定，换主题只改这两个值 |

音效不是音频文件，**原版就是合成出来的**（带通噪声 + 低音 thud + 卷积混响）。所以「用原版音效」= 把这套合成图照搬进浏览器，代码就是上面那一行，没有任何素材版权问题。

配色：两套主题共用同一套「5 层色阶 + 16 档明暗」，只换 5 个基准色（`THEMES.light` / `THEMES.dark`）：

- 浅色：米白纸面 `#f6f2e8` + 墨色方块 `#1e1d1b`，撞击时向橙 `#e2622e` 提亮。
- 深色：陶黑纸面 `#191510`（暖的、带米味的黑）+ 米色方块 `#efe6d8`，撞击时向橙 `#ff8a4c` 提亮。

几何、光照方向、阴影 MAX 混合规则都没变，换主题只换色值。

---

## 与原版的差异（诚实清单）

1. **渲染后端**：原版是 wgpu 把 quad 画进离屏纹理再合成；这里优先用 **WebGL2 instanced 绘制**（同一份 quad 数据、同一套 `pins.wgsl` 覆盖率抗锯齿），没有 WebGL2 才退回 Canvas2D（`?2d` 可强制）。两条路径几何、颜色、排序一致。
2. **弹球是重做的**：原版 Brick Breaker 跑在 Rune 的应用状态机里（`machine::Board::Game` + 独立的 paddle/ball/关卡），这里按同样的碰撞口径重写了一个自包含版本：球撞方块用 `pins/mod.rs::collide` 的「方块边缘到球心的间隙」判定，击中的方块以 `vx*0.35 ± 140` 飞散，球按法线反弹。原版的关卡/计分/音阶连击保留在 `Cue::Brick` 的 combo 里。

   与原版球的手感差别（按需求调整）：**没有重力**，球保持恒定速率 520 px/s，墙、挡板、方块的反弹都是纯反射再归一化，所以打得再久也不会变慢、发球也不会软绵绵；挡板反弹角按击球点偏移给 30°–70°，并强制竖直分量不低于速率的 34%，避免球卡成水平来回。命数是 3 条，左下角圆点表示，漏接一次少一个。
3. **没有的东西**：打字机彩蛋、lodger 收合动画。
4. **颜色**：原版字母只有 3 档色阶（白 / 灰 / 暗）；上传图片则是**每个方块带自己的颜色**，面朝光提亮、侧面是本色的阴影，和原版的「面 / 侧 / 声」着色模型同构，只是底色从色阶换成了图片像素色。所以照片是彩色方块，不再是黑白。
5. **随机数**：图钉抖动、噪声 offset 用同一个 xorshift64* 流；混响和噪声表用 `Math.random` 生成（原版用同一个流，但这是不可观察差异）。
6. **新增**：图片上传、像素化、密度/间距、冲击范围/力度滑杆、深浅主题、掉落开关、可换的默认字——原版都没有。
7. **默认字样不是原版 logo**：按需求换成 `CHILL`（内置 **7×7 粗体**像素字库，笔画 2 格、放大 2 倍 → **78×14 网格 / 596 个方块**，正好和原版 logo 一样的格子尺寸）。原版是 5×7 细体、576 块。
8. **飞出的方块改成正方体**：原版飞行块按 `depth = 1.7×pitch` 拉伸成长方体，且 pop 时还会放大到 2.6×；这里改为「挤出长度 = 面长」的正方体，且不再随 pop 放大，因此和板上的方块一样大。
9. **空格子只留浅印**：原版会为每个空位画一圈深色 edge + 底板（`socket_rim` / `socket_floor`），打掉一片后满屏小格子。这里改成「背景色往黑/白偏 11%/16%」的一枚浅方块印——看得出位置，但不抢眼。

---

## 性能

1280×800 实测：

| 场景 | 帧率 |
| --- | --- |
| 默认 CHILL（596 块） | 165 fps（165Hz 屏的 rAF 上限） |
| 彩色图案 744 块 | 165 fps |
| 满密度 95×95 = 7630 块，边点边飞 | 165 fps |
| 密度拉满 140×140 = 13726 块 | 155 fps |

渲染改成 WebGL2 之后，瓶颈从「每帧几千次 `fillRect`」变成「每帧把 quad 写进 instance buffer」，一万多个方块也就 ~6 万个 quad，仍然打满屏幕刷新率（13726 块时 155 fps）。另外：静止且没有交互时整帧跳过；图案超过 20000 格会自动降采样（`MAX_CELLS`），因为再往上的成本在 CPU 侧的每帧 quad 构建。

---

## 文件

```
little-pin-board/
├── index.html              # 全部代码（HTML + CSS + JS），单文件可部署
├── README.md               # 本文件
├── PROGRESS.md             # 开发进度、手感对照与迭代记录
├── THIRD_PARTY_NOTICES.md  # 第三方许可
├── LICENSE                 # MIT
├── .nojekyll               # 让 GitHub Pages 原样发布（不走 Jekyll）
└── shots/                  # README 用的截图
```

## 许可证

本体代码 MIT（含原版版权声明，见 `index.html` 顶部注释与 `THIRD_PARTY_NOTICES.md`）。
没有引入任何第三方音频、字体或图片素材。
