# Cloudflare Workers 反代 Telegram Bot API 教程

> 适用于国内服务器（如阿里云中国区）无法直接访问 Telegram API 的场景，通过 Cloudflare Worker 做反向代理，让 Hermes Agent 能够正常连接 Telegram Bot。

---

## 背景

国内服务器（阿里云、腾讯云等）存在以下问题，导致无法直接访问 Telegram API：

| 问题 | 说明 |
|------|------|
| **DNS 污染** | 运营商 DNS 将 `api.telegram.org` 解析到错误的 IP（如 Facebook IP） |
| **TCP 阻断** | 即使手动指定正确 IP，TCP 连接到 Telegram 服务器也会被重置 |
| **SNI 阻断** | TLS 握手中的 SNI 暴露目标域名，直接被拦截 |

由于 Telegram 在国内完全没有节点，任何直连方案都不可行。**解决方案**：利用 Cloudflare Worker 做反向代理。

---

## 原理

```
┌──────────────┐      HTTPS       ┌─────────────────────┐     HTTPS     ┌───────────────────┐
│  国内服务器    │ ──────────────→ │  Cloudflare Worker   │ ────────────→ │  api.telegram.org │
│ (Hermes Agent)│ ←────────────── │  tg.mybb-jy.top      │ ←──────────── │  (Telegram API)   │
└──────────────┘                  └─────────────────────┘               └───────────────────┘
```

**关键点**：

1. **国内服务器 → Cloudflare Worker**：Cloudflare CDN 在国内有节点（北京、上海等），网络可达
2. **Cloudflare Worker → Telegram API**：Worker 运行在 Cloudflare 边缘节点，可以访问国外任意 API
3. **Worker 充当中间人**：接收你的请求，原样转发给 `api.telegram.org`，再把响应回传

**为什么可行**：
- Cloudflare 的 Anycast 网络在中国有大量边缘节点
- 从国内到 Cloudflare 的连接质量很好（走 CN2/IPLC 等优质线路）
- Worker 的出口 IP 是 Cloudflare 的 IP，不受国内限制

---

## 前提条件

在开始之前，请确保你有：

- [x] **Cloudflare 账号**（免费版即可）
- [x] **一个已托管在 Cloudflare 的域名**（如 `mybb-jy.top`）
- [x] **Cloudflare API Token**（需要以下权限）：
  - `Account > Workers Scripts > Edit`
  - `Zone > DNS > Edit`
- [x] **Hermes Agent 已安装**（`pip install hermes-agent` 或其他安装方式）
- [x] 了解你的 Cloudflare **Account ID** 和 **Zone ID**

### 如何获取 Account ID 和 Zone ID

**Account ID**：
1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 点击右侧栏的 **"Workers & Pages"**
3. 在 URL 中可以看到 Account ID：`https://dash.cloudflare.com/{account_id}/workers`

**Zone ID**：
1. 登录 Cloudflare Dashboard
2. 选择你的域名（如 `mybb-jy.top`）
3. 在 **Overview** 页面右侧栏可以看到 **Zone ID**

**API Token**：
1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/profile/api-tokens)
2. 点击 **"Create Token"**
3. 选择 **"Edit Cloudflare Workers"** 模板（已包含 Workers Scripts 权限）
4. 额外添加权限：`Zone > DNS > Edit`，并限定到你的域名
5. 创建后保存好 Token（只显示一次）

---

## 步骤

### 步骤 1：创建 Worker 脚本

Worker 脚本是反代的核心。它的工作是：接收所有发往 `tg.mybb-jy.top` 的请求，把请求转发给 `api.telegram.org`，再把响应返回给客户端。

**Worker 代码**：

```js
addEventListener("fetch", event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  // 获取原始请求 URL
  const url = new URL(request.url);
  
  // 将目标替换为 Telegram API
  url.hostname = "api.telegram.org";
  url.protocol = "https:";
  
  // 创建新的 Headers，保留原始请求头
  const headers = new Headers(request.headers);
  
  // ⚠️ 关键：必须设置 Host 头为 api.telegram.org
  // 否则 Telegram 服务器会拒绝请求（返回 403 或断开连接）
  headers.set("Host", "api.telegram.org");
  
  // 创建新的请求对象
  const newReq = new Request(url.toString(), {
    method: request.method,
    headers: headers,
    body: request.body,
    redirect: "follow"
  });
  
  // 发送请求并返回响应
  return fetch(newReq);
}
```

