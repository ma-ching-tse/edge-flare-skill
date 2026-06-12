# 图片扭曲效果逆向分析

> 分析对象：
> 1. https://system.studio/work/patch — 横向滚动画廊的"边缘扇形翻折"效果
> 2. https://raggededge.com/ — 首屏视频的"鼠标横向剪切"效果
>
> 分析方法：直接下载两个站点的生产 JS bundle，提取出完整的 GLSL shader 源码和驱动逻辑（raggededge 的代码甚至未混淆，带注释）。以下全部基于真实源码，不是猜测。

---

## 一、共同的底层套路

两个站点用的是同一类技术：**WebGL 平面 + 着色器 UV/顶点扭曲**，但实现策略不同：

| | system.studio | raggededge.com |
|---|---|---|
| WebGL 库 | OGL（轻量级） | Three.js |
| 扭曲发生在 | **顶点着色器**（真的弯曲网格） | **片段着色器**（只偏移采样坐标） |
| 驱动信号 | 滚动位置（贴图块离视口边缘的距离） | 鼠标 X 坐标 |
| 渲染策略 | DOM + GL 混合（平坦部分是真 DOM，只有弯曲部分由 GL 接管） | 整个视频由 GL 全屏渲染 |
| 附加效果 | CRT 风格色散（红蓝通道分离）、圆角 SDF 遮罩 | 无 |

---

## 二、raggededge.com：鼠标驱动的横向剪切（简单，先讲）

源码位置：`OpeningCredits-BivqJm8d.js`（懒加载 chunk，未混淆）。

### 结构
- 一个 `position: fixed` 全屏 canvas（`pointer-events: none`）盖在首屏上
- Three.js `OrthographicCamera(-1,1,1,-1,0,1)` + `PlaneGeometry(2,2)` 全屏四边形
- 视频本身 `opacity: 0`，画面通过 `VideoTexture` 进入 GL

### 核心 shader（原文）

顶点着色器是直通的，全部扭曲在片段着色器里：

```glsl
uniform sampler2D videoTexture;
uniform float shiftAmount;
varying vec2 vTexCoord;

void main() {
    vec2 uv = vTexCoord;

    // 抛物线权重：上下边缘为 0，垂直中线为 1
    float ramp = 1.0 - pow(2.0 * (uv.y - 0.5), 2.0);

    // 候选偏移后的 x
    float shiftedX = uv.x + shiftAmount * ramp;

    // 左右边缘用 smoothstep 软衰减，避免采样越界产生的硬拉伸
    float fade = smoothstep(0.0, 0.5, shiftedX) * (1.0 - smoothstep(0.5, 1.0, shiftedX));

    uv.x = mix(uv.x, shiftedX, fade);
    gl_FragColor = texture2D(videoTexture, uv);
}
```

三行就是全部精髓：
1. **抛物线 ramp** —— 让画面中部位移最大、上下边缘不动，形成"果冻被推弯"的视觉
2. **shiftAmount × ramp** —— 横向剪切量
3. **边缘 fade** —— 防止 UV 超出 [0,1] 时出现像素拉丝

### 交互驱动（JS 侧）

```js
// 鼠标 X → 目标偏移，范围约 ±0.2（归一化到 -1..1 后乘 -0.2，方向与鼠标相反）
target = (e.clientX / window.innerWidth * 2 - 1) * -0.2;

// 每帧线性插值（缓动系数 0.1），这是"果冻感"的来源
current += (target - current) * 0.1;
material.uniforms.shiftAmount.value = current;
```

细节：
- 触屏设备（`pointer: coarse`）直接禁用，回退到普通视频
- 用统一的 ticker 以 60fps 渲染，每帧 `videoTexture.needsUpdate = true`

---

## 三、system.studio/work/patch：滚动驱动的边缘扇形翻折（复杂）

源码位置：`main-B5OmZQKT.js`（混淆，但 shader 是模板字符串原样保留，含开发注释）。

