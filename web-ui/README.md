# Web-UI 用户网页端

Web-UI 是 ChatGPT 共享服务的用户访问入口。它提供与 ChatGPT 网页一致的聊天界面，并把页面所需的接口、实时连接和文件请求统一转发到上游。在组合部署中，上游就是 [ChatGPT-Share](/chatgpt-share/) 服务端（下文也称 Share-Server）：Share-Server 负责账号池、用户、会话和管理后台，Web-UI 负责用户看到和操作的页面。

> 本文面向部署与运维人员。账号、用户、额度与计费、审核限流、管理后台等内容请参见 [ChatGPT-Share](/chatgpt-share/)。

## 功能特性

- **完整聊天页面**：提供与 ChatGPT 网页版一致的聊天体验，并支持根据配置显示或隐藏部分入口。
- **分享模式**：用户先选择车辆，再用用户 Token 登录；登录后进入聊天页面。
- **镜像模式**：完整代理上游，使用上游的真实登录态，适合直接接入兼容的 ChatGPT 上游。
- **无状态**：登录态保存在浏览器中，不需要持久化卷，升级后无需迁移数据。
- **请求转发**：页面所需的接口、实时连接和文件上传下载由 Web-UI 统一转发到上游。
- **模型与会话控制**：支持按配置合并模型目录、隐藏指定模型，并可在服务端忽略快速模式或强制替换思考等级。
- **历史回退**：会话不可用时可展示已有历史内容，账号或上游恢复后继续使用。
- **健康检查**：提供独立的 `/healthz` 探活端点，不渲染页面、不请求上游、不依赖登录态。
- **多实例友好**：多个 Web-UI 实例可以同时服务同一个 Share-Server。

## 与 ChatGPT-Share 的关系

组合部署时，用户只访问 Web-UI，管理后台仍在 Share-Server：

```text
用户浏览器
    │  HTTPS
    ▼
Web-UI（用户入口，宿主机 8400）
    │
    │  UPSTREAM_URL
    ▼
Share-Server（容器内 8001 / 宿主机 8300）
    ├── 账号池、车队与登录
    ├── 用户与会话数据
    ├── 管理后台 /xyhelper
    └── 接入网关 ──> ChatGPT
```

- **Web-UI** 负责页面展示、用户登录流程、请求转发和实时连接。
- **Share-Server** 负责账号、车队、用户 Token、会话记录和管理能力。
- **登录态在浏览器中**：Web-UI 不保存会话数据，因此不需要挂载数据卷。
- **Share-Server 不可用会导致页面无法正常使用**：在分享模式下，车队列表、登录和聊天请求都依赖 Share-Server。

## 部署前准备

- 一台可运行 Docker 的服务器；组合部署的服务器要求见 [ChatGPT-Share](/chatgpt-share/)。
- 已安装 Docker 和 Docker Compose。
- 一个可解析的域名以及 HTTPS 证书。
- 组合部署需要先准备好 Share-Server、接入网关和账号池。
- 单独部署时，需要已有可用的上游服务地址，且该服务需要兼容 Web-UI 使用的接口约定。

> **提示**
> 如果只是搭建一套完整的 ChatGPT 共享服务，建议直接使用组合部署，不需要单独安装本服务。组合部署会自动配置 Web-UI 与 Share-Server 的连接。

## 组合部署（推荐）

使用 [ChatGPT-Share](/chatgpt-share/) 中介绍的一键安装或手动安装方式即可同时部署 Web-UI 和 Share-Server。组合部署中，Web-UI 的关键连接已经预先配置：

```yaml
UPSTREAM_URL: "http://chatgpt-share-server:8001"
RUN_MODE: "share"
LOGIN_URL: "/list"
```

- `UPSTREAM_URL` 使用容器网络中的服务名，不需要填写宿主机端口或公网域名。
- 用户通过 Web-UI 的 `8400` 端口访问；管理后台仍然通过 Share-Server 的 `8300` 端口访问。
- 首次部署后必须修改 `FAKE_TOKEN_SECRET`，并建议隐藏不需要的页面入口。详见下文配置章节。
- 组合部署当前将 `SHOW_WORKSPACE` 设为 `false`，此时不合并模型目录，并隐藏车队列表中的 Codex 用量标签；如需合并模型目录，可以改为 `true`。

## 单独部署

