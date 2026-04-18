---
name: hermes-n8n-integration
description: Hermes + n8n 工作流集成，通过 Execute Command 节点调用 Hermes 进行内容审核
---

# Hermes + n8n 工作流集成

## 核心发现

n8n 的 Execute Command 节点调用 Hermes 时，必须用 `-Q` (quiet mode) 抑制所有 UI 输出，只返回纯文本回复。

## n8n Execute Command 节点配置

```
Command: wsl
Arguments: -l ~/.hermes-agent/venv/bin/hermes chat -q "请审核：{{ $json.content }}" -Q --source n8n

Execute in WSL: true
```

## 关键参数说明

| 参数 | 作用 |
|------|------|
| `-q "..."` | 单次查询（非交互模式） |
| `-Q` | 安静模式，抑制 banner/spinner/tool 输出，只返回最终回复 |
| `--source n8n` | 标注来源，方便在 session 历史里过滤 |
| `-m model` | 可选，指定模型 |
| `-s skill` | 可选，预加载技能 |

## 典型工作流

内容 → n8n HTTP Request 节点 → Execute Command 调用 Hermes 审核 → n8n 后续处理节点

输出在 stdout，后续节点直接 `$json.output` 取值。

## 注意事项

- 必须用完整路径调用：`~/.hermes-agent/venv/bin/hermes`（或 Windows 下对应路径）
- 不需要 `--resume` 或 `-c`，每次调用独立新 session
- 如果需要在外部网络访问 Hermes API，gateway 需加 `--insecure` 并绑定 `0.0.0.0`
