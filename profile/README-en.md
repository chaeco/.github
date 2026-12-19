<img src="./icon.jpg" alt="Chaeco logo" width="128" height="128">

# Chaeco

[简体中文](./README.md) · **English** · [All repositories](https://github.com/orgs/chaeco/repositories)

We build TypeScript tools for Node.js and the browser. Pick one library for a specific task, or share a single route definition between your API and its documentation.

**Try it:** [Run the router example](https://github.com/chaeco/auto-router/tree/main/example) · [Generate sample docs](https://github.com/chaeco/auto-api-docs/tree/main/example)

<details open>
<summary><strong>Choose a tool</strong></summary>

| I want to… | Project | How it works |
| --- | --- | --- |
| Define endpoints with filenames | [auto-router](https://github.com/chaeco/auto-router) | Register routes at startup in Node.js or generate a route manifest at build time for a Fetch Worker. |
| Generate API docs | [auto-api-docs](https://github.com/chaeco/auto-api-docs) | Turn a route registry into OpenAPI, standalone HTML, a Postman collection or Markdown. |
| Browse a historical project | [jwt-permission](https://github.com/chaeco/jwt-permission) | No longer maintained. Kept for reference; not recommended for new projects. |
| Use SQLite in Node.js | [sqlo](https://github.com/chaeco/sqlo) | Define tables, write typed queries and run migrations with `node:sqlite`. |
| Log server requests | [logger](https://github.com/chaeco/logger) | Attach request context, redact sensitive fields and rotate files by size. |
| Log browser events | [lite-log](https://github.com/chaeco/lite-log) | Write to the console or a custom sink without a filesystem. |

</details>

<details open>
<summary><strong>Example: how do the docs stay in sync with the API?</strong></summary>

With the `/api` prefix, `get-users.ts` maps to `GET /api/users`. Once the Node.js app registers the route, the docs generator can read it directly. There's no second list of endpoints to maintain.

```mermaid
flowchart TD
    Files["Controller files"] --> Router["auto-router"]
    Router -->|Registered| Registry["app.$routes.all"]
    Registry --> Docs["auto-api-docs"]
    Routes["Existing route array"] --> Docs
    Docs --> Spec["OpenAPI · Postman"]
    Docs --> Page["HTML · Markdown"]
```

**A lock icon in the docs doesn't enforce access.** Upstream middleware verifies the JWT. Provide access rules explicitly or derive them from route metadata in your app; do not rely on labels in generated docs.

</details>

<details>
<summary><strong>Feedback and contributions</strong></summary>

Open an issue in the relevant repository with the package version, your Node.js or browser version, and a minimal example. Remove tokens, secrets and real user data first.

For pull requests, describe what changed, how it worked before and how you tested it. See each repository's `LICENSE` for its terms.

</details>
