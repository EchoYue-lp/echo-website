# Echo

> **历史英文参考**
> 本页保留旧版产品说明；当前产品请阅读[中文说明](/eko/docs/overview)。下文不是当前中文主维护文档的同步译文。

**/ˈɛk.oʊ/** · **EK-oh**

Echo is a local personal assistant running on the user's machine. The approved
target has one GUI product entry, with IM messages and cron as retained background
triggers. GUI terminals, Agent shell tools, desktop launch arguments and the
independent SDK Host stdio protocol remain valid capabilities.

The historical baseline described here contained TUI, REPL, CLI/JSONL and channel adapters.
Their shared services remain authoritative during migration; the old requirement
to keep expanding all console surfaces has been superseded. Removing console
entry points must wait for GUI-owned IM lifecycle, cron and recovery acceptance.
This documentation change does not delete any runtime entry or protocol.

Echo no longer requests the framework LSP feature, registers language-server tools,
or exposes LSP commands/settings/IPC. Old configuration and plugin declarations
receive explicit retirement diagnostics without deleting user files. Mixed plugins
retain legal components and their existing publication/cleanup receipts. Framework
A2A/LSP APIs still exist pending both consumers' acceptance; console surfaces,
IM, cron, MCP and Subagent are retained in this consumer-only change.

## Capability boundary

- Read project instructions, files, and code context
- Use tools, skills, hooks, plugins, and user-configured MCP servers
- Organize work with a conversation Todo. The main Agent can act directly or delegate, and a new Run can continue the same Todo.
- Discover, inspect, message, follow up, wait for, and interrupt Conversation Agents and exact Task Subagent attempts through six bounded `agent_*` tools
- Mark interrupted runs after restart and use saved conversation state, Todo, and results to continue in a new Run. GUI, IM, and cron share the application runtime.
- Keep an unsettled execution nonterminal and retain its original owner; an unknown outcome does not authorize replay or duplicate execution
- Control Skills, prepared Plugin generations, MCP, Hooks, Browser, and direct-user tool visibility through scoped application authorities
- Publish generation-bound hot memory once for the primary, existing pooled Agents, and future Agents at the next model safe point
- Store structured application state, including conversations, memory, runs, and checkpoints, in local SQLite. Application-managed attachments and large outputs can remain files.

This website is a reviewed projection of product facts; it does not define Echo behavior or public APIs. The [Echo source repository](https://github.com/EchoYue-lp/echo-agent-cli), its maintained docs, and its ADRs remain authoritative for implementation and configuration.
