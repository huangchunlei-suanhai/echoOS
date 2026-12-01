# 天枢 Skill/Tool 能力总览：正式前端联调说明

本说明只涉及“Skill能力”和“Tool能力”两个控件。能力目录表示**当前部署的后端版本支持的能力**，不是当前会话可立即执行的工具集合。简易前端已完成验收；正式前端与 Java 登录链路仍需联调。

## 接入前提

- 使用已部署本功能的天枢实例；正式接口仅在 `AI_CONVERSATION_MODE=production` 且 Java 用户详情校验可用时开放。确认目标实例的 `/openapi.json` 包含下表路径。开发端口与稳定端口由部署决定，不要在前端写死 `8091` 或 `8094`。
- 沿用现有正式联调方式：浏览器登录 Java 平台后，向天枢 REST 请求添加 `token: <平台登录token>`。不传浏览器自填的用户 ID、SSH 用户名，也无需先创建会话。
- 跨域访问时，天枢及其前置网关都要允许正式前端 Origin、`GET`、`OPTIONS` 和 `token` 请求头；前端请求不带 Cookie 凭据。

## 启动联调后端

复用开发端口 `8094`，不另开 `8096`。先停止当前占用 `8094` 的 local 调试网关和配套 `8112` 简易调试页，再从包含能力目录代码的开发工作区启动 `production` 模式网关。稳定服务 `8091` 保持运行，不要让两个实例共用数据目录。

先确认根目录 `.env` 已配置可用的 `JAVA_USER_DETAIL_URL`、`OPENAI_API_KEY` 和模型参数；不要把凭据贴入命令或联调群。使用独立数据目录，并将前端实际 Origin 填入 CORS 配置：

```bash
cd /home/TianShu/develop/sftg_ai_backend
mkdir -p /home/data/tianshu-agent-capabilities-dev
HOST=0.0.0.0 \
PORT=8094 \
AI_CONVERSATION_MODE=production \
AGENT_DATA_ROOT=/home/data/tianshu-agent-capabilities-dev \
AI_DEPLOYMENT_ID=capabilities-integration-dev \
CORS_ALLOW_ORIGINS=https://frontend.example.com \
CORS_ALLOW_ANY_ORIGIN=false \
scripts/run_gateway.sh
```

启动前确认 `8094` 已释放，且运行账号有权写入联调数据目录。将示例 `https://frontend.example.com` 替换成正式前端页面的真实 Origin（协议、域名和端口，不含路径）。浏览器仍通过现有 HTTPS AI 网关入口访问；联调期间该入口应转发到本机 `8094`，并允许 `OPTIONS`、`GET` 和 `token` 请求头。不要把 `0.0.0.0` 当作浏览器访问地址。启动后从该实例的 `/openapi.json` 确认存在下方两个路由，再由前端用真实 Java 登录 token 调用。结束联调后停止该开发实例；`8091` 稳定服务不受影响。

前端联调前需要后端提供：可访问的 HTTPS AI 网关地址、已部署能力接口的后端版本、允许的前端 Origin，以及本说明中的接口与响应契约。`capability_overview_ui_prototype.html` 是静态样式稿，不是接口服务，也不需要部署到后端。

## 接口

| 操作 | 方法和路径 | 说明 |
| --- | --- | --- |
| 获取目录 | `GET /api/ai/capabilities` | 一次返回 Tool 与 Skill 元数据，不含 Skill 正文 |
| 获取正文 | `GET /api/ai/capabilities/skills/{package}/content?cursor={cursor}` | 点击展开时调用；首请求不传 `cursor`，之后按 `next_cursor` 逐页请求 |

两接口均返回 `Cache-Control: no-store`。`package` 来自目录响应，作为单个路径段使用前须 `encodeURIComponent`。每次打开或刷新控件重新请求目录；不要维护静态 Tool 名称表。

请求示例（`<AI网关地址>` 与 `<平台登录token>` 使用联调环境实际值）：

```http
GET <AI网关地址>/api/ai/capabilities
token: <平台登录token>
```

目录响应结构（仅示意，条目数量和版本以实际响应为准）：

```json
{
  "schema_version": 1,
  "generated_at": "2026-11-27T12:00:00+08:00",
  "catalog_version": "sha256:...",
  "tools": [{
    "category": "skill",
    "title": "读取 Skill 正文",
    "name": "skills.read",
    "description": "...",
    "availability": "task_required",
    "risk": "low",
    "task_scoped": true
  }],
  "skills": [{
    "package": "repository:example",
    "name": "example",
    "title": "示例 Skill",
    "description": "...",
    "version": "sha256:...",
    "content_sha256": "...",
    "main_resource": "SKILL.md"
  }]
}
```

`availability` 是**条件代码**，当前可能为 `task_required`（需要任务）、`task_and_scene_required`（需要任务和场景）、`task_and_cgraph_runner_required`（还需 CGraph 执行器）。它不代表已通过权限、审批或运行环境检查。`generated_at` 是本次目录生成时间，不是各 Skill 文件的修改时间。`catalog_version` 用于判断目录内容是否变化；Skill 的 `version` 来自包内容指纹。

正文响应包含 `package`、`resource`、`contents`、`content_sha256`、`start`、`end`、`next_cursor` 等字段。按顺序拼接各页 `contents`；`next_cursor` 为 `null` 时结束。正文可能包含 YAML frontmatter，展示时使用 `textContent` 或安全 Markdown 渲染，不能直接拼接 `innerHTML`。目录刷新或用户身份变化后，丢弃尚未完成的旧请求及已缓存正文。

## 页面与错误处理

- “Skill能力”：展示列表、标题、描述、版本和目录刷新时间；正文仅在用户展开时读取。
- “Tool能力”：按 `category` 分组，展示 `title`、`name` 和可用条件；`skills.*` 作为 Tool 正常显示，Skill 包只在 Skill 列表显示。
- 两控件均需有加载中、空目录和请求失败状态。正文需有加载中、读取失败、内容过长和重试状态；限制页面累计展示长度。内容或目录变化导致游标失效时，清空本次正文并提示重新加载。
- 无效或过期 token 返回 `401`；正式模式未启用返回 `404`；目录生成失败返回 `503`。正文不存在或游标无效目前返回 `404`，超过后端单资源限制返回 `413`。不要把这些错误当作空目录。

## 联调验收

1. 使用真实平台账号登录，在目标正式模式实例上分别打开两个控件，确认目录与当前部署版本一致；刷新后重新请求并显示时间。
2. 展开一条 Skill，确认正文按需加载、分页完整、特殊字符原样显示；再验证空目录、接口失败、超长内容和 token 过期时的页面状态。
3. 核对 Tool 标题、名称和可用条件的显示；切换账号或退出登录后，旧账号的请求结果不得回填页面。

本说明承接既有正式前端的 Java token、网关与 CORS 约定；会话、WebSocket 和长期记忆接口不在本次联调范围。历史协议参考：[11 月 26 日正式前端联调协议](https://github.com/huangchunlei-suanhai/echoOS/blob/develop/sftg_report/2026/week/1126%E5%A4%A9%E6%9E%A2%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E4%B8%8E%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AE%A1%E7%90%86%E5%9F%BA%E7%A1%80%E7%89%88-%E6%AD%A3%E5%BC%8F%E5%89%8D%E7%AB%AF%E8%81%94%E8%B0%83%E5%8D%8F%E8%AE%AEv1.0.0.md)。相关后端说明见 [Skill/Tool 开发总览](AGENT_SKILLS_AND_TOOLS.md) 和 [网关维护说明](GATEWAY_OPERATIONS.md)。
