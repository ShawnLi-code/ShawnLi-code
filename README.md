# Shawn Li

**AI 应用测试 · 语音交互 · 测试开发**

我关注 AI 的回答和实际结果是否一致。语音助手说“已关灯”，我会核对工具参数和设备灯态。语音合成收到了首包，我还会检查整段音频能否完整返回。

## 测试平台

| 在线演示 | 可以看什么 |
| --- | --- |
| [**TestFlow ↗**](https://testflow.shawnli.xyz/) | 多角色对话批测、模型横评与提示词版本对比，观察流式语音合成的首包延迟。 |
| [**ZenithQA ↗**](https://zenithqa.shawnli.xyz/) | 管理测试用例与执行报告，通过跨接口传参串联业务流程，分别检查 HTTP 状态、业务码和返回字段。 |

两个平台的源码仓库均为私有，以上链接提供在线演示。

## 测试实践

- **大模型评测**　用同一组业务场景比较模型的回复质量、意图理解和自然度，结合延迟与成本评估选型。使用 LLM-as-a-Judge 辅助评分，人工复核质检异常。
- **语音与设备**　对照工具调用记录、设备指令和真机状态，排查漏调、误调及执行结果与回复不一致的问题。
- **性能与排障**　结合首音频延迟（TTFA）和完整流成功率评估 TTS 并发表现，结合话单、日志与 SIP 信令排查通话异常。

## 开源项目

| 项目 | 用途与技术 | 测试与发布 |
| --- | --- | --- |
| [**OfferRouter**](https://github.com/ShawnLi-code/OfferRouter) | 本地优先的 AI 岗位匹配与求职管理桌面应用 · Rust / Tauri 2 / SQLite | [模拟模型响应与数据校验](https://github.com/ShawnLi-code/OfferRouter/blob/main/src-tauri/src/tests.rs) · [发布流程](https://github.com/ShawnLi-code/OfferRouter/blob/main/.github/workflows/release.yml) · [官网下载](https://shawnli-code.github.io/offerrouter-site/) |
| [**opencode-glass**](https://github.com/ShawnLi-code/opencode-glass) | OpenCode 桌面主题与交互插件 · TypeScript / Vite | [Node.js 自动化测试与桌面验收脚本](https://github.com/ShawnLi-code/opencode-glass/tree/main/tests) |
| [**AuraQuota**](https://github.com/ShawnLi-code/AuraQuota) | 多平台 AI 额度监控与提醒 · Rust / Tauri 2 / React | [版本记录](https://github.com/ShawnLi-code/AuraQuota/releases) |
| [**agy-opencode**](https://github.com/ShawnLi-code/agy-opencode) | 面向 OpenCode 的 AI 工具协议适配插件 · TypeScript / ACP | [项目说明](https://github.com/ShawnLi-code/agy-opencode#readme) |

**常用工具**　Python · pytest · FastAPI · SQL · Docker · Linux · Wireshark · sngrep

<sub>联系：<a href="mailto:lixiang_tester@163.com">lixiang_tester@163.com</a></sub>
