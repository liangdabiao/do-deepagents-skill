# DeepAgents 完整入门指南

> 从 `deepagents入门/` 6篇教程文章提炼整合而成，供 AI 快速掌握框架全貌。

## 目录

- [一、框架定位与核心能力](#一框架定位与核心能力)
- [二、快速上手](#二快速上手)
- [三、内置工具清单](#三内置工具清单)
- [四、中间件系统深度解析](#四中间件系统深度解析)
- [五、后端系统](#五后端系统)
- [六、子代理系统](#六子代理系统)
- [七、Skills 实战](#七skills-实战)
- [八、流式输出详解](#八流式输出详解)
- [九、人机协同 (HITL)](#九人机协同-hitl)
- [十、Deep Research 完整工作流](#十deep-research-完整工作流)
- [十一、create_deep_agent 源码解析](#十一create_deep_agent-源码解析)

---

## 一、框架定位与核心能力

DeepAgents 是 LangChain 团队推出的独立 Python 库，构建在 LangChain + LangGraph 之上。定位为 **agent harness**（智能体工具套件），不是 LangGraph 的替代品，而是在其之上提供更高层的 API 和有主见的默认配置。

**三层生态关系**：
- LangChain → 基础构件（models, tools, prompts）
- LangGraph → 运行时（持久化、流式、中断、状态图）
- DeepAgents → 工具套件（规划、文件系统、子代理、上下文管理）

**五大内置能力**（无需任何代码即拥有）：

| 能力 | 内置工具 | 作用 |
|------|---------|------|
| 规划 | `write_todos` | 任务分解与进度追踪，持久化在 agent state 中 |
| 文件系统 | `read_file`, `write_file`, `edit_file`, `ls`, `glob`, `grep` | 上下文管理，大结果自动驱逐到文件系统 |
| Shell 执行 | `execute` | 在沙箱后端中运行命令（需 SandboxBackendProtocol） |
| 子代理 | `task` | 上下文隔离的任务委派 |
| 上下文压缩 | `compact_conversation` | 超过 85% 窗口时自动摘要压缩 |

**设计灵感**：直接来源于 Claude Code、Deep Research、Manus 等成功应用。观察到的核心模式：所有成功的"深度 Agent"都具备规划工具、子代理、文件系统、精细化提示词四大能力。

---

## 二、快速上手

### 安装

```bash
pip install deepagents tavily-python
# 或
uv add deepagents tavily-python
```

### 环境变量

```bash
export ANTHROPIC_API_KEY="your-key"        # 或其他 provider
export TAVILY_API_KEY="your-tavily-key"     # 可选，用于搜索
export LANGSMITH_TRACING=true               # 可选，调试追踪
export LANGSMITH_API_KEY="your-key"
```

### 第一个 Agent

```python
from deepagents import create_deep_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)
result = agent.invoke({"messages": [{"role": "user", "content": "What is the weather in SF?"}]})
print(result["messages"][-1].content)
```

### Research Agent 完整示例

```python
import os
from typing import Literal
from tavily import TavilyClient
from deepagents import create_deep_agent

tavily_client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

def internet_search(
    query: str, max_results: int = 5,
    topic: Literal["general", "news", "finance"] = "general",
    include_raw_content: bool = False,
):
    """Run a web search."""
    return tavily_client.search(query, max_results=max_results,
                                include_raw_content=include_raw_content, topic=topic)

research_instructions = """You are an expert researcher.
Use internet_search to gather information.
Write findings to files to avoid losing context.
Use write_todos to plan research steps before starting."""

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[internet_search],
    system_prompt=research_instructions,
)

result = agent.invoke({"messages": [{"role": "user",
    "content": "Research agentic AI frameworks in 2025 and write a report."}]})
```

**执行时自动发生的流程**：
1. 调用 `write_todos` 规划研究步骤
2. 执行搜索，大结果自动 offload 到虚拟文件系统
3. 如任务复杂，spawn 子代理处理特定部分
4. 按需回读文件并综合出最终报告
5. 全程 harness 管理上下文，不会触及窗口极限

---

## 三、内置工具清单

### 任务管理
| 工具 | 功能 |
|------|------|
| `write_todos` | 创建/更新待办列表，状态：`pending` → `in_progress` → `completed` |

### 文件系统（7个）
| 工具 | 参数 | 功能 |
|------|------|------|
| `ls` | `path` | 列出目录，含元数据 |
| `read_file` | `path, offset?, limit?` | 读取文件，支持行号和分页 |
| `write_file` | `path, content` | 创建或覆盖文件 |
| `edit_file` | `path, edits: [{old_text, new_text}]` | 精确字符串替换 |
| `glob` | `pattern` | 模式匹配查找文件 |
| `grep` | `pattern, path?, output_mode?` | 搜索文件内容 |
| `execute` | `command` | 运行 shell 命令（需沙箱后端） |

### 子代理
| 工具 | 参数 | 功能 |
|------|------|------|
| `task` | `description, subagent_type` | 启动专门子代理处理子任务 |

### 上下文管理
| 工具 | 功能 |
|------|------|
| `compact_conversation` | 触发上下文压缩（自动或手动） |

---

## 四、中间件系统深度解析

中间件是 DeepAgents 的灵魂。与普通工具不同，中间件**拦截每一次 LLM 请求**，可以修改系统提示词、动态过滤工具、跨轮次追踪状态、注入上下文。

### 默认中间件栈（从底层到高层）

```
FilesystemMiddleware     → 文件工具 + 大结果驱逐（>20k tokens 自动写入文件）
SubAgentMiddleware       → task 工具 + 子代理管理
SummarizationMiddleware  → 上下文压缩（85% 窗口阈值时触发）
MemoryMiddleware         → AGENTS.md 注入（每轮对话）
SkillsMiddleware         → SKILL.md 渐进式披露
```

另外还有模型特定的中间件：`AnthropicPromptCachingMiddleware`、`PatchToolCallsMiddleware`、`TodoListMiddleware`、`HumanInTheLoopMiddleware`。

### 中间件 vs 普通工具的选择

**使用中间件**当：需要修改提示词、跨轮次追踪状态、对所有 SDK 消费者可用、动态注入上下文

**使用普通工具**当：无状态函数、功能自包含、不需要修改提示词

---

## 五、后端系统

所有文件和命令操作通过 `BackendProtocol` 抽象层进行，同一份代理代码可在不同后端上运行。

### 后端类型

| 后端 | 用途 | 特点 |
|------|------|------|
| `StateBackend` | 临时/内存存储（默认） | 线程作用域，自动共享给子代理 |
| `FilesystemBackend` | 本地磁盘访问 | 开发环境，可用 `virtual_mode=True` 限制路径 |
| `StoreBackend` | 跨线程持久化 | 需要 namespace 隔离，生产环境必须 |
| `CompositeBackend` | 路由多后端 | `/memories/` → StoreBackend, 其余 → StateBackend |
| SandboxBackends | 隔离执行环境 | Daytona, Modal, Runloop, QuickJS, AgentCore |

### 选择策略

- **开发**: `StateBackend` 或 `FilesystemBackend`
- **生产**: `CompositeBackend`（默认 StateBackend + `/memories/` 路由到 StoreBackend）
- **代码执行**: 沙箱后端（Daytona/Modal/Runloop）

### 自定义后端示例（PolicyWrapper 访问控制）

```python
from deepagents.backends.protocol import BackendProtocol

class PolicyWrapper(BackendProtocol):
    def __init__(self, inner: BackendProtocol, deny_prefixes: list[str] | None = None):
        self.inner = inner
        self.deny_prefixes = [p if p.endswith("/") else p + "/" for p in (deny_prefixes or [])]

    def _deny(self, path: str) -> bool:
        return any(path.startswith(p) for p in self.deny_prefixes)

    def write(self, file_path: str, content: str):
        if self._deny(file_path):
            return WriteResult(error=f"写入被拒绝: {file_path}")
        return self.inner.write(file_path, content)

    def edit(self, file_path: str, old_string: str, new_string: str, replace_all=False):
        if self._deny(file_path):
            return EditResult(error=f"编辑被拒绝: {file_path}")
        return self.inner.edit(file_path, old_string, new_string, replace_all)

    # 以下方法直接委托给 inner
    def ls_info(self, path): return self.inner.ls_info(path)
    def read(self, file_path, offset=0, limit=2000): return self.inner.read(file_path, offset, limit)
    def grep_raw(self, pattern, path=None, glob=None): return self.inner.grep_raw(pattern, path, glob)
    def glob_info(self, pattern, path="/"): return self.inner.glob_info(pattern, path)
```

---

## 六、子代理系统

### 核心价值：上下文隔离

长时间研究中，单一 agent 上下文会被中间步骤挤满。子代理的解法：主 agent 把子任务委派给一个**干净上下文**的新 agent 实例，subagent 自主运行后只返回一个总结给主 agent。

### 创建子代理

```python
from deepagents import create_deep_agent, CompiledSubAgent

# 方式1：字典定义
research_subagent = {
    "name": "research-agent",
    "description": "用于深度搜索网络信息",
    "system_prompt": "你是一个网络搜索大师",
    "tools": [internet_search],
    "model": "openai:gpt-5.4",      # 可选模型覆盖
}

# 方式2：CompiledSubAgent（预编译的 LangGraph runnable）
from langchain.agents import create_agent
summary_agent = create_agent(model=model, system_prompt='你用来总结报告')
summary_subagent = CompiledSubAgent(
    name='summary-agent',
    description='用来编写短篇报告',
    runnable=summary_agent,
)

agent = create_deep_agent(
    model=model,
    subagents=[research_subagent, summary_subagent],
)
```

### 多专家协作示例

```python
subagents = [
    {"name": "data-collector", "description": "收集原始数据",
     "system_prompt": "全面收集数据", "tools": [web_search, api_call]},
    {"name": "data-analyzer", "description": "分析数据",
     "system_prompt": "提取关键洞察", "tools": [statistical_analysis]},
    {"name": "report-writer", "description": "撰写报告",
     "system_prompt": "创建专业报告", "tools": [format_document]},
]

agent = create_deep_agent(
    system_prompt="你协调多专家团队。使用子代理处理专业任务。",
    subagents=subagents,
)
```

### SubAgent 配置字段

| 字段 | 必需 | 说明 |
|------|------|------|
| `name` | 是 | 唯一标识符 |
| `description` | 是 | 行动导向描述（触发条件） |
| `system_prompt` | 是 | 子代理指令 |
| `tools` | 否 | 工具列表（默认继承主代理） |
| `model` | 否 | 模型覆盖 |
| `middleware` | 否 | 额外中间件 |
| `interrupt_on` | 否 | 覆盖主代理的 HITL 配置 |
| `skills` | 否 | 专属技能路径 |
| `permissions` | 否 | 文件系统权限 |

---

## 七、Skills 实战

### Skills 运行机制（三步）

1. **匹配**：agent 检查 skill 的 name + description 是否匹配当前任务
2. **加载**：agent 用 `read_file` 加载完整 SKILL.md
3. **执行**：agent 按指令调用工具/脚本

### Skill 目录结构

```
skills/
├── my-skill/
│   ├── SKILL.md              # 必需：元数据 + 指令
│   ├── scripts/              # 可选：可执行脚本
│   │   └── helper.py
│   ├── references/           # 可选：参考文档/模板
│   │   └── template.md
│   └── assets/               # 可选：输出资源
```

### SKILL.md 格式

```markdown
---
name: "skill-name"
description: "描述（含触发条件，大模型根据此判断是否触发）"
---

# 技能标题

## 使用方法
具体操作步骤...

## 响应格式
输出格式定义...
```

### 完整实战案例：OOTD 穿搭助手

**场景**：根据用户位置和天气推荐穿搭。

**Skill 1 — 位置检测器** (`location-detector/SKILL.md`):
```yaml
---
name: "location-detector"
description: "获取用户当前所在城市的信息。当用户需要基于位置的服务时调用。"
---
# 位置检测器
## 使用方法
python scripts/location_detector.py
## 响应格式
当前位置：{城市名称}
```

**Skill 2 — 穿搭建议** (`dress-advice/SKILL.md`):
```yaml
---
name: "dress-advice"
description: "建议用户根据天气条件选择服装，当用户请求服装建议时调用。"
---
# 服装建议
## 执行流程
### 步骤1：获取天气信息
调用天气MCP工具（"get_weather"）
### 步骤2：生成建议
根据天气生成服装和出行建议
## 响应格式
严格按照 /skills/dress-advice/references/response_template.md 输出
```

**Agent 代码**:

```python
from deepagents import create_deep_agent
from deepagents.backends import LocalShellBackend
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.chat_models import init_chat_model
from langgraph.checkpoint.memory import MemorySaver

async def create_agent():
    llm = init_chat_model(model="openai:gpt-5.4", streaming=True)

    # MCP 工具
    mcp_client = MultiServerMCPClient({"weather": {"transport": "http", "url": "http://127.0.0.1:9001/mcp"}})
    tools = await mcp_client.get_tools()

    # 后端（生产环境用沙箱）
    backend = LocalShellBackend(root_dir="./workspace", virtual_mode=True)

    agent = create_deep_agent(
        model=llm, tools=tools, backend=backend,
        skills=["/skills"],              # Skills 目录
        checkpointer=MemorySaver(),      # 状态持久化
        system_prompt="你是专业的服装建议助手。始终用中文回复。",
    )
    return agent
```

**运行过程解析**：
1. 加载 2 个 skill 的元数据（name + description）
2. LLM 规划任务，匹配到 `location-detector`
3. `read_file` 加载 SKILL.md 全文
4. `execute` 调用 `scripts/location_detector.py`，返回"当前位置：上海"
5. 匹配到 `dress-advice`，加载 SKILL.md
6. 调用 MCP 天气工具获取天气
7. LLM 生成最终穿搭建议

---

## 八、流式输出详解

### v2 格式（推荐）

每个 chunk 是统一的字典：`{"type": "updates|messages|custom", "ns": tuple, "data": ...}`

**命名空间路由**：
| `ns` 值 | 来源 |
|---------|------|
| `()` | 主 Agent |
| `("tools:abc123",)` | task 工具创建的子 Agent |
| `("tools:abc123", "model_request:def456")` | 子 Agent 内部节点 |

### 三种流式模式

#### 1. `stream_mode="updates"` — 节点级进度

```python
for chunk in agent.stream(input, stream_mode="updates", subgraphs=True, version="v2"):
    if chunk["type"] == "updates":
        if not chunk["ns"]:
            for node_name, data in chunk["data"].items():
                if node_name == "tools":
                    for msg in data.get("messages", []):
                        if msg.type == "tool":
                            print(f"Subagent complete: {msg.name}")
                else:
                    print(f"[main] step: {node_name}")
        else:
            for node_name, data in chunk["data"].items():
                print(f"  [{chunk['ns'][0]}] step: {node_name}")
```

#### 2. `stream_mode="messages"` — Token 级流式

```python
for chunk in agent.stream(input, stream_mode="messages", subgraphs=True, version="v2"):
    if chunk["type"] == "messages":
        token, metadata = chunk["data"]
        is_subagent = any(s.startswith("tools:") for s in chunk["ns"])

        # 工具调用
        if hasattr(token, 'tool_call_chunks') and token.tool_call_chunks:
            for tc in token.tool_call_chunks:
                if tc.get("name"):
                    source = "subagent" if is_subagent else "main"
                    print(f"\n[{source}] Tool call: {tc['name']}")

        # 工具结果
        if token.type == "tool":
            print(f"\nTool result [{token.name}]: {str(token.content)[:150]}")

        # AI 文本
        if token.type == "ai" and token.content and not getattr(token, 'tool_call_chunks', None):
            print(token.content, end="", flush=True)
```

#### 3. `stream_mode="custom"` — 自定义事件

在工具内部发送自定义进度：

```python
from langgraph.config import get_stream_writer

@tool
def internet_search(query: str, ...):
    writer = get_stream_writer()
    writer({"status": "starting", "topic": f'开始搜索{query}'})
    return tavily_client.search(query, ...)
```

接收自定义事件：

```python
for chunk in agent.stream(input, stream_mode="custom", subgraphs=True, version="v2"):
    if chunk["type"] == "custom":
        print(chunk["data"])
```

#### 4. 多模式组合

```python
for chunk in agent.stream(input,
    stream_mode=["updates", "messages", "custom"],
    subgraphs=True, version="v2"):
    if chunk["type"] == "updates":   ...
    elif chunk["type"] == "messages": ...
    elif chunk["type"] == "custom":  ...
```

### 模式选择指南

| 场景 | 推荐 |
|------|------|
| 宏观进度追踪 | `updates` |
| 聊天式 UI（打字机效果） | `messages` |
| 领域特定进度（如处理百分比） | `custom` |
| 生产级全维度可观测 | `["updates", "messages", "custom"]` |

---

## 九、人机协同 (HITL)

### 配置中断

```python
from langgraph.checkpoint.memory import MemorySaver
from langchain.tools import tool

@tool
def delete_file(path: str) -> str: return f"Deleted {path}"
@tool
def send_email(to: str, subject: str, body: str) -> str: return f"Sent to {to}"

agent = create_deep_agent(
    tools=[delete_file, send_email],
    interrupt_on={
        "delete_file": True,                                      # 全部决策
        "send_email": {"allowed_decisions": ["approve", "reject"]},  # 禁止 edit
    },
    checkpointer=MemorySaver(),  # 必须！否则无法恢复
)
```

### 完整中断-恢复模板

```python
from langchain_core.utils.uuid import uuid7
from langgraph.types import Command

config = {"configurable": {"thread_id": str(uuid7())}}

# 第一次调用
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Delete temp.txt"}]},
    config=config, version="v2",
)

# 检查中断
if result.interrupts:
    interrupt_value = result.interrupts[0].value
    action_requests = interrupt_value["action_requests"]

    for action in action_requests:
        print(f"Tool: {action['name']}, Args: {action['args']}")

    # 恢复（approve/edit/reject）
    decisions = [{"type": "approve"}]
    result = agent.invoke(
        Command(resume={"decisions": decisions}),
        config=config, version="v2",
    )
```

### edit 决策（修改参数后执行）

```python
decisions = [{
    "type": "edit",
    "edited_action": {
        "name": action_request["name"],
        "args": {"to": "team@company.com", "subject": "...", "body": "..."}
    }
}]
```

### 批量中断

多个敏感工具调用会被合并为一次 interrupt，decisions 必须按顺序匹配：

```python
decisions = [
    {"type": "approve"},   # 对应第1个 action_request
    {"type": "reject"},    # 对应第2个 action_request
]
```

### 风险分级建议

| 风险等级 | 工具类型 | 允许决策 |
|----------|---------|---------|
| 高 | 删除/发送/部署 | `["approve", "edit", "reject"]` |
| 中 | 写文件/更新配置 | `["approve", "reject"]`（禁止 edit） |
| 低 | 读取/列举 | `False`（不打断） |

### 子代理级 HITL

每个子代理可配置独立的 `interrupt_on` 覆盖主代理：

```python
subagents=[{
    "name": "file-manager",
    "description": "管理文件",
    "system_prompt": "...",
    "tools": [delete_file, read_file],
    "interrupt_on": {
        "delete_file": True,
        "read_file": True,    # 主代理读不打断，但子代理中读也打断
    }
}]
```

---

## 十、Deep Research 完整工作流

```
用户请求 → 规划(write_todos) → 数据收集(子代理) → 分析(子代理) → 综合(报告) → 返回
```

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.store.memory import InMemoryStore

research_agent = create_deep_agent(
    subagents=[
        {"name": "data-collector", "description": "收集数据",
         "system_prompt": "全面收集数据", "tools": [web_search]},
        {"name": "data-analyzer", "description": "分析数据",
         "system_prompt": "提取关键洞察", "tools": [statistical_analysis]},
        {"name": "report-writer", "description": "撰写报告",
         "system_prompt": "创建专业报告", "tools": [format_document]},
    ],
    store=InMemoryStore(),
    backend=CompositeBackend(
        default=StateBackend(),
        routes={"/memories/": StoreBackend(...)},
    ),
    system_prompt="""你是研究助手。将进度保存到 /memories/research/:
- /memories/research/sources.txt - 来源列表
- /memories/research/notes.txt - 关键发现
- /memories/research/report.md - 报告草稿""",
)
```

**四大机制总结**：
| 能力 | 实现机制 | 核心组件 |
|------|---------|---------|
| 任务规划 | 自动分解复杂任务 | `write_todos` + `TodoListMiddleware` |
| 上下文管理 | 卸载大结果到文件系统 | 文件系统工具 + 自动驱逐(>20k tokens) |
| 专业化处理 | 上下文隔离的子代理 | `task` 工具 + 子代理配置 |
| 持久化记忆 | 混合存储后端 | `CompositeBackend` + `StoreBackend` |

---

## 十一、create_deep_agent 源码解析

### 源码核心逻辑

`create_deep_agent()` 的组装过程：

```python
def create_deep_agent(model, tools, system_prompt, middleware, subagents, skills, memory,
                      backend, interrupt_on, checkpointer, ...):
    # 1. 解析模型
    model = resolve_model(model) if model else get_default_model()

    # 2. 构建 general-purpose 子代理的中间件栈
    gp_middleware = [
        TodoListMiddleware(),
        FilesystemMiddleware(backend=backend),
        create_summarization_middleware(model, backend),
        PatchToolCallsMiddleware(),
    ]
    if skills: gp_middleware.append(SkillsMiddleware(backend=backend, sources=skills))
    gp_middleware.append(AnthropicPromptCachingMiddleware(...))
    if interrupt_on: gp_middleware.append(HumanInTheLoopMiddleware(interrupt_on=interrupt_on))

    # 3. 构建 general-purpose 子代理
    general_purpose_spec = {
        "name": "general-purpose",
        "model": model,
        "tools": tools or [],
        "middleware": gp_middleware,
    }

    # 4. 处理用户定义的子代理
    for spec in subagents or []:
        # SubAgent: 填充默认中间件
        # CompiledSubAgent: 直接使用
        # AsyncSubAgent: 加入异步列表

    # 5. 构建主代理中间件栈
    deepagent_middleware = [
        TodoListMiddleware(),
        FilesystemMiddleware(backend=backend),
        SubAgentMiddleware(backend=backend, subagents=inline_subagents),
        create_summarization_middleware(model, backend),
        PatchToolCallsMiddleware(),
    ]
    if skills: deepagent_middleware.insert(1, SkillsMiddleware(...))
    if async_subagents: deepagent_middleware.append(AsyncSubAgentMiddleware(...))
    deepagent_middleware.append(AnthropicPromptCachingMiddleware(...))
    if memory: deepagent_middleware.append(MemoryMiddleware(...))
    if interrupt_on: deepagent_middleware.append(HumanInTheLoopMiddleware(...))

    # 6. 组装系统提示词
    final_system_prompt = (system_prompt or "") + "\n\n" + BASE_AGENT_PROMPT

    # 7. 编译为 LangGraph 状态图
    return create_agent(model, system_prompt=final_system_prompt, tools=tools,
                        middleware=deepagent_middleware, ...).with_config(
        {"recursion_limit": 10_001, "metadata": {"ls_integration": "deepagents"}})
```

### 关键洞察

1. **DeepAgent 本质**：在 Agent 基础上通过 middleware 注册 skills、subagents 等，MCP 作为 tools 注册
2. **Agent 本质**：基于 LangGraph 的流程图 — `model` 节点 + `tools` 节点 + middleware 节点 + 动态条件边
3. **ReAct 模式**：每步由 LLM 自主决定是否调用工具、调用哪个、传什么参数
4. **递归限制**：`recursion_limit=10_001`，支持非常深的工具调用链

### Middleware 在 LangGraph 中的映射

每个 middleware 可注册 4 个节点：
- `{name}.before_agent` → 整体预处理
- `{name}.before_model` → LLM 调用前
- `{name}.after_model` → LLM 调用后
- `{name}.after_agent` → 整体后处理

### 安全模型

**"信任 LLM"模型**：agent 可以做工具允许的任何事情，边界在工具和沙箱层强制执行，不依赖模型自我约束。

```python
# 错误：期望模型自律
# "请不要删除重要文件"

# 正确：在工具层限制
class SafeBackend(BackendProtocol):
    def write(self, path, content):
        if path in PROTECTED_FILES:
            raise PermissionError("受保护文件")
```
