# ChatGPT-Share服务

ChatGPT-Share（服务端通常称为 Share-Server）是 ChatGPT 共享服务的账号与数据中枢，负责维护上游账号池、车队、用户与登录授权、会话记录、接口转发以及管理后台。它通常与 [Web-UI](/web-ui/) 一起部署：Web-UI 提供用户看到的网页，ChatGPT-Share 提供账号、会话、后台和全部接口能力。

> 本文面向部署与运维人员。用户入口的配置与使用方式，请参见 [Web-UI](/web-ui/)；如需对接自定义授权服务，请参见下文“登录与授权”章节。

## 功能特性

- **账号池与车队**：维护 ChatGPT 账号，支持批量添加、状态检测、可用性判断和额度查看。
- **用户与授权**：支持后台维护用户 Token，也支持接入已有用户系统或自定义授权服务；自定义 OAuth 可按需自动补建本地用户。
- **会话与历史**：可记录完整会话内容并支持本地分页，在账号异常、限流或不可用时提供历史内容回退和只读查看；支持关闭会话漫游。
- **接口转发**：统一承接聊天接口、实时连接、Pages / PPT 实时编辑、文件上传下载等请求，并转发到接入网关。
- **会话用量与计费**：支持 5 小时 / 7 天 USD 额度；仅 `auto`、名称以 `instant` 结尾的模型和高级限额兜底模型 `gpt-instant-fallback` 免费；支持重置已用额度，管理后台提供会话用量估算。
- **管理后台**：提供运行概览、账号管理、用户管理、会话管理、会话用量和系统设置等管理能力。
- **内容审核与频率限制**：可接入审核限流服务，按用户和模型控制请求频率，支持禁用指定模型和违禁词。
- **库文件清理**：可接入清理服务，定期清理账号侧上传的历史附件和图片。
- **API 对接**：可启用独立鉴权的管理接口，将账号、用户、会话等数据接入自有系统。

## 组件关系

组合部署时，Share-Server 与 Web-UI 共用同一套账号和车队数据：

```text
用户浏览器
    │  HTTPS
    ▼
Web-UI（用户网页入口，宿主机 8400）
    │
    │  页面、会话、文件等请求
    ▼
Share-Server（宿主机 8300 / 容器内 8001）
    ├── MySQL       账号、用户、会话等业务数据
    ├── Redis       会话缓存与运行数据
    ├── 审核限流    内容审核与请求频率限制
    ├── 库文件清理  历史文件清理
    └── 接入网关 ──> ChatGPT
```

- **Web-UI 无业务数据**：登录态保存在浏览器中，因此可以多实例部署；账号池和会话记录由 Share-Server 提供。
- **Share-Server 有状态**：MySQL 和 Redis 中保存业务数据，升级、迁移前需要备份。
- **接入网关是模型请求的出口**：Share-Server 通过 `CHATPROXY` 与 `AUTHKEY` 访问接入网关，本身不直接提供模型能力。
- **Web-UI 与 Share-Server 需要一起运行**：Web-UI 的接口、实时连接和车队列表请求都会在容器网络内转发到 Share-Server。

## 部署形态

推荐使用组合部署包，一次启动 Web-UI、Share-Server、MySQL、Redis、审核限流和库文件清理服务。Share-Server 和 Web-UI 默认使用镜像 `xyhelper/chatgpt-share-server:latest` 与 `ghcr.io/xyhelper/chatgpt-web-ui:latest`。部署完成后对外提供以下入口：

| 入口 | 宿主机端口 | 说明 |
| --- | --- | --- |
| Web-UI 用户入口 | `8400` | 用户聊天页，未登录时先展示车队列表 |
| Share-Server 旧版页面与管理后台 | `8300` | 管理后台路径为 `/xyhelper` |
| 库文件清理管理页 | `9900` | 路径为 `/gpt.html`，不需要时可关闭 |
| MySQL、Redis、审核服务 | 不映射 | 仅在容器网络内访问，不应暴露到公网 |

> **提示**
> 生产环境推荐只通过 `80/443` 反向代理对外提供 Web-UI，并单独用受保护的域名提供管理后台。不要长期将 `8300`、`9900` 直接暴露在公网。

## 部署前准备