如果已经有一套可用的 Share-Server，或希望将 Web-UI 接入其他兼容上游，可以只部署 Web-UI。

### 使用官方部署包

```bash
git clone https://github.com/xyhelper/chatgpt-web-ui-deploy.git
cd chatgpt-web-ui-deploy
```

编辑 `docker-compose.yml`，至少确认以下配置：

```yaml
environment:
  UPSTREAM_URL: "https://api.example.com"
  RUN_MODE: "share"
  LOGIN_URL: "/list"
  FAKE_TOKEN_SECRET: "<足够长的随机密钥>"
```

然后启动服务：

```bash
./deploy.sh
```

部署脚本会拉取最新镜像、重建容器并清理未使用的旧镜像；不会覆盖你修改过的 `docker-compose.yml`。启动后，示例配置访问 `http://服务器IP:8000`。

### 最小 Compose 示例

不借助部署脚本时，也可以直接使用镜像启动：

```yaml
services:
  chatgpt-web-ui:
    image: ghcr.io/xyhelper/chatgpt-web-ui:latest
    restart: unless-stopped
    ports:
      - "8000:80"
    environment:
      PORT: "80"
      UPSTREAM_URL: "https://api.example.com"
      RUN_MODE: "share"
      LOGIN_URL: "/list"
      FAKE_TOKEN_SECRET: "<足够长的随机密钥>"
```

```bash
docker compose up -d
```

> **说明**
> `UPSTREAM_URL` 在镜像中有默认值，但该默认值只适合演示或测试。正式部署必须改为自己实际可访问的上游地址，否则页面会打开，但接口请求会失败。

### 使用镜像

Web-UI 以 Docker 镜像形式发布，镜像地址为：

```text
ghcr.io/xyhelper/chatgpt-web-ui:latest
```

镜像已内置页面所需的资源，启动时不需要挂载静态文件；服务本身不保存用户数据，也不需要为登录态配置文件卷。

## 首次访问

### 分享模式

组合部署或使用 `RUN_MODE=share` 时，用户访问流程如下：

1. 打开 Web-UI 地址，例如 `https://chat.example.com`。
2. 未登录时会跳转到车队列表页面。
3. 选择一辆可用车辆。
4. 输入 Share-Server 中配置的用户 Token。
5. 登录成功后进入聊天页面。

用户 Token 由 Share-Server 管理；Web-UI 不负责创建用户或修改 Token。

### 镜像模式

`RUN_MODE=mirror` 时，Web-UI 完整代理上游。未登录时会跳转到默认登录页面，由用户填写上游的访问令牌或上游支持的登录信息。该模式适用于有自己的上游账号或已有登录体系的场景。

### 管理后台

管理后台不在 Web-UI 中。组合部署时，请访问 Share-Server 的：

```text
https://admin.example.com/xyhelper
```

管理后台的账号、用户、会话和审核配置，请参考 [ChatGPT-Share](/chatgpt-share/)。

## 运行模式

`RUN_MODE` 决定 Web-UI 的登录流程和请求行为，部署前需要根据使用场景选择。

| 模式 | 适用场景 | 未登录跳转 | 必配项 |
| --- | --- | --- | --- |
| `mirror` | 完整代理上游，适合已有真实登录态的上游 | `/auth/uilogin` | `UPSTREAM_URL` |
| `share` | 与 Share-Server 组合，用户先选车再输入用户 Token | `/list` | `RUN_MODE=share`、`UPSTREAM_URL`、`LOGIN_URL=/list`、`FAKE_TOKEN_SECRET` |
| `xymirror` | 镜像分享模式，使用独立登录页直接输入用户 Token | `/auth/mirrorlogin` | `RUN_MODE=xymirror`、`UPSTREAM_URL`、`LOGIN_URL=/auth/mirrorlogin`、`FAKE_TOKEN_SECRET` |

- **mirror**：默认模式，适合直接接入兼容的上游服务；不需要配置 `FAKE_TOKEN_SECRET`。
- **share**：组合部署使用的模式，客户端先展示车队列表，依赖 Share-Server 提供车辆和登录能力。
- **xymirror**：与 share 类似，同样使用用户 Token 登录，但不展示车队列表，而是使用独立登录页；适合不希望暴露车队列表的场景。

