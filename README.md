# 手势 Pong（p5 + MediaPipe Hands）

基于浏览器摄像头与 TensorFlow.js [**@tensorflow-models/hand-pose-detection**](https://github.com/tensorflow/tfjs-models/tree/master/hand-pose-detection)（MediaPipe Hands，默认 **mediapipe 运行时**）的双人 Pong：  
使用 `p5.js` 绘制球、挡板与计分；仅识别张掌（`palm`）控制左右挡板 Y 轴。  
页面采用**透明游戏层** + **独立手部叠加层**（双层画布），手部骨架与游戏内容分离绘制。

## 功能概览

- **单文件运行**：`index.html`。
- **原生双手**：`maxHands: 2`，整幅画面**单次** `estimateHands`（不再做左右半幅双次推理）。
- **双层画布**：
  - **下层** `#game-layer`：p5 画布，中线、挡板、小球、比分、状态文字。
  - **上层** `#hand-overlay`：原生 2D Canvas，仅绘制手部关键点与骨架（`pointer-events: none`）。
- **透明背景**：游戏层 `clear()` 后为透明，可叠在任意页面背景上。
- **摄像头**：`getUserMedia` 理想分辨率默认 `640×480`，减轻推理负担（见 `PARAM.camIdealWidth/Height`）。

## 项目结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 单文件：TFJS、hand-pose-detection、p5、游戏与手势逻辑 |
| `libs/*.min.js`（可选） | 可将 `@tensorflow/tfjs`、`hand-pose-detection`、`p5` 下载到本地后改 `<script src>` |

脚本加载顺序（均在 `index.html` 的 `<head>` 中）：

1. **`@mediapipe/hands/hands.js`**：Closure 打包，会把 **`Hands` 挂到 `globalThis`**（供 hand-pose-detection UMD 的第二参数使用）。
2. **`@tensorflow/tfjs@4.9.0/dist/tf.min.js`**
3. **`@tensorflow-models/hand-pose-detection` 的 `hand-pose-detection.min.js`（UMD）**
4. **`p5.min.js`**

不要使用 jsdelivr 对 `hand-pose-detection` 的 **`+esm`** 入口：它会去拉 `@mediapipe/hands` 的伪 ESM，而官方包**没有** named export `Hands`，会报 `does not provide an export named 'Hands'`。

模型类型与 `maxHands` 在 **`PARAM.hpModelType` / `PARAM.hpMaxHands`** 中配置。

## 运行方式

需要 **HTTPS** 或 **localhost**，勿长期用 `file://` 打开。

```bash
cd "/Users/shh/Downloads/01 Personal/库/Test"
python3 -m http.server 8080
```

访问：`http://127.0.0.1:8080/index.html`，允许摄像头权限。

## 首次加载与网络

- 默认 `runtime: 'mediapipe'`：首次会拉取 MediaPipe 的 wasm/data 资源（通常比 tfhub 更稳）。
- 可用地址栏 `?tfjs` 切到 TFJS 运行时；该模式首次需下载 TensorFlow Hub 权重。
- 若识别失败，请先看开发者工具 **Network** 是否有 CDN 资源被拦截。

## 调试建议

- 地址栏 **`?debug=1`**：在手部层显示 L/R palm 小标签。
- **`?nolandmarks`**：关闭手部叠加层绘制（游戏层不变）。
- 左右对调：默认 **`mirrorCanvasX: false`**（物理左/右与屏幕一致）。若要「照镜子」手感，用 **`?mirror=1`** 或把 **`PARAM.mirrorCanvasX`** 设为 `true`。检测用 **`detectFlipHorizontal`**（`estimateHands`），与画布镜像分开配置，避免重复翻转。

## 参数调参（`PARAM`）

- **`hpModelType`**：`lite`（默认，更快）或 `full`（更准）。
- **`hpMaxHands`**：默认可检测手数上限 `2`。
- **`camIdealWidth` / `camIdealHeight`**：摄像头理想分辨率。
- **`detectCooldownIdleMs` / `detectCooldownRoundMs`**：推理最小间隔，避免 GPU 占满导致掉帧。
- **`palmHoldFrames`**、**`palmMinFingerExtended`**、**`paddleSmooth`** 等：张掌判定与挡板平滑。

## 手势识别开发与修改记录

- **从 ml5 迁移到 hand-pose-detection**：改为 `@tensorflow-models/hand-pose-detection` + MediaPipe Hands，原生支持 `maxHands: 2`，不再做左右半幅双推理拼接。
- **修复 ESM 导入问题**：弃用 `+esm`，改用 `hands.js -> tf.min.js -> hand-pose-detection.min.js(UMD)` 的稳定加载顺序。
- **运行时策略升级**：默认 `hpRuntime: 'mediapipe'`（更抗网络环境差异），并保留 `?tfjs` 兼容入口。
- **镜像逻辑拆分**：检测翻转与画布镜像分离为 `detectFlipHorizontal` / `mirrorCanvasX`，避免重复翻转导致左右反向。
- **控制规则收敛为 Palm-only**：仅张掌参与挡板控制；同侧多手时优先取“最前面”（按手部深度 `z`）那只。
- **可观测性增强**：底部状态增加 `runtime=...` 与 `检出=N手`，并统一显示启动/推理错误信息，便于快速排障。

## 技术栈

- **p5.js**：游戏循环与游戏层绘制。
- **TensorFlow.js + hand-pose-detection**：MediaPipe Hands（默认 `runtime: 'mediapipe'`，可切 `?tfjs`）与 `staticImageMode: false` 视频跟踪。

## 许可

若仓库未单独声明许可证，默认以仓库所有者配置为准；第三方库版权归各自项目。