- 一台 2 核 2G 以上服务器，推荐 Ubuntu 20.04 LTS 或更新版本；账号和并发较多时按实际需要提高配置。
- 已安装 Docker、Docker Compose、Git 和 curl。
- 一个可解析到服务器的域名，以及可用的 HTTPS 证书。
- 接入网关地址和对应的鉴权密钥（`CHATPROXY`、`AUTHKEY`）。
- 服务器能够访问接入网关；通常无需直接访问 ChatGPT 官网。
- 建议设置系统时区和时间同步，并仅放行 `22/80/443` 等必要端口。

常用初始化命令：

```bash
timedatectl set-timezone Asia/Shanghai
apt install ntpdate -y
ntpdate time.windows.com
```

## 安装

### 一键安装

```bash
curl -sSfL https://raw.githubusercontent.com/xyhelper/chatgpt-share-server-deploy/deploy/quick-install.sh | bash
```

脚本会创建部署目录、拉取镜像并启动整套服务。执行前请确认服务器已安装 Docker 和 Docker Compose，且当前用户具有部署权限。

### 手动安装

```bash
git clone -b deploy --depth=1 https://github.com/xyhelper/chatgpt-share-server-deploy.git chatgpt-share
cd chatgpt-share
./deploy.sh
```

安装完成后，在部署目录的 `docker-compose.yml` 中确认接入网关配置：

```yaml
environment:
  CHATPROXY: "https://gateway.example.com"
  AUTHKEY: "<你的接入密钥>"
```

修改后重启服务：

```bash
docker compose up -d --force-recreate chatgpt-share-server
```

## 首次启动后必做

部署完成后可以通过以下地址访问：

- 用户网页：`http://服务器IP:8400`
- 管理后台：`http://服务器IP:8300/xyhelper`
- 库文件清理页（如启用）：`http://服务器IP:9900/gpt.html`

管理后台初始账号为 `admin`，初始密码为 `123456`。首次登录后请立即修改密码，并完成以下安全设置：

1. **修改 Web-UI 的登录态密钥**：`FAKE_TOKEN_SECRET` 必须设置为随机值；使用默认占位值时，任何人都可能伪造登录态。具体位置和生成方式见 [Web-UI](/web-ui/) 的安全建议章节。
2. **修改后台登录态密钥**：将 `config.yaml` 中的 `modules.base.jwt.secret` 改为固定随机值，避免容器重启后管理员登录态失效。
3. **配置后台文件域名**：将 `config.yaml` 中的 `cool.file.domain` 改为管理后台实际对外的地址，否则后台上传的图片或文件会指向错误地址。
4. **设置数据库密码**：如果修改了数据库密码，请同步修改 `config.yaml` 中的 `database.default.pass` 与部署文件中的数据库密码。
5. **保护管理入口**：通过 HTTPS 反向代理访问管理后台，并按需增加 IP 白名单或 Basic Auth。库文件清理页同样需要保护。

修改 `docker-compose.yml` 或 `config.yaml` 后需要重启对应服务才会生效：

```bash
docker compose up -d --force-recreate chatgpt-share-server
```

## 配置说明

Share-Server 支持通过 `config.yaml` 和同名环境变量配置。**优先级为：`config.yaml` > 环境变量 > 默认值**。组合部署会将 `config.yaml` 挂载为容器内的 `/app/config.yaml`；同一个配置项两处都填写时，以 `config.yaml` 为准。

- `config.yaml` 中的键名区分大小写，例如应写 `CHATPROXY`，不要写成 `chatproxy`。
- 环境变量一般写在 `docker-compose.yml` 的 `environment` 中。
- 修改配置后需要重启服务才能生效。

### 接入与基础

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `CHATPROXY` | 必填 | 接入网关地址，模型请求最终转发到这里 |
| `AUTHKEY` | 必填 | 接入网关鉴权密钥，与 `CHATPROXY` 配套使用 |
| `PORT` | `8001` | 容器内监听端口；组合部署固定映射为 `8300:8001`，一般无需修改 |
| `ASSET_PREFIX` | 镜像内置 | 页面静态资源前缀 |
| `WSSERVER` | 镜像内置 | 页面使用的 WebSocket 服务地址 |
| `VOICESERVER` | 镜像内置 | 语音服务 WebSocket 地址，需能被浏览器直接访问 |
| `SHOWGPTSLIST` | `false` | 是否显示未被隔离的 GPTs 列表 |

