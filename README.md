# Shawn Li

专注 **AI 语音交互与大模型应用测试**，主要方向为端到端语音链路质控、多轮对话评测与测试工具研发，业余开发 Coding Agent 相关插件。

### 工作范围

```text
语音网关 / 接入 ──▶ ASR 与 LLM 多轮对话 ──▶ 流式 TTS 首包时延（TTFA） ──▶ 接口与合规回归
```

- **对话评测**：多角色对抗批测、LLM-as-a-Judge 评分校准、Prompt 与模型版本回归。
- **语音与网关质控**：流式 TTS 首包时延（TTFA）与弱网观测，基于日志、话单及 Wireshark / sngrep 排查并发断连与链路异常。
- **测试工具化**：将接口回归、批测对比、压测记录与网关巡检工程化落地。

### 项目

| 项目 | 说明 | 链接 |
| :--- | :--- | :--- |
| **TestFlow** | AI 对话批测与语音调试台。四角色自动对撞评测、多模型横评、Prompt 差异对比，集成流式 TTS 首包时延观测与网关巡检 | [repo](https://github.com/ShawnLi-code/testflow) · [demo](https://testflow.shawnli.xyz/) |
| **ZenithQA** | 测试管理与接口回归平台。HTTP / 业务码 / 合规拦截三层分离断言与链路阻断，覆盖场景回归、压测与缺陷跟踪 | [repo](https://github.com/ShawnLi-code/zenith-qa-platform) · [demo](https://zenithqa.shawnli.xyz/) |
| **agy-opencode** | 基于 ACP 协议的 OpenCode 插件。本地 OpenAI-Compatible 桥接、多账号隔离、流式会话持久化与 Tool-Loop 代理 | [repo](https://github.com/ShawnLi-code/agy-opencode) |
| **opencode-glass** | OpenCode Desktop 玻璃风格主题与交互插件。动态模糊、滚动节流、几何缓存，附带自动化回归测试 | [repo](https://github.com/ShawnLi-code/opencode-glass) |

<sub>TestFlow / ZenithQA 在线演示均内置体验账号，登录页可直接进入。</sub>

### 技术栈

- **开发**：Python（FastAPI、pytest）、TypeScript（React）、SQLite、Docker
- **协议与排障**：HTTP / WebSocket、SIP / RTP、Linux 日志分析、Wireshark / sngrep
- **AI 相关**：LLM-as-a-Judge 评测、流式语音链路观测、ACP / OpenAI-Compatible 协议

---

<sub>联系：<a href="mailto:lixiang_tester@163.com">lixiang_tester@163.com</a></sub>
