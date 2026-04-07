# 🏹 开源猎人 | Repo Hunter
 Hunting the best of GitHub with AI. | 每日 AI 精选 GitHub 硬核开源项目。Join us on Telegram: https://t.me/OpenSource_Hunter


> **利用 Go + Gemini AI 每日自动狩猎 GitHub 上最硬核的开源项目。**

[![Telegram Channel](https://img.shields.io/badge/Telegram-Channel-blue?style=for-the-badge&logo=telegram)](https://t.me/OpenSource_Hunter)
[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=for-the-badge&logo=go)](https://go.dev/)

## 🌟 为什么关注我们？

GitHub 每天产生数以千计的仓库，作为开发者，我们没有时间一一筛选。**Repo Hunter** 旨在解决信息过载：

- **自动化筛选**：基于 Star 增长率、活跃度和技术质量进行多维度抓取。
- **AI 硬核摘要**：由 Gemini 1.5 Pro 生成 50 字以内的中文摘要，直击项目痛点。
- **专注领域**：侧重于 #网络安全、#Go语言、#云原生、#生产力工具。
- **无废话推送**：拒绝广告，每日仅推 3-5 条最优质的“猎物”。

## 📬 订阅方式

由于 GitHub 动态具有滞后性，所有实时狩猎结果将第一时间推送到 Telegram 频道：

👉 **[点击加入：开源猎人 Telegram 频道](https://t.me/OpenSource_Hunter)**

---

## 🛠 技术实现 (How it works)

本项目自主开发，运行于海外 VPS。

1. **Collector**: 使用 Go 协程并发轮询 GitHub API。
2. **AI Summarizer**: 请求至 Gemini API 进行内容提炼。
3. **Publisher**: 自动调度发送逻辑，确保推送频率符合开发者作息。

## 🤝 贡献与建议

如果你有好的开源项目推荐，或者对自动化逻辑有改进建议，欢迎提交 Issue。

---
*保持好奇，持续狩猎。*
