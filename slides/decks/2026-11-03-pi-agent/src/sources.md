# 内容来源与核对范围

核对日期：2026-10-26（结构重构后复核 2026-12-13）。Pi 源码固定到 [d5b3de22](https://github.com/earendil-works/pi/tree/d5b3de22d0e24a3e9c38a9410d3329b099717283)，不是对未来版本的承诺。当前 Pi 已更新到 1.9.x，本稿机制描述仍然成立，API、事件名与默认值以官方文档为准。

## 官方来源

| 内容 | 官方来源 |
| --- | --- |
| 一次请求的整体链路 | [how-pi-works.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/how-pi-works.md) |
| 三层结构与终端界面基础设施 | 各包 README |
| 消息类型、内容块与两层转换 | [message-types.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/message-types.md)、[agent/README](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/README.md) |
| 工具参数校验、执行、异常与结果回注 | [agent-loop.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts) |
| 内置八把 tool、三组组合、参数与输出截断 | [tools/index.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/coding-agent/src/core/tools/index.ts)、同目录的 read.ts、write.ts、edit.ts、bash.ts、powershell.ts、grep.ts、find.ts、ls.ts、truncate.ts |
| tool 的 snippet 与 guidelines 如何进 system prompt | [system-prompt.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/coding-agent/src/core/system-prompt.ts) |
| 事件类型、订阅与扩展 | [agent/README](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/README.md)、[extensions.md](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/coding-agent/docs/extensions.md) |
| 会话树、当前分支与 /tree、/fork、/clone | [sessions.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md) |
| JSONL、id / parentId 与条目类型 | [session-format.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/session-format.md) |
| 压缩触发、切点与结构化摘要 | [compaction.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/compaction.md) |
| 系统提示词与上下文文件 | [configuration.md](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/coding-agent/docs/configuration.md)、[skills.md](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/coding-agent/docs/skills.md) |
| 权限、信任与隔离 | [security.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md)、[containerization.md](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md) |

## 页面与来源对应

| 页 | 机制 | 主要依据 |
| --- | --- | --- |
| 2 | 三层结构、依赖方向 | 各包 README、how-pi-works.md |
| 3 | system prompt 是最前面的 system message；当前分支、tool 定义与 skill 目录 | how-pi-works.md 的 Context、message-types.md 的 SystemMessage、coding-agent 的 system-prompt.ts、agent/README 的 Message Flow |
| 4 | 内层八种角色、外层四种、调用 ID 关联 | message-types.md、packages/ai/src/types.ts、agent/README |
| 5 | 适配层、流式事件与结束原因 | packages/ai、agent/README 的 Event Flow |
| 6 | 工具管道、钩子、错误即消息、输出截断 | agent-loop.ts 的 prepareToolCall 与 executePreparedToolCall、agent/README 的 Tools 与 Error Handling |
| 7 | 循环、停止原因与两种干预 | agent-loop.ts、agent/README 的 Steering and Follow-up |
| 8 | 真实 Pi 核心运行记录 | demo/pi-runtime/run.mjs、result.json、独立 pnpm-lock.yaml |
| 9 | 截断、组装、compaction、分支摘要四层 | sessions.md、compaction.md、session-format.md、coding-agent 的 tools/truncate.ts |
| 10 | 分支与回退，不回滚磁盘 | sessions.md、session-format.md |
| 11 | 订阅与扩展、决策点事件 | agent/README 的 Event Types 与 Extensions |
| 12 | 无内建权限系统、进程内执行、提示注入 | security.md、containerization.md、extensions.md |
| 14 | 内置八把 tool 的参数与输出边界、三组组合、tools 段与 rules 段的来源 | tools/index.ts 等九个文件、system-prompt.ts |
| 15 | tool、MCP、skill、extension 的定位与选中方式 | extensions.md、mcp.md、skills.md、codemode.md |

## 演示边界

- 第 2–7、9–12 页的职责图表示职责与数据流向，不是每次调用的严格调用栈，也不代表所有产品共用的内部协议。
- 第 8 页展示实际 Pi 核心循环的保存记录，使用预设模型回复与自定义教学工具；模型没有实际推理，因此不证明 Pi CLI 或任何模型能自主解决任务。页面只读取 `result.json`，不执行本机命令。
- 附录第 16 页在浏览器计算示例，不等于 Pi 在本机执行工具。
- `demo/` 可离线重放修复前后的行为，输出来自实际断言。
- 省略了校验、错误处理、取消、并发与流式执行的实现细节，以固定版本源码为准。
- `/tree` 和 `/fork` 操作的是会话，不会自动回滚磁盘文件。

## 教程与产品对照

| 来源 | 使用范围 |
| --- | --- |
| [冬瓜的 Pi Agent 教程](https://www.dgzhuya.com/) | 参考十章覆盖的知识领域，改为按一次请求的链路讲解，未照搬章节内容。教程源码轨基于 Pi v0.80.2，实战轨基于 v0.83.0。 |
| [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | Harness、会话状态、事件、工具、沙箱与批准策略 |
| [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) | 收集上下文、行动、验证的循环 |
| [OpenCode Agents](https://opencode.ai/docs/agents/) | 主 Agent、子 Agent、模型与工具权限配置 |

对照核对日期：2026-10-26。产品映射是对公开职责的归纳，不推断闭源模型与服务实现，也不做未经测量的性能排名。

## Pi 实现补充

- 第 6 页的管道只保留主干：完整管道在前后还各有参数预处理与后置钩子（可修改结果）。
- 第 8 页执行 npm 发布包 [@earendil-works/pi-agent-core@1.4.0](https://www.npmjs.com/package/@earendil-works/pi-agent-core/v/1.4.0)，固定版本与依赖完整性记录在 `demo/pi-runtime/pnpm-lock.yaml`。实验记录：5 次模型边界调用、4 次工具执行，修复前 2/4 通过，修复后 4/4 通过，最终事件 agent_end。
- 第 9 页的压缩默认 `reserveTokens` 16384、`keepRecentTokens` 20k，以官方 compaction.md 为准。
- 第 14 页的数值按固定版本源码核对：`DEFAULT_MAX_LINES` 2000、`DEFAULT_MAX_BYTES` 50KB、`GREP_MAX_LINE_LENGTH` 500；grep / find / ls 的默认条数分别是 100 / 1000 / 500；默认 `selectedTools` 是 read、bash、edit、write。2026-12-14 在 `main` 上复核，结论一致。
- 第 12 页的权限表述依据官方 security.md：Pi 不包含限制文件系统、进程、网络或凭据访问的内建权限系统。

## Slidev 表达与视觉参考

- [Slidev 53.0.0 发布说明](https://github.com/slidevjs/slidev/releases/tag/v53.0.0)，Node.js 22.12+。
- [点击与动画](https://sli.dev/guide/animations)、[Shiki Magic Move](https://sli.dev/features/shiki-move)。
- 视觉参考 Anthony Fu 的《Make Tools That People Love》与 sxzz 的《Vue Vapor：重新发明》：大字、留白和低对比背景控制节奏。设计参考核对日期：2026-10-27。
- 本稿的布局、CSS 与职责图组件独立编写；`MechanismDiagram` 为本稿自绘 SVG，按点击逐层显露。
