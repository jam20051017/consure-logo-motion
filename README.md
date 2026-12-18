# Consure Logo Motion · 品牌 logo 动效

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Vanilla%20JS-e34f26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![Live Demo](https://img.shields.io/badge/demo-open%20in%20browser-ff5c00.svg)](https://jam20051017.github.io/consure-logo-motion/)

> **EN:** Rebuilt a brand logo from flat bitmap into a layered, animatable SVG, with a single-page HTML motion demo. Motion personality: **precise · fluid · alive**.

把静态位图重绘为可动的 SVG 结构（粒子层与字标层分离），再用单页 HTML 做成可直接打开的品牌动效演示。

动效个性词为 **precise · fluid · alive**，依据 logo 自身的视觉语言（粒子排列、C 形渐变色扫弧、重斜体字标）确定。

## 在线体验

👉 **https://jam20051017.github.io/consure-logo-motion/**

或本地直接双击 `consure-logo/logo_motion.html` 打开（无外部依赖、无需联网）。

## 目录

```
consure-logo/
├─ logo.svg             静态可动结构矢量（粒子与字标分层）
├─ logo_motion.html     动效演示页（单文件，含内联样式与脚本）
└─ motion_spec.md       动效规范：个性词、节奏、缓动与分镜说明
```

## 实现要点

- **分层矢量**：位图 → 粒子（按网格/散射重排）+ C 形渐变色扫弧 + 重斜体字标，逐层可控
- **节奏与缓动**：分镜式时间轴，粒子聚合 → 色弧扫过 → 字标落定，自定义缓动曲线
- **零依赖单文件**：演示页所有 SVG / CSS / JS 内联，任意浏览器直接打开
- **规范先行**：`motion_spec.md` 记录个性词、节奏、缓动与每段分镜意图，便于后续改版

## 备注

- QA 截图与中间产物不纳入版本管理。
- 如需复用其中的粒子动效逻辑，改动最集中在 `logo_motion.html` 的 SVG 图层与时间轴脚本。

## 贡献与反馈

欢迎交流动效实现思路或提 Issue。如果这个项目对你有启发，欢迎点个 ⭐ **Star** 支持一下。
