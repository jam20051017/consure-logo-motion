# Consure 康旭禾 — Logo Motion Spec

源文件：`D:/workbuddy1/2026-10-09-11-42-54/康旭禾海报/logo_raw.png`（867×273，RGBA 透明底）
交付：`logo.svg`（静态可动结构矢量）、`logo_motion.html`（秀场级动效页）、本文件、`outputs/` 全套 QA 证据

---

## 1. Motion brief（先定调，再画）

**个性词**：**precise（精准）· fluid（流动）· alive（有生命感）**
依据来自 logo 自己的视觉语言：13+3 个椭圆粒子沿统一方向渐进排列（科研/细胞/流动感）、
C 是一条渐变色扫弧（动势）、字标是重斜体（速度感）。三者共同指向"精密但不僵硬"。

**使用场景**：品牌片头 / 官网首屏 / 提案封面的一次性 reveal。
默认 1700ms 的 splash 级入场，落定后为完全静止的定格状态（不循环、不呼吸）。

**编舞草图**：粒子从外向内收拢成 mark → 扫弧自下而上"擦"出来 → 字标自左向右一笔写出 →
康旭禾作为第三层细节抬升 → 整体一次极轻微的呼吸落定。

---

## 2. 部件清单（每个都是可独立寻址的 actor）

| id | 内容 | 数量 | 动画角色 |
|---|---|---|---|
| `#mark` | 粒子簇容器 | 1 | 分组 |
| `#d01`…`#d16` | 16 个椭圆粒子（内含 `#dot-01…16`） | 16 | 一级：收拢入场 |
| `#c-swoosh` / `#c-swoosh-path` | 渐变扫弧 | 1 路径 | 一级：擦除式显现 |
| `#wordmark` | 字标容器（承载整词擦除） | 1 | 二级：横向书写 |
| `#letter-o` … `#letter-e` | o n s u r e | 6 | 二级：轻微错峰沉降 |
| `#wordmark-cn` | 中文容器 | 1 | 三级 |
| `#cn-kang-g` / `#cn-xu-g` / `#cn-he-g` | 康 / 旭 / 禾（各含 `-base` 白底 + 墨迹两路径） | 3 组 | 三级：自下而上擦除 + 上浮 |
| `#lockup` | 整组 | 1 | 收尾：整体呼吸 |

结构约束已满足：一个语义部件一个元素；椭圆是基元（可精确缩放/旋转）；中文"白底 + 墨迹"两层分离，
便于后续替换配色或做单字动效；所有 id 稳定，动效只按 id 命中，不用 `nth-child`。

---

## 3. 时间轴（共 1700ms，20% / 50% / 30% 形状）

| 阶段 | 区间 | 内容 |
|---|---|---|
| 预备 anticipation | 0–340ms（20%） | 粒子在"起飞位"（放电 30px、缩至 0.70、淡入）蓄势 |
| 主 action | 340–1190ms（50%） | 340–930 粒子依次收拢并过冲落位；400–1020 扫弧自下而上擦出；640–1010 字标一笔写就 |
| 跟随 follow-through | 1190–1700ms（30%） | 1150–1714 康旭禾抬升显现；1400–1700 整体 1.012→1 呼吸落定 |

细节节奏：

- 粒子：16 个按 x 坐标从左到右错峰 **26ms**，单粒子 480ms（90ms 淡入 → 120ms 收拢 → 140ms 过冲 → 落位）。
- 扫弧：400ms 开始，360ms 内完成擦除（bottom→top，clip-path inset 百分比按 bbox 解析），
  同时 0.965→1.012→1 缩放 + −3.2°→0.8°→0 旋转，让"弧"是飞进来的而不是淡出来的。
- 字标：640–1010 一次性左→右擦除（书写感），每字母各自 620+26j 起 210ms 的淡入与 5px 沉降 —— 擦除是主，字母沉降是重叠动作。
- 中文：1150 / 1222 / 1294 三字错峰 72ms，各 290ms 擦除 + 0.965→1.006→1 缩放 + 10px 上浮。
- 收尾：1400–1700 整组 1.012 → 0.9985 → 1（一次呼吸，不是弹跳）。

