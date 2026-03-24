# repo-memory

[English](./README.md) | [简体中文](./README.zh-CN.md)

`repo-memory` 是一个为 AI 代理提供长期仓库上下文的轻量级 skill。

它面向真实代码仓库中的长期开发：在改代码前先理解项目架构和本地约定，保持不同会话之间的连续性，并支持多个窗口或多个代理并行协作。

## 为什么使用它

- 在长期开发过程中保持稳定的仓库上下文
- 让代理先读懂代码库，再开始改动
- 尽量延续现有架构、模式和代码风格
- 减少每次新会话都重复解释项目背景
- 让并行开发更稳、更一致

## 推荐使用方式

对于 Codex 这类工具，最推荐的方式是直接把仓库 URL 发给 AI，并让它安装这个 skill。

```text
请从 https://github.com/<你的账号>/repo-memory 安装这个 skill
```

是否能够自动安装，取决于宿主工具是否支持 skill 安装。

## 这个 Skill 会做什么

- 在编辑代码前先读取足够的仓库上下文
- 判断仓库阶段：空仓库、早期、活跃、成熟
- 区分事实、推断和用户明确确认的意图
- 把 memory 文件当作轻量导航层，而不是重流程系统
- 只有在用户明确要求时才创建或更新 memory 文档

## 仓库内容

- `SKILL.md`：skill 的核心定义
- `openai.yaml`：skill 元数据
- `memory-file-templates.md`：初始化或更新 memory 时可选使用的模板

## 许可证

MIT。见 [LICENSE](./LICENSE)。
