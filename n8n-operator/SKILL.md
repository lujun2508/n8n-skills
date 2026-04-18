---
name: n8n-operator
version: 2.0.0
description: n8n 工作流助手 - 通过 REST API 设计、创建、修改和管理 n8n 工作流。适合：自动化工程师、DevOps、流程编排。
metadata:
  openclaw:
    emoji: "⚙️"
    requires:
      bins: ["curl"]
      env: ["N8N_BASE_URL", "N8N_API_KEY"]
---

# n8n 工作流助手

> 通过 n8n REST API 设计、创建、修改和管理工作流。无需 MCP，纯 REST API 调用即可完全操控 n8n。

## 元信息

- **Name:** n8n-operator
- **Version:** 2.0.0
- **Author:** AI-generated for OpenClaw
- **License:** MIT
- **Dependencies:** n8n 2.x 实例 + API Key

---

## ⚠️ 首次使用必读

### 1. API Key 格式关键发现
| Key格式 | 示例 | 有效性 | 说明 |
|---------|------|--------|------|
| **JWT格式** | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`（约260字符） | ✅ **有效** | n8n Settings → API 创建的默认格式 |
| **短格式** | 40字符字母数字 | ❌ 无效 | 部分n8n实例不接受 |

> **踩坑记录**：遇到 401 错误时，先确认端口是否正确（Docker 映射端口可能不是默认的 5673），再确认 Key 格式。

### 2. 端口问题
| 环境 | 默认端口 | 检查命令 |
|------|----------|----------|
| n8n直接安装 | 5673 | - |
| **Docker容器** | 通常是 5678 | `docker ps | grep n8n` |

### 3. 401错误排查流程
```
401错误 → 三步排查：
  Step 1: 确认 n8n 服务端口（docker port 或 netstat 确认）
  Step 2: 确认Key是JWT格式（约260字符）
  Step 3: 确认Key在 n8n UI → Settings → API 中已激活
```

### 4. n8n 2.x 关键差异（必须遵守）

> 以下规则经过真实 n8n 2.x 实例验证，违反任一条都会导致 API 报错。

1. **`active` 是只读字段** — 创建/更新时不传 `active`
2. **`tags` / `staticData` 是只读字段** — 创建时不传
3. **`shared` / `activeVersion` / `pinData` 是只读字段** — PUT 更新时不传
4. **激活用专用端点** — `POST /api/v1/workflows/{id}/activate`（body: `{}`）
5. **PUT 是全量替换** — 只传 `name`/`nodes`/`connections`/`settings`，否则 `must NOT have additional properties`
6. **PATCH 不支持** — n8n 2.x 返回 `PATCH method not allowed`
7. **Webhook lastNode 模式** — `responseMode: "lastNode"` 时，最后一个节点返回值自动作为 HTTP 响应，**不要加 `respondToWebhook` 节点**
8. **激活后等待 1-2 秒** — 再触发 Webhook，确保路由注册完成

---

## 何时激活

当用户请求以下操作时，自动激活此 Skill：

- 创建/修改/删除 n8n 工作流
- 激活/停用/执行 n8n 工作流
- 查看 n8n 工作流列表或执行记录
- 添加节点、连接节点
- 设计自动化流程
- 任何涉及 n8n 的请求

---

## 前置条件

### 配置环境变量

```bash
export N8N_BASE_URL=http://localhost:5678  # 替换为你的 n8n 实例地址
export N8N_API_KEY=your_jwt_format_api_key_here
```

### 获取自己的 API Key
获取 API Key：
8n 界面 → Settings → API → Create an API Key

### 认证方式

所有 API 请求必须携带：
```
X-N8N-API-KEY: <N8N_API_KEY>
Content-Type: application/json
```

### 连通性检查

```bash
# Step 1: 确认n8n容器在运行（Docker 环境）
docker ps | grep n8n

# Step 2: 确认端口映射
docker port <container_name> 5678

# Step 3: 测试API连通性
curl -s -o /dev/null -w "%{http_code}" \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  "$N8N_BASE_URL/api/v1/workflows"

# 200 → 正常 | 401 → Key无效 | 000 → 网络不通
```

> **Windows注意：** 在PowerShell中使用`curl.exe`调用真正的curl（不是Invoke-WebRequest别名）

---

## 核心工作流

Agent 必须严格遵循以下 4 阶段：

### 阶段 1：理解需求
1. 确认工作流目的和功能
2. 识别触发方式（Webhook / Schedule / Manual）
3. 列出节点和数据流向
4. 确认后进入下一阶段

### 阶段 2：规划设计
1. 从 [workflow-patterns.md](references/workflow-patterns.md) 选择架构模式
2. 绘制节点连接图
3. 从 [node-templates.md](references/node-templates.md) 选择节点配置
4. 规划错误处理策略
5. 展示设计方案，等待确认

### 阶段 3：逐步构建

```
Step 1: 创建空骨架 → 获取 workflow_id
Step 2: 逐个添加节点（每次 1-3 个）
Step 3: 建立节点连接
Step 4: GET 验证完整工作流
Step 5: 激活（用户确认后）
```

### 阶段 4：验证交付
1. 确认已激活
2. 提供 Webhook URL
3. 展示测试结果
4. 记录 workflow_id

---

## API 速查

### 基础 URL

```
{N8N_BASE_URL}/api/v1
```

### 工作流管理

| 操作 | 方法 | 端点 |
|------|------|------|
| 列表 | `GET` | `/workflows?active=true&limit=50` |
| 详情 | `GET` | `/workflows/{id}` |
| 创建 | `POST` | `/workflows` |
| 更新 | `PUT` | `/workflows/{id}`（全量替换） |
| 删除 | `DELETE` | `/workflows/{id}` |
| 激活 | `POST` | `/workflows/{id}/activate` |
| 停用 | `POST` | `/workflows/{id}/deactivate` |
| 执行 | `POST` | `/workflows/{id}/execute` |

### 凭证管理

| 操作 | 方法 | 端点 |
|------|------|------|
| 列表 | `GET` | `/credentials` |
| 创建 | `POST` | `/credentials` |

### 执行记录

| 操作 | 方法 | 端点 |
|------|------|------|
| 列表 | `GET` | `/executions?workflowId={id}&status=error&limit=20` |
| 详情 | `GET` | `/executions/{id}` |
| 重试 | `POST` | `/executions/{id}/retry` |

### 常用 curl 示例

```bash
# 列出所有工作流
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_BASE_URL/api/v1/workflows?limit=50"