### 整体架构：DOM + GL 混合渲染

这是这个站最讲究的地方。页面是一个**横向滚动轨道**（垂直滚轮被转换成 `translate3d` 横移）。瓷砖（图片/视频/文字块）平时就是普通 DOM 元素；只有当瓷砖滑入**视口左右边缘 10% 区域**时，一个全屏固定的 GL canvas（`z-index:30`、`pointer-events:none`）才接管渲染，让它"翻折"出去：

- 每个瓷砖对应一个 **48×14 细分的平面网格**（顶点扭曲需要足够的细分）
- 图片瓷砖：直接把 `<img>` 上传为纹理；视频瓷砖：每帧更新纹理；**文字瓷砖**（`[data-curtain-text]`）：用 Canvas 2D 把 DOM 文本逐行重绘成快照再上传
- GL 接管时，DOM 元素被 `clip-path` 裁掉对应部分，避免双重渲染；接缝处 shader 里有专门的 seam 混合带保证"DOM 平坦区 ↔ GL 弯曲区"无缝衔接
- 仅在 `min-width: 768px` 且非 `prefers-reduced-motion` 时启用；DPR 上限 3

### 顶点着色器（原文，注释是开发者自己写的）

```glsl
precision highp float;
attribute vec2 uv;
attribute vec3 position;
uniform vec2 uResolution;
uniform vec4 uRect;        // 瓷砖的屏幕矩形 left, top, width, height（CSS px，y 向下）
uniform float uBandCenter; // 整条轨道共享的水平中线，让所有瓷砖作为一张"布"一起弯
uniform float uFan;        // 扇形强度 = 0.6
uniform float uEdgeZone;   // 边缘区宽度 = 0.1（视口宽的 10%）
uniform float uEdgePow;    // 曲线指数 = 2.6
uniform float uLeftGate;   // 轨道开头没有内容时 = 0（开头不弯）
uniform float uRightGate;  // 轨道结尾同理
varying vec2 vUv;
varying float vEdge;

void main() {
    vUv = uv;
    vec2 screen = uRect.xy + vec2(uv.x, 1.0 - uv.y) * uRect.zw;

    float sx = screen.x / uResolution.x;        // 0..1 横跨窗口
    float dist = min(sx, 1.0 - sx);             // 离最近边缘的距离
    float edge = pow(smoothstep(uEdgeZone, 0.0, dist), uEdgePow);
    edge *= mix(uLeftGate, uRightGate, step(0.5, sx));

    float blend = smoothstep(2e-4, 3e-4, edge); // 和片段遮罩同曲线，保证 DOM/GL 接缝对齐
    // 核心一行：以共享中线为轴，垂直方向放大 —— 越靠近屏幕边缘放大越多 → 扇形张开
    float y = uBandCenter + (screen.y - uBandCenter) * (1.0 + uFan * edge * blend);

    float nx = sx * 2.0 - 1.0;
    float ny = 1.0 - y / uResolution.y * 2.0;
    gl_Position = vec4(nx, ny, 0.0, 1.0);
    vEdge = edge;
}
```

扭曲的本质就一行：

```
y' = center + (y - center) × (1 + 0.6 × edge^权重)
```

即**以整条轨道的水平中线为轴做垂直缩放**，缩放量随"离视口边缘的接近程度"按 `pow(smoothstep, 2.6)` 曲线增长，最大放大 1.6 倍。因为所有瓷砖共享同一条中线（`uBandCenter`），整排瓷砖看起来像一张纸的两端被同时向上下掰开。

### 片段着色器（原文）