> **注意**
> `share` 和 `xymirror` 模式使用用户 Token 完成 Web-UI 本地登录，同时依赖 Share-Server 提供的上游账号登录态；请务必配置独立的 `FAKE_TOKEN_SECRET`。

## 配置说明

Web-UI 支持通过挂载的 `config.yaml` 或环境变量配置，优先级为：

```text
config.yaml（挂载） > 环境变量 > 镜像内置默认值
```

挂载时，配置文件在容器内的路径为 `/app/config.yaml`。日常部署通常直接使用环境变量即可；修改配置后需要重启或重建容器。

### 基础配置

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `80` | 容器内监听端口，必须与 `ports` 映射中的容器端口一致 |
| `UPSTREAM_URL` | 演示地址 | 上游服务地址，正式部署必须修改 |
| `RUN_MODE` | `mirror` | 运行模式，取值见上文 |
| `LOGIN_URL` | `/auth/uilogin` | 未登录时跳转的登录地址 |
| `FAKE_TOKEN_SECRET` | 镜像内置值 | 本地登录态密钥，仅 `share` / `xymirror` 使用；生产必须改为随机值 |
| `CLIENT_MAX_BODY_SIZE` | `512MB` | 请求体大小上限，支持 `KB/MB/GB` 后缀或纯数字；`0` 表示不限制 |

### 会话请求处理

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `IGNORE_FAST_SERVICE_TIER` | `false` | 设为 `true` 时，服务端在转发会话请求前移除 `service_tier:"fast"`，按默认标准模式处理；覆盖聊天、续传和会话初始化请求 |
| `FORCE_THINKING_EFFORT` | 空 | 非空时，服务端在转发会话请求前把请求中已有的思考等级替换为该值；原本没有该字段的请求不注入。建议值：`standard`、`extended`、`min`、`max`、`ultra`、`xhigh`、`zero` |

> **注意**
> 开启上述任一开关后，相关会话请求体必须是未压缩的合法 JSON，否则请求会返回 400。

### 模型目录

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SHOW_WORKSPACE` | `true` | 模型合并总开关。`true` 时合并聊天与工作模型目录；`false` 时不合并。该开关不再控制聊天/工作切换器的显示；设为 `false` 时车队列表中的 Codex 用量标签也会隐藏 |
| `HIDDEN_MODELS` | 空 | 从前端模型列表中隐藏的模型 slug，逗号分隔；不区分大小写，忽略空白和重复项。对聊天模型和工作模型列表均生效；隐藏默认模型时会自动回退到首个可见模型。只影响前端展示，不拦截会话请求继续使用这些模型 |

> **提示**
> 当前版本中，`SHOW_WORKSPACE` 不再用于显示或隐藏聊天/工作切换器。组合部署示例默认将其设为 `false`，因此默认不合并模型目录；需要合并时可以改为 `true`。
>
> `HIDDEN_MODELS` 示例：`gpt-6-2-thinking,gpt-6.2-sol-wm`。隐藏模型只影响模型选择列表，不会阻止已有会话或直接请求继续使用这些模型。
>
> 工作模型清单由 Web-UI 镜像内置，升级镜像后会更新。

### 页面入口显示

以下配置控制侧边栏入口是否显示，默认均为显示。`false` 只隐藏入口，不会改变用户权限；用户能否使用某项功能仍取决于账号和上游。

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SHOW_SCHEDULED_MENU` | `true` | 是否显示“已安排/定时任务”入口 |
| `SHOW_PROJECTS_MENU` | `true` | 是否显示“项目”分区 |
| `SHOW_LIBRARY_MENU` | `true` | 是否显示“资料库”入口 |
| `SHOW_PLUGINS_MENU` | `true` | 是否显示“插件”入口 |
| `SHOW_GPT_MENU` | `true` | 是否显示 GPTs 入口 |
| `SHOW_SITES_MENU` | `true` | 是否显示“站点”入口 |
| `SHOW_EXPLORE_MENU` | `true` | 是否显示“探索/更多”入口 |
| `SHOW_DOT_MENU` | `true` | 是否显示 Dot 入口 |

示例：

```yaml
environment:
  SHOW_PROJECTS_MENU: "false"
  SHOW_PLUGINS_MENU: "false"
```

> **提示**
> 不同账号类型和上游版本可能没有这些入口。即使配置为显示，如果账号本身没有对应能力，也可能看不到相应菜单。