### 登录与会话

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `OAUTH_URL` | 空 | 自定义授权服务地址；为空时使用内置用户校验，见下文“登录与授权” |
| `OAUTH_AUTO_CREATE_USER` | `false` | 自定义 OAuth 登录成功后，本地不存在该用户时自动补建用户记录；开启后可在后台单独设置额度和模型权限；不要与 `/auth/oauthfree` 同时开启 |
| `SESSION_MAX_AGE` | `720` | 登录会话最长存活时间，单位小时，默认 720 小时（30 天） |
| `PROHIBIT_MULTIPLE_LOGIN` | `false` | 为 `true` 时，同一个用户 Token 只能在一处保持登录 |
| `PROHIBIT_CONCURRENT_REQUEST` | `false` | 为 `true` 时，同一个用户 Token 的并发提问会被拒绝 |
| `ALLOW_DUPLICATE_USER_TOKEN` | `false` | 是否允许同一个用户 Token 在用户管理中重复添加 |
| `RECORD_CONVERSATION` | `false` | 是否记录会话内容；开启后可在账号异常时回退查看历史 |
| `CONVERSATION_LOCAL_DETAIL_TTL` | `5m` | 会话详情可直接从本地返回的时间窗；`0` 表示关闭，仅通过环境变量配置 |
| `DISALLOW_ROAM` | `false` | 为 `true` 时关闭会话漫游，用户换车后不能继续查看历史会话 |
| `ENFORCE_CONVERSATION_OWNERSHIP` | `false` | 为 `true` 时严格校验会话归属，用户只能访问和操作自己的会话 |
| `ALLOW_CHANGE_CAR_ON_429` | `false` | 遇到 429 时是否允许换车重试，通常需要同时开启 `RECORD_CONVERSATION` |
| `ConversationNotifyUrl` | 空 | 对话回调地址，配置后每次提问都会异步通知该地址 |
| `ConversationDoneUrl` | 空 | 对话结束回调地址；每轮对话完成、失败或客户端断开时异步通知，可用于释放外部并发名额 |
| `CONVERSATION_REFRESH_CRON` | 每 4 小时（`@every 4h`） | 会话列表刷新频率，仅通过环境变量配置；账号或会话较多时可适当降低频率 |

> **提示**
> `ENFORCE_CONVERSATION_OWNERSHIP` 默认为关闭。关闭时，列表仍按用户 Token 过滤，但知道会话 ID 的用户可以打开和操作该会话；开启后，非会话所属用户访问会返回 404。多用户共享时，建议在确认页面流程兼容后开启。

### 额度与后台

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `DEFAULT_QUOTA_5H_USD` | `0` | 会话默认 5 小时 USD 额度；`0` 表示不限量。用户管理页「默认额度」优先于该值 |
| `DEFAULT_QUOTA_7D_USD` | `0` | 会话默认 7 天 USD 额度；`0` 表示不限量。用户管理页「默认额度」优先于该值 |
| `QUOTA_USAGE_EVENT_RETENTION_DAYS` | `30` | 额度用量明细保留天数；`0` 表示不自动清理 |
| `CONVERSATION_USAGE_PRICING_URL` | 远程地址（镜像有兜底快照） | 会话用量估算使用的价格目录地址，仅通过环境变量配置 |
| `APIAUTH` | 空 | 管理 API 鉴权密钥；设置后启用 `/adminapi/chatgpt/*` 接口 |
| `CLOSE_ACCOUNT_ON_UNUSUAL_ERROR` | `false` | 遇到异常错误时是否停用当前账号，避免持续报错 |

### 审核、文件与清理

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `AUDIT_LIMIT_URL` | 空 | 审核限流服务地址；组合部署已内置并自动接通 |
| `LIBCLEANUPSERVER` | 空 | 库文件清理服务地址；组合部署已内置并自动接通 |

> **说明**
> 上述配置项可以通过 `config.yaml` 或环境变量设置，但组合部署中的审核限流、库文件清理地址默认通过环境变量接入；如果写入 `config.yaml`，会覆盖环境变量中的值。修改前请确认两者没有冲突。

## 账号与车队

账号与车队是共享服务的基础：

1. 在管理后台的账号管理中添加上游 ChatGPT 账号，支持单条添加和批量添加。
2. 系统会定期检测账号状态，后台可查看在线、下线、可用性和额度等信息。
3. 用户访问 Web-UI 后，会在车队列表中看到当前可用的车辆。
4. 用户选择车辆并登录后，后续聊天请求会使用该车辆对应的上游账号，但真实的账号凭据不会下发给用户。

