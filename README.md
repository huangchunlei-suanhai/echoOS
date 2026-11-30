# echoOS

天枢相关设计、联调资料、演示页面和工作汇报的工作区。各目录按用途维护；跨仓源码引用以对应仓库与提交为准。

## 目录

| 路径 | 内容 | 维护入口 |
| --- | --- | --- |
| [CAX_UI](CAX_UI/README.md) | 天枢界面设计作品站 | source/ 原图和 catalog；导入脚本生成 public/ 页面资源 |
| [Code_Flow_Observatory](Code_Flow_Observatory/README.md) | 代码链路复盘页面 | app.js、data/、scripts/、evidence/ |
| [frontend_ai](frontend_ai/README.md) | 前端研发协议、界面设计、记忆与上下文设计 | 按主题索引查看当前版和历史版 |
| [sftg_report](sftg_report/README.md) | 周报、会议记录和季度汇总 | 按年、日期归档 |
| [tiangong_ai_group](tiangong_ai_group/AGENT_ARCHITECTURE_ABSTRACT.md) | Agent 架构总纲 | 该文档 |
| [skills](skills/write-meeting-note/SKILL.md) | 会议纪要 Skill | 各 Skill 自身的 SKILL.md |

## 维护约定

- 协议保留日期、阶段和版本；相同版本号若基线不同，按日期分别归档，并在索引里说明当前适用范围。
- 周报引用研发文档中的正式协议，避免把附件副本作为另一份维护入口。
- CAX_UI 的 public/pages.json 和 public/assets/pages/ 由 npm run import 生成；源码分支保留 source/ 原图，部署使用 dist/。
- Code Flow Observatory 的固定快照数据与证据属于可复盘材料；移动或再生成时核对脚本路径和源码提交。
- 移动文档时同步更新相对链接。跨仓链接依赖本机相邻工作区，独立克隆本仓时可能不可用。
