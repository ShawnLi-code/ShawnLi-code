# Shawn Li

专注 **AI 语音交互与大模型应用质量工程**，同时独立开发 **Rust + Tauri 2 本地优先 AI 桌面工具** 与 Coding Agent 插件。

<p>
  <a href="https://shawnli-code.github.io/offerrouter-site/"><img src="https://img.shields.io/badge/OfferRouter-官网与三端下载-0f766e?style=flat-square" alt="OfferRouter 官网" /></a>
  <a href="https://github.com/ShawnLi-code/AuraQuota/releases"><img src="https://img.shields.io/badge/AuraQuota-AI%20额度悬浮监控-4338ca?style=flat-square" alt="AuraQuota Releases" /></a>
  <a href="https://testflow.shawnli.xyz/"><img src="https://img.shields.io/badge/TestFlow-在线%20Demo-334155?style=flat-square" alt="TestFlow Demo" /></a>
  <a href="https://zenithqa.shawnli.xyz/"><img src="https://img.shields.io/badge/ZenithQA-在线%20Demo-334155?style=flat-square" alt="ZenithQA Demo" /></a>
</p>

### 开源桌面应用与 Agent 工具

| 项目 | 定位与特点 | 技术栈 | 链接 |
| :--- | :--- | :--- | :--- |
| **OfferRouter** | 本地优先的 AI 求职选岗、3 档企业风控评估与多平台投递协同桌面端。单文件零端口运行、本地 SQLite 隐私存储、内置无头 CLI | Rust · Tauri 2 · SQLite | [官网](https://shawnli-code.github.io/offerrouter-site/) · [repo](https://github.com/ShawnLi-code/OfferRouter) · [release](https://github.com/ShawnLi-code/OfferRouter/releases) |
| **AuraQuota** | 极简毛玻璃 Windows 常驻悬浮工具，聚合 6 平台 AI 多账号配额监控（三态贴边窗口、低额度预警、DPAPI 本地加密） | Rust · Tauri 2 · React | [repo](https://github.com/ShawnLi-code/AuraQuota) · [release](https://github.com/ShawnLi-code/AuraQuota/releases) |
| **agy-opencode** | 基于 ACP 协议的 OpenCode 插件。本地 OpenAI-Compatible 桥接、多账号隔离、流式会话持久化与 Tool-Loop 代理 | TypeScript · ACP | [repo](https://github.com/ShawnLi-code/agy-opencode) |
| **opencode-glass** | OpenCode Desktop 毛玻璃主题与交互插件。动态模糊、滚动节流、几何缓存，内置 27 项自动化回归测试 | TypeScript · Vitest | [repo](https://github.com/ShawnLi-code/opencode-glass) |

### AI 语音与大模型评测

```text
语音网关 / 接入 ──▶ ASR 与 LLM 多轮对话 ──▶ 流式 TTS 首包时延（TTFA） ──▶ 接口与合规回归
```

- **对话评测**：多角色对抗批测、LLM-as-a-Judge 评分校准、Prompt 与模型版本回归。
- **语音与网关质控**：流式 TTS 首包时延（TTFA）与弱网观测，基于日志、话单及 Wireshark / sngrep 排查并发断连与链路异常。
- **测试工具化**：将接口回归、批测对比、压测记录与网关巡检工程化落地。

| 平台 | 说明 | 体验入口 |
| :--- | :--- | :--- |
| **TestFlow** | AI 对话批测与语音调试台。四角色自动对撞评测、多模型横评、Prompt 差异对比，集成流式 TTS 首包时延观测与网关巡检 | [在线 Demo](https://testflow.shawnli.xyz/) |
| **ZenithQA** | 测试管理与接口回归平台。HTTP / 业务码 / 合规拦截三层分离断言与链路阻断，覆盖场景回归、压测与缺陷跟踪 | [在线 Demo](https://zenithqa.shawnli.xyz/) |

<sub>TestFlow / ZenithQA 源码为私有仓库；在线演示均内置体验账号，登录页可直接进入。</sub>

### 技术栈

- **客户端与后端**：Rust（Tauri 2）、Python（FastAPI、pytest）、TypeScript（React）、SQLite、Docker
- **AI 与评测工程**：LLM-as-a-Judge 评测、流式语音链路观测（TTFA）、ACP / OpenAI-Compatible 协议
- **协议与排障**：HTTP / WebSocket、SIP / RTP、Linux 日志分析、Wireshark / sngrep

---

<sub>联系：<a href="mailto:lixiang_tester@163.com">lixiang_tester@163.com</a></sub>
