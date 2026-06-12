# 原站提取的生产 Shader（逆向参考）

提取日期：2026-06-11。来源为两站生产 bundle 原文，仅做排版，未改动逻辑。

## 1. system.studio（bundle: main-B5OmZQKT.js，OGL）

### 实测常量

```
DPR 上限        = 3
网格细分        = 48 × 14
uEdgeZone      = 0.1     (视口宽 10%)
uEdgePow       = 2.6
uFan           = 0.6
uChroma        = 0.02
seam 阈值      = 2e-4 / 3e-4 / 0.012   (DOM↔GL 接缝混合带，全 GL 复刻时不需要)
文本快照并发    = 4
```

### 顶点着色器（原文，`${vf}`=2e-4, `${Xl}`=3e-4）

```glsl
precision highp float;
attribute vec2 uv;
attribute vec3 position;
uniform vec2 uResolution;
uniform vec4 uRect;       // left, top, width, height (css px, y-down)
uniform float uBandCenter; // shared centerline so the whole rail warps as one sheet
uniform float uFan;
uniform float uEdgeZone;
uniform float uEdgePow;
uniform float uLeftGate;  // 0 when there is no content past the left edge (start)
uniform float uRightGate; // 0 when there is no content past the right edge (end)
varying vec2 vUv;
varying float vEdge;

void main() {
  vUv = uv;
  // uv.y = 0 is the bottom of the plane in ogl; map it to the tile's bottom edge.
  vec2 screen = uRect.xy + vec2(uv.x, 1.0 - uv.y) * uRect.zw;

  // The rail scrolls sideways; flare at the left/right edges, gated at the tails so the very
  // start and end read flat. The whole rail warps around one shared centerline.
  float sx = screen.x / uResolution.x;       // 0..1 across the window
  float dist = min(sx, 1.0 - sx);            // 0 at the edges, 0.5 at the centre
  float edge = pow(smoothstep(uEdgeZone, 0.0, dist), uEdgePow);
  edge *= mix(uLeftGate, uRightGate, step(0.5, sx));
  // Ramp warp with the same curve as the fragment mask so flat DOM and warped GL stay aligned
  // in the seam band — a hard step or clip at zonePx left white gaps or vertical tears.
  float blend = smoothstep(2e-4, 3e-4, edge);
  float y = uBandCenter + (screen.y - uBandCenter) * (1.0 + uFan * edge * blend);

  float nx = sx * 2.0 - 1.0;
  float ny = 1.0 - y / uResolution.y * 2.0;
  gl_Position = vec4(nx, ny, 0.0, 1.0);
  vEdge = edge;
}
```

### 片段着色器（原文，`${nR}`=0.012）

```glsl
precision highp float;
uniform sampler2D tMap;
uniform float uChroma;
uniform float uFullTile; // whole-tile GL (video, text); else just the seam tails
uniform vec2 uUvScale;   // object-fit: cover crop
uniform vec2 uUvOffset;
uniform vec2 uTileSize;  // tile px size, for rounding full-tile corners
uniform float uRadius;   // corner radius px (0 = square; matches the DOM's rounded tile)
varying vec2 vUv;
varying float vEdge;

void main() {
  vec2 uv = uUvOffset + vUv * uUvScale;
  vec4 base = texture2D(tMap, uv);
  float seam = smoothstep(2e-4, 3e-4, vEdge);
  // fx gates glass/chroma to the outer warp — at the DOM handoff seam stays base.rgb so
  // brightness matches (GLASS at seam onset was causing a sudden lighter band).
  float fx = smoothstep(3e-4, 0.012, vEdge);
  // Widen the R/B split toward the bent edge so it reads as CRT-style dispersion (strongest where
  // the warp is most extreme) rather than a flat offset across the tail.
  float ca = uChroma * fx * (0.4 + vEdge);
  float r = texture2D(tMap, uv + vec2(0.0, ca)).r;
  float b = texture2D(tMap, uv - vec2(0.0, ca)).b;
  float mask = uFullTile > 0.5 ? 1.0 : seam;
  // Round the full-tile (video) corners to match the DOM's rounded tiles. Signed rounded-box
  // distance in unwarped tile pixels, with a soft 1.5px edge.
  if (uRadius > 0.0) {
    vec2 q = abs(vUv * uTileSize - uTileSize * 0.5) - uTileSize * 0.5 + uRadius;
    float d = min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - uRadius;
    mask *= 1.0 - smoothstep(0.0, 1.5, d);
  }
  vec3 rgb = mix(base.rgb, vec3(r, base.g, b), fx);
  gl_FragColor = vec4(rgb * base.a, base.a) * mask;
}
```

### 每帧驱动逻辑要点（反混淆理解）

- 垂直滚轮 → 轨道 `translate3d(-scroll, 0, 0)` 横移；扭曲量不含速度项，纯由位置决定
- `uLeftGate = clamp(已滚距离 / 边缘区px, 0, 1)`；`uRightGate = clamp(剩余可滚距离 / 边缘区px, 0, 1)`
- 每瓷砖每帧 `getBoundingClientRect()` → `uRect`；进入边缘区才 `mesh.visible = true`
- GL 接管的部分用 `clip-path` 从 DOM 上裁掉（`Ol(node, leftClip, rightClip)`）
- 文字瓷砖用 `document.createTreeWalker(SHOW_TEXT)` + Canvas2D `fillText` 逐行快照
- 仅 `min-width: 768px` 且非 `prefers-reduced-motion`；WebGL 创建失败静默回退 DOM

## 2. raggededge.com（chunk: OpeningCredits-BivqJm8d.js，Three.js，未混淆）

### 设置

- `OrthographicCamera(-1, 1, 1, -1, 0, 1)` + `PlaneGeometry(2, 2)` 全屏四边形
- `VideoTexture`（LinearFilter，RGBFormat），视频 DOM `opacity: 0`
- 触屏（`pointer: coarse`）禁用；canvas `fixed top-0 left-0 w-full h-full pointer-events-none`

### 顶点着色器（直通）

```glsl
varying vec2 vTexCoord;
void main() {
  vTexCoord = uv;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
```

### 片段着色器（原文）

```glsl
precision mediump float;
uniform sampler2D videoTexture;
uniform float shiftAmount;
varying vec2 vTexCoord;

void main() {
    vec2 uv = vTexCoord;

    // Parabolic ramp: 0 at top/bottom, 1 in the middle
    float ramp = 1.0 - pow(2.0 * (uv.y - 0.5), 2.0);

    // Compute potential shifted UV
    float shiftedX = uv.x + shiftAmount * ramp;

    // Falloff near edges using smoothstep (soft limit rather than hard clamp)
    float fade = smoothstep(0.0, 0.5, shiftedX) * (1.0 - smoothstep(0.5, 1.0, shiftedX));

    // Apply smoothed shift
    uv.x = mix(uv.x, shiftedX, fade);

    gl_FragColor = texture2D(videoTexture, uv);
}
```

### 驱动（原文逻辑）

```js
// mousemove:
target = (e.clientX / window.innerWidth * 2 - 1) * -0.2;
// 每帧 (60fps ticker):
current += (target - current) * 0.1;
uniforms.shiftAmount.value = current;
videoTexture.needsUpdate = true;  // readyState >= 3 时
```

（bundle 里还有 `curveStrength`/`edgeWarp` 两个 uniform 每帧在更新，但 shader 中并未使用——疑似废弃代码。）
