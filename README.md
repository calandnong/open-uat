<p align="center">
  <h1 align="center">OpenUAT</h1>
  <p align="center">AI 视觉驱动 UI 自动化测试平台</p>
  <p align="center">
    <a href="https://github.com/calandnong/open-uat"><img src="https://img.shields.io/badge/GitHub-calandnong%2Fopen--uat-blue?logo=github" alt="GitHub"></a>
    <a href="https://github.com/calandnong/open-uat/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>
  </p>
</p>

OpenUAT 是一个开源的移动端 UI 自动化测试平台，致力于通过 AI 视觉理解能力，让自动化测试编写更简单、维护更轻松、执行更高效。

## 为什么做这个

传统的 UI 自动化测试面临几个核心痛点：

- **元素定位脆弱** — 一点点 UI 变动就导致脚本大面积失败
- **设备资源浪费** — 设备分散在各人手上，利用率低
- **用例维护成本高** — 选择器、坐标、等待策略到处硬编码
- **多人协作困难** — 账号、设备、报告各自为战

OpenUAT 试图从根本上解决这些问题。

## 核心理念

**用自然语言描述操作，让 AI 理解界面**

```typescript
await agent.aiAct('点击登录按钮');
await agent.aiWaitFor('页面加载完成');
await agent.aiAssert('显示"缴费成功"');
```

不需要写复杂的选择器，不需要关心页面结构变化，像教一个人操作手机一样写测试。

## 架构愿景

```
┌──────────────────────────────────────────────────────┐
│                    用例层                              │
│         自然语言描述的测试用例 & 声明式计划              │
├──────────────────────────────────────────────────────┤
│                    测试框架                            │
│      核心引擎 · 多设备调度 · 重试 · 报告生成           │
├──────────────────────────────────────────────────────┤
│                    设备中心                            │
│     设备池化 · 远程投屏 · 并发调度 · 租约管理          │
├──────────────────────────────────────────────────────┤
│                    平台桥接                            │
│          Android ADB / iOS WDA 统一抽象               │
├──────────────────────────────────────────────────────┤
│                    物理设备                            │
│          本地 USB 设备 / 云端设备                      │
└──────────────────────────────────────────────────────┘
```

## 规划能力

| 能力 | 说明 | 阶段 |
|------|------|------|
| AI 视觉驱动 | 基于屏幕截图理解 UI，自然语言操作与断言 | Phase 1 |
| 本地执行 | 单设备本地运行测试用例 | Phase 1 |
| 设备池化 | Hub Server 统一管理设备接入与分配 | Phase 1 |
| 远程执行 | 申请远程设备，连接后执行测试 | Phase 2 |
| 多设备并发 | batch 模式，多设备并行跑用例 | Phase 2 |
| 计划执行 | 声明式 `.plan.yml`，自动分配设备和账号 | Phase 2 |
| 账号池管理 | Test Server 中心化管理测试账号 | Phase 3 |
| 报告中心 | 测试报告上传、存储、可视化展示 | Phase 3 |
| Webhook 通知 | 执行完成自动通知（企微/钉钉等） | Phase 3 |
| 远程调试 | Web 投屏、ADB 终端、远程安装应用 | Phase 4 |
| 云端设备接入 | 对接 WeTest 等云测平台 | Phase 4 |

## 技术选型

- **语言**: TypeScript
- **AI 能力**: [Midscene.js](https://midscenejs.com/) — AI 驱动的 UI 自动化 SDK
- **平台**: Android (ADB) / iOS (WDA)
- **包管理**: pnpm workspace monorepo
- **服务通信**: REST API + WebSocket

## 项目结构（规划）

```
packages/
├── testing/
│   ├── core/              # 核心引擎
│   ├── cli/               # 命令行工具
│   └── server/            # 资源管理服务（账号、计划、报告）
└── hub/
    ├── server/            # 设备中心服务
    ├── node/              # 设备接入节点
    ├── client/            # 远程设备 SDK
    └── device-manager/    # 设备管理 Web UI
```

## 现状

 🚧 **项目处于规划/早期开发阶段，持续建设中...**

## License

MIT