**没有任何两个部件共用同一组起止时间**（粒子 26ms 错峰、字母 26ms 错峰、中文字 72ms 错峰）。

---

## 4. 缓动 token（keyframes 内一律写字面量）

| token | 值 | 用途 |
|---|---|---|
| `--p2m-ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | 决定性抵达，长尾 |
| `--p2m-ease-settle` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | 过冲回弹 |
| `--p2m-ease-soft` | `cubic-bezier(0.33, 0.02, 0.2, 1)` | 擦除/呼吸的柔和推拉 |
| `--p2m-ease-in` | `cubic-bezier(0.42, 0, 0.78, 0.42)` | 蓄势段加速 |

> ⚠️ 关键实现约束：`@keyframes` 里写 `var(--token)` 在 Chromium 会被静默丢弃并退化成 linear
> （该技能 v2 的核心教训）。所以 keyframes 内全部写死字面量 cubic-bezier，token 只用于
> `animation:` 简写与文档。已用缓动探针验证实际生效（见 §7）。

---

## 5. 应用的动画原则

| 原则 | 落点 |
|---|---|
| Staging | 三层信息按主次依次登场（粒子 → 字标 → 中文），任一时刻画面只有一个视觉焦点 |
| Anticipation | 粒子先外扩蓄势再收拢；扫弧起点缩放 0.965 并反向转 −3.2° |
| Slow In / Slow Out | 全部段位使用非对称缓动；擦除用柔和 S 曲线 |
| Timing | 单粒子 480ms、扫弧 360ms、单字母 210ms —— 越重的部件越慢（粒子簇 > 扫弧 > 字母 > 中文） |
| Overlapping Action | 粒子收拢（尾段）、扫弧擦除、字标书写三者在 640–1010 区间重叠，不排队 |
| Follow Through | 过冲 1.05 / 1.012 / 1.006 后回收；字母落位后仍有 0.5px 的余摆 |
| Arc | 扫弧本身是弧线运动；粒子收拢轨迹沿统一斜向（约 20°），不是直线散射 |
| Appeal | 渐变色随位置保持"左靛右青"，收拢时颜色跟着位置流动 |

---

## 6. 交互与工程约束

- **依赖**：单文件、零外部依赖（字体/脚本/图片均无），SVG 由 JS DOM 重建。
- **展示尺度**：主 logo 按 SVG 固有宽度 0.7 倍呈现（模板默认），四周留白避免裁切。
- **原子动效**：4 个（Hover 压弹 / Pulse 呼吸 / Arc 弧摆 / Press 挤压），由同一 `logo.svg` 派生。
- **调参**：Replay 重播、Slow motion 切换、速度滑块 0.25–2.5x（对**正在播放**的主动画实时生效）。
- **无障碍**：`prefers-reduced-motion: reduce` 下所有动画关闭、直接呈现终态。
- **QA 钩子**：`#logo-root`、`?t=<ms>`、`?static=1`、`window.__p2mReady` 全部可用。

---

## 7. QA 证据（可复核）

