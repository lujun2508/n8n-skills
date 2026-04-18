# Hermes n8n Skills

两个 n8n 相关 Skills 的开源版本，已脱敏处理。

## 包含内容

### 1. n8n-operator

通过 n8n REST API 管理工作流的完整技能，包含：

- **SKILL.md** — 核心文档（n8n 2.x API 规则、踩坑总结、4阶段工作流法）
- **references/node-templates.md** — 30+ 节点 JSON 模板
- **references/workflow-patterns.md** — 6 种经典工作流架构模式
- **scripts/n8n_api.py** — Python API 客户端
- **scripts/n8n_tester.py** — 工作流测试工具
- **scripts/n8n_optimizer.py** — 工作流性能分析工具

### 2. hermes-n8n-integration

让 n8n 通过 Execute Command 节点调用 Hermes 进行内容审核的集成方案。

## 环境变量

使用前需要配置：

```bash
export N8N_BASE_URL=http://localhost:5678
export N8N_API_KEY=your_jwt_format_api_key
```

## n8n 2.x 必读规则

1. `active` / `tags` / `staticData` 是只读字段，API 创建/更新时不传
2. 激活用 `POST /api/v1/workflows/{id}/activate`（不是 PUT body）
3. PUT 是全量替换，只传 `name`/`nodes`/`connections`/`settings`
4. `jsonParameters: false` — HTTP Request 节点必须设为 false

## License

MIT