![车队列表页面示例](image-1.webp)

如果开启了 `RECORD_CONVERSATION`，会话内容会保存在 Share-Server 中。账号异常或上游不可用时，系统会在权限范围内提供历史内容回退；这有助于用户继续查看已有记录，但不能替代上游账号本身。

## 登录与授权

### 使用内置用户校验

未配置 `OAUTH_URL` 时，登录由 Share-Server 内置的用户校验完成：

- 在管理后台的“用户管理”中创建用户 Token，并设置有效期。
- 用户访问 Web-UI，选择车辆后输入该 Token。
- Token 必须存在且未过期；登录成功后，Token 作为用户唯一标识参与会话隔离和额度统计。
- 同一个 Token 请勿随意更换或共享，否则会话归属和用量会发生变化。

### 对接自定义授权服务

如果已有用户系统，可以将 `OAUTH_URL` 指向自己的授权接口。登录时，ChatGPT-Share 会以 POST 表单方式向该地址发送以下字段，并依据返回结果决定是否放行：

| 参数 | 是否必需 | 说明 |
| --- | --- | --- |
| `usertoken` | 是 | 用户 Token，作为会话隔离和会话归属的依据 |
| `carid` | 是 | 车辆编号（车队名称） |
| 其他字段 | 否 | 登录页面提交的其他参数也会一并传递 |

成功响应示例：

```json
{
  "code": 1,
  "msg": "登录成功",
  "expireTime": "2026-12-31 23:59:59",
  "carid": "A01",
  "usertoken": "user-demo-token"
}
```

| 字段 | 是否必需 | 说明 |
| --- | --- | --- |
| `code` | 必需 | `1` 表示允许登录，其他值表示不允许 |
| `msg` | 可选 | 登录失败时展示给用户的提示信息 |
| `expireTime` | 可选 | 用户 Token 的过期时间 |
| `carid` | 可选 | 返回非空时会覆盖请求中的车辆编号 |
| `usertoken` | 可选 | 返回非空时会覆盖请求中的用户 Token |
| `isPlus` | 可选 | 用户类型标记，部分场景下用于车辆匹配；自动补建用户时会写入本地记录 |

> **注意**
> 自定义授权接口返回的 `usertoken` 是会话隔离的重要依据，同一用户的 Token 不要随意变化。

### 自动补建本地用户

对接自定义 OAuth 时，外部用户默认不会出现在本地用户管理中，管理后台也就无法为其单独设置额度或模型权限。开启 `OAUTH_AUTO_CREATE_USER` 后，登录成功且本地没有该用户时，会自动补建记录：

```yaml
OAUTH_AUTO_CREATE_USER: true
```

- 已存在的用户不会被覆盖；只补建缺失记录。补建后可在用户管理页查看和设置。
- 新用户默认允许全部模型，额度字段留空并使用全局默认额度，备注标记为“OAuth 自动创建”。
- `expireTime` 优先取 OAuth 返回值；未返回或无法解析时按 `SESSION_MAX_AGE` 计算。
- `isPlus` 取 OAuth 返回值。
- 补建失败只记录日志，不影响登录。

> **注意**
> 如果 `OAUTH_URL` 指向内置 `/auth/oauthfree`，不要开启 `OAUTH_AUTO_CREATE_USER`，否则每个新 token 都会创建一条用户记录。

### 公益模式

不需要注册、希望用户输入任意有效 Token 即可进入时，可以将 `OAUTH_URL` 指向内置免费模式：

```yaml
OAUTH_URL: "http://127.0.0.1:8001/auth/oauthfree"
```

免费模式会校验 Token 为 6～50 位字母数字组合；不传车辆编号时，系统会从可用车辆中自动选择。该模式适合公开体验环境，不适合需要严格用户归属、配额或审核控制的场景。使用免费模式时不要开启 `OAUTH_AUTO_CREATE_USER`。

### 通过接口直接登录

如果希望由自有系统生成登录链接，可以直接使用 `/auth/logintoken`。该接口会按当前 `OAUTH_URL` 校验用户，支持 GET 和 POST。

