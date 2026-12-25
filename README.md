<h1 align="center">Deep Water Exploration (潛水大探索)</h1>

<p align="center">
  <strong>Playable HTML5 / CSS3 / JS Underwater Arcade Survival Game with Dynamic Depth Zones &amp; Touch Controls</strong><br />
  原生 HTML5 海底冒險生存街機遊戲 — 動態深海分層、氧氣資源管理、鯊魚閃避與桌機／行動雙端支援
</p>

<p align="center">
  <a href="https://uyen666.github.io/deepwater/"><img src="https://img.shields.io/badge/Play%20Live-GitHub%20Pages-2ea043.svg?style=flat-square" alt="Play Live" /></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
</p>

<p align="center">
  <a href="https://uyen666.github.io/deepwater/"><strong>▶ Play Now / 線上試玩</strong></a> · <a href="#-english">English</a> · <a href="#-繁體中文">繁體中文</a>
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Deep Water Exploration game preview" width="760" />
</p>

---

## 🇺🇸 English

### Overview

**Deep Water Exploration** is a lightweight, zero-build HTML5 underwater arcade game. Dive through four escalating depth zones (`0m → 200m → 350m → 500m+`), collect bubbles to replenish oxygen, bounce off rising rock obstacles to reload jumps, and dodge faster deep-sea sharks on either desktop keyboard (`↑ ↓ ← →`) or mobile touch gestures.

- **Play Instantly**: Open the [Live Demo on GitHub Pages](https://uyen666.github.io/deepwater/), or open `index.html` in any modern browser.

---

## 🇹🇼 繁體中文

《潛水大探索》是一款基於原生 HTML5 / DOM 物理模擬與 CSS3 動畫技術開發的水下冒險街機遊戲。支援直接於 [GitHub Pages 線上遊玩](https://uyen666.github.io/deepwater/)。

## ✨ 遊戲特色 (Features)

1. **🌊 動態海底深度與環境變色 (Dynamic Depth Zones)**
   - 遊戲畫面會隨下潛深度即時漸變背景色彩，從明亮的淺水區過渡至幽暗的危險深度。
   - 包含四個區域：**淺水區 (0m)**、**中等深度 (200m)**、**深水區 (350m)** 與 **危險深度 (500m+)**。
2. **⚖️ 水中物理與障礙跳躍機制 (Physics & Jump Reload)**
   - 模擬水流阻力與自然沉降物理。
   - 玩家可站在上升的岩石障礙物上重置並獲得「向上跳躍」衝力。
3. **⚠️ 動態難度與資源管理 (Resource & Threat Management)**
   - 深度越深，氧氣消耗速度越快，氣泡生成頻率降低。
   - 深海中的鯊魚游速更快、傷害更高，並帶有危險警告閃爍光效。
4. **📱 全平台支援 (Cross-Platform Mobile & Desktop)**
   - 支援 PC 鍵盤操控與手機手勢拖曳/滑動操控（Touch Gestures）。
5. **🎵 豐富音效與靜音功能 (Audio Controls)**
   - 包含背景音樂、跳躍音效與氣泡收集音效，提供一鍵靜音/開啟切換（🔊/🔇）。

---

## 🎮 遊戲方法與機制 (Gameplay & Mechanics)

### 核心目標
在**氧氣**或**生命值**耗盡前儘可能下潛更深，收集氣泡補充氧氣，避開障礙與鯊魚，獲取最高探索分數。

### 遊戲元素說明
| 元素名稱 | 視覺外觀 | 效果與影響 |
| :--- | :--- | :--- |
| **潛水員 (Player)** | 黃色頭盔 + 水藍面罩 + 氧氣筒 | 玩家控制的角色，具有水中阻力與沉降特性。 |
| **氣泡 (Bubble)** | 半透明青色發光氣泡 | 觸碰後可**補充 40% 氧氣**並獲得 **+30 分**與音效。 |
| **障礙物 (Obstacle)** | 上升的暗色方塊 | 具備實體碰撞，碰撞會阻擋移動。踩踏上方可**解鎖跳躍**。 |
| **鯊魚 (Shark)** | 灰/暗色游泳鯊魚 | 觸碰會**扣除生命值 (20+)** 並**扣除 50 分**，引發畫面震動。 |

---

## 🕹️ 操作說明 (Controls)

### 💻 PC / 鍵盤操控 (Keyboard)
- **`↑` (上方向鍵)**：向上跳躍 / 衝刺（需接觸障礙物重置跳躍狀態）
- **`↓` (下方向鍵)**：加速下潛
- **`←` / `→` (左右方向鍵)**：左右平移

### 📱 手機 / 觸控操控 (Touch Controls)
- **向上滑動 (Swipe Up)**：觸發跳躍
- **向下滑動 (Swipe Down)**：加速下潛
- **左右拖曳 (Drag Left / Right)**：左右移動
- **靜音按鈕 (Mute Button)**：點擊右下角 🔊 鈕可關閉/開啟聲音

---

## 🏗️ 專案架構 (Project Architecture)

專案採用輕量化單頁 Web 應用程式 (Single-Page Application) 架構設計，無額外依賴框架，開啟即玩：

```
deepwater/
│
├── index.html               # 核心遊戲邏輯、DOM 介面 UI、CSS 樣式與動畫
├── my-background-music.mp3  # 遊戲背景音樂檔案
└── README.md                # 專案說明文件
```

### 技術細節與模組劃分 (`index.html`)
- **UI & 視覺層 (Styles)**: 包含 CSS3 繪製之潛水員、氣泡、鯊魚向量視覺效果、HUD 能量條、高科技邊框及畫面震動動畫 (`shakeScreen`)。
- **物理系統 (Physics Loop)**: 透過 `requestAnimationFrame` 驅動，計算 Velocity、Friction (水中阻力 0.8) 及 Gravity 效果。
- **碰撞檢測系統 (AABB Collision)**:
  - 邊界重疊計算 (`handleObstacleCollision`)：判斷玩家與障礙物四周重疊量，達成硬實體碰撞與立足跳躍觸發。
- **難度曲線控制器 (`calculateDifficultyFactor`)**: 基於當前深度計算 obstacles/sharks/bubbles/oxygen 四維難度增長因子。
- **音效管理 (Audio Engine)**: 使用 HTML5 Audio API，控制背景音樂循環播放與靜音切換。

---

## 🚀 如何運行 (How to Run)

本專案無需任何建置步驟 (No Build Step Needed) 或套件安裝：

1. **直接開啟**：
   雙擊 `index.html` 檔案，即可於任何現代瀏覽器（Google Chrome, Edge, Safari, Firefox）中開啟遊玩。
2. **本機伺服器運行** (選擇性)：
   若需避免部分瀏覽器對本機媒體檔案的 CORS/Autoplay 限制，可使用 VS Code 的 `Live Server` 擴充功能或 Python 本機伺服器：
   ```bash
   python -m http.server 8000
   ```
   隨後於瀏覽器造訪 `http://localhost:8000` 即可。

---

## 📊 計分與結算機制 (Scoring System)

遊戲結束時（氧氣歸零或生命歸零），會顯示詳細的分數結算明細：

- **深度基礎分**：`最大深度 × 2`
- **氣泡收集分**：`收集氣泡數 × 30`
- **避開鯊魚分**：`成功避開鯊魚數 × 20`
- **區域探索獎勵**：
  - 淺水區：`+30`
  - 中等深度：`+100`
  - 深水區：`+200`
  - 危險深度：`+500`
- **生存時間獎勵**：每生存 10 秒額外獲得 `+15` 分

---

*Enjoy diving into the deep waters! 🤿🌊*