**代码说明**：

| 部分 | 作用 |
|------|------|
| `url.hostname = "api.telegram.org"` | 将请求目标改为 Telegram API |
| `headers.set("Host", "api.telegram.org")` | **必须设置**，否则 Telegram 会因 Host 不匹配而拒绝 |
| `method: request.method` | 保留原始 HTTP 方法（GET/POST 等） |
| `body: request.body` | 转发请求体（POST 请求需要） |
| `redirect: "follow"` | 自动跟随重定向 |

> ⚠️ **重要**：`Host` 头必须设为 `api.telegram.org`。Cloudflare Worker 默认会把 Host 设为你的域名（`tg.mybb-jy.top`），Telegram 服务器收到这个 Host 会直接拒绝连接。

---

### 步骤 2：通过 API 创建 Worker

使用 Cloudflare REST API 部署 Worker 脚本。在终端执行以下命令（替换变量）：

```bash
# 设置变量
CF_TOKEN="your-api-token"
ACCOUNT_ID="your-account-id"
SCRIPT_NAME="tg-proxy"

# 上传 Worker 脚本
curl -X PUT \
  "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/workers/scripts/${SCRIPT_NAME}" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -H "Content-Type: multipart/form-data" \
  -F "script=@worker.js;type=application/javascript+module" \
  -F 'metadata={"main_module":"worker.js","bindings":[]};type=application/json'
```

**说明**：
- `SCRIPT_NAME` 是 Worker 的名称，这里用 `tg-proxy`
- 脚本文件 `worker.js` 需要先保存好（内容即步骤 1 的代码）
- Cloudflare 要求使用 multipart/form-data 格式上传
- 返回 `"success": true` 表示部署成功

**返回示例**：
```json
{
  "success": true,
  "errors": [],
  "result": {
    "id": "tg-proxy",
    "etag": "...",
    ...
  }
}
```

> 💡 **也可以在 Dashboard 操作**：登录 Cloudflare → Workers & Pages → Create → Create Worker → 粘贴代码 → Save and Deploy。但通过 API 更适合自动化。

---

### 步骤 3：创建 DNS 记录（绑定自定义域名）

需要创建一个 DNS 记录，将 `tg.mybb-jy.top` 指向 Cloudflare Workers。

**标准做法**：创建一个 AAAA 记录，IP 设为 `100::`，开启代理（proxied）。

```bash
# 创建 AAAA 记录
curl -X POST \
  "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "AAAA",
    "name": "tg",
    "content": "100::",
    "proxied": true
  }'
```

**说明**：
- `type: AAAA`：使用 IPv6 记录类型
- `name: tg`：子域名 `tg.mybb-jy.top`
- `content: "100::"`：这是一个虚拟 IPv6 地址，不会实际路由到任何地方
- `proxied: true`：**必须开启代理**（橙色云朵），这样流量会经过 Cloudflare 网络
- 当开启 proxied 时，Cloudflare 会将该域名的流量路由到你绑定的 Worker

> 💡 为什么要用 `100::`？这是 Cloudflare 官方推荐的"哑"地址，仅用于占位。实际流量由 Worker 处理，不会真的路由到 `100::`。

---

### 步骤 4：添加 Worker Route

将 `tg.mybb-jy.top/*` 的所有请求路由到你的 Worker。

```bash
# 添加路由规则
curl -X POST \
  "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/workers/routes" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "pattern": "tg.mybb-jy.top/*",
    "script": "tg-proxy"
  }'
```

**说明**：
- `pattern`：匹配规则，`tg.mybb-jy.top/*` 匹配该域名下的所有路径
- `script`：指向步骤 2 创建的 Worker 名称

