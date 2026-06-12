# Edge Flare — WebGL 图片扭曲画廊 Skill

[English](#english) | 在线演示 **Live Demo** → https://ma-ching-tse.github.io/edge-flare-skill/

滚动画廊中的图片滑到视口边缘时，以整排共享的中线为轴**扇形翻折张开**，并伴随
CRT 风格色散。效果逆向自 [system.studio/work/patch](https://system.studio/work/patch)
的生产 shader（参数为实测原值），封装为可复用的 **Claude Code Skill** + 零依赖单文件模板。

![preview](docs/preview.jpg)

## 特性

- **零依赖**：原生 WebGL 单文件 HTML，无 Three.js / OGL / 构建工具，浏览器直接打开
- **横向 / 竖向滚动**两种模式，一个参数切换
- **内置调参面板**：可拖拽悬浮面板，实时调节弯曲强度、色散幅度、边缘区宽、曲线指数、圆角、缓动，一键恢复默认值
- **生产级细节**：CRT 色散、圆角 SDF 遮罩、轨道首尾压平、`prefers-reduced-motion` 降级、DPR 封顶、视口外剔除
- 图片加载失败自动回退程序生成纹理，离线也能跑

## 快速开始

直接打开 demo：

```bash
git clone https://github.com/ma-ching-tse/edge-flare-skill.git && cd edge-flare-skill
open index.html        # 或双击，无需任何安装
```

## 作为 Claude Code Skill 使用

把 `skills/webgl-image-distortion` 拷到你的项目或全局 skill 目录：

```bash
# 项目级
cp -R skills/webgl-image-distortion <你的项目>/.claude/skills/
# 或全局
cp -R skills/webgl-image-distortion ~/.claude/skills/
```

然后在 Claude Code 里直接说：

> 给这个页面加一个边缘翻折画廊效果 / Add an edge-flare gallery to this page

Claude 会读取 [SKILL.md](skills/webgl-image-distortion/SKILL.md) 里的集成指引（含 React/Vue
嵌入方式、视频纹理、降级清单）和 [模板](skills/webgl-image-distortion/templates/edge-flare.html)，
按你的项目结构落地。

## 核心原理

扭曲发生在顶点着色器（48×14 细分网格），核心一行：

```glsl
y' = bandCenter + (y - bandCenter) * (1.0 + fan * edge);
// edge = pow(clamp(1.0 - dist / edgeZone, 0.0, 1.0), edgePow)
// dist = 顶点离视口边缘的归一化距离
```

所有瓷砖共享同一条 `bandCenter` 中线，整排像一张布的两端被掰开。完整分析（含从原站
bundle 提取的生产 shader 原文与逐行解读）见 [ANALYSIS.md](ANALYSIS.md) 与
[references/extracted-shaders.md](skills/webgl-image-distortion/references/extracted-shaders.md)。

## 参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `direction` | `horizontal` | `vertical` = 竖向滚动（也可 URL `?dir=vertical`） |
| `fan` | 0.6 | 边缘放大量（0.3 含蓄 / 1.0 夸张） |
| `edgeZone` | 0.1 | 弯曲区占视口比例 |
| `edgePow` | 2.6 | 曲线指数，越大末端越陡 |
| `chroma` | 0.02 | 色散强度，0 = 关闭 |
| `radius` | 18 | 瓷砖圆角 px |
| `segsX/segsY` | 48/14 | 网格细分 |
| `ease` | 0.08 | 滚动缓动 |

## 致谢

效果原创于 [System Studio](https://system.studio)（[Patch 项目页](https://system.studio/work/patch)）。
本仓库为技术逆向学习与复用封装，shader 注释中保留了原开发者的设计意图说明。

## License

MIT

---

## English

A reusable **Claude Code Skill** + zero-dependency WebGL template recreating the
scroll-driven "edge flare" image distortion from
[system.studio/work/patch](https://system.studio/work/patch): gallery tiles fan
open around a shared centerline as they reach the viewport edge, with CRT-style
chromatic aberration.

- Single-file vanilla WebGL (no Three.js/OGL/build step) — just open `index.html`
- Horizontal & vertical scrolling, draggable in-page control panel with live
  sliders and reset
- Install the skill: copy `skills/webgl-image-distortion` into `~/.claude/skills/`,
  then ask Claude Code to "add an edge-flare gallery" to any page
- Full reverse-engineering write-up in [ANALYSIS.md](ANALYSIS.md) (Chinese)
