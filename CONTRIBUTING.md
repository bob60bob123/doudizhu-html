# Contributing Guide / 贡献指南

[English](#english) · [中文](#中文)

---

## English

Thank you for considering contributing to Dou Dizhu! This project values **simplicity** above all — please read these guidelines before opening a PR.

### Core Principles

1. **Single-file architecture** — Everything lives in `doudizhu-game.html`. Do not split into multiple files, add bundlers, or introduce build steps.
2. **Zero dependencies** — No npm packages, no CDN libraries (except Google Fonts, which is already used). Pure HTML/CSS/vanilla JS.
3. **Match the existing style** — Art deco Shanghai casino aesthetic. Gold, crimson, jade. Don't repaint the theme.
4. **Surgical changes** — Edit only what your change requires. Don't reformat or "improve" adjacent code.

### How to Contribute

#### 1. Reporting Bugs
Open an issue using the [Bug Report template](./.github/ISSUE_TEMPLATE/bug_report.md). Include:
- Browser and version
- Steps to reproduce
- What you expected vs. what happened
- A screenshot if relevant

#### 2. Suggesting Features
Open an issue using the [Feature Request template](./.github/ISSUE_TEMPLATE/feature_request.md). Describe **why** the feature is valuable, not just what it does.

#### 3. Submitting Pull Requests

```bash
# 1. Fork and clone
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Create a feature branch
git checkout -b feat/your-feature-name

# 3. Edit doudizhu-game.html
# 4. Validate JS syntax (Windows)
node -e "const fs=require('fs');const html=fs.readFileSync('doudizhu-game.html','utf8');const m=html.match(/<script>([\s\S]*?)<\/script>/);if(m){fs.writeFileSync('temp_game.js',m[1]);}"
node --check temp_game.js
rm temp_game.js

# 5. Test in browser — play a full game and verify all card types
# 6. Commit and push
git commit -m "feat: brief description"
git push origin feat/your-feature-name

# 7. Open a Pull Request using the PR template
```

### Testing Checklist (Required Before PR)

Open `doudizhu-game.html` and verify:

- [ ] Game starts and deals 17 cards to each player + 3 landlord cards
- [ ] Bidding works (all bid amounts and pass)
- [ ] All card types play correctly: single, pair, triple, triple+single, triple+pair, straight, pair straight, plane, plane+wings, bomb, rocket
- [ ] AI plays sensibly (no illegal plays, no stuck turns)
- [ ] Pass logic: after two consecutive passes, `lastPlay` clears and the challenged player leads
- [ ] Bomb/rocket doubles the bet multiplier
- [ ] Round end announces winner and updates score
- [ ] No console errors

### Adding a New Card Type

If you add to the `CARD_TYPES` enum, you **must** update all six handlers (see [`CLAUDE.md`](./CLAUDE.md)):

1. `CARD_TYPES` enum
2. `analyzePlay()` — detect the pattern
3. `isValidPlay()` — check it can beat the last play
4. `getValidPlays()` — generate valid follow-ups
5. `announceCardType()` — voice announcement
6. `getKeyValue()` — comparison value

### Commit Message Convention

We loosely follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — new feature
- `fix:` — bug fix
- `style:` — CSS/visual changes
- `refactor:` — code restructure without behavior change
- `docs:` — documentation
- `chore:` — tooling, CI, config

### Code Style

- 4-space indentation in JavaScript
- Chinese in user-facing strings, English in code/comments where it improves clarity
- Match the existing CSS organization (custom properties at top, components grouped)

### Questions?

Open an issue tagged `question` — we're happy to help.

---

## 中文

感谢您考虑为斗地主项目贡献代码!本项目奉行**极简主义**,请在提交 PR 前先阅读本指南。

### 核心原则

1. **单文件架构** —— 所有代码集中在 `doudizhu-game.html` 中。不要拆分成多个文件,不要引入打包工具或构建步骤。
2. **零依赖** —— 不使用 npm 包,不引入 CDN 库(已有的 Google Fonts 除外)。纯 HTML/CSS/原生 JS。
3. **风格一致** —— 保持上海艺术装饰赌场风格:金、绛红、翡翠绿。不要随意更换主题。
4. **改动精准** —— 只修改与本次需求相关的代码,不要顺手"改进"周边代码或重新格式化。

### 贡献方式

#### 1. 报告 Bug
使用 [Bug 报告模板](./.github/ISSUE_TEMPLATE/bug_report.md) 创建 Issue,请包含:
- 浏览器及版本
- 重现步骤
- 期望行为 vs 实际行为
- 必要时附截图

#### 2. 功能建议
使用 [功能请求模板](./.github/ISSUE_TEMPLATE/feature_request.md) 创建 Issue。请说明该功能**为什么有价值**,而非仅仅描述它是什么。

#### 3. 提交 Pull Request

```bash
# 1. Fork 并克隆
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>

# 2. 创建特性分支
git checkout -b feat/你的功能名

# 3. 编辑 doudizhu-game.html
# 4. 验证 JS 语法 (Windows)
node -e "const fs=require('fs');const html=fs.readFileSync('doudizhu-game.html','utf8');const m=html.match(/<script>([\s\S]*?)<\/script>/);if(m){fs.writeFileSync('temp_game.js',m[1]);}"
node --check temp_game.js
rm temp_game.js

# 5. 浏览器中测试 —— 完整玩一局,验证所有牌型
# 6. 提交并推送
git commit -m "feat: 简短描述"
git push origin feat/你的功能名

# 7. 使用 PR 模板提交 Pull Request
```

### 测试清单(PR 提交前必检)

打开 `doudizhu-game.html` 验证以下项:

- [ ] 开局发牌正确:每人 17 张 + 3 张底牌
- [ ] 叫地主流程正常(各分值及不叫)
- [ ] 所有牌型可正常出:单张、对子、三张、三带一、三带二、顺子、连对、飞机、飞机带翅膀、炸弹、王炸
- [ ] AI 出牌合理(无非法出牌,无卡顿)
- [ ] 不要逻辑:连续两次不要后 `lastPlay` 清空,被挑战者起新轮
- [ ] 炸弹/王炸正确翻倍底注
- [ ] 局结束正确播报胜者并更新积分
- [ ] 控制台无报错

### 新增牌型

如需扩展 `CARD_TYPES` 枚举,**必须**同步更新六处处理器(详见 [`CLAUDE.md`](./CLAUDE.md)):

1. `CARD_TYPES` 枚举
2. `analyzePlay()` —— 识别牌型
3. `isValidPlay()` —— 校验能否压住上家
4. `getValidPlays()` —— 生成有效跟牌
5. `announceCardType()` —— 语音播报
6. `getKeyValue()` —— 比较取值

### 提交信息规范

参考 [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` —— 新功能
- `fix:` —— 缺陷修复
- `style:` —— CSS/视觉调整
- `refactor:` —— 不改变行为的重构
- `docs:` —— 文档
- `chore:` —— 工具/CI/配置

### 代码风格

- JavaScript 使用 4 空格缩进
- 用户可见字符串用中文,代码/注释酌情使用英文(取决于哪种更清晰)
- 遵循现有 CSS 组织方式(自定义属性置顶,组件按区块分组)

### 有疑问?

发起 Issue 并打上 `question` 标签,欢迎咨询。
