---
name: webgl-image-distortion
description: Apply the system.studio-style scroll-driven edge flare distortion to image/video galleries — tiles fan open with chromatic aberration as they reach the viewport edge. Supports horizontal and vertical scrolling. Use when the user asks for 图片扭曲 / 边缘翻折 / 扇形展开画廊 / edge flare / scroll distortion gallery / WebGL warp effects.
---

# Edge Flare 图片扭曲画廊

把 system.studio/work/patch 的"边缘扇形翻折"效果应用到任意网页：滚动画廊中的瓷砖
滑到视口边缘时，以整排共享的中线为轴扇形张开，并伴随 CRT 风格色散。Shader 与参数
逆向自该站生产代码（完整原文见 [references/extracted-shaders.md](references/extracted-shaders.md)）。

模板：[templates/edge-flare.html](templates/edge-flare.html) ——
**零依赖单文件 HTML**（原生 WebGL，不需要 Three.js/OGL/构建工具），浏览器直接打开即可
运行；离线时自动回退到程序生成纹理。支持横向与竖向滚动两种模式。

## 使用流程

1. 读取模板文件，理解结构：`CONFIG` 参数区 → GLSL shader → WebGL 骨架 → 滚动驱动。
2. 集成到用户项目时按需改造：
   - **换素材**：改 `CONFIG.srcFor`（图片需 CORS 可用）。视频纹理：每帧
     `texImage2D` 重传（`readyState >= 2` 时），`LINEAR` filter，不生成 mipmap。
   - **嵌入现有页面**：保留 `<canvas>` + `<script>` 部分；canvas 改为绝对定位盖住目标
     容器，`uResolution`/resize 逻辑改用容器尺寸而非 `innerWidth`。
   - **React/Vue**：把 script 内容包进 `useEffect`/`onMounted`，清理函数中
     `cancelAnimationFrame` + 移除事件监听 + `getExtension('WEBGL_lose_context')?.loseContext()`。
3. 调参（见下表），在浏览器里实际滚动验证手感。

## 参数速查（默认值即原站实测值）

| 参数 | 默认 | 效果 |
|---|---|---|
| `direction` | horizontal | `vertical` 切换为竖向滚动（卡片竖排、上下边缘左右扇开；URL 调试：`?dir=vertical`） |
| `fan` | 0.6 | 边缘放大量；0.3 含蓄，1.0 夸张 |
| `edgeZone` | 0.1 | 弯曲区占滚动轴视口比例；调大则更早开始弯 |
| `edgePow` | 2.6 | 曲线指数；越大越"末端突然上翘" |
| `chroma` | 0.02 | 色散强度；**设 0 即完全关闭色散** |
| `radius` | 18 | 瓷砖圆角 px |
| `segsX/segsY` | 48/14 | 网格细分；弯曲出现折线时调大 |
| `ease` | 0.08 | 滚动缓动；越小越绵 |

## 核心原理（改造时必须理解）

- 扭曲发生在**顶点着色器**（真弯曲网格，所以需要细分）。核心一行：
  `y' = bandCenter + (y - bandCenter) * (1 + fan * edge)`，其中
  `edge = pow(clamp(1 - dist/edgeZone, 0, 1), edgePow)`，再乘 left/right gate
  让轨道两端保持平直。
- **与原站的一处有意偏离**：原站用 `pow(smoothstep(edgeZone, 0, dist), edgePow)`，
  smoothstep 在屏幕边缘处斜率归零，瓷砖轮廓离开屏幕时会"拱"出圆肩（视觉像被加了大圆角）；
  模板改用幂次线性 ramp，边缘斜率非零，瓷砖以陡峭直边离开屏幕、拐角锐利。想要 100%
  原站曲线就换回 smoothstep。
- **所有瓷砖共享同一条 bandCenter 中线**——这是"整排像一张布一起弯"的关键，别用每块
  瓷砖自己的中心。
- 色散在片段着色器：R/B 通道沿扇开方向反向偏移 `chroma * fx * (0.4 + vEdge)`，越弯越散。
- 圆角用有符号圆角矩形 SDF 在未扭曲的瓷砖像素空间里算，1.5px 软边。
- **轴向切换**：shader 里用 `uAxis`（0 横向 / 1 竖向）通过 `mix()` 选择"沿哪个轴检测
  边缘、沿哪个轴扇开"；JS 侧布局/滚动/拖拽都按 `direction` 走主轴逻辑。改造成其他
  轴向组合时改这两处即可。
- 扭曲量纯由"瓷砖离视口边缘多近"决定，**没有速度项**；动画感来自滚动本身的 lerp 缓动。

## 必做的降级与性能（生产经验，来自原站）

- `prefers-reduced-motion: reduce` → 扭曲与色散强度置 0（模板已处理）。
- WebGL context 创建失败 → 静默回退到普通 DOM 画廊（try/catch，别让页面崩）。
- DPR 封顶（2~3），canvas `pointer-events: none`（若盖在可交互内容上），视口外瓷砖跳过绘制。
- 原站仅在 `min-width: 768px` 时启用此效果，移动端回退普通布局。

## 高保真复刻的注意项

模板为了可复用做了一个重大简化：**全部瓷砖由 GL 渲染**。原站是 DOM+GL 混合——平坦区
是真实 DOM（文字可选中、图片清晰），只有边缘弯曲尾部由 GL 接管，接缝用
`smoothstep(2e-4, 3e-4, edge)` 混合带 + DOM `clip-path` 对齐。视觉上两者一致；只有当
用户明确需要"弯曲区外保持真实 DOM"（可访问性/选中/SEO）时才需要实现混合方案，细节见
[references/extracted-shaders.md](references/extracted-shaders.md)。