### 实时连接与文件上传

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `WSSSERVER` | 镜像内置值 | 页面实时功能使用的 WebSocket 转发地址，需能被浏览器直接访问 |
| `UPLOAD_URL` | 空 | 文件上传方式；为空时由本服务转发上传 |
| `FILES_DISABLE_AUTH` | `false` | 关闭上传接口的登录校验，仅用于独立上传节点 |
| `FILES_CORS_ORIGINS` | 空；开启 `FILES_DISABLE_AUTH` 时默认为 `*` | 允许跨域上传的来源，多个用逗号分隔 |
| `FILES_CORS_ALLOW_CREDENTIALS` | `false` | 是否允许跨域上传携带 Cookie |

- **默认上传**：不配置 `UPLOAD_URL` 时，浏览器将文件上传到当前 Web-UI，由 Web-UI 转发到上游。这是推荐方式。
- **指定上传地址**：`UPLOAD_URL` 可以设置为另一个 Web-UI 实例的地址，让浏览器直接上传到该节点，用于大流量场景。
- **原始地址**：将 `UPLOAD_URL` 设为 `raw` 时，使用上游返回的原始上传地址；仅在浏览器能够直接访问上游存储时使用。

> **安全警告**
> 开启 `FILES_DISABLE_AUTH` 后，该实例的上传接口不再校验登录态，等于一个开放的上传转发器。它只能通过内网或防火墙限制访问，不能直接暴露到公网。`FILES_CORS_ORIGINS=*` 不能替代网络访问控制。

## 反向代理与 HTTPS

Web-UI 可以单独作为用户入口，推荐通过 HTTPS 反向代理访问。以下以 Caddy 为例：

```caddyfile
chat.example.com {
    reverse_proxy 127.0.0.1:8400
}
```

Caddy 默认会自动处理 WebSocket 和流式响应，适合作为推荐方案。

### Nginx 示例

```nginx
server {
    listen 443 ssl http2;
    server_name chat.example.com;

    # TLS 证书配置略

    client_max_body_size 512m;

    location / {
        proxy_pass http://127.0.0.1:8400;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_buffering off;
        proxy_request_buffering off;
        proxy_read_timeout 300s;
    }
}
```

需要重点关注：

- **上传大小**：不要使用 Nginx 默认的 1MB 限制；建议设置为 `512m`，实际可用大小还会受服务端和上游配置影响。
- **WebSocket**：实时聊天相关连接需要正确转发 `Upgrade` 和 `Connection` 请求头。
- **流式响应**：对聊天输出关闭 `proxy_buffering`，避免内容被代理缓存到响应结束才显示。
- **长连接超时**：适当延长 `proxy_read_timeout`，避免长回复或语音连接被提前断开。
- **动态接口不要缓存**：不要在 CDN 或反向代理上缓存页面、登录接口和聊天接口。
- **HTTPS**：语音输入等浏览器能力通常要求安全上下文；正式环境建议全程使用 HTTPS。

> **注意**
> 如果使用域名登录，请确保反向代理正确传递 `Host` 和 `X-Forwarded-Proto`。登录态与 Cookie 和当前域名绑定，域名或协议配置不一致时可能出现登录后反复跳转。

## 健康检查

`/healthz` 是独立探活端点，返回 `200` 和 `ok`，不会渲染页面、请求上游或检查登录态。它适合 Docker healthcheck、负载均衡和 Kubernetes 探针：

```bash
curl -i http://127.0.0.1:8400/healthz
```

不要使用 `/` 做健康检查。根路径需要渲染页面，未登录时还可能跳转登录页，无法准确反映服务是否存活。

## 运行与维护

### 查看状态与日志

```bash
docker compose ps
docker compose logs -f chatgpt-web-ui
```

### 升级

Web-UI 不保存业务数据，升级只需要更新镜像并重建容器：

```bash
docker compose pull
docker compose up -d
```

或使用部署脚本：

```bash
./deploy.sh
```

组合部署中的自动更新服务会按周期更新镜像。更新过程中正在进行的聊天或上传连接可能中断，建议在低峰期进行。

### 备份

Web-UI 不需要备份数据库，也不需要在容器中保留文件。需要备份的是：

- `docker-compose.yml`
- 挂载的 `config.yaml`（如果使用）
- 你自定义的反向代理配置

如果同时使用 ChatGPT-Share，请按照 [ChatGPT-Share](/chatgpt-share/) 的说明备份业务数据。

