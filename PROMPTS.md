# 校友会首页（v1 澄湖大学 → v2 韶关学院校友会）· 提示词与版本记录

## 一、原始需求（主人原话，逐字保留）

```text
做一个现代大学校友会官网首页，单文件 HTML，可直接预览。
视觉与气质
•  浅色编辑风，参考少数派（sspai.com）：米白/浅灰背景、白卡片、深色文字、干净克制、留白充足。
•  整体感觉专业、有品质、温暖但不花哨，适合正式官网使用。
交互层
•  全屏抽象背景，作为氛围层，不抢内容。
•  抽象形式可以是：粒子网络、流动线条、柔和光球、软网格、或其他非具象的生成图形（避免真实物体如树木、草地、动物，以免显得假）。
•  鼠标移动时，抽象元素有轻微响应（牵引、偏移、涟漪或光效变化）。
•  页面滚动时，抽象层有对应变化（相机推进、形态展开、强度变化等）。
内容结构
•  顶部导航 + 大标题 Hero。
•  下方内容区：精选故事卡片、近期活动卡片、照片墙。
•  照片墙有交错进入动画，滚动时有轻微视差。
•  卡片悬停有轻微上浮。
技术要求
•  单文件 HTML，内联 CSS 与 JS。
•  尽量少依赖外部资源；如需 Three.js，使用稳定 CDN。
•  性能可控，移动端可用。
•  文案可占位，主题为校友会。
参考气质
•  交互体验参考 Lusion.co、ActiveTheory.net 的官网级抽象互动。
•  界面干净度参考少数派。
```

## 二、执行简报（Chief of Staff 交给构建方的完整 brief，原文为英文，逐字保留）

```text
Build a modern university alumni association homepage as ONE self-contained HTML file at /workspace/alumni-site/index.html, with inline CSS and JS. It must preview directly when opened in a browser. Write the copy in Simplified Chinese, as placeholders; invent a fictional university and association, such as 「澄湖大学校友会」. Use no real people's private details.

Visual style. Light editorial, in the spirit of sspai.com (少数派):
- Off-white or light grey background (around #F6F5F2), white cards, dark text (#1a1a1a), restrained accent colour, generous whitespace.
- Clean typography: a system font stack with good CJK support (PingFang SC, "Noto Sans SC", Microsoft YaHei), plus a serif option for display headings.
- It should feel professional, warm and high quality, not flashy, and fit a formal institutional website.

Interaction layer:
- A fullscreen fixed abstract background canvas behind the content, as atmosphere only: low contrast, never fighting the text.
- Use non-figurative generative forms, for example a soft particle network with gently flowing lines, plus a few large blurred light orbs or a soft grid. No real objects such as trees, grass or animals.
- On mouse move, elements respond subtly: particles drift or are pulled toward or away from the cursor, and orbs shift.
- On scroll, the layer changes in step with the page: a camera push-in or depth change, the form spreading out, or intensity and colour shifting by section. Make it smooth, interpolated with lerp.
- You may use Three.js from a stable CDN (for example https://unpkg.com/three@0.160.0/build/three.module.js or jsdelivr), or plain Canvas2D or WebGL. Choose whatever gives a Lusion.co or ActiveTheory-like refined feel while staying performant.
- Cap devicePixelRatio at 2 or below.
- Reduce the particle count on mobile and small screens.
- Pause the animation when the tab is hidden.
- Respect prefers-reduced-motion.
- Touch support: touchmove acts like the mouse.
- If WebGL or the CDN fails, the page must still look good with a static gradient fallback.

Content structure:
1. A top nav: logo or wordmark, links (首页, 校友故事, 活动, 校友风采, 捐赠, 加入我们) and a CTA button. It sticks on scroll with a subtle translucent white blurred background. On mobile it becomes a hamburger menu.
2. A large Hero: an eyebrow line, a big headline, a subtitle, two buttons, and maybe a few key stats (校友人数, 分会数, 年度活动).
3. 精选故事 (featured stories): 3–6 white cards with an image, tag, title, excerpt, author and date.
4. 近期活动 (upcoming events): cards with a date block, title, place and a sign-up link.
5. 照片墙 (photo wall): a masonry or staggered grid of about 9–12 images.
   - Staggered entrance animation with IntersectionObserver: fade and translate in, with an incremental delay.
   - Light scroll parallax, with columns or items moving at slightly different speeds.
6. A footer with contact details, links and a copyright line.
- Every card lifts slightly on hover (translateY of about -4px, with a softer, larger shadow) and has a smooth transition.

Images: use reliable placeholder photos, for example https://picsum.photos/seed/<word>/800/600, with explicit width and height or aspect-ratio to avoid layout shift, loading="lazy", and a neutral background colour while loading.

Quality bar:
- Responsive from 360px to 1440px+.
- No horizontal scroll on mobile.
- Accessible contrast.
- Semantic HTML.
- No console errors.

Verify it yourself: serve it locally (for example `python3 -m http.server`) and use a headless browser (install Playwright and Chromium if needed) to:
- take screenshots at desktop 1440x900 (the top of the page and after scrolling to the photo wall) and at mobile 390x844, saved to /workspace/alumni-site/shots/;
- check the console for errors;
- confirm the canvas renders (non-blank).
Look at the screenshots and fix any issues, such as an unreadable hero, a background that is too strong, broken layout or overlap, before reporting.

Report back:
- the file path and size;
- the external dependencies used;
- the screenshot paths;
- one short paragraph on the background effect and how it reacts to mouse and scroll;
- any known limitations.
```

