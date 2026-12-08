# CopperTwin / 铜双

> 从 `.eprj3` 版图到可追溯、可复验的 SI/PI 预检证据。

[![Contest](https://img.shields.io/badge/%E8%B5%9B%E9%A2%98-%E5%98%89%E7%AB%8B%E5%88%9BEDA%20AI%E7%94%9F%E6%80%81%E7%83%AD%E8%BA%AB%E8%B5%9B-0A7AFF)](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)

`#嘉立创EDA AI生态热身赛`

## 项目状态

**M1 · 立项与证据链脚手架（2026-12-08）**

CopperTwin 是面向嘉立创EDA专业版（EasyEDA Pro）的开源 SI/PI 预检工具与 Agent Skill。目标是让 AI 在修改版图前后得到同一套可量化、可复验的工程证据，而不是只凭截图或语言模型判断“看起来可以”。

## 要解决的问题

现有 EDA 工作流通常把 SI/PI 分成两个割裂阶段：

1. 版图工程师依赖经验检查线宽、参考平面、过孔和去耦；
2. 完整电磁仿真成本高，往往到样板回来后才暴露问题。

AI Agent 可以直接编辑 `.eprj3`，但如果缺少确定性检查和物理证据，自动修改会放大错误。CopperTwin 把“发现风险 → 解释原因 → 生成受控修改计划 → 修改后复验”固化成一条链。

## 计划交付

- 零第三方依赖解析 `.eprj3` / `.epcb2` 的真实铜皮、走线、过孔、焊盘和网络。
- 叠层感知的阻抗预检、换层/参考平面检查、通道损耗估算。
- 电源网络直流压降、载流余量和去耦网络阻抗预检。
- 可交互 HTML 证据报告与机器可读 `report.json`。
- 受控 `patch-plan.json`，由 Agent 通过嘉立创EDA CLI 执行并再次审计。
- MCP Server 与 `SKILL.md`，可接入主流 AI Agent。
- 至少 3 个可运行案例和固定验收阈值。

## 非目标与诚实边界

CopperTwin 的第一阶段不是 3D 全波求解器，也不替代厂商 DRC、IBIS-AMI 联合仿真、实测或专家签核。所有结论都会标注模型、输入假设和置信度；无法从工程文件证明的内容将明确标记为“需客户端/实测复核”。

## 开发记录

本项目在赛事期间新建并持续开发。提交前的验收结果、测试命令和限制见 `TARGET_ACCEPTANCE.md`、`EXPERIMENTS.md` 与 `docs/`。

## License

Apache-2.0
