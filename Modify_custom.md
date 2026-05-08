# 项目修改记录 (codex-bridge-build)

## 修改时间线

### 2026-05-07（最新）

#### 问题描述（多 Agent 并行场景下的 Error 2013）

```
stream disconnected before completion: invalid params, tool call result does not follow tool call (2013)
```

**复现场景：**
- Codex 使用多个 Agent（通常 3 个）并行搜索多个问题
- 每个 Agent 调用不同的 GitNexus 工具（如 `gitnexus_query`、`gitnexus_impact` 等）
- Codex 生成子 Agent 后立即报错，但子 Agent 仍可正常执行任务

**问题本质：**

MiniMax Chat API 要求 messages 数组中的 tool results 必须**严格按顺序**紧跟在对应的 tool call 之后：

```
正确顺序：
messages = [
  {"role": "assistant", "tool_calls": [{"id": "call_1", ...}]},  // 工具调用 1
  {"role": "tool", "tool_call_id": "call_1", "content": "..."},   // 结果 1 必须紧跟
  {"role": "assistant", "tool_calls": [{"id": "call_2", ...}]},  // 工具调用 2
  {"role": "tool", "tool_call_id": "call_2", "content": "..."},   // 结果 2 必须紧跟
]
```

**多 Agent 并行时的问题：**

Codex Responses API 的 `input` 数组中，`function_call` 和 `function_call_output` 是**分开独立传输**的：

```
假设：
- Agent A 调用 call_1, call_2
- Agent B 调用 call_3, call_4

输入数组顺序可能是：
call_1 → call_2 → call_3 → call_4 → output_3 → output_1 → output_4 → output_2
```

**根本原因：**

原始代码按顺序遍历 input，遇到 `function_call` 就加入 pending 队列，遇到 `function_call_output` 才尝试配对。当多个 Agent 并行时，pending 队列有多个元素，结果乱序到达时无法正确配对，导致顺序错乱。

**修复方案：**

采用**预处理 + 立即配对**策略：

1. **预处理阶段**：遍历整个 input，构建 `output_by_call_id` 哈希表

2. **处理 function_call/custom_tool_call 时**：立即检查是否有对应 output
   - 如果有：立即配对发送（确保 tool_call 紧跟 tool_result）
   - 如果没有：加入 pending 队列

3. **处理 function_call_output 时**：跳过已配对的（避免重复）

```rust
// 预处理：构建 call_id -> output 的哈希表
let mut output_by_call_id: HashMap<String, &Value> = HashMap::new();
for item in input_items.iter() {
    if item.get("type").and_then(Value::as_str) == Some("function_call_output") {
        if let Some(call_id) = item.get("call_id").and_then(Value::as_str).filter(|v| !v.is_empty()) {
            output_by_call_id.insert(call_id.to_string(), item);
        }
    }
    // custom_tool_call_output 同理...
}

// 处理 function_call 时立即配对
if let Some(output_item) = output_by_call_id.remove(&call_id) {
    // 立即发送 tool result，紧跟在 tool call 后面
    messages.push(json!({ "role": "tool", ... }));
} else {
    pending_tool_call_ids.push_back(call_id);
}
```

**涉及文件：**
- `node_modules/@heungtae/codex-chat-bridge/src/bridge/mapping.rs`

**修复状态：**
- ✅ 已修复
- ✅ 已编译
- ✅ 验证通过：减少并发后多 Agent 任务正常执行

**备注：**
高并发场景下可能触发 MiniMax Token Plan 的限流（2062 错误），这是 API 层面的限制，非代码问题。

---

### 2026-05-07（配置修复）

#### 问题描述
配置好 codex-bridge-build 后，与 codex 对话时日志显示以下错误：

```
2026-05-07T00:25:54.580479Z WARN codex_chat_bridge: upstream error response body: ... unknown model 'provider/codex-minimax-m2.7' (2013)
```

#### 涉及文件
1. `C:\Users\zhsmi\.config\codex-chat-bridge\conf.toml`
2. `C:\Users\zhsmi\.codex\config.toml`

#### 配置内容

**conf.toml:**
```toml
api_key_env = "MINIMAX_API_KEY"
[routers.codex]
incoming_url = "http://127.0.0.1:8787/responses"
upstream_url = "https://api.minimaxi.com/v1/chat/completions"
upstream_wire = "chat"
upstream_model = "codex-MiniMax-M2.7"
```

**~/.codex/config.toml:**
```toml
model_provider = "minimax_bridge"
model = "codex-MiniMax-M2.7"
model_reasoning_effort = "high"
disable_response_storage = true

[model_providers.minimax_bridge]
name = "minimax"
base_url = "http://127.0.0.1:8787"
wire_api = "responses"
requires_openai_auth = true
```

#### 根本原因
codex-chat-bridge 的模型名称映射机制：
- Claude Code 请求的模型名称（如 `provider/codex-minimax-m2.7`）需要通过 `upstream_model` 配置映射到上游 MiniMax API 支持的模型名称
- 配置后**需要重启 codex-chat-bridge 服务**才能生效