## 三、版本记录

### v1（2026-12-15）
- **形态**：单文件 `index.html`，内联 CSS 与 JS，无任何 JS 框架或 Three.js 依赖；背景用原生 Canvas2D 实现。唯一外部资源是 picsum.photos 占位图。
- **视觉**：米白底 #F6F5F2、白卡片、深色文字 #1a1a1a、湖青色主色 #1F5F5B 加少量暖金色点缀；正文用系统中文无衬线字体栈，大标题用宋体/思源宋体衬线字体。
- **背景氛围层**：四个大面积柔光球加一张带景深的粒子网络（细连线）。
  - 鼠标或手指移动时，粒子被轻轻推开并带一点旋涡，光球朝反方向微微偏移，光标处有一圈暖色柔光；点击或触摸会泛起一圈涟漪。
  - 页面滚动时，镜头往前推，粒子形态向外展开；光球配色按所在板块（Hero、故事、活动、照片墙、捐赠）平滑过渡，所有变化都经过 lerp 插值。
  - 性能与兼容：DPR 上限为 2；小屏粒子数从 110 降到 46；标签页隐藏时主背景循环暂停（**更正**：照片墙视差另开了一个 rAF 循环，隐藏和静止时并没有停，v2 已修复）；prefers-reduced-motion 下只画一帧静态画面，不随鼠标动；Canvas 不可用时显示 CSS 静态渐变兜底。
- **内容结构**：
  - 吸顶导航：滚动后变为半透明白底加模糊，移动端是汉堡菜单，支持 Esc 关闭。
  - Hero：眉标、大标题、副标题、两个按钮，以及三项数字统计（带滚动计数动画）。
  - 精选故事：5 张卡片，第一张是横跨两列的封面故事。
  - 近期活动：4 张卡片，每张有日期块、时间、地点、余位和报名链接。
  - 照片墙：12 张图，由 JS 按屏宽分成 2、3 或 4 列瀑布流；用 IntersectionObserver 做交错淡入上移，各列以不同速度视差滚动。
  - 捐赠与加入的 CTA 区块，以及页脚。
- **交互细节**：所有卡片悬停时上浮 4px，阴影变得更大更柔和。
- **验证**：用无头 Chrome（playwright-core）截图，包括桌面 1440×900、移动 390×844、360 宽、移动菜单、无 Canvas 兜底、减少动态模式。控制台零报错，Canvas 非空，无横向滚动。截图在 `shots/`（v2 时已从 PNG 重新压缩为同名 JPG）。

### v2（2026-12-15）· 韶关学院校友会：等高线 / 年轮 + 毛玻璃

#### 主人的需求（原话，逐字保留）

```text
完成了，除了粒子网格以外还有别的吗？在开始设计之前可以找一些现有的最佳实践，参考人家的官网，再扣题回到这个官网的主题。好的借鉴过来。
```

```text
能否增加一些前段时间很火的毛玻璃效果。
```

```text
行 就按推荐的来！
```

主人后续补充（经 Chief of Staff 转述）：sgaa 原型的 DESIGN.md 不具约束力，设计上可以完全自主决定，例如可以用胶囊眉题、可以换主色；已批准的方向（A 等高线、四处毛玻璃、韶关内容、修复审查问题、完整验证）不变。

调研笔记留在线下，不在本仓库（第六节方向 A、第七节玻璃拟态、第八节缺失的内容结构）。

#### 执行简报（v2 build brief，精简版）