```glsl
precision highp float;
uniform sampler2D tMap;
uniform float uChroma;    // 色散强度 = 0.02
uniform float uFullTile;  // 视频/文字 = 整块走 GL；图片只渲染弯曲尾部
uniform vec2 uUvScale;    // object-fit: cover 裁剪
uniform vec2 uUvOffset;
uniform vec2 uTileSize;   // 瓷砖像素尺寸（圆角用）
uniform float uRadius;    // 圆角半径 px
varying vec2 vUv;
varying float vEdge;

void main() {
    vec2 uv = uUvOffset + vUv * uUvScale;
    vec4 base = texture2D(tMap, uv);
    float seam = smoothstep(2e-4, 3e-4, vEdge);
    float fx   = smoothstep(3e-4, 0.012, vEdge);

    // CRT 风格色散：R/B 通道沿 y 反向偏移，越弯越散
    float ca = uChroma * fx * (0.4 + vEdge);
    float r = texture2D(tMap, uv + vec2(0.0, ca)).r;
    float b = texture2D(tMap, uv - vec2(0.0, ca)).b;

    float mask = uFullTile > 0.5 ? 1.0 : seam;

    // 圆角：有符号圆角矩形 SDF，1.5px 软边
    if (uRadius > 0.0) {
      vec2 q = abs(vUv * uTileSize - uTileSize * 0.5) - uTileSize * 0.5 + uRadius;
      float d = min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - uRadius;
      mask *= 1.0 - smoothstep(0.0, 1.5, d);
    }

    vec3 rgb = mix(base.rgb, vec3(r, base.g, b), fx);
    gl_FragColor = vec4(rgb * base.a, base.a) * mask;  // 预乘 alpha
}
```

### 实测参数表（从 bundle 提取的真实常量）

| 参数 | 值 | 含义 |
|---|---|---|
| `uFan` | 0.6 | 最大垂直放大 60% |
| `uEdgeZone` | 0.1 | 视口宽度的 10% 为弯曲区 |
| `uEdgePow` | 2.6 | 弯曲曲线指数（越大越"末端突然上翘"） |
| `uChroma` | 0.02 | 色散最大 UV 偏移 |
| 网格细分 | 48 × 14 | 顶点扭曲的平滑度 |
| DPR 上限 | 3 | 性能保护 |
| seam 阈值 | 2e-4 / 3e-4 / 0.012 | DOM↔GL 接缝混合带 |

### 每帧驱动逻辑（JS 侧，已反混淆理解）

```
每帧 rAF：
  1. 轨道横移 = -min(max(-track.left, 0), maxScroll) → translate3d
  2. leftGate  = clamp(已滚距离 / 边缘区px, 0, 1)   // 开头不弯
     rightGate = clamp(剩余滚距 / 边缘区px, 0, 1)   // 结尾不弯
  3. 对每个瓷砖：
     - getBoundingClientRect() → uRect
     - 是否进入左/右边缘区 → mesh.visible
     - 进入则给 DOM 设置 clip-path 裁掉被 GL 接管的部分
     - uBandCenter = 轨道垂直中心
     - cover 裁剪 → uUvScale / uUvOffset
  4. 一次 renderer.render()
```

注意：**没有任何缓动/速度项参与扭曲**——扭曲量纯粹由"瓷砖当前位置离视口边缘多近"决定，滚动本身的缓动（lerp）间接让弯曲看起来是平滑动画。

---

## 四、可复用化要点（打包成 skill 时的设计依据）

1. **两种效果可以共享一套零依赖 WebGL 骨架**（编译 shader、细分平面、纹理上传、rAF + lerp 驱动），不需要 Three.js/OGL。
2. 可暴露的参数：`strength / ease / edgeZone / edgePow / chroma / radius / segments`。
3. 简化建议：复刻 system.studio 时**放弃 DOM+GL 混合**（那是为了文字选中、SEO 和清晰度做的工程优化），直接全瓷砖 GL 渲染，视觉 100% 一致，代码量减少约 70%。seam 阈值常量随之不再需要。
4. 必做的降级：`prefers-reduced-motion`、触屏（pointer: coarse）、WebGL 创建失败时回退普通 DOM。
5. 性能关键：DPR 封顶、`pointer-events:none` 的覆盖 canvas、视口外瓷砖跳过绘制。
