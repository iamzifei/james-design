[English](README.md) | [中文](README.zh-CN.md)

# james-design

一个 Claude Code 的专业 UI 设计技能。让你的 AI 编程助手变身设计师，创建高保真 HTML 设计、交互原型、演示幻灯片、动画和视觉探索。

## 功能

- **演示幻灯片** — 支持键盘/触摸翻页的 HTML 演示文稿
- **交互原型** — 基于 React + Babel 的高保真可点击原型
- **UI 探索** — 多设计方案对比，Tweaks 面板一键切换
- **动画** — CSS 过渡、React 状态动画、Popmotion 复杂动效
- **视觉设计** — 配色研究、字体排版、布局探索

所有输出都是**纯 HTML** — 无需构建，无需安装依赖，浏览器直接打开。

## 安装

### 方式 A：使用 `skills` CLI（推荐）

```bash
npx skills add https://github.com/iamzifei/james-design -y -g
```

### 方式 B：手动安装

将 `SKILL.md` 复制到 Claude Code 技能目录：

```bash
mkdir -p ~/.claude/skills/james-design
cp SKILL.md ~/.claude/skills/james-design/
```

## 使用方法

安装后，在 Claude Code 中触发：

```
/james-design 做一个 SaaS 产品的落地页

/james-design 做一份 10 页的 AI 趋势演讲 PPT

/james-design 做一个移动端引导流程的原型

/james-design 设计一个暗色主题的仪表盘 UI
```

也可以用自然语言，技能会自动触发：

```
设计一个三档定价页面
做一个聊天应用的交互原型
帮我做季度总结的幻灯片
```

## 工作流程

1. **提问澄清** — 了解受众、风格、约束条件、需要几种方案
2. **探索上下文** — 读取你的设计系统、UI 组件库、品牌素材
3. **迭代构建** — 先出草稿，根据反馈逐步完善
4. **输出 HTML** — 单文件交付，任意浏览器打开即用

### 设计原则

- 从现有设计上下文出发（UI 组件库、截图、品牌素材），而非从零开始
- 提供 3 个以上方案，覆盖不同维度（布局、配色、交互）
- 交互原型使用 React + Babel
- 状态持久化（幻灯片位置、Tweaks 设置）存入 localStorage
- 文件自包含，不需要外部构建工具

## 示例

### 演示幻灯片

```
/james-design 做一份 10 分钟的 AI 心理学演讲，
温暖人文风格，暗红色配色，中文
```

输出：9 页 HTML 演示文稿，支持键盘导航、进度条、触摸滑动、位置记忆。

[查看示例 →](samples/slide-deck-example.html)

### 交互原型

```
/james-design 做一个带拖拽列的任务管理应用原型
```

输出：基于 React 的看板，支持拖拽交互、动画效果、Tweaks 面板切换暗色模式和卡片密度。

### UI 探索

```
/james-design 探索按钮样式，主色 #4F46E5，
展示不同尺寸、圆角和悬停状态的变体
```

输出：画布布局展示 20+ 种按钮变体，按维度分组，支持实时 CSS 调整。

## 技术栈

技能输出的 HTML 可选使用：

| 技术 | 用途 | 来源 |
|------|------|------|
| React 18.3.1 | 交互原型 | unpkg（锁定版本 + 完整性校验） |
| Babel 7.29.0 | 内联 JSX 转译 | unpkg（锁定版本 + 完整性校验） |
| Popmotion 11.0.5 | 复杂动画 | unpkg |
| CSS/SVG | 其他所有 | 原生 |

所有依赖通过 CDN 加载，版本锁定并带完整性哈希。无需 `npm install`。

## 致谢

灵感来自 Pliny 的 [Claude Design System Prompt](https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/Claude-Design-Sys-Prompt.txt)，经改编打包为可分发的 Claude Code 技能。

## 许可证

MIT