| 项目 | 结果 | 文件 |
|---|---|---|
| 几何 IoU（白底合成源） | **0.917**（src_only 2476 px / render_only 731 px） | `outputs/fit_metrics.json` |
| 粒子基元对位 | 16/16 匹配，中心偏差均值 **0.72px**（最大 0.92），长短轴偏差 ≤0.5px，角度 ≤2.5° | `work/compare_dots.py` 输出 |
| 差异热图 | 残差集中在 1px 抗锯齿边缘 + C 尖端约 3px | `outputs/diff_heatmap.png` |
| 曲线规模 | 572 段三次贝塞尔（16 椭圆 + 1 扫弧 + 6 字母 + 3 中文字） | `logo.svg` |
| 路径审计 | 132 段（`#cn-kang`），3 处 <1.2px 短段，19 处 >8° 夹角（均为字形本来就有尖角） | `outputs/bezier_audit.json` |
| 缓动是否真生效 | 探针：`#wordmark` 在 700/760/820/900ms 的 inset 为 87.5% / 49.1% / 22.0% / 5.8%，与设计曲线一致，**非 linear** | 见 §7.1 |
| 连续性扫描（字标段 620–1020） | **No stall+pop signature** | — |
| 连续性扫描（中文段 1140–1620） | 1530ms 处一次 116px 跳变（该段 12000px 墨量的 1%，落在中文字收尾 + 整体呼吸的噪声区内），判定可接受 | — |
| 终帧契约（同管线） | `?static=1` vs `?t=1700` **max diff 0 / 0 px** —— 完全一致 | `outputs/qa_static.png`、`outputs/qa_end.png` |
| 首帧无残留 | `?t=0` 非白像素 **0**（无端点墨点、无尾迹泄漏） | — |
| 过程帧 | 0/300/620/780/1000/1250/1450/1700 八帧，无出框裁切 | `outputs/motion_strip.png` |

### 7.1 缓动探针原始读数

```
   t(ms)        #wordmark clip-path         #c-swoosh-path clip-path
    700    inset(0 87.47% 0 0)              inset(1.61% 0 0)
    760    inset(0 49.13% 0 0)              inset(0%)
    820    inset(0 22.04% 0 0)              inset(0%)
    900    inset(0  5.75% 0 0)              inset(0%)
```

若 keyframe 缓动被丢弃退化成 linear，760ms 应读到约 67.6%，实际 49.1% —— 曲线确实在生效。

---

## 8. 已知取舍（诚实披露）

1. **C 的尖端**：源图右上那片"叶尖"在原稿中只有 1–2px 宽，50% 覆盖率轮廓本身就短一点，
   最终比原稿短约 3px（在 867px 宽的 logo 上是 0.35%）。已用到 4 倍上采样 + 0.05px² 拟合误差，
   再压低只会开始追抗锯齿噪声，故停手。
2. **康旭禾的字形**：原稿是一套带描边的圆体，本机没有同款字体，故按轮廓拟合而非替换字体，
   转角处比原稿略圆一点（1–2px 级）。这样做的好处是字形完全忠实于原稿，代价是路径段数较多。
3. **IoU 0.917 而非更高**：残差几乎全在 1px 抗锯齿边缘与上面两处结构细节上；
   按"平滑优先于像素拟合"的验收标准，没有为了刷 IoU 去加噪点。
4. **中文字幕段的 116px 跳变**：属擦除 + 淡入叠加的固有形态，不是 stall+pop（前后帧连续、无静止再突现）。

---

## 9. 复现方式（下次要改就改这三步）

```bash
PY="C:/WB2/home/.workbuddy/binaries/python/envs/default/Scripts/python.exe"

# 1) 几何：测量粒子 → 拟合路径 → 组装 SVG
$PY work/measure_dots.py && $PY work/fit_paths.py && $PY work/build_logo.py

# 2) 动效：改 work/gen_motion_css.py 里的时间点 → 重新生成 CSS 与 HTML
$PY work/gen_motion_css.py
$PY "C:/Users/33797/.workbuddy-2/skills/pixel2motion/scripts/animate_svg_showcase.py" \
    logo.svg --css work/motion.css --out logo_motion.html \
    --title "Consure 康旭禾 — Logo Motion" --duration-hint 1700

# 3) QA（本机无 Chrome，走 Edge 通道）
export P2M_BROWSER_CHANNEL=msedge
$PY "C:/Users/33797/.workbuddy-2/skills/pixel2motion/scripts/capture_motion_frames.py" logo_motion.html \
    --times 0,300,620,780,1000,1250,1450,1700 --out outputs/motion_frames \
    --strip outputs/motion_strip.png --compare-final outputs/final_render.png --viewport 760x260 --scale 1.6
```

渲染几何叠加图需要 `CHROME_BIN="C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe"`。