> 💡 **也可以在 Dashboard 操作**：Workers & Pages → 你的 Worker → Settings → Triggers → Custom Domains → 添加 `tg.mybb-jy.top`。

---

### 步骤 5：配置 Hermes Agent

编辑 Hermes Agent 的配置文件，告诉它使用代理地址访问 Telegram API。

**配置文件**：`config.yaml`（通常在 `~/.hermes/config.yaml` 或项目目录下）

在 `telegram` 部分添加 `extra.base_url` 和 `extra.base_file_url`：

```yaml
# Hermes Agent 配置
telegram:
  token: "your-bot-token-here"    # 你的 Telegram Bot Token
  extra:
    base_url: "https://tg.mybb-jy.top/bot"       # ⚠️ 必须以 /bot 结尾
    base_file_url: "https://tg.mybb-jy.top/file/bot" # ⚠️ 必须以 /file/bot 结尾
```

**配置说明**：

| 配置项 | 说明 |
|--------|------|
| `telegram.token` | 你的 Telegram Bot Token（从 @BotFather 获取） |
| `telegram.extra.base_url` | 消息 API 代理地址，**必须以 `/bot` 结尾** |
| `telegram.extra.base_file_url` | 文件下载代理地址，**必须以 `/file` 结尾** |

> ⚠️ **关键**：`base_url` **必须以 `/bot` 结尾**，`base_file_url` **必须以 `/file` 结尾**！  
> 这是因为 `python-telegram-bot` 库会在 `base_url` 后面直接拼接 `token/method`。  
> 例如调用 `getMe` 时，实际请求 URL 会是：  
> `https://tg.mybb-jy.top/bot{token}/getMe`  
> 而下载图片时请求的是：  
> `https://tg.mybb-jy.top/file/bot{token}/<file_path>`  
> 如果不以正确后缀结尾，URL 格式会不对，请求会失败。

**DashScope 配置**（如果使用阿里云 DashScope 作为 LLM 后端）：

```yaml
llm:
  provider: "dashscope"           # 国际版用 dashscope-intl
  api_key: "your-dashscope-key"
  base_url: "https://dashscope.aliyuncs.com/compatible-mode/v1"  # 中国区
  # 国际版用：https://dashscope-intl.aliyuncs.com/compatible-mode/v1
```

> 💡 如果你的 DashScope 账号是国际版，provider 要用 `dashscope-intl`，base_url 也要用国际版端点。

---

### 步骤 6：重启 Gateway

配置完成后，重启 Hermes Gateway 使配置生效：

```bash
# 重启 gateway
hermes gateway restart
```

重启后查看日志确认是否正常连接：

```bash
# 查看日志
hermes gateway logs -f
```

日志中应该能看到类似：
```
[INFO] Telegram Bot connected: @your_bot_name
```

---

## 验证

### 验证 Worker 是否正常工作

使用 curl 直接测试你的代理地址：

```bash
curl "https://tg.mybb-jy.top/bot123:fake/getMe"
```

**预期返回**：
```json
{
  "ok": false,
  "error_code": 401,
  "description": "Unauthorized"
}
```

这个返回说明：
- ✅ Worker 正常工作（请求到达了 Telegram API）
- ✅ Host 头设置正确（Telegram 服务器接受了请求）
- ✅ Token 无效是预期的（因为用的是假 Token）
- ✅ HTTPS 连接正常

**如果返回其他错误**：
- 返回 Cloudflare 错误页面 → Worker 部署或路由配置有问题
- 返回 `{"ok":false,"error_code":404}` → URL 路径不对，检查 `/bot` 前缀
- 超时无响应 → Worker 代码或网络有问题

### 验证 Hermes 连接

```bash
# 重启 gateway
hermes gateway restart

# 查看日志
hermes gateway logs -f

# 发送一条测试消息给你的 Bot，看是否收到回复
```

---

## 踩坑记录

以下是实际部署过程中遇到的问题和解决方案：

### 1. DNS 污染

**问题**：阿里云 DNS 把 `api.telegram.org` 解析到 Facebook IP（如 `157.240.x.x`）