```text
在 /workspace/alumni-site/index.html 上做 v2，仍是单文件、内联 CSS/JS、无构建步骤，尽量不用 CDN；保持少数派式浅色编辑风，移动优先。
1. 背景：方向 A「等高线 / 年轮」。暖米白纸面，极淡等高线（alpha 约 0.06–0.12）缓慢起伏，像丹霞地形图和年轮；鼠标轻推附近线条，点击泛起涟漪，滚动缓慢改变线条疏密/相位。Canvas2D 或单个片元着色器，不用 Three.js。移动端降分辨率、减线条、必要时 30fps；prefers-reduced-motion 下只画静态一帧；标签页隐藏或离屏时暂停；保留渐变兜底。
2. 毛玻璃只用在导航、首屏信息面板、活动卡、照片说明四处；故事卡、正文、表单保持实色。白色约 72%（照片说明约 45%），saturate(160%) blur(18px)，1px 白边 + 顶部内高光，可加细颗粒；不对模糊半径做动画；@supports 实色兜底；尊重 prefers-reduced-transparency；玻璃上文字在最差位置也要 ≥4.5:1。
3. 内容从虚构的「澄湖大学」换成韶关学院校友会。可用的真实信息：1958 年建校、位于广东韶关、丹霞山是世界自然遗产、浈江与武江在市区汇成北江。其他事实未经官方核实一律不用；故事不用真实人名，用「2008 届 · 中文系校友」这类示例；页脚注明是设计演示、内容为示例。
4. 视觉变量：暖纸底约 #f6f4ef；更沉的丹霞红做强调色，少量使用；一个能通过小字对比度的暖赭色；衬线标题只用于首屏和区块标题，首屏 clamp(36px,6vw,64px)；大卡圆角 14–16px，两层悬停阴影；桌面区块间距 64/96px。
5. 补上调研发现缺失的内容：「欢迎回家」首屏 + 返校入口、届别时间轴（手机横向滑动）、校友分会分布、加入/回馈/参与三个入口、记忆征集、一排快捷服务入口；保留精选故事、活动和照片墙。照片说明必须和画面一致：用 Wikimedia Commons 上丹霞山/韶关/北江的照片并在页脚列出作者和许可。
6. 修复 samwise 对 v1 的全部审查问题并逐条验证。
7. 验证：无头 Chrome 控制台零报错；320/360/390/768/1440 无横向滚动；测空闲时 rAF；禁用 JS 时内容可见；测玻璃上文字和小号强调色文字的对比度；截图存 shots-v2/（JPEG/WebP，每张 ≤400KB）；v1 的 shots/ PNG 重新压成同名 JPG。
```

#### 设计决定（每条一句理由）
- **背景用 Canvas2D 等值线（marching squares），不用 WebGL 着色器**：线条是 1px 矢量描边，在高 DPR 下清晰；每帧计算约 0.3–0.9ms，不依赖 GPU，在无头 Chrome 和低端机上更稳。
- **等高线 = 噪声地形 + 以首屏右侧为圆心的径向项**：噪声给出丹霞地形图的起伏，径向项给出一圈圈年轮，两者叠加就是「地形图 + 年轮」。
- **每第 5 条线加深（计曲线）**：沿用真实地形图的画法，让图案有层次，不只是一片均匀细线。
- **滚动时线条相位缓慢移动、越往下线条越密**：对应「时间一层层展开」，变化慢，不抢内容。
- **背景渐变放进 body::before 固定伪元素，canvas 透明只画线**：渐变只绘制一次，每帧不再重画大面积径向渐变，也避开 iOS 上 background-attachment:fixed 的问题。
- **主色换成丹霞红 #b3361f（原 #d7191a 加深）**：更像红砂岩、更沉稳；在纸底上 5.5:1，白字压在上面 6.1:1，小字也能用。
- **辅助色用暖赭 #8a581c**：用于眉题、状态等小字，纸底 5.5:1、白底 6.0:1，替代对比度不够的 #B7732F。
- **眉题保持纯文字 + 一小段红色短线，不用胶囊**：主人已允许用胶囊，但纯文字更干净，跟少数派式编辑风一致，玻璃面板上也少一层底色。
- **首屏标题「北江从这里出发，你也是。欢迎回家。」**：用真实地理事实（两江在韶关汇成北江）做隐喻，扣住「出发与回家」。
- **首屏左侧一块玻璃面板，右侧留给年轮**：面板保证文字清楚，右侧空白让背景成为主视觉。
- **导航做成悬浮圆角玻璃条**：参考 Apple/Raycast，玻璃只用在功能层；移动端下拉菜单用实色，避免玻璃叠玻璃。
- **照片说明玻璃用 50% 白（简报约 45%）**：实测 45% 附近在暗部照片上余量太小，50% 时最差位置仍有 5.9:1。
- **活动卡用玻璃、日期块保持实色**：日期是扫读重点，实色更清楚；返校日卡片的日期块用丹霞红突出。
- **照片全部换成 Wikimedia Commons 的丹霞山和韶关实景**：保证图注和画面一致，页脚列出作者、许可和原图链接。
- **人物、回忆、活动、分会和数字全部标「示例」**：除 4 条已确认的公开信息外，不编造看起来像真实数据的内容。
- **分会分布做成以韶关为圆心的示意图 + 列表**：不画精确地图，避免比例和边界问题，标明「示意图 · 非比例 · 示例数据」。
- **届别时间轴在所有尺寸都横向滚动，桌面加左右箭头**：七个年代放一行太挤，横向滚动统一了手机和桌面的操作。
- **记忆征集表单是演示**：提交后只提示「设计演示，内容不会被提交」，不发送任何数据。

