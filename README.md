# 👋 你好，我是 Yang David（COS85-Coder）

**环境监测专业在读 × AI 辅助独立开发者。**
我把细分场景里真实存在的痛点，做成打开网页就能用、离线也能跑的开源小工具。

---

## 🚀 精选项目

| 项目 | 解决什么问题 | 亮点 | 链接 |
|---|---|---|---|
| **[LabLedger](https://github.com/COS85-Coder/LabLedger)**<br>实验室仪器与标物台账预警系统 · v0.2 | 实验室用 Excel 管仪器校准周期、标准物质有效期和人员上岗证，换人交接容易漏、到期没人提醒，评审或检查时才发现超期 | 仪器设备、标准物质/试剂、人员上岗证三类台账统一管理；自动统计已过期 / 7 天内 / 30 天内到期；二维码标签手机扫码查状态；游客 / 实验员 / 管理员多角色权限；明面操作日志 + 底层 SHA-256 哈希链与 HMAC 封印的防篡改黑匣子日志；FastAPI + SQLite，Windows 双击一键启动，数据只存在本地 `data/` 文件夹 | [下载 Windows 一键版](https://github.com/COS85-Coder/LabLedger/releases/latest) |
| **[EnvMonitor-Auditor](https://github.com/COS85-Coder/EnvMonitor-Auditor)**<br>环境监测报告批量修约与自查助手 · v1.2 | 监测报告结果表里最容易被审核挑出的细节：Excel 的 `ROUND` 不是 GB/T 8170「四舍六入五成双」、未检出写法因介质而异、先修约再判定、室内空气验收忘扣室外本底 | 按十进制逐位修约；内置 GB 3838-2002、GB 8978-1996、GB/T 18883-2022、GB 55016-2021 四套规则包，可克隆自定义并导入导出 JSON；粘贴 / 导入时自动识别对应国标；扣除室外本底（氡除外）、按房间汇总、平行样相对偏差质控；判定一律用修约前原始值；纯前端离线 PWA，数据不上传 | [在线体验](https://cos85-coder.github.io/EnvMonitor-Auditor/) |
| **[OC-Card-Studio](https://github.com/COS85-Coder/OC-Card-Studio)**<br>OC 设定卡工坊 | OC 设定卡、扩列条、画师约稿价目表通常要会用专业设计软件才能做出来 | 二游官宣风多种模板；3 大模式；高清 PNG 导出（3:4 画幅可达 2400 × 3200）；JSON 档案保存 / 读取；手机端长按保存；纯离线单文件，立绘不上传 | [在线体验](https://cos85-coder.github.io/OC-Card-Studio/) |
| **[Whale-Pet](https://github.com/COS85-Coder/Whale-Pet)**<br>鲸娘桌宠 | 想要一个能常驻桌面、会对话、有状态的 AI 桌宠 | Electron 透明置顶、鼠标穿透；Live2D 与 Q 版两套皮肤；接任意 OpenAI 兼容大模型；六区触摸反应；SQLite 存储随时间衰减的情绪数值；可接 QQ（NapCat / 官方 Bot）；后端打包成 exe，免装 Python | [源码与说明](https://github.com/COS85-Coder/Whale-Pet) |
| **[pet-kb](https://github.com/COS85-Coder/pet-kb)**<br>桌宠问题库 | 做桌宠时反复遇到的问题（透明窗穿透、动画帧、Live2D 加载、素材生成……）分散在各处，不好查 | 把掘金公开文章（只保留标题、链接、摘要并标注出处）与 Whale-Pet 开发中真实踩过的坑整理成结构化数据；按技术栈和主题打标签；附自包含的静态查询页；脚本只用 Python 标准库 | [在线查询页](https://cos85-coder.github.io/pet-kb/) |

## 🎯 我在做什么

- **环境监测与实验室效率工具**：把标准条款里的修约、未检出、限值判定等规则，变成可以批量执行、能在报出前自查的工具。
- **纯前端、零依赖的离线小工具 / PWA**：不装软件、不注册，电脑和手机浏览器直接打开，数据留在本机。
- **AI 辅助独立开发与开源实践**：用 AI 协助写代码和文档，把开发中遇到的问题和解决办法整理出来开源，供同样不会写代码的人参考。

## 💬 反馈与交流

- 发现 Bug、限值或条款有出入，想要补充新的标准规则包，或者有工具点子，欢迎到对应项目的 [Issues](https://github.com/COS85-Coder/EnvMonitor-Auditor/issues) 里留言。
- 觉得哪个工具有用，点个 ⭐ Star 就是对我最大的鼓励。