#### 解决方案
修改 `conf.toml` 中的 `upstream_model` 配置后，重启 codex-bridge-build 服务。

---

### 2026-04-27~04-26（完整修改记录）

#### 修改概述
配置 Codex 使用 MiniMax Token Plan API（通过 codex-chat-bridge 将 Responses API 转换为 Chat Completions API）

#### 涉及文件

##### 1. bin/codex-chat-bridge.js
**修改内容：** 添加 Windows 平台 `.exe` 路径检测

**修改原因：** 原始代码只检测 Unix 风格的路径，Windows 上会找不到二进制文件

```javascript
const isWindows = process.platform === "win32";
const releaseBin = isWindows
  ? resolve(root, "target", "release", "codex-chat-bridge.exe")
  : resolve(root, "target", "release", "codex-chat-bridge");
const debugBin = isWindows
  ? resolve(root, "target", "debug", "codex-chat-bridge.exe")
  : resolve(root, "target", "debug", "codex-chat-bridge");
```

##### 2. src/bridge/mapping.rs
**修改内容：** 添加 `developer` 角色到 `user` 的映射

**修改原因：** MiniMax API 不支持 `developer` 角色，需要转换为 `user` 角色

```rust
"message" => {
    let role = item.get("role").and_then(Value::as_str).unwrap_or("user");
    let chat_role = if role == "developer" { "user" } else { role };
    // ... rest of message handling
}
```

##### 3. src/bridge/streaming.rs
**修改内容：** 添加 `ThinkTagParser` 来解析和过滤 thinking 标签

**修改原因：** Codex 回复中包含 `<think>` `` 原始标签，需要解析并正确处理

```rust
let mut think_parser = ThinkTagParser::default();
// ...
for parsed in think_parser.feed(&content) {
    match parsed.kind {
        ThinkContentKind::Text => {
            // emit as text
        }
        ThinkContentKind::Thinking => {
            if feature_flags.enable_reasoning_stream_events {
                // emit reasoning events
            }
        }
    }
}
```

##### 4. C:\Users\zhsmi\.config\codex-chat-bridge\conf.toml
**最终配置：**
```toml
api_key_env = "MINIMAX_API_KEY"

[routers.codex]
incoming_url = "http://127.0.0.1:8787/responses"
upstream_url = "https://api.minimaxi.com/v1/chat/completions"
upstream_wire = "chat"
upstream_model = "codex-MiniMax-M2.7"
```

##### 5. C:\Users\zhsmi\.codex\config.toml
**最终配置：**
```toml
model_provider = "minimax_bridge"
model = "codex-MiniMax-M2.7"
model_reasoning_effort = "high"
disable_response_storage = true

[model_providers.minimax_bridge]
name = "minimax"
base_url = "http://127.0.0.1:8787"
wire_api = "responses"
requires_openai_auth = true
```

##### 6. C:\Users\zhsmi\.codex\auth.json
**配置：**
```json
{
  "OPENAI_API_KEY": "PROXY_MANAGED"
}
```

---

#### 系统环境变量配置

需要设置两个系统级用户环境变量：

| 变量名 | 值 | 说明 |
|--------|-----|------|
| `HOME` | `%USERPROFILE%` 或 `C:\Users\zhsmi` | Rust 程序需要，Windows 上默认无此变量 |
| `MINIMAX_API_KEY` | 你的实际 API 密钥 | MiniMax API 访问密钥 |

**设置方式：**
- Windows 搜索 "环境变量" → "编辑系统环境变量" → 用户变量
- 新建 `HOME` = `%USERPROFILE%`
- 新建 `MINIMAX_API_KEY` = `你的API密钥`
- **需要重启 VSCode** 使环境变量生效

---

#### 启动方式

在 PowerShell 中运行：
```powershell
$env:HOME = $env:USERPROFILE
$env:MINIMAX_API_KEY = "你的API密钥"
& "d:\ProgramData\codex-bridge-build\node_modules\@heungtae\codex-chat-bridge\target\release\codex-chat-bridge.exe" --api-key-env MINIMAX_API_KEY --config "C:\Users\zhsmi\.config\codex-chat-bridge\conf.toml"
```

---

#### 工作流程

```
Codex (Responses API)
    ↓ http://127.0.0.1:8787/responses
codex-chat-bridge
    ↓ 转换为 Chat Completions 格式
    ↓ 映射模型名称
    ↓ 转换 developer→user 角色
MiniMax API (Chat Completions API)
    ↓
响应 → codex-chat-bridge → Codex
```

---

### 2026-04-30（历史记录）

#### 问题描述
日志显示 `unknown model 'gpt-5.4-mini'` 错误

#### 涉及文件
- `临时记录文档.txt`（已保存的错误日志）

#### 说明
此为早期配置问题，已通过后续配置解决。