| 参数 | 是否必需 | 说明 |
| --- | --- | --- |
| `usertoken` | 是 | 用户 Token |
| `carid` | 是 | 车辆编号（车队名称） |
| `resptype` | 否 | 传入 `json` 时返回 JSON；其他值或不传时返回页面或跳转 |

GET 请求示例：

```text
https://chat.example.com/auth/logintoken?usertoken=user-demo-token&carid=A01&resptype=json
```

POST 使用相同参数。接口行为如下：

- 未传 `resptype` 或值不是 `json`：登录成功后跳转聊天页面，失败时在登录页面展示错误。
- `resptype=json`：登录成功返回 `{"code":1,"msg":"登录成功"}`，失败返回 `{"code":0,"msg":"登录错误提示"}`。

> **提示**
> 该接口会写入登录会话，请使用用户实际访问的域名。使用内置用户校验时，需要先在用户管理中添加有效的用户 Token。

## 管理后台

管理后台地址为 `http://服务器IP:8300/xyhelper`（配置域名后使用实际地址），初始账号 `admin`、初始密码 `123456`。

后台主要提供以下管理能力：

- **运行概览**：查看账号、用户、当日请求量和用量等统计信息。
- **账号管理**：添加上游账号、批量添加、状态检测、可用性和额度查看。
- **用户管理**：维护用户 Token、有效期、默认额度和批量额度设置，并支持重置已用额度。
- **会话管理**：按用户、账号、会话标题等条件查看会话记录。
- **会话用量**：按本地会话历史估算会话的输入、缓存输入 token 与费用。
- **系统设置**：维护站点参数，公告可通过参数 `notice` 配置，支持 HTML 内容。

初次登录后请尽快修改管理员密码；如果后台需要对外访问，请通过 HTTPS 反向代理，并限制访问来源。

![管理后台登录页](image.webp)

## 额度与用量

### 5 小时 / 7 天额度

当前版本中，5 小时和 7 天 USD 额度对普通聊天和工作会话都生效。仅 `auto`、名称以 `instant` 结尾的模型和高级限额兜底模型 `gpt-instant-fallback` 免费；其余模型会按价格目录将 token 换算为 USD。

- `DEFAULT_QUOTA_5H_USD` / `DEFAULT_QUOTA_7D_USD` 设置全局默认额度，`0` 表示不限量。
- 可在用户管理页设置默认额度，或为单个用户、批量用户单独设置额度；页面中设置的默认额度优先于环境变量。
- 普通聊天模型名会映射到对应的计价模型，例如 `gpt-6-2` → `gpt-6.2-sol`、`gpt-6-pro` → `gpt-6-astra`。
- 免费模型不会扣除额度，但仍会记录 token 用量。
- 多轮会话已有历史上下文按缓存输入单价估算，本轮新增输入按普通输入单价估算；新会话或本地没有会话历史时，只按当前请求估算。
- 历史内容全部按缓存命中处理是当前业务近似，不代表上游每轮一定命中缓存；缓存写入费未计入。

> **升级提示**
> 此前 5 小时 / 7 天额度只作用于工作会话；当前版本起普通聊天也会进入额度和费用统计。已经设置用户额度、且普通聊天使用非免费模型的部署，升级后会开始受额度限制，升级前请确认现有额度配置。

### 会话用量估算

管理后台提供“会话用量”，按开启会话记录（`RECORD_CONVERSATION`）后保存的本地历史，估算所有会话的普通输入、缓存输入、输出 token 和费用。

- 统计范围包含普通聊天和工作会话；`auto`、名称以 `instant` 结尾的模型和高级限额兜底模型 `gpt-instant-fallback` 免费，不计费用。
- 管理后台同时展示普通输入、缓存输入、输出 token 和估算 USD 费用，并可按会话查看缓存输入。
- 价格目录随镜像提供；默认从预设的远程地址同步，远程不可用时使用镜像内的价格快照。
- 如需更换价格目录，可通过环境变量 `CONVERSATION_USAGE_PRICING_URL` 指定。
- 系统每 10 分钟补算最近会话，也可以在后台手动重新计算。
- 估算结果不包含系统提示词、工具 schema、图片和隐藏推理；多轮历史按缓存命中估算，属于业务近似，不代表上游每轮一定命中缓存，也不能作为上游官方账单。

### 重置已用额度

用户管理页支持对单个用户或批量用户执行“重置已用”：

