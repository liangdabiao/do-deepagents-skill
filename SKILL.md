---
name: do-deepagents-skill
description: Master the DeepAgents framework (LangChain's deep agent SDK). Use when building, debugging, or maintaining projects that use the `deepagents` Python library — including create_deep_agent(), middleware, backends, subagents, skills, memory, streaming, human-in-the-loop, sandboxes, interpreters, permissions, CLI (dcode), and Deep Agents Code. Covers architecture, APIs, configuration, production deployment, and comparison with Claude Agent SDK. Trigger on: deepagents, deep agents, create_deep_agent, deep agent, langchain agent harness, dcode, AGENTS.md, SKILL.md (in deepagents context).
---

# DeepAgents Framework Mastery

## What is DeepAgents

`deepagents` is LangChain's agent harness — a standalone Python library built on LangChain + LangGraph that provides opinionated defaults for building agents that handle complex, multi-step tasks. Core function: `create_deep_agent()` returns a compiled LangGraph `CompiledStateGraph`.

**Framework positioning**: LangChain (building blocks) → LangGraph (runtime) → DeepAgents (harness/opinionated defaults)

## `create_deep_agent()` — Complete Parameter Reference

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model: str | BaseChatModel | None = None,
    tools: Sequence[BaseTool | Callable | dict[str, Any]] | None = None,
    *,
    system_prompt: str | SystemMessage | None = None,
    middleware: Sequence[AgentMiddleware] = (),
    subagents: Sequence[SubAgent | CompiledSubAgent | AsyncSubAgent] | None = None,
    skills: list[str] | None = None,
    memory: list[str] | None = None,
    permissions: list[FilesystemPermission] | None = None,
    backend: BackendProtocol | BackendFactory | None = None,
    interrupt_on: dict[str, bool | InterruptOnConfig] | None = None,
    response_format: ResponseFormat[ResponseT] | type[ResponseT] | dict[str, Any] | None = None,
    context_schema: type[ContextT] | None = None,
    checkpointer: Checkpointer | None = None,
    store: BaseStore | None = None,
    debug: bool = False,
    name: str | None = None,
    cache: BaseCache | None = None,
) -> CompiledStateGraph
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | `str \| BaseChatModel \| None` | `None` | LLM in `"provider:model"` format (e.g. `"anthropic:claude-sonnet-4-6"`) or initialized model instance |
| `tools` | `Sequence[BaseTool \| Callable \| dict] \| None` | `None` | Custom tools (functions, `@tool` decorated, or `BaseTool` instances). Added to built-in tools |
| `system_prompt` | `str \| SystemMessage \| None` | `None` | Custom instructions prepended to built-in prompt |
| `middleware` | `Sequence[AgentMiddleware]` | `()` | Additional middleware layers (logging, retries, interpreters, custom hooks) |
| `subagents` | `Sequence[SubAgent \| CompiledSubAgent \| AsyncSubAgent] \| None` | `None` | Custom subagent definitions for context-isolated delegation |
| `skills` | `list[str] \| None` | `None` | Paths to skill directories containing `SKILL.md` files |
| `memory` | `list[str] \| None` | `None` | Paths to `AGENTS.md` memory files (always loaded, unlike skills) |
| `permissions` | `list[FilesystemPermission] \| None` | `None` | Declarative read/write permission rules for filesystem access |
| `backend` | `BackendProtocol \| BackendFactory \| None` | `None` | Virtual filesystem backend (default: `StateBackend()`) |
| `interrupt_on` | `dict[str, bool \| InterruptOnConfig] \| None` | `None` | Human-in-the-loop config mapping tool names to interrupt settings |
| `response_format` | `ResponseFormat \| type \| dict \| None` | `None` | Structured output schema (Pydantic model or schema dict) |
| `context_schema` | `type \| None` | `None` | Custom context schema for passing runtime data |
| `checkpointer` | `Checkpointer \| None` | `None` | Persistence layer (required for HITL and multi-turn). E.g. `MemorySaver()` |
| `store` | `BaseStore \| None` | `None` | Cross-thread persistent store (required for `StoreBackend`) |
| `debug` | `bool` | `False` | Enable debug mode |
| `name` | `str \| None` | `None` | Agent name for identification |
| `cache` | `BaseCache \| None` | `None` | Tool call caching |