```bash
# 阿里云 DNS 解析结果（错误）
nslookup api.telegram.org
# Server: 223.5.5.5
# Address: 223.5.5.5#53
# Name: api.telegram.org
# Address: 157.240.12.35  ← 这是 Facebook 的 IP！
```

**解决**：使用 Cloudflare Worker 代理，完全绕过 DNS 解析。

### 2. TCP 阻断

**问题**：即使手动指定正确的 Telegram IP（如 `149.154.167.220`），TCP 连接仍被重置

```bash
# 尝试直接连接（会失败）
curl --connect-timeout 5 -v https://149.154.167.220/bot123:fake/getMe
# * Connection reset by peer
```

**解决**：通过 Cloudflare Worker 代理，国内服务器只连接 Cloudflare CDN，不直连 Telegram。

### 3. Host 头问题

**问题**：Worker 未设置 `Host: api.telegram.org`，Telegram 返回 403 或连接被拒

**表现**：
```json
{"ok":false,"error_code":403,"description":"Forbidden: suspicious request"}
```

**解决**：在 Worker 代码中必须显式设置 `headers.set("Host", "api.telegram.org")`

### 4. base_url 格式错误

**问题**：`base_url` 末尾没有 `/bot`，导致 URL 拼接错误

**错误示例**：
```yaml
# ❌ 错误：没有 /bot
base_url: "https://tg.mybb-jy.top/"

# 实际请求 URL：https://tg.mybb-jy.top/{token}/getMe
# Telegram 收到的是：/{token}/getMe → 404
```

**正确示例**：
```yaml
# ✅ 正确：以 /bot 结尾
base_url: "https://tg.mybb-jy.top/bot"

# 实际请求 URL：https://tg.mybb-jy.top/bot{token}/getMe
# Telegram 收到的是：/bot{token}/getMe → 正常处理
```

### 5. API Token 权限不足

**问题**：API Token 权限不够，导致创建 Worker 或 DNS 记录失败

**错误返回**：
```json
{
  "success": false,
  "errors": [{"code": 10000,"message": "Authentication error"}]
}
```

**解决**：确保 API Token 有以下权限：
- `Account > Workers Scripts > Edit`
- `Zone > DNS > Edit`
- 并且限定到你的具体域名

### 6. DashScope 国际版 vs 中国区

**问题**：DashScope 有国际版和中国区两个端点，配置错误会导致 API 调用失败

| 版本 | Provider | Base URL |
|------|----------|----------|
| 中国区 | `dashscope` | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| 国际版 | `dashscope-intl` | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` |

**解决**：根据你的 DashScope 账号类型选择对应的配置。

---

### 7. **图片/文件下载失败（InvalidToken）**

**问题**：配置了 `base_url` 代理后，消息收发送正常，但发送图片时 Hermes 报 `telegram.error.InvalidToken: Not Found`，无法看到图片内容。

**原因**：Telegram Bot API 有两个端点：
- `api.telegram.org/bot<token>/...` — 消息 API（走代理正常）
- `api.telegram.org/file/bot<token>/...` — 文件下载（未走代理）

在国内服务器上，文件下载直连 `api.telegram.org` 被墙，报 `InvalidToken` 错误。

**解决**：在 Hermes 配置中添加 `base_file_url`：

```yaml
telegram:
  extra:
    base_url: "https://tg.mybb-jy.top/bot"       # 已有
    base_file_url: "https://tg.mybb-jy.top/file/bot" # 新增，注意是 /file/bot 不是 /file
```

> 💡 Cloudflare Worker 代理是对 `/bot` 和 `/file` 路径一视同仁的，只要 Worker 代码做的是透明转发（见步骤 1），加上 `base_file_url` 配置后文件下载会自动走代理。

---

## 完整操作脚本

以下是完整的自动化脚本，可以一键部署：

```bash
#!/bin/bash
# 一键部署 Cloudflare Workers 反代 Telegram API