- 清空选中用户的 5 小时 / 7 天窗口已用金额和预占金额，并将窗口起点、重置时间改为当前时间起算。
- 不修改用户额度配置，也不删除历史用量事件。
- 只对已存在额度窗口的本地用户生效；从未产生用量的用户无需重置。
- 重置期间正在进行的请求仍会正常结算。

## 内容审核与频率限制

组合部署默认包含审核限流服务，由 `AUDIT_LIMIT_URL` 接入。它可以按“用户 Token + 模型”统计请求频率，并可选开启内容审核。

限流规则配置在部署文件的审核服务环境中：

```yaml
DEFAULT: "20/3h"      # 未单独配置的模型：每 3 小时最多 20 次
GPT-5-6: "60/3h"      # 模型 gpt-5-6：每 3 小时最多 60 次
GPT-5_5-WM: "60/3h"   # 模型名中的 . 在配置键中写作 _
```

- 配置键由模型名转为大写后，将 `.` 替换为 `_` 得到。
- 未单独配置的模型使用 `DEFAULT`。
- 将某个模型的值写成 `DISABLED` 可禁用该模型；请求会返回 403。
- 频率超限时返回 429，并给出可读的等待提示。
- 违禁词配置在 `data/auditlimit/keywords.txt`，每行一个词；命中后返回 400。
- 如果配置了 `AUDIT_LIMIT_URL` 指向外部审核服务，则内置审核限流配置和关键词文件不再生效。

无需审核限流时，可以移除 Share-Server 的 `AUDIT_LIMIT_URL` 配置；如需使用外部服务，请自行实现对应的审核接口。

## 文件与语音服务

- **文件上传与下载**：上传文件通过 Share-Server 转发到上游，服务本身不长期保存用户文件；大文件上传需要确保反向代理放宽请求体限制。
- **库文件清理**：开启 `LIBCLEANUPSERVER` 后，账号登录态刷新时会触发历史文件清理；清理服务的管理页位于 `9900` 端口的 `/gpt.html`，请保护该页面。
- **语音服务**：`VOICESERVER` 需要是浏览器可直接访问的 WebSocket 地址。使用默认服务时通常无需修改；自建语音服务后，将其指向对外可访问的 WebSocket 地址。

> **提示**
> 如果上传大文件失败，请优先检查反向代理的请求体大小限制；实时聊天的连接问题则需要检查 WebSocket 和流式响应配置。具体配置见 [Web-UI](/web-ui/) 的反向代理章节。

## 管理 API 对接

配置 `APIAUTH` 后，会在 `/adminapi/chatgpt/*` 下启用一组与后台管理功能对应的管理接口，用于接入自有系统：

```yaml
APIAUTH: "<足够长的随机密钥>"
```

调用时在请求头中携带：

```text
apiauth: <APIAUTH 的值>
```

该接口具备管理能力，不依赖后台登录态，请仅在受控网络或带白名单的反向代理后使用，不要直接暴露到公网。`APIAUTH` 为空时，对应接口不可用。

## 反向代理

用户入口推荐将域名反向代理到 Web-UI 的 `8400`，管理后台单独使用一个域名反向代理到 `8300`。

### Caddy 示例

```caddyfile
chat.example.com {
    reverse_proxy 127.0.0.1:8400
}

admin.example.com {
    reverse_proxy 127.0.0.1:8300
}
```

Caddy 会自动处理 WebSocket 升级。使用管理后台域名时，请同步更新 `config.yaml` 中的 `cool.file.domain`。

### Nginx 注意事项

如果你使用 Nginx，并需要直接代理旧版页面或后台，请至少确认：

- 反向代理传递 `Host`、`X-Forwarded-Proto` 等请求头。
- 为上传接口放宽 `client_max_body_size`。
- 为实时连接启用 WebSocket 升级。
- 对聊天流式响应关闭代理缓冲，避免用户侧迟迟收不到内容。
- 不要对动态接口和页面做 CDN 缓存。

Web-UI 用户入口的完整 Nginx 示例见 [Web-UI](/web-ui/) 的反向代理章节。

## 运行与维护

以下命令均在部署目录执行：

```bash
# 查看状态
docker compose ps

# 查看日志
docker compose logs -f chatgpt-share-server

# 重启
docker compose up -d --force-recreate chatgpt-share-server

# 停止
docker compose stop

# 启动
docker compose start
```