**Invocation**:
```python
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Hello"}]},
    config={"configurable": {"thread_id": "123"}}
)
print(result["messages"][-1].content)
```

## Five Built-in Capabilities

| Capability | Tool(s) | Description |
|------------|---------|-------------|
| **Planning** | `write_todos` | Task decomposition with statuses: `pending`, `in_progress`, `completed` |
| **Virtual Filesystem** | `read_file`, `write_file`, `edit_file`, `ls`, `glob`, `grep` | Context management via pluggable backends |
| **Shell Execution** | `execute` | Shell commands (sandbox backends only) |
| **Subagent Spawning** | `task` | Context-isolated delegation to specialized subagents |
| **Context Compression** | `compact_conversation` | Auto-summarization at 85% context window |

## Built-in Tools — Complete Reference

### Filesystem Tools (via FilesystemMiddleware)

| Tool | Description |
|------|-------------|
| `ls` | List directory contents with metadata (size, modified time) |
| `read_file` | Read file contents with line numbers; supports `offset`/`limit`; multimodal: images (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.heic`, `.heif`), video, audio, PDF/PPT |
| `write_file` | Create new files (create-only semantics — errors on conflict) |
| `edit_file` | Exact string replacement; `replace_all` for global mode |
| `glob` | Find files matching patterns (e.g., `**/*.py`) |
| `grep` | Search file contents; output modes: files only, content with context, counts |

### Execution & Planning Tools

| Tool | Description |
|------|-------------|
| `execute` | Run shell commands (sandbox backends only; default timeout 120s) |
| `write_todos` | Create/update structured task list (statuses: `pending`, `in_progress`, `completed`) |
| `task` | Delegate work to subagents; creates fresh agent with isolated context |
| `compact_conversation` | Trigger context summarization when approaching window limits |
| `eval` | Run JavaScript in QuickJS runtime (requires `CodeInterpreterMiddleware`) |

## Middleware Stack

Default middleware layers (bottom-to-top):

| Middleware | Purpose | Key Behavior |
|------------|---------|--------------|
| `FilesystemMiddleware` | File tools + large-result eviction | Evicts tool results >20k tokens to filesystem, replaces with `read_file` pointer |
| `SubAgentMiddleware` | `task` tool + subagent spawning | Creates isolated context per subagent; returns single final report |
| `SummarizationMiddleware` | Auto context compression | Triggers at 85% context window; summarizes older messages |
| `MemoryMiddleware` | AGENTS.md injection | Loads memory files every turn (always loaded, not progressive) |
| `SkillsMiddleware` | SKILL.md progressive disclosure | Reads frontmatter at startup; loads full content when relevant |
| `TodoListMiddleware` | Task tracking | Manages `write_todos` tool state |
| `AnthropicPromptCachingMiddleware` | Token optimization | Reduces redundant processing for Anthropic models |
| `PatchToolCallsMiddleware` | Error recovery | Fixes interrupted tool call messages |

**Custom middleware** uses `@wrap_tool_call` decorator or `AgentMiddleware` class:
```python
from langchain.agents.middleware import wrap_tool_call

@wrap_tool_call
def log_tool_calls(request, handler):
    print(f"Tool call: {request.name}")
    result = handler(request)
    return result

agent = create_deep_agent(model="...", middleware=[log_tool_calls])
```

**Interpreter middleware** (QuickJS):
```python
from langchain_quickjs import CodeInterpreterMiddleware
agent = create_deep_agent(model="...", middleware=[CodeInterpreterMiddleware()])
```

## System Prompt Assembly

Order: **`USER` → (`BASE` or `CUSTOM`) → `SUFFIX`**, joined by `\n\n`.

| Slot | Source | Notes |
|------|--------|-------|
| `USER` | `system_prompt=` argument | Always at front; caller's instructions take precedence |
| `BASE` | SDK default (`BASE_AGENT_PROMPT`) | Always present unless replaced by `CUSTOM` |
| `CUSTOM` | `HarnessProfile.base_system_prompt` | Replaces `BASE` outright when profile sets it |
| `SUFFIX` | `HarnessProfile.system_prompt_suffix` | Always at end; model-tuning guidance |

## Backend Hierarchy

| Backend | Scope | `execute` tool | Best For |
|---------|-------|----------------|----------|
| `StateBackend` | Thread-scoped (state) | No | Default; scratch pad for intermediate results |
| `FilesystemBackend` | Local disk | No | Local dev, CI; requires `virtual_mode=True` for safety |
| `StoreBackend` | Cross-thread (LangGraph store) | No | Long-term memory, multi-thread persistence |
| `ContextHubBackend` | LangSmith Hub repo | No | Durable storage without separate LangGraph store |
| `LocalShellBackend` | Local disk + shell | Yes | Local dev with shell; extends `FilesystemBackend` |
| Sandbox backends | Isolated environment | Yes | Modal, Daytona, Runloop, LangSmith; code execution |
| `CompositeBackend` | Routes by path prefix | Per route | Mix backends: e.g. `StateBackend` default + `StoreBackend` for `/memories/` |

**CompositeBackend routing** (most common pattern):
```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.store.memory import InMemoryStore

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=CompositeBackend(
        default=StateBackend(),
        routes={"/memories/": StoreBackend(namespace=lambda rt: (rt.server_info.user.identity,))},
    ),
    store=InMemoryStore(),
)
```

## Subagents

### Dictionary-based (most common)

```python
research_subagent = {
    "name": "researcher",              # Required: unique identifier
    "description": "Research topics",   # Required: used for delegation decisions
    "system_prompt": "You are...",      # Required: does NOT inherit from main
    "tools": [internet_search],         # Optional: overrides inherited tools entirely
    "model": "openai:gpt-5.4",         # Optional: defaults to main agent model
    "middleware": [],                    # Optional: does NOT inherit
    "interrupt_on": {},                 # Optional: overrides main agent
    "skills": ["/skills/research/"],    # Optional: does NOT inherit
    "response_format": MySchema,        # Optional: structured output
    "permissions": [...],               # Optional: replaces parent's permissions
}
```

**Default subagent**: A `general-purpose` subagent is auto-added unless you provide one with that name. Disable with `GeneralPurposeSubagentProfile(enabled=False)`.

### CompiledSubAgent (for complex workflows)
Pass a pre-built LangGraph `CompiledStateGraph` as a `CompiledSubAgent` for full graph topology control.

### AsyncSubAgent (background tasks)
Use for long-running tasks with `start`, `check`, `update`, `cancel` operations.

## Permissions

```python
from deepagents import create_deep_agent, FilesystemPermission

agent = create_deep_agent(
    model="...",
    permissions=[
        FilesystemPermission(operations=["write"], paths=["/policies/**"], mode="deny"),
        FilesystemPermission(operations=["read", "write"], paths=["/workspace/**"], mode="allow"),
    ],
)
```

- **Evaluation**: First-match-wins; if no rule matches, operation is allowed
- **Operations**: `"read"`, `"write"`
- **Modes**: `"allow"`, `"deny"`
- **Subagents**: Inherit parent permissions by default; `permissions=` replaces entirely
- **Note**: Permissions do NOT apply to sandbox backends (use backend policy hooks instead)

## Skills System

```python
agent = create_deep_agent(
    model="...",
    skills=["/skills/"],  # Directory containing SKILL.md files
    backend=StateBackend(),
    checkpointer=MemorySaver(),
)
```

- **SKILL.md format**: YAML frontmatter (`name`, `description`) + markdown body + `references/` + `scripts/`
- **Progressive disclosure**: Frontmatter read at startup; full content loaded only when relevant
- **Interpreter skills**: JavaScript modules loaded into QuickJS runtime

## Memory (AGENTS.md)

```python
agent = create_deep_agent(
    model="...",
    memory=["/AGENTS.md"],   # Always loaded every turn
    checkpointer=MemorySaver(),
)
```

- Uses `AGENTS.md` files for persistent context (coding style, preferences, conventions)
- **Always loaded** (unlike skills which use progressive disclosure)
- With `StateBackend`: seed via `"files": {"/AGENTS.md": create_file_data(content)}`
- With `StoreBackend`: use `store.put()` to pre-populate

## Human-in-the-Loop

```python
from langgraph.checkpoint.memory import MemorySaver

agent = create_deep_agent(
    model="...",
    interrupt_on={
        "write_file": True,                    # approve, edit, reject, respond
        "execute": {"allowed_decisions": ["approve", "reject"]},
    },
    checkpointer=MemorySaver(),  # REQUIRED for HITL
)
```

- **Decisions**: `approve`, `edit`, `reject`, `respond`
- **Subagent HITL**: Subagents can have their own `interrupt_on` config
- **Checkpointer is mandatory** for HITL to work

## Streaming

```python
# Stream modes
for event in agent.stream(
    {"messages": [{"role": "user", "content": "Hello"}]},
    config={"configurable": {"thread_id": "123"}},
    stream_mode="updates",  # "updates" | "messages" | "custom"
):
    print(event)
```

- **Stream modes**: `updates` (state snapshots), `messages` (token-by-token), `custom`
- **v2 format**: Structured events with namespace routing
- **Subagent streaming**: Events include agent metadata for frontend integration
- **Event streaming**: `stream_events()` with typed projections

## Structured Output

```python
from pydantic import BaseModel, Field

class Report(BaseModel):
    title: str = Field(description="Report title")
    findings: list[str]

agent = create_deep_agent(model="...", response_format=Report)
result = agent.invoke({"messages": [...]})
print(result["structured_response"])  # Validated Pydantic model
```

## Harness Profiles

```python
from deepagents import HarnessProfile, register_harness_profile

register_harness_profile(
    "openai:gpt-5.4",
    HarnessProfile(
        system_prompt_suffix="Respond in under 100 words.",
        excluded_tools=frozenset({"ls", "glob"}),
        general_purpose_subagent=GeneralPurposeSubagentProfile(enabled=False),
    ),
)
```

- **Registration keys**: Provider (`"openai"`) or `provider:model` (`"openai:gpt-5.4"`)
- **Merge**: Provider-level and model-level profiles merge at resolution time

## Ecosystem

- **Deep Agents Code** (`dcode`) — Terminal coding agent (like Claude Code), built on the same SDK
- **ACP** — Agent Client Protocol connector for editor integration (Zed, VS Code)
- **Eval Framework** — Behavior testing with LangSmith tracing
- **Partner Backends** — Daytona, Modal, Runloop, QuickJS, AgentCore

## When to Use DeepAgents

**Use when**: Multi-step tasks, large tool results, subagent delegation needed, cross-session memory, coding agents, research automation.

**Use simpler tools when**: Simple 1-2 tool calls, need fine-grained graph topology control, or already deeply invested in custom LangGraph workflows.

## Documentation Reference Map

All documentation is bundled inside this skill. Read the relevant file when deep knowledge is needed for a specific topic.

### Official Documentation (references/docs/)

| Topic | File | When to Read |
|-------|------|-------------|
| Framework overview | [Deep Agents overview.md](references/docs/Deep Agents overview.md) | Understanding what DeepAgents is, when to use it |
| Getting started | [Quickstart.md](references/docs/Quickstart.md) | Building first agent, installation, basic usage |
| Full customization | [Customize Deep Agents.md](references/docs/Customize Deep Agents.md) | All configuration options, parameters, advanced setup |
| Harness built-in tools | [Harness capabilities.md](references/docs/Harness capabilities.md) | Built-in tool details, middleware behavior |
| Configuration system | [Configuration.md](references/docs/Configuration.md) | config.toml, environment variables, data locations |
| Model selection | [Models.md](references/docs/Models.md) | Supported models, evaluation scores, model switching |
| Model providers | [Model providers.md](references/docs/Model providers.md) | Provider setup, credentials, CLI model flags |
| Profiles system | [Profiles.md](references/docs/Profiles.md) | Provider/model-specific config bundles |
| Backends & storage | [Backends.md](references/docs/Backends.md) | StateBackend, FilesystemBackend, StoreBackend, CompositeBackend |
| Sandbox execution | [Sandbox.md](references/docs/Sandbox.md) | Sandbox architecture, lifecycle, file operations |
| Sandbox providers | [Sandboxes.md](references/docs/Sandboxes.md) | Daytona, Modal, Runloop, AgentCore, LangSmith setup |
| Remote sandboxes | [Use remote sandboxes.md](references/docs/Use remote sandboxes.md) | Remote sandbox configuration |
| Subagents | [Subagents.md](references/docs/Subagents.md) | Custom subagents, CompiledSubAgent, context isolation |
| Async subagents | [Async subagents.md](references/docs/Async subagents.md) | Background tasks, start/check/update/cancel |
| Subagent in Code | [Use subagents in Deep Agents Code.md](references/docs/Use subagents in Deep Agents Code.md) | Subagent usage in CLI agent |
| Streaming | [Streaming.md](references/docs/Streaming.md) | Stream modes, v2 format, namespace routing |
| Event streaming | [Event streaming.md](references/docs/Event streaming.md) | stream_events(), typed projections, subagent streams |
| Subagent streaming | [Subagent streaming.md](references/docs/Subagent streaming.md) | Frontend subagent cards, React hooks |
| Interpreters | [Interpreters.md](references/docs/Interpreters.md) | QuickJS runtime, PTC, code-first orchestration |
| Skills system | [Skills.md](references/docs/Skills.md) | SKILL.md format, progressive disclosure, interpreter skills |
| Memory | [Memory.md](references/docs/Memory.md) | Long-term memory, scopes, episodic/semantic memory |
| Memory & Skills summary | [Memory and Skills.md](references/docs/Memory and Skills.md) | Quick reference for both systems |
| Context engineering | [Context engineering in Deep Agents.md](references/docs/Context engineering in Deep Agents.md) | Context types, compression pipeline, runtime context |
| Permissions | [Permissions.md](references/docs/Permissions.md) | FilesystemPermission, rule ordering, glob patterns |
| Human-in-the-loop | [Human-in-the-loop.md](references/docs/Human-in-the-loop.md) | interrupt_on, decisions, subagent HITL |
| MCP tools | [MCP tools.md](references/docs/MCP tools.md) | MCP server configuration, tool loading |
| Todo list | [Todo list.md](references/docs/Todo list.md) | write_todos, task tracking, frontend integration |
| Deep Agents Code (CLI) | [Deep Agents Code.md](references/docs/Deep Agents Code.md) | dcode CLI, features, configuration, skills |
| Frontend integration | [Frontend.md](references/docs/Frontend.md) | useStream hook, React components |
| Data locations | [Data locations.md](references/docs/Data locations.md) | File paths, config precedence |
| Production deployment | [Going to production.md](references/docs/Going to production.md) | Multi-tenancy, security, scaling, monitoring |
| vs Claude Agent SDK | [Comparison with Claude Agent SDK.md](references/docs/Comparison with Claude Agent SDK.md) | Feature comparison, when to choose which |

### Synthesized Introductory Guide (from deepagents入门/ tutorials)

| Topic | File | When to Read |
|-------|------|-------------|
| Complete Getting Started Guide | [getting-started.md](references/getting-started.md) | First time learning the framework — covers all topics with code examples |