#### 修复 samwise 对 v1 的审查问题（逐条已验证）
1. 视差常驻 rAF 空转 → 视差、背景、指针、计数器合并成一个循环；视差只在照片墙进入视口时计算，画面稳定后不再请求高频帧。实测：静止时 30 次/秒（背景缓慢起伏，见下），15 秒无操作后 15 次/秒；减少动态模式下 0 次/秒。（v1 静止时 100–120 次/秒）
2. 减少动态时循环仍在跑 → reduce 下不启动循环，只画一帧静态；监听 change 事件，运行中切换也生效。实测：切到 reduce 后 0 次/秒，切回后恢复约 30 次/秒。
3. #B7732F 小字对比度 3.5:1 → 换成暖赭 #8a581c（纸底 5.5:1）。
4. 禁用 JS 时 .reveal 不可见 → 隐藏状态只写在 `.js .reveal` 下（`<head>` 里一行脚本加 js 类）。实测禁用 JS：32 个 reveal 元素全部可见，照片墙正常排版。
5. iOS 上 background-attachment:fixed → 改为 body::before 固定伪元素。
6. 粒子连线逐条 stroke → 等高线分两组 Path2D（普通线、计曲线），每帧只 stroke 两次。
7. 全屏径向渐变每帧重画 → 渐变移到 CSS 伪元素只画一次；光标暖光用离屏预渲染的精灵图 drawImage。
8. lerp 没按 dt 归一 → 统一用 `1-(1-k)^(dt·60)`。
9. 照片说明只在 hover 显示 → 说明条始终显示（手机和桌面一致）。
10. 点菜单链接后 aria-label 仍是「关闭菜单」→ 统一由 setMenu() 同时更新 aria-expanded 和 aria-label。实测点链接后为「打开菜单」/false。
11. nav 上 display:contents → 删除。
12. 按钮指向自身区块、8 个 href="#" → 全部指向真实区块锚点；脚本检查 0 个 href="#"，所有锚点都有对应 id。
13. 计数器加载即开始并先清零闪动 → 只在进入视口时开始；只有在屏幕外时才预先归零，看得见时不重置。
14. 未使用的 ticking 变量 → 删除。
15. iOS 地址栏伸缩导致画布重分配 → 只有宽度变化或高度变大时才重新分配；淡入延迟只在初始化时计算一次。
16. 截图过大 → v1 的 9 张 PNG（约 13MB）重新压成同名 JPG（共约 1.1MB），mobile-full 缩到 390 宽；v2 截图每张 ≤ 175KB。
17. README「中性灰底」与 PROMPTS「隐藏时暂停」不准确 → 已更正。

#### 背景动画的帧率说明
方向 A 要求等高线「缓慢起伏」，所以背景本身一直在动，循环不会完全停下。为此做了分档：有鼠标、滚动或涟漪时 60fps（手机约 30fps）；静止时 30fps（手机 24fps）；15 秒无操作后降到 15fps；标签页隐藏时完全停止；减少动态模式下 0。每帧脚本耗时实测平均约 0.8ms（桌面）/ 0.3ms（手机视口）。

#### 验证（无头 Chrome，playwright-core，脚本 `alumni-site-tools/check-v2.js`）
- 控制台：320/360/390/768/1440 各宽度、移动端、减少动态、无 Canvas 兜底下均 0 报错 0 警告。
- 横向滚动：320/360/390/768/1440 下 scrollWidth 都等于视口宽度。
- 对比度（隐去文字后截图取背景最暗像素计算）：首屏面板正文 9.2:1、眉题赭色 5.4:1、红色标题字 5.5:1；导航链接 9.1:1；活动卡状态赭色 5.4:1、红色链接 5.5:1；照片说明最差 5.9:1。
- 截图：`shots-v2/`。

### v2.1（2026-12-16）

v2.1 (2026-12-16): fixed idle-frame scheduling per samwise review (touch idle drop to 15fps, elapsed-time scheduling, instant wake); removed dangling research reference.