### 数据与备份

所有持久化数据都位于部署目录的 `data/` 下：

| 目录 | 内容 |
| --- | --- |
| `data/mysql` | 账号、用户、会话等业务数据 |
| `data/redis` | 缓存、会话和清理任务数据 |
| `data/chatgpt-share-server` | 运行数据与日志 |
| `data/auditlimit` | 违禁词表 |

备份或迁移时，请同时打包 `data/`、`config.yaml` 和 `docker-compose.yml`。升级 MySQL 大版本前必须先备份，因为数据文件升级后通常无法直接回退。

### 升级

组合部署默认启用了自动更新服务，会周期性拉取 `latest` 镜像。也可以手动升级：

```bash
docker compose pull
docker compose up -d
```

`./deploy.sh` 只拉取镜像，不会覆盖你修改过的 `docker-compose.yml` 和 `config.yaml`。如果同时需要更新部署文件，请先备份，再拉取并手工合并：

```bash
cp docker-compose.yml docker-compose.yml.bak
cp config.yaml config.yaml.bak
git pull --ff-only
# 按实际需要合并本地修改
./deploy.sh
```

> **注意**
> 不要使用 `git checkout .` 或 `git reset --hard` 来更新部署文件，这会清空你已设置的随机密钥、数据库密码和上传域名。

升级前建议先备份 `data/`。自动更新可能包含数据库结构变更，升级期间聊天或上传长连接也可能被重启打断。

## 安全建议

- 首次部署后立即修改后台默认密码。
- 将 `FAKE_TOKEN_SECRET`、`modules.base.jwt.secret`、`APIAUTH` 和数据库密码设置为独立随机值，不要使用默认值或示例值。
- 只对外开放 `80/443`；`8300` 和 `9900` 应通过 HTTPS 反向代理、VPN、IP 白名单或 Basic Auth 保护。
- 不要将数据库、Redis 和审核服务映射到公网。
- 使用 HTTPS，避免在不可信网络中使用明文 HTTP 登录。
- 为不同用户分配不同的用户 Token，不要共用 Token。
- 多用户场景下评估开启 `ENFORCE_CONVERSATION_OWNERSHIP`，并定期检查审核限流和额度设置。
- 妥善保管 `CHATPROXY`、`AUTHKEY`、用户 Token 和备份文件，不要在文档、工单或聊天中直接粘贴真实凭据。

## 常见问题

### 用户登录失败

- 使用内置校验时，确认用户 Token 已添加且未过期。
- 使用自定义授权时，确认 `OAUTH_URL` 可访问，且返回的 `code` 为 `1`。
- 确认所选车辆状态可用，且用户类型与车辆类型匹配。

### 请求返回 429 或 403

- 429 可能是请求频率超限，也可能是会话额度不足；请根据提示等待，或检查用户管理中的额度设置。
- 普通聊天和工作会话都会计入额度，仅 `auto`、名称以 `instant` 结尾的模型和高级限额兜底模型 `gpt-instant-fallback` 免费。
- 个人额度用尽时，提示会按界面语言显示车号和恢复时间，并说明是个人额度而不是共享账号（车辆）限额。
- 403 可能表示模型被 `DISABLED` 禁用、内容审核未通过，或用户/账号权限不足。

### 文件上传失败

优先检查反向代理的 `client_max_body_size` 是否过小。具体配置见 [Web-UI](/web-ui/) 的反向代理章节。

### 用户看不到车队或页面无法打开

先确认 Web-UI 与 Share-Server 是否都处于运行状态，并检查 `docker compose ps` 和服务日志。用户入口在 Web-UI，管理后台在 Share-Server；两者端口不同。

### 可以直接使用旧版页面吗

可以。访问 Share-Server 的 `8300` 端口即可使用旧版页面和管理后台；Web-UI 与旧版页面共用同一套数据。新部署建议以 Web-UI 作为用户入口。

### 可以部署多个 Web-UI 吗

可以。Web-UI 无业务数据，多个实例可以指向同一个 Share-Server。所有实例需使用相同的接入地址和登录态密钥，用户最终访问哪个实例由负载均衡决定。

## 相关文档

- [Web-UI](/web-ui/)：用户网页入门、运行模式、菜单配置、反向代理与健康检查
- [快速开始](/quick-start/)：组件关系与整体部署顺序
