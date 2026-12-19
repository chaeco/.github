<img src="./icon.jpg" alt="Chaeco 标志" width="128" height="128">

# Chaeco

**简体中文** · [English](./README-en.md) · [全部仓库](https://github.com/orgs/chaeco/repositories)

我们用 TypeScript 做 Node.js 和浏览器开发工具。你可以只选一个库，也可以让路由和 API 文档共用同一份定义。

**动手试试：** [运行路由示例](https://github.com/chaeco/auto-router/tree/main/example) · [生成示例文档](https://github.com/chaeco/auto-api-docs/tree/main/example)

<details open>
<summary><strong>按需求选工具</strong></summary>

| 你想做什么？ | 项目 | 用法 |
| --- | --- | --- |
| 用文件名定义接口 | [auto-router](https://github.com/chaeco/auto-router) | 在 Node.js 启动时注册路由，或为 Fetch Worker 在构建时生成路由清单。 |
| 从路由生成文档 | [auto-api-docs](https://github.com/chaeco/auto-api-docs) | 读取路由表，输出 OpenAPI、独立 HTML、Postman 集合或 Markdown。 |
| 查阅历史项目 | [jwt-permission](https://github.com/chaeco/jwt-permission) | 不再维护，仅供查阅，不建议新项目接入。 |
| 在 Node.js 中使用 SQLite | [sqlo](https://github.com/chaeco/sqlo) | 基于 `node:sqlite` 定义表、编写类型化查询和执行迁移。 |
| 记录服务端请求 | [logger](https://github.com/chaeco/logger) | 关联请求上下文，对敏感字段脱敏，按大小轮转日志文件。 |
| 记录浏览器事件 | [lite-log](https://github.com/chaeco/lite-log) | 输出到控制台或自定义接收器，无需文件系统。 |

</details>

<details open>
<summary><strong>一个例子：接口和文档如何保持一致？</strong></summary>

配置 `/api` 前缀后，`get-users.ts` 对应 `GET /api/users`。Node.js 应用注册成功后，文档生成器可以直接读取这条路由，不必再维护一份接口清单。

```mermaid
flowchart TD
    Files["控制器文件"] --> Router["auto-router"]
    Router -->|注册成功| Registry["app.$routes.all"]
    Registry --> Docs["auto-api-docs"]
    Routes["已有的路由数组"] --> Docs
    Docs --> Spec["OpenAPI · Postman"]
    Docs --> Page["HTML · Markdown"]
```

**文档里的锁图标不控制访问。** JWT 验证由上游中间件完成。应用应显式提供权限规则或从路由元数据生成规则，不依赖文档上的标记。

</details>

<details>
<summary><strong>反馈与贡献</strong></summary>

在对应仓库提交 Issue 时，请附上包版本、Node.js 或浏览器版本，以及能复现问题的最小示例。请先移除令牌、密钥和真实用户数据。

提交 Pull Request 时，请说明改动前后的行为和验证方法。各项目的许可证见仓库内的 `LICENSE`。

</details>
