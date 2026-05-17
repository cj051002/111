

readme\_content = '''# SonicCanvas — 沉浸式音乐艺术网站



一个基于现代前端动画库构建的音乐艺术展示网站，融合播放演示、歌曲介绍与沉浸式艺术体验。



\## 项目结构



```

music-art-web/

├── index.html          # 主页面

├── README.md           # 项目说明

├── css/

│   └── style.css       # 样式表

├── js/

│   └── main.js         # 核心脚本

└── assets/

&#x20;   ├── icon/           # Lottie JSON 图标

&#x20;   │   ├── play.json   # 播放按钮图标

&#x20;   │   ├── pause.json  # 暂停按钮图标

&#x20;   │   ├── music.json  # 音乐导航图标

&#x20;   │   └── record.json # 唱片图标

&#x20;   └── lottie/         # Lottie 背景动效

&#x20;       └── wave.json   # 波形背景动画

```



\## 使用的动画库



本项目综合应用了 4 个主流前端动画库，各自承担不同职责，形成互补关系：



\### 1. GSAP (GreenSock Animation Platform)



\- \*\*来源\*\*：https://gsap.com/

\- \*\*版本\*\*：3.12.5（通过 CDN 引入）

\- \*\*核心作用\*\*：

&#x20; - \*\*时间轴控制\*\*：Hero 区域标题、副标题、CTA 按钮的精确序列入场动画

&#x20; - \*\*ScrollTrigger 滚动触发\*\*：歌曲卡片、歌词区域、频谱艺术区的滚动入场效果

&#x20; - \*\*无限循环动画\*\*：唱片持续旋转（`repeat: -1`），支持播放/暂停精确控制

&#x20; - \*\*3D 变换\*\*：画廊卡片鼠标悬停时的 `rotateX/Y` 倾斜效果

&#x20; - \*\*导航交互\*\*：移动端汉堡菜单图标变形动画

\- \*\*选用理由\*\*：2025 年起核心库及所有插件完全免费，是行业标准的专业动画引擎，支持毫秒级时间轴控制，适合需要精确编排的复杂序列动画。



\### 2. Anime.js



\- \*\*来源\*\*：https://animejs.com/（国内镜像 https://animejs.cn/）

\- \*\*版本\*\*：3.2.1（通过 CDN 引入）

\- \*\*核心作用\*\*：

&#x20; - \*\*Stagger 网格动画\*\*：8×8 节拍图案矩阵的从中心扩散入场效果（`anime.stagger(30, { grid: \[8, 8], from: 'center' })`）

&#x20; - \*\*数字缓动\*\*：歌曲播放量、评论数等统计数字从 0 到目标值的平滑增长（`innerHTML` 动画 + `easeOutExpo`）

&#x20; - \*\*弹性缓动\*\*：按钮点击、方块交互的物理弹性效果（`easeOutElastic`）

&#x20; - \*\*节拍同步\*\*：16 条频谱柱形图根据 BPM 实时跳动

&#x20; - \*\*粒子浮动\*\*：Hero 区域背景粒子的随机浮动动画

\- \*\*选用理由\*\*：轻量级（约 15KB），API 极简直观，原生支持 `innerHTML` 数字动画和 `stagger` 网格参数，与 GSAP 形成互补。



\### 3. Lottie



\- \*\*来源\*\*：https://lottiefiles.com/（官方播放器 https://github.com/airbnb/lottie-web）

\- \*\*版本\*\*：5.12.2（通过 CDN 引入）

\- \*\*核心作用\*\*：

&#x20; - \*\*矢量图标动画\*\*：播放按钮、暂停按钮、音乐导航图标的 JSON 矢量渲染

&#x20; - \*\*跨平台一致性\*\*：同一 JSON 文件在不同设备上保持像素级一致的动画效果

&#x20; - \*\*状态切换\*\*：播放/暂停图标的状态切换动画

&#x20; - \*\*轻量渲染\*\*：相比 GIF/视频，矢量 JSON 文件体积极小

\- \*\*选用理由\*\*：由 Airbnb 开源，是设计师到开发者的桥梁，通过 After Effects 导出 JSON 即可在前端直接渲染，实现设计零损耗。



\### 4. Animate.css



\- \*\*来源\*\*：https://animate.style/（国内文档 https://animatecss.node.org.cn/）

\- \*\*版本\*\*：4.1.1（通过 CDN 引入）

\- \*\*核心作用\*\*：

&#x20; - \*\*基础入场动画\*\*：为不支持复杂 JS 动画的元素提供 CSS 预设动画类（如 `animate\_\_fadeIn`、`animate\_\_zoomIn`）

&#x20; - \*\*性能优化\*\*：纯 CSS 实现，无需 JavaScript 计算，适合简单的透明度/位移入场

&#x20; - \*\*降级方案\*\*：作为 GSAP/Anime.js 的辅助，处理基础过渡效果

\- \*\*选用理由\*\*：零 JavaScript 开销，预设动画类直接通过 HTML class 使用，是 CSS3 Animation 的标准化封装。



\## 功能模块



\### 1. 播放演示（Player Section）



\*\*核心动画：\*\*

\- \*\*唱片转动\*\* — GSAP `rotation` 无限循环，3秒/圈，播放时启动

\- \*\*唱臂摆动\*\* — CSS `transform: rotate()` 配合 GSAP 缓动，播放时移动到唱片上方

\- \*\*节拍同步\*\* — 根据 BPM（95-175）计算节拍间隔，Anime.js 驱动 16 条可视化柱形图

\- \*\*Lottie 图标\*\* — 播放/暂停按钮使用 JSON 矢量动画，支持悬停缩放

\- \*\*进度条\*\* — 实时更新，支持点击跳转



\*\*代码示例：\*\*

```javascript

// 唱片旋转（GSAP）

gsap.to('#vinylRecord', {

&#x20;   rotation: '+=360',

&#x20;   duration: 3,

&#x20;   repeat: -1,

&#x20;   ease: 'none'

});



// 节拍同步（Anime.js）

anime({

&#x20;   targets: '.beat-bar',

&#x20;   height: (el, i) => Math.random() \* 72 + 8,

&#x20;   opacity: \[0.6, 1, 0.3],

&#x20;   duration: 200,

&#x20;   delay: anime.stagger(30),

&#x20;   easing: 'easeOutQuad'

});

```



\### 2. 歌曲介绍（Songs Section）



\*\*核心动画：\*\*

\- \*\*Canvas 波形可视化\*\* — 每首歌曲独特的 Canvas 动画（波形/环形/粒子）

\- \*\*数字缓动\*\* — Anime.js `innerHTML` 动画，从 0 增长到目标值，带 `easeOutExpo` 缓动

\- \*\*歌词逐行高亮\*\* — GSAP 逐行入场 + 定时高亮切换，模拟卡拉 OK 效果

\- \*\*卡片滚动入场\*\* — GSAP ScrollTrigger 触发，stagger 延迟



\*\*代码示例：\*\*

```javascript

// 数字缓动（Anime.js）

anime({

&#x20;   targets: '.stat-value',

&#x20;   innerHTML: \[0, 2.4],

&#x20;   round: 10,

&#x20;   duration: 2000,

&#x20;   easing: 'easeOutExpo'

});



// 歌词逐行（GSAP）

gsap.fromTo('.lyric-line', 

&#x20;   { opacity: 0, x: -20, filter: 'blur(4px)' },

&#x20;   { opacity: 0.4, x: 0, filter: 'blur(0px)', duration: 0.6, stagger: 0.1 }

);

```



\### 3. 沉浸式艺术（Immersive Section）



\*\*核心动画：\*\*

\- \*\*频谱可视化\*\* — 4 种模式（柱状图/环形/波形/粒子），Canvas 实时渲染

\- \*\*节拍图案矩阵\*\* — 8×8 网格，点击触发 Anime.js 涟漪效果 + 相邻单元格联动

\- \*\*3D 画廊\*\* — CSS `perspective` + GSAP `rotateX/Y` 鼠标跟踪

\- \*\*数字缓动展示\*\* — 4 组大数字，滚动触发，Anime.js 缓动 + 进度条填充



\*\*代码示例：\*\*

```javascript

// 图案矩阵 stagger（Anime.js）

anime({

&#x20;   targets: '.matrix-cell',

&#x20;   scale: \[0, 1],

&#x20;   opacity: \[0, 1],

&#x20;   delay: anime.stagger(30, { grid: \[8, 8], from: 'center' }),

&#x20;   duration: 600,

&#x20;   easing: 'easeOutElastic(1, .5)'

});



// 3D 画廊（GSAP）

gsap.to('.gallery-card', {

&#x20;   rotateY: 5,

&#x20;   rotateX: -5,

&#x20;   scale: 1.05,

&#x20;   duration: 0.4,

&#x20;   ease: 'power2.out'

});

```



\## 动画库分工对比



| 动画类型 | 使用库 | 选用原因 |

|---------|--------|---------|

| 唱片旋转 | GSAP | 需要精确控制播放/暂停/速度，支持无限循环 |

| 节拍条 | Anime.js | 轻量快速，适合高频更新，支持函数式高度计算 |

| 图标动效 | Lottie | 矢量无损，设计到代码零损耗，跨平台一致 |

| 入场动画 | Animate.css | 零 JS 开销，性能最优，适合简单过渡 |

| 滚动触发 | GSAP ScrollTrigger | 行业标准，精确控制触发时机和动画参数 |

| 数字缓动 | Anime.js | 原生支持 `innerHTML` 动画，无需额外计算 |

| 网格涟漪 | Anime.js | `stagger` + `grid` 参数完美支持矩阵动画 |

| 歌词逐行 | GSAP | 时间轴控制，精确同步入场与高亮时机 |

| Canvas 可视化 | 原生 API | 性能要求极高，无需库开销 |



\## 运行方式



1\. 直接在浏览器中打开 `index.html`

2\. 所有依赖通过 CDN 加载，无需安装

3\. 推荐使用 Chrome/Firefox/Edge 最新版本



\## 浏览器支持



\- Chrome 90+

\- Firefox 88+

\- Safari 14+

\- Edge 90+



\## 性能优化



1\. \*\*Canvas 离屏渲染\*\* — 使用 `requestAnimationFrame` 避免重绘

2\. \*\*GSAP `will-change`\*\* — 自动添加 GPU 加速

3\. \*\*Anime.js 批量动画\*\* — 单一 `requestAnimationFrame` 循环

4\. \*\*IntersectionObserver\*\* — 仅在视口内触发动画

5\. \*\*Lottie 轻量 JSON\*\* — 矢量动画，无位图开销



\## 参考资源



\- \[GSAP 官方文档](https://gsap.com/docs/v3)

\- \[Anime.js 文档](https://animejs.com/documentation)

\- \[LottieFiles](https://lottiefiles.com/)

\- \[Animate.css](https://animate.style/)