# ========== 配置部分 ==========
CF_TOKEN="your-api-token"           # Cloudflare API Token
ACCOUNT_ID="your-account-id"        # Cloudflare Account ID
ZONE_ID="your-zone-id"              # 域名 Zone ID
DOMAIN="mybb-jy.top"                # 你的域名
SUBDOMAIN="tg"                      # 子域名前缀
SCRIPT_NAME="tg-proxy"              # Worker 名称

# ========== 步骤 1：创建 Worker 脚本 ==========
cat > worker.js << 'EOF'
addEventListener("fetch", event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  url.hostname = "api.telegram.org";
  url.protocol = "https:";
  
  const headers = new Headers(request.headers);
  headers.set("Host", "api.telegram.org");
  
  const newReq = new Request(url.toString(), {
    method: request.method,
    headers: headers,
    body: request.body,
    redirect: "follow"
  });
  
  return fetch(newReq);
}
EOF
echo "✅ Worker 脚本已创建"

# ========== 步骤 2：上传 Worker ==========
echo "📤 上传 Worker..."
curl -s -X PUT \
  "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/workers/scripts/${SCRIPT_NAME}" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -F "script=@worker.js;type=application/javascript+module" \
  -F 'metadata={"main_module":"worker.js","bindings":[]};type=application/json' | jq '.success'

# ========== 步骤 3：创建 DNS 记录 ==========
echo "🌐 创建 DNS 记录..."
curl -s -X POST \
  "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/dns_records" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"type\": \"AAAA\",
    \"name\": \"${SUBDOMAIN}\",
    \"content\": \"100::\",
    \"proxied\": true
  }" | jq '.success'

# ========== 步骤 4：添加 Worker Route ==========
echo "🔗 添加 Worker Route..."
curl -s -X POST \
  "https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/workers/routes" \
  -H "Authorization: Bearer ${CF_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"pattern\": \"${SUBDOMAIN}.${DOMAIN}/*\",
    \"script\": \"${SCRIPT_NAME}\"
  }" | jq '.success'

# ========== 步骤 5：验证 ==========
echo ""
echo "🎉 部署完成！"
echo "📍 代理地址：https://${SUBDOMAIN}.${DOMAIN}/bot"
echo ""
echo "请在 Hermes 配置中添加："
echo "telegram:"
echo "  extra:"
echo "    base_url: \"https://${SUBDOMAIN}.${DOMAIN}/bot\""
echo "    base_file_url: \"https://${SUBDOMAIN}.${DOMAIN}/file/bot\""
echo ""
echo "然后重启：hermes gateway restart"
```

**使用方法**：

```bash
# 1. 编辑脚本中的配置变量
# 2. 运行脚本
chmod +x deploy.sh
./deploy.sh
```

---

## 常见问题 (FAQ)

### Q1: Worker 有请求限制吗？

免费版 Worker 每天有 100,000 次请求限制。对于个人使用的 Hermes Agent 完全够用。如果需要更多，可以升级到付费版（$5/月，1000 万次请求）。

### Q2: 需要备案吗？

不需要。`tg.mybb-jy.top` 使用 Cloudflare 的代理服务，不需要 ICP 备案。但你的根域名（`mybb-jy.top`）如果指向国内服务器则需要备案。

### Q3: 延迟如何？

正常情况下，从国内服务器通过 Cloudflare Worker 访问 Telegram API 的延迟在 200-500ms，完全可以接受。相比直连（完全不可用），这是一个质的飞跃。

### Q4: 安全吗？

请求全程 HTTPS 加密。Cloudflare Worker 只做透明转发，不会修改请求内容。但要注意：
- Bot Token 会经过 Worker，确保 Worker 代码是可信的
- 使用本文档提供的代码即可，不要使用来路不明的 Worker 代码

### Q5: 可以用于其他 API 代理吗？

可以！只需修改 Worker 代码中的目标地址即可代理任何 HTTPS API。但请注意遵守相关服务的使用条款。

---

## 相关链接

- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [Cloudflare API 文档](https://developers.cloudflare.com/api/)
- [python-telegram-bot 文档](https://docs.python-telegram-bot.org/)
- [Hermes Agent 文档](https://github.com/your-org/hermes-agent)

---

*最后更新：2026-06-14*