# 获取单个工作流
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_BASE_URL/api/v1/workflows/123"

# 激活
curl.exe -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" -H "Content-Type: application/json" -d "{}" "$N8N_BASE_URL/api/v1/workflows/123/activate"

# 停用
curl.exe -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_BASE_URL/api/v1/workflows/123/deactivate"

# 删除
curl -s -X DELETE -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_BASE_URL/api/v1/workflows/123"

# 手动执行
curl -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" -H "Content-Type: application/json" -d '{"data": {"key": "value"}}' "$N8N_BASE_URL/api/v1/workflows/123/execute"
```

> **Windows 注意：** PowerShell 的 `curl` 是 `Invoke-WebRequest` 别名，用 `curl.exe` 调用真正的 curl。

---

## 节点数据结构

```json
{
  "parameters": {},
  "id": "unique-uuid",
  "name": "Node Display Name",
  "type": "n8n-nodes-base.xxx",
  "typeVersion": 1,
  "position": [250, 300],
  "credentials": {},
  "disabled": false
}
```

**关键规则：**
1. `type` 始终用完整格式 `n8n-nodes-base.xxx`
2. `id` 用 UUID v4
3. `name`既是显示名称，也是 `connections` 中引用的 key
4. 建议位置间距：x=220, y=200

---

## 连接数据结构

```json
{
  "SourceNodeName": {
    "main": [
      [
        { "node": "TargetNodeName", "type": "main", "index": 0 }
      ]
    ]
  }
}
```

**三层嵌套：**
```
{源节点} → {输出类型} → [[{目标列表}]]
```

**常见模式：**

线性（A→B→C）：
```json
{"A":{"main":[[{"node":"B","type":"main","index":0}]]}},
{"B":{"main":[[{"node":"C","type":"main","index":0}]]}}
```

分支（IF→true/false）：
```json
{"IF":{"main":[[{"node":"True","type":"main","index":0}],[{"node":"False","type":"main","index":0}]]}}
```

并行（A→B+C→D）：
```json
{"A":{"main":[[{"node":"B","type":"main","index":0},{"node":"C","type":"main","index":0}]]}}
```

---

## n8n 表达式语法速查

在 `parameters` 中使用 `={{ }}` 嵌入动态值。

| 变量 | 用途 | 示例 |
|------|------|------|
| `$json` | 当前节点输入 | `{{ $json.email }}` |
| `$json.body` | Webhook 请求体 | `{{ $json.body.data }}` |
| `$json.query` | URL 查询参数 | `{{ $json.query.page }}` |
| `$node["Name"].json` | 引用指定节点输出 | `{{ $node["HTTP"].json.data }}` |
| `$now` | 当前时间 | `{{ $now.toISO() }}` |
| `$env` | 环境变量 | `{{ $env.MY_VAR }}` |
| `$input.first()` | 第一个输入项 | `{{ $input.first().json.name }}` |

**Webhook 陷阱：** POST 请求体在 `$json.body` 下，不是直接在 `$json` 下。

---

## HTTP Request 节点正确配置（实测关键）

发送 JSON body 的正确配置：

```json
{
  "parameters": {
    "sendBody": true,
    "specifyBody": "json",
    "jsonParameters": false,
    "jsonBody": "={{ JSON.stringify({key: 'value'}) }}"
  }
}
```

**关键：`jsonParameters: false` 是必须的！设为 `true` 直接崩溃。**

| 参数 | 值 | 说明 |
|------|-----|------|
| `sendBody` | `true` | 启用请求体 |
| `specifyBody` | `"json"` | JSON 格式 |
| `jsonParameters` | **`false`** | 必须为 false |
| `jsonBody` | `"={{ ... }}"` | 用表达式传递 |

---

## 常见问题排查

| 问题 | 原因 | 解决 |
|------|------|------|
| 401 | API Key 无效 | 重新生成 |
| 400 `active is read-only` | 传了 `active` | 不传，用 POST /activate |
| 400 `tags is read-only` | 传了 `tags` | 不传 |
| 400 `must NOT have additional properties` | PUT 传了额外字段 | 只传 name/nodes/connections/settings |
| 405 `PATCH method not allowed` | n8n 2.x 不支持 | 用 PUT 全量替换 |
| 500 `Unused Respond to Webhook node` | lastNode 模式下用了 respondToWebhook | 删掉，用 Code 节点返回 |
| Webhook 404 | 激活后立即触发 | 等 1-2 秒 |
| Wait 节点导致激活失败 | Wait for Callback 配置问题 | 用 Code + setTimeout 替代 |
| HTTP Request 崩溃 | `jsonParameters: true` | 改为 `false` |

---

## 试错规则

同一问题试错超过 3 次 → 必须停止：
1. 搜索文档/社区找类似问题
2. 剖析错误根本原因
3. 制定针对性方案
4. 验证后记录
