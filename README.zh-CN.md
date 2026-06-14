# 🎴 斗地主 — 上海老牌局

> 单文件 HTML 实现的斗地主纸牌游戏,重现 1920 年代上海老式赌场的雍容气息。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![无依赖](https://img.shields.io/badge/%E4%BE%9D%E8%B5%96-%E6%97%A0-success)](#)
[![在线游玩](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%B8%B8%E7%8E%A9-brightgreen)](#-在线游玩)

**语言:** [English](./README.md) · [简体中文](./README.zh-CN.md)

---

## 📖 项目简介

**斗地主**是中国最流行的扑克游戏之一。本项目是一个功能完整的单文件 HTML 实现,采用**上海艺术装饰(Art Deco)赌场**风格 —— 金色、绛红、翠绿交织,配备拥有完整策略思维的 AI 对手、音效及中文语音播报。

**无需构建工具,无需依赖框架。打开 HTML 文件即玩。**

## ✨ 功能特性

- 🎨 **上海艺术装饰主题** —— 绛红、古铜金、翡翠绿三色搭配
- 🃏 **完整游戏逻辑** —— 叫地主、出牌、计分,涵盖所有标准牌型
- 🤖 **策略型 AI 对手** —— 记牌、农民配合、智能炸弹时机
- 🔊 **沉浸式音效** —— Web Audio API 生成的过程音效 + SpeechSynthesis 中文语音播报
- 🎯 **完整牌型支持** —— 单张、对子、三张、顺子、连对、飞机、炸弹、王炸
- 💰 **下注与计分** —— 叫分倍率、炸弹/王炸翻倍底注
- 📱 **响应式设计** —— 桌面优先,兼容平板和手机
- 🚀 **零依赖** —— 纯 HTML/CSS/JavaScript 单文件实现

## 🎮 在线游玩

若已部署到 GitHub Pages(详见下方[部署说明](#-部署到-github-pages)),可访问:

```
https://<你的用户名>.github.io/<仓库名>/doudizhu-game.html
```

或直接下载 `doudizhu-game.html`,用任意现代浏览器打开即可。

## 🚀 快速开始

```bash
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>
# 浏览器打开 doudizhu-game.html 即可
```

完全无需 `npm install`,无需构建。

## 🎯 游戏玩法

### 游戏目标
率先出完手中所有牌即获胜。**地主**单挑两名**农民**,农民之间需配合。

### 流程概览
1. **发牌** —— 每位玩家发 17 张,留 3 张作底牌
2. **叫地主** —— 玩家依次叫分(1/2/3 分)或不叫,最高分者成为地主并获得 3 张底牌
3. **出牌** —— 地主先出,玩家轮流出比上家更大的牌或选择"不要"
4. **胜负** —— 谁先出完手牌谁赢。地主单赢,或两位农民一起赢

### 牌型表

| 牌型 | 说明 | 示例 |
|------|------|------|
| **单张** | 一张牌 | `7` |
| **对子** | 两张相同点数 | `8 8` |
| **三张** | 三张相同点数 | `9 9 9` |
| **三带一** | 三张 + 任意一张单 | `9 9 9 + 3` |
| **三带二** | 三张 + 任意一对 | `9 9 9 + 4 4` |
| **顺子** | 5 张及以上连续单张(3 到 A) | `3 4 5 6 7` |
| **连对** | 3 对及以上连续对子 | `3 3 4 4 5 5` |
| **飞机** | 2 组及以上连续三张 | `7 7 7 8 8 8` |
| **飞机带翅膀** | 飞机 + 单张/对子 | `7 7 7 8 8 8 + 3 4` |
| **炸弹** | 四张相同点数 | `K K K K` |
| **王炸** | 大小王 | `小王 大王` |

**王炸最大,可打任何牌。炸弹大于普通牌,但小于更大的炸弹和王炸。**

## 🏗️ 技术架构

整个项目集中在单个 HTML 文件中,分三层结构:

| 行号范围 | 层 | 用途 |
|---------|-----|------|
| 约 10–850 | **CSS** | 艺术装饰样式、卡牌设计、动画 |
| 约 850–960 | **HTML** | 游戏 UI 标记、按钮 |
| 约 960–2700 | **JavaScript** | 游戏类、逻辑、AI |

### 核心类
- **`Card`** —— 花色、点数、值、ID,DOM 元素创建
- **`Player`** —— 手牌列表、角色(`地主`/`农民`)、移除牌操作
- **`Game`** —— 状态机、回合管理、牌堆、AI、音效、记牌

### 游戏状态机
```
空闲(IDLE) → 发牌(DEALING) → 叫地主(BIDDING) → 出牌(PLAYING) → 局结束(ROUND_END)
```

### AI 策略亮点
- **记牌系统** —— 追踪已出牌点,估算对手手牌
- **首出策略** —— 优先出低对/单张,保留大牌
- **跟牌检测** —— 枚举所有能压住上家的合法出法
- **策略打分** —— 综合考虑手牌强度、死牌、底注、局面阶段
- **炸弹/王炸时机** —— 关键时刻才出,绝不浪费
- **队友配合** —— 农民为队友的炸弹"不要"让路

完整技术细节详见 [`CLAUDE.md`](./CLAUDE.md) 和 [`SPEC.md`](./SPEC.md)。

## 🌐 部署到 GitHub Pages

仓库已配置 GitHub Actions,推送到 `main` 分支自动部署。

### 启用步骤
1. 将代码推送到 GitHub
2. 进入仓库 **Settings** → **Pages**
3. 在 "Build and deployment" 中将 **Source** 设为 **GitHub Actions**
4. 推送 `main` 分支,[`.github/workflows/deploy-pages.yml`](./.github/workflows/deploy-pages.yml) 工作流自动完成部署

部署完成后访问 `https://<你的用户名>.github.io/<仓库名>/doudizhu-game.html` 即可游玩。

## 🌍 浏览器支持

支持以下特性的现代浏览器均可运行:
- ES6+ JavaScript
- CSS Grid / Flexbox / Custom Properties
- Web Audio API(音效)
- SpeechSynthesis API(中文语音播报,可选,降级时静默)

**已测试:** Chrome、Edge、Firefox、Safari(桌面端和移动端)。

## 🤝 参与贡献

欢迎贡献!提交 PR 前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

几条核心原则:
- 保持**单 HTML 文件**结构 —— 不引入构建步骤、不增加依赖
- 与现有**艺术装饰风格**保持一致
- 修改逻辑后请测试所有牌型组合

## 📜 开源协议

本项目采用 **MIT 协议**开源 —— 详见 [LICENSE](./LICENSE) 文件。

## 🙏 致谢

- 灵感源自 1920 年代上海艺术装饰风格
- 字体: [Cinzel Decorative](https://fonts.google.com/specimen/Cinzel+Decorative)、[Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC)、[Playfair Display](https://fonts.google.com/specimen/Playfair+Display)、[Libre Baskerville](https://fonts.google.com/specimen/Libre+Baskerville) —— Google Fonts 提供
- 游戏规则遵循标准斗地主规则

---

<p align="center">
  <i>♠ ♥ ♦ ♣ 愿你的炸弹永远在最恰当的时刻落下。</i>
</p>
