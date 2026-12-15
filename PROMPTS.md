# 澄湖大学校友会首页 · 提示词与版本记录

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
  - 性能与兼容：DPR 上限为 2；小屏粒子数从 110 降到 46；标签页隐藏时暂停；prefers-reduced-motion 下只画一帧静态画面，不随鼠标动；Canvas 不可用时显示 CSS 静态渐变兜底。
- **内容结构**：
  - 吸顶导航：滚动后变为半透明白底加模糊，移动端是汉堡菜单，支持 Esc 关闭。
  - Hero：眉标、大标题、副标题、两个按钮，以及三项数字统计（带滚动计数动画）。
  - 精选故事：5 张卡片，第一张是横跨两列的封面故事。
  - 近期活动：4 张卡片，每张有日期块、时间、地点、余位和报名链接。
  - 照片墙：12 张图，由 JS 按屏宽分成 2、3 或 4 列瀑布流；用 IntersectionObserver 做交错淡入上移，各列以不同速度视差滚动。
  - 捐赠与加入的 CTA 区块，以及页脚。
- **交互细节**：所有卡片悬停时上浮 4px，阴影变得更大更柔和。
- **验证**：用无头 Chrome（playwright-core）截图，包括桌面 1440×900、移动 390×844、360 宽、移动菜单、无 Canvas 兜底、减少动态模式。控制台零报错，Canvas 非空，无横向滚动。截图在 `shots/`。