### 多实例部署

Web-UI 是无状态的，可以部署多个实例并指向同一个 Share-Server。多实例部署时请确保：

- 所有实例的 `UPSTREAM_URL` 指向同一个上游。
- 所有实例的 `RUN_MODE`、`LOGIN_URL` 和 `FAKE_TOKEN_SECRET` 完全一致，否则用户在不同实例间会出现登录态不匹配。
- 负载均衡不需要额外的会话保持，但应允许 WebSocket 和长连接。

## 安全建议

- **修改 `FAKE_TOKEN_SECRET`**：使用随机值，例如 `openssl rand -hex 32`。使用默认值等同于公开登录密钥。
- **全实例统一密钥**：多个 Web-UI 实例必须使用相同密钥；多人知道密钥时，应视为该部署的登录态凭据，及时更换。
- **使用 HTTPS**：登录态保存在浏览器 Cookie 中，不安全的 HTTP 连接可能导致凭据泄露。
- **保护上游和管理后台**：Share-Server 的管理后台位于 `8300`，应通过 HTTPS 反向代理、IP 白名单或 Basic Auth 保护，不要直接暴露。
- **不要公开管理端口**：MySQL、Redis、审核服务和管理后台都不应直接映射到公网。
- **控制上传节点**：开启 `FILES_DISABLE_AUTH` 的实例只能用于受控网络，不能作为公网用户入口。
- **定期检查用户 Token**：在 Share-Server 中及时停用或删除不再使用的用户 Token。
- **不要记录敏感信息**：日志、工单和文档中不要保存用户 Token、Cookie 或 `FAKE_TOKEN_SECRET`。

## 常见问题

### 页面能打开，但接口全部报错

检查 `UPSTREAM_URL` 是否仍为占位地址，以及服务器能否访问该地址。容器日志通常会显示连接错误或上游返回的错误：

```bash
docker compose logs -f chatgpt-web-ui
```

### 登录后反复跳回登录页

常见原因包括：

- `RUN_MODE` 与当前部署方式不匹配，例如 share 模式却指向了不支持该登录方式的上游。
- `LOGIN_URL` 与运行模式不对应。
- 修改了 `FAKE_TOKEN_SECRET` 或与上游的登录态不匹配。
- 反向代理没有正确传递 Host、Cookie 或 HTTPS 协议。
- 浏览器使用了旧的域名或协议访问。

### 上传文件提示 413 或失败

检查 Nginx 的 `client_max_body_size` 是否过小。Web-UI 自身的请求体上限由 `CLIENT_MAX_BODY_SIZE` 控制，前置代理的限制不应小于它。大文件上传还依赖上游服务的能力，请确保上游和反向代理都能处理较大的请求体。

### 实时功能或语音连接失败

检查反向代理是否转发 WebSocket，并确认 `WSSSERVER` 对应的地址以及 Share-Server 中的语音服务地址能被浏览器直接访问。对于 Nginx，需要配置 `Upgrade` 和 `Connection` 请求头；对于 CDN 或防火墙，需要允许 WebSocket 和长连接。

### 某些侧边栏入口看不到

如果配置项已经是 `true` 仍看不到，通常是因为当前账号类型或上游版本没有该能力，而不是隐藏开关失效。可以切换到支持的账号进行确认。

### 为什么关闭 `SHOW_WORKSPACE` 后仍能看到聊天/工作切换器

当前版本中，`SHOW_WORKSPACE` 是模型合并总开关，不再控制聊天/工作切换器的显示。关闭它不会隐藏该切换器。关闭时模型目录不合并，车队列表中的 Codex 用量标签也会隐藏。

### 修改密钥后用户需要重新登录吗

需要。`FAKE_TOKEN_SECRET` 同时用于生成本地登录态和校验登录态。修改后，已有本地登录态会失效，用户重新登录即可。

### Web-UI 能单独使用吗

可以。使用 `RUN_MODE=mirror` 并配置可用的上游即可单独运行；但如果要使用车队列表、用户 Token 登录和 Share-Server 的账号池，需要使用 `share` 模式并连接 Share-Server。

## 相关文档

- [ChatGPT-Share](/chatgpt-share/)：账号池、用户授权、额度与计费、会话与管理后台
- [快速开始](/quick-start/)：组件关系与部署顺序
