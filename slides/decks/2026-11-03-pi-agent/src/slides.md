---
theme: default
title: Pi Agent：一句话，到一次提交
author: 内部技术分享
colorSchema: dark
aspectRatio: 16/9
transition: fade-out
mdc: true
routerMode: hash
layout: default
class: talk-cover
fonts:
  provider: none
---

<div class="cover-eyebrow">PI AGENT · IMPLEMENTATION WALKTHROUGH</div>

<h1 class="cover-title">一句话，<br>到一次<span>提交</span></h1>

<div class="cover-deck">以 Pi 为例，拆开 Coding Agent 的实现</div>
<div class="cover-signature">context · message · model · tool · loop · session · extension</div>

<!--
**本页目标｜约 1 分钟**

开场直接给结论：今天不讲概念，直接看 Pi 的实现。

**开场可以这样说**

“我们在终端里打一句话，几秒后代码被改好、测试跑过。中间发生了什么？今天不讲抽象概念，直接拆 Pi 的实现：一次请求从进入 session，到组装 context、调用模型、执行 tool、回到模型，直到落盘。”

先约定一个词：Harness 指模型外围组织工作过程的运行系统。模型负责生成下一步，Harness 负责把输入、tool 和结果接起来。

**过渡**

“先看 Pi 把这件事拆成了哪几层、哪几个环节。”

**来源备查，不用念**

来源：Pi 官方 how-pi-works.md；固定版本 agent-loop.ts。
-->

---
name: overview
class: talk-diagram
clicks: 3
---

<h1>全景：三层结构与八个环节</h1>
<div class="slide-lead">一次请求从进入 session 到落盘，依次经过下面八个环节。</div>

<MechanismDiagram kind="architecture" :step="$clicks" />

<div class="stage-chips">
<span>① context</span><span>② message</span><span>③ model</span><span>④ tool</span><span>⑤ result</span><span>⑥ loop</span><span>⑦ session</span><span>⑧ extension</span>
</div>

<div class="map-foot">依赖只能从上往下：去掉上层，下层仍然可以单独使用。</div>

<!--
**本页目标｜约 2 分钟**

给出全篇地图，后面每一页对应其中一个环节。

**按画面讲**

- 初始，pi-coding-agent：“tool、session、extension 都在这一层，是具体业务。”
- 点击 1，pi-agent-core：“message、循环、运行 event 在这一层，是通用引擎。”
- 点击 2，pi-ai：“模型与提供商适配在这一层，只管怎么调模型。”
- 点击 3，pi-tui：“终端界面是独立基础设施，不在每次模型调用的必经路径上。”

**关键一句**

依赖只能从上往下。去掉上层，下层还能单独用：只用 pi-ai 可以调模型，只用 core 可以跑自己的 Agent。这也是判断分层是否被污染的试金石。

**过渡**

“第一个环节：模型到底能看到什么。”

**来源备查，不用念**

来源：固定版本各包 README；官方 how-pi-works.md。
-->

---
name: context
class: talk-diagram
clicks: 4
---

<h1>Context：先决定模型能看到什么</h1>
<div class="slide-lead">规则、目标、观察结果和 tool 定义，在这里组装成本轮输入。</div>

<MechanismDiagram kind="context" :step="$clicks" />

<div class="fact-list">
<div>system prompt 不是上下文之外的东西：它就是 message 列表最前面那条 role 为 system 的 message，tool 定义也挂在它上面。</div>
<div>它由命名段落拼装：基础人设、tool 说明、规则、context 文件、skill 目录、工作目录；skill 全文按需加载。</div>
<div>历史只取当前 branch，其他 branch 不进入本轮输入。</div>
</div>

<!--
**本页目标｜约 2 分 30 秒**

讲清“本轮输入”是怎么拼出来的，这是最容易被忽略、也最影响结果的一步。

**按画面讲**

- 初始，规则：“长期约定，比如项目规范、构建命令。”
- 点击 1，目标：“用户这次要解决的问题。”
- 点击 2，观察：“已经读到的代码和测试结果。”
- 点击 3，tool 定义与本轮 context：“可采取的动作也一起进入输入；context 在这里筛选、排序、转换。”
- 点击 4，模型：“模型只看到本轮输入，看不到整个 session。”

**关键一句**

模型的表现，很大程度由这一步决定。同样一个模型，输入里有没有项目规范、有没有 tool 定义、有没有上一次失败输出，结果完全不同。

**边界说明**

system prompt 不是上下文之外的东西：它就是 message 列表最前面那条 role 为 system 的 message，tool 定义也挂在它上面。它由命名段落拼装，除基础人设外，每段都包在同名标签里，后续可以按名字替换或删除。

裁剪与翻译分两步：前者处理“留哪些 message”，后者处理“怎么变成模型认识的消息”。细节以固定版本源码为准。

**过渡**

“这些内容进入输入之前，先要变成 message。”

**来源备查，不用念**

来源：官方 how-pi-works.md 的 Context 一节；固定版本 packages/agent/README.md 的 Message Flow。
-->

---
name: messages
class: talk-diagram
clicks: 3
---

<h1>Message：内层八种，外层四种</h1>
<div class="slide-lead">功能层要八种角色，模型层只认四种；翻译发生在最后一次调用之前。</div>

<MechanismDiagram kind="messages" :step="$clicks" />

<div class="fact-list">
<div>内层八种：system、user、assistant、toolResult、bashExecution、custom、branchSummary、compactionSummary。</div>
<div>后四种是 coding-agent 的扩展，发送前会翻译成模型认识的消息；外层只有 system、user、assistant、toolResult。</div>
</div>

<!--
**本页目标｜约 2 分钟**

解释为什么会有“两层 message”，以及 tool call 和结果怎样靠调用 ID 对上。

**按画面讲**

- 初始，user：“用户的目标进入历史。”
- 点击 1，assistant：“模型返回 tool call，带调用 ID。”
- 点击 2，toolResult：“tool 结果用同一个 ID 关联回请求。”
- 点击 3，下一轮：“目标、已有 message 和新结果一起，构成下一轮输入。”

**关键一句**

数据结构要同时照顾两个读者：模型只认四种消息，功能层需要八种角色。设计时不要为了协议方便提前把数据拍扁，一旦拍扁，界面和持久化就拿不回结构。

**如果有人追问八种**

system、user、assistant、toolResult 是通用角色；bashExecution（直接跑的命令）、custom（extension 注入的上下文）、branchSummary、compactionSummary 是 coding-agent 的扩展，发送前会翻译成模型认识的消息。

**过渡**

“message 准备好了，接下来是真正发起调用。”

**来源备查，不用念**

来源：固定版本 message-types.md 与 packages/agent/README.md。
-->

---
name: model
class: talk-diagram
clicks: 2
---

<h1>模型调用：一个循环接多个提供商</h1>
<div class="slide-lead">适配层只约定输入和输出，不规定中间怎么实现。</div>

<MechanismDiagram kind="adapter" :step="$clicks" />

<div class="fact-list">
<div>回复是流式的：开始、增量更新、结束，各发一次 event。</div>
<div>回复里除了文字，还可能有 tool call；结束原因由一个字段标记。</div>
<div>每次调用都记录用量与成本。</div>
</div>

<!--
**本页目标｜约 2 分钟**

说明为什么需要适配层，以及模型返回了什么。

**按画面讲**

- 初始，Agent 循环：“循环只管 context 和 tool，不关心具体供应商。”
- 点击 1，pi-ai：“适配层提供统一接口。”
- 点击 2，多个提供商：“各家的 message 格式、流式方式、思考参数都不一样，由适配层翻译。”

**关键一句**

模型只是提出请求，它不碰环境。返回内容里有文字，也可能有 tool call；结束原因可能是正常结束、还要继续、出错或被取消。

**过渡**

“拿到 tool call 之后，真正的动作才开始。”

**来源备查，不用念**

来源：固定版本 packages/ai 与 packages/agent/README.md 的 Event Flow。
-->

---
name: pipeline
class: talk-diagram
clicks: 3
---

<h1>Tool：一次调用要穿过校验、hook 与执行</h1>
<div class="slide-lead">名称定位实现，参数按 Schema 校验，调用 ID 把结果关联回请求。</div>

<MechanismDiagram kind="contract" :step="$clicks" />

<div class="fact-list">
<div>校验之后、执行之前有前置 hook，可以拦截或改写这次调用。</div>
<div>失败不会打断循环：异常被编码成一条带错误标记的结果交回模型。</div>
<div>输出会被截断，避免一条命令的输出撑爆 context。</div>
</div>

<a class="jump-link" href="#/14" @click.stop="$slidev.nav.go(14)">延伸：Pi 内置的八把 tool →</a>

<!--
**本页目标｜约 2 分 30 秒**

把“调用 tool”从一个函数调用，纠正成一条受控管道。

**按画面讲**

- 初始，name：“按名称找到已注册的实现。”
- 点击 1，path：“参数按 Schema 校验，不合法就不执行。”
- 点击 2，id：“调用 ID 用来把请求和结果对上。”
- 点击 3，execute：“由宿主执行真实动作，模型不直接碰环境。”

**关键一句**

错误信息写得越具体，模型纠错能力越强。只回“查询失败”，模型只能瞎猜；告诉它“表不存在，库里只有三张表”，它马上知道换表名。

**边界说明**

完整管道在前后还各有一步：参数预处理和后置 hook（可修改结果）。本页只保留主干。

**延伸**

有人问“Pi 到底给了模型哪些 tool”时，右下角跳到附录第 14 页，那里有八把内置 tool 的参数与输出边界。

**过渡**

“tool 结果回来了，循环怎么决定要不要继续？”

**来源备查，不用念**

来源：固定版本 agent-loop.ts 的 prepareToolCall 与 executePreparedToolCall；packages/agent/README.md 的 Tools 与 Error Handling。
-->

---
name: loop
class: talk-diagram
clicks: 4
---

<h1>循环：什么时候继续，什么时候结束</h1>
<div class="slide-lead">一个 turn 是一次模型调用加一批 tool；一次完整运行是多个 turn。</div>

<MechanismDiagram kind="loop" :step="$clicks" />

<div class="fact-list">
<div>结束原因可能是正常完成、出错或被取消。</div>
<div>运行中可以插话：等这一批 tool 跑完再注入。</div>
<div>也可以追加：Agent 本来要停时，再跑一轮。</div>
</div>

<!--
**本页目标｜约 2 分钟**

讲清循环的停止条件与两种干预方式。

**按画面讲**

- 初始，context：“目标和已有的观察结果。”
- 点击 1，模型：“生成下一步。”
- 点击 2，tool 执行：“宿主产生真实动作。”
- 点击 3，结果 message：“内容、输出或错误，回到 context。”
- 点击 4，本轮结束：“没有新的 tool call，这一轮就结束。”

**关键一句**

决策外包给模型输出，代码只做最简单的信号判断。内核只有十几行，产品功能是按需叠加上去的。

**过渡**

“这套循环跑起来是什么样？用真实 Pi 核心跑一遍。”

**来源备查，不用念**

来源：固定版本 agent-loop.ts 与 packages/agent/README.md 的 Steering and Follow-up。
-->

---
name: runtime
class: talk-runtime
clicks: 4
---

<h1>真实运行：核对结果是否回到下一次输入</h1>
<PiRuntimeProof :step="$clicks" />

<!--
**本页目标｜约 3 分钟**

用真实 Pi 核心验证机制：tool 结果确实回到了下一次输入。

**先说明实验边界**

“这里是已保存的本地运行记录。Pi core 负责调度，模型回复由脚本预设，read、edit、bash 是精简自定义教学 tool。文件读写和测试真实发生在独立临时目录。”网页本身只展示记录。

补一句版本口径：“这是核对时的版本，Pi 当前已更新到 1.9.x。演示用固定依赖复现，机制没有变。”

**按五个状态讲**

- 初始，读取实现：“返回真实文件内容，脚本检查下一次调用确实拿到了它。”
- 点击 1，复现报错：“失败输出也进入下一次输入。”
- 点击 2，执行修改：“临时文件真正改变。”
- 点击 3，再次验证：“同一组验收重跑通过。”
- 点击 4，本轮结束：“五次模型边界调用、四次 tool 执行，最后收到结束 event。”

**关键一句**

这个实验验证的是参数校验、tool 执行和结果回注，没有验证模型的自主规划或纠错。

**操作与衔接**

如果听众要求复现，可在本稿源码目录运行 `pnpm --dir demo/pi-runtime demo`，无需模型。运行失败就保留报错，继续展示已保存记录。

**来源备查，不用念**

来源：demo/pi-runtime/run.mjs、result.json、独立 pnpm-lock.yaml。
-->

---
name: session
class: talk-diagram
clicks: 2
---

<h1>Session 与 Context：本轮输入从哪里来</h1>
<div class="slide-lead">Session 记录是完整的；本轮 context 是筛选和 compaction 之后的结果。</div>

<MechanismDiagram kind="session" :step="$clicks" />

<div class="fact-list">
<div>截断：单条 tool 输出有行数和字节两个上限（默认 2000 行、50KB），先到先算，不返回半行。</div>
<div>compaction：接近窗口上限时触发，从最新 message 往回累加找切点；摘要用固定模板，原始条目不删除。</div>
<div>分支摘要：离开 branch 时，可以把旧 branch 的结论带进新 branch。</div>
</div>

<!--
**本页目标｜约 2 分 30 秒**

讲清 session 记录与本轮 context 的区别，以及 compaction 怎么做。

**按画面讲**

- 初始，session 记录：“一行一个条目，每个条目有 ID 和父 ID。”
- 点击 1，选择与转换：“取当前 branch，应用摘要，保留近期 message。”
- 点击 2，本轮 context：“这才是真正送进模型的内容。”

**关键一句**

切点从最新 message 往回累加，保留最近的 context，因为越近的内容越关键。摘要用固定模板，让模型每个维度都必须填一遍。

**四层各管一件事**

截断管“单条太大”，组装管“该带哪些”，compaction 管“历史太长”，分支摘要管“换 branch 后别丢结论”。任何一层都不能替代其他层。

**过渡**

“既然记录是完整的，能不能退回去换个思路？”

**来源备查，不用念**

来源：官方 sessions.md、compaction.md、session-format.md。
-->

---
name: branch
class: talk-diagram
clicks: 3
---

<h1>Session 分支：换 branch 只移动当前位置</h1>
<div class="slide-lead">Session 是一棵只追加的树；离开时可以生成摘要带进新 branch。</div>

<MechanismDiagram kind="branch" :step="$clicks" />

<div class="fact-list">
<div>每个条目记录父节点，写入后不再修改。</div>
<div>切换模型、调整思考级别也记录成节点，回退时状态自动回到当时的样子。</div>
</div>

<div class="bottom-note">最容易踩的坑：换 branch 不会回滚已经写进磁盘的文件。</div>

<!--
**本页目标｜约 2 分钟**

讲清 session 树的价值和边界。

**按画面讲**

- 初始，共同起点：“读取与复现是两条 branch 共有的。”
- 点击 1，方案 A：“一条路线走到测试。”
- 点击 2，方案 B：“换个思路，从起点长出另一条 branch。”
- 点击 3，磁盘状态：“文件状态要另外管理。”

**关键一句**

树形加只追加，实现的是“不丢数据的回退”。代价是存储，但换来的是可以随时换思路而不破坏历史。

**过渡**

“机制讲完了。想给 Pi 加能力，挂在哪里？”

**来源备查，不用念**

来源：官方 sessions.md 与 session-format.md。
-->

---
name: events
class: talk-diagram
clicks: 3
---

<h1>Event 与 Extension：观察与干预的两条通道</h1>
<div class="slide-lead">subscribe 只能观察，extension 可以干预；差别在于 Agent 等不等你的返回值。</div>

<MechanismDiagram kind="events" :step="$clicks" />

<div class="fact-list">
<div>extension 是加载进 Pi 进程的模块，可注册 tool、命令和事件处理；subscribe 只能观察。</div>
<div>extension 可以干预：拦 tool、改 context、换 prompt，Agent 会等你的返回值。</div>
<div>tool 执行前后、发给模型之前，这几个决策点只有 extension 能收到。</div>
</div>

<a class="jump-link" href="#/15" @click.stop="$slidev.nav.go(15)">延伸：tool / MCP / skill / extension 怎么选 →</a>

<!--
**本页目标｜约 2 分钟**

回答最实际的问题：想加审计、加拦截、改 context，挂在哪里。

**按画面讲**

- 初始，Agent 运行：“文字和 tool call 在同一次运行里产生。”
- 点击 1，运行 event：“开始、更新、结束，各发一次。”
- 点击 2，界面与日志：“只读消费，适合展示和记录。”
- 点击 3，extensionhook：“按契约参与流程，可以改变结果。”

**关键一句**

判断用哪条通道，只问一句：你的代码要不要改变 Agent 的行为。要就写 extension，不要 subscribe 就够了。

**边界说明**

extension 运行在 Agent 进程内，拥有与宿主相同的权限；event 名与能力随版本变化。

**过渡**

“最后一件事：这些动作的边界在哪里。”

**来源备查，不用念**

来源：固定版本 packages/agent/README.md 的 Event Types 与 Extensions。
-->

---
name: boundary
class: talk-diagram
clicks: 2
---

<h1>权限边界：Pi 靠运行环境限权</h1>
<div class="slide-lead">tool 在 Pi 进程内执行，权限等于启动它的用户。</div>

<MechanismDiagram kind="boundary" :step="$clicks" />

<div class="fact-list">
<div>Pi 没有内建权限系统：tool 在进程内执行，权限等于启动它的用户，也不会每次调用弹窗确认。</div>
<div>extension hook 可以拦截调用，但那是扩展能力；项目信任只决定加载哪些项目资源，不限制 tool 能访问什么。</div>
<div>文件、命令输出和模型回复都可能夹带指令，属于外部数据；要真正的边界，只能靠容器、虚拟机或沙箱。</div>
</div>

<!--
**本页目标｜约 2 分钟**

把安全边界讲清楚，避免听众以为“prompt 里说了只改这个文件”就安全了。

**按画面讲**

- 初始，模型请求：“提示里的约定只能指导行为，起不到强制作用。”
- 点击 1，tool 执行：“tool 在 Pi 进程内运行，权限等于启动它的用户。”
- 点击 2，真实环境：“文件、进程、网络，只有容器、虚拟机或沙箱能限制影响范围。”

**关键一句**

看转录、用信任机制、审查改动，都替代不了隔离。真正的边界是限制它能访问和影响的范围。

**容易被追问**

“批准”这套流程是 extension 自己写的，Pi 不提供。官方示例就是监听 `tool_call` 事件，用 `ctx.ui.confirm` 问用户，用户不同意就返回 `{ block: true, reason }`：

```ts
pi.on("tool_call", async (event, ctx) => {
  if (isToolCallEventType("bash", event) && event.input.command.includes("rm -rf")) {
    const ok = await ctx.ui.confirm("Dangerous!", "Allow rm -rf?")
    if (!ok) return { block: true, reason: "Blocked by user" }
  }
})
```

补充三点：`event.input` 可以就地改写参数，改完不再重新校验；`tool_call` 处理函数出错会直接拦下这次调用（fail-safe）；只有 TUI 和 RPC 模式能弹窗，JSON 与 print 模式下 UI 方法是空操作，扩展只能按规则直接放行或拦截。

项目信任只决定加载哪些项目资源，不限制 tool 能访问什么。

**过渡**

“回到开头，一句话到一次提交。”

**来源备查，不用念**

来源：官方 security.md 与 containerization.md。
-->

---
name: closing
class: talk-finale
clicks: 1
---

<div class="section-label">回到开头</div>
<h1>一句话，到一次<span>提交</span>。</h1>

<div class="chain">
<div class="chain-row">
<span class="chain-end">一句话</span>
<i>→</i><span>context</span>
<i>→</i><span>message</span>
<i>→</i><span>model</span>
<i>→</i><span>tool</span>
</div>
<div class="chain-row">
<span>result</span>
<i>→</i><span>loop</span>
<i>→</i><span>session</span>
<i>→</i><span>extension</span>
<i>→</i><span class="chain-end">一次提交</span>
</div>
</div>

<div class="closing-line" v-click="1">中间这八个环节，就是 Harness。</div>

<div class="bottom-note">同一个循环可以嵌进不同的产品；想继续深入，附录第 18 页按目的给了三条阅读路线。</div>

<!--
**本页目标｜约 1 分钟**

回扣开场的问题，把今天走过的链路收成一句话。

**按画面讲**

- 初始，读一遍这条链路：“开头我们问，一句话怎么变成一次提交。答案就是这条链：context、message、model、tool、result、loop、session、extension。”
- 点击 1：“中间这八个环节，就是 Harness。模型负责生成下一步，外面这一圈负责把输入、tool 和结果接起来。”

**结束可以这样说**

“先抓住这条链路，再看 Skills、MCP、多 Agent，就知道它们补在哪个位置。”

主讲到此结束，停下来接提问。后面五页是按需使用的附录。
-->

---
name: builtin-tools
transition: none
---

# 附录：Pi 内置的八把 tool

<table class="cap-table tool-table">
<thead><tr><th></th><th>参数</th><th>做什么</th><th>输出边界</th></tr></thead>
<tbody>
<tr><td>read</td><td>path · offset? · limit?</td><td>读文本与图片，图片作为附件</td><td>前 2000 行或 50KB；续读用 offset</td></tr>
<tr><td>write</td><td>path · content</td><td>整文件写入，自动建父目录</td><td>存在即覆盖；同文件改动排队</td></tr>
<tr><td>edit</td><td>path · edits[]</td><td>精确文本替换，一次可多段</td><td>oldText 必须唯一且不重叠</td></tr>
<tr><td>bash</td><td>command · timeout?</td><td>执行命令，返回 stdout + stderr</td><td>保留最后 2000 行或 50KB</td></tr>
<tr><td>powershell</td><td>command · timeout?</td><td>bash 的同构版本</td><td>同 bash</td></tr>
<tr><td>grep</td><td>pattern · path? · glob?</td><td>按内容搜索，遵守 .gitignore</td><td>100 条或 50KB；单行 500 字符</td></tr>
<tr><td>find</td><td>pattern · path? · limit?</td><td>按 glob 找文件，遵守 .gitignore</td><td>1000 条或 50KB</td></tr>
<tr><td>ls</td><td>path? · limit?</td><td>列目录，含 dotfiles</td><td>500 条或 50KB</td></tr>
</tbody>
</table>

<div class="cap-examples">
<div><b>三组内置组合</b><span>默认 read + bash + edit + write；只读 read + grep + find + ls；全开八把</span></div>
<div><b>用法说明随 tool 进 system prompt</b><span>schema 约束 tool call 格式，snippet 与 guidelines 拼成 tools 段和 rules 段</span></div>
</div>

<a class="back-link" href="#/6" @click.stop="$slidev.nav.go(6)">← 回到第 6 页</a>

<!--
**本页用途｜可选，约 1–2 分钟**

有人问“Pi 到底给了模型哪些 tool”“输出为什么会被截断”时使用。第 6 页右下角有跳转链接。

**先纠正一个说法**

默认那一组是 read、bash、edit、write 四把；Pi 一共内置八把，另外四把是 powershell、grep、find、ls。

**按表格讲**

- read：“读文本和图片，图片作为附件回给模型。输出按前 2000 行或 50KB 截断，大文件用 offset 接着读。”
- write：“整文件写入，不存在就创建、存在就覆盖，父目录自动建。”
- edit：“精确文本替换。每个 oldText 必须在原文里唯一、互不重叠，逼模型先 read 看清原文再改。”
- bash：“在当前目录执行，返回 stdout 和 stderr。截断保留的是最后 2000 行，因为报错和结果通常在末尾；被截断时完整输出存临时文件，需要的话可以再去 read。”
- powershell：“bash 的同构版本，Windows 上用，参数和截断规则一样。”
- grep / find / ls：“搜内容、找文件、列目录，都遵守 .gitignore，默认上限分别是 100 条、1000 条、500 条。”

**关键一句**

每把 tool 的用法说明跟着 tool 定义走：schema 约束 tool call 的格式，snippet 和 guidelines 拼进 system prompt 的 tools 段和 rules 段。所以换一组 tool，system prompt 里的规则也跟着变。

**边界**

表里是 Pi 的默认值，可按配置调整；数值按固定版本源码核对。

**来源备查，不用念**

来源：packages/coding-agent/src/core/tools/ 下的 index.ts、read.ts、write.ts、edit.ts、bash.ts、powershell.ts、grep.ts、find.ts、ls.ts、truncate.ts，以及 core/system-prompt.ts。
-->

---
name: capabilities
transition: none
---

# 附录：能力从哪来，怎么被选中

<table class="cap-table">
<thead><tr><th></th><th>是什么</th><th>模型怎么知道</th><th>谁决定用</th></tr></thead>
<tbody>
<tr><td>tool</td><td>一个可执行函数</td><td>name、description、parameters 写进 system prompt</td><td>模型看描述</td></tr>
<tr><td>MCP</td><td>外部服务器的 tool，注册成 mcp__服务器__tool</td><td>看 exposure：direct 直接声明，deferred 等 tool_search，codemode 只给脚本</td><td>模型、脚本或搜索</td></tr>
<tr><td>skill</td><td>一个目录：SKILL.md 加脚本、参考、素材</td><td>只把 name、description 和路径放进 prompt</td><td>模型匹配后自己 read 全文</td></tr>
<tr><td>extension</td><td>加载进 Pi 进程的模块</td><td>不进 prompt</td><td>你写的代码在固定环节触发</td></tr>
</tbody>
</table>

<div class="cap-examples">
<div><b>搜资料、查文档</b><span>MCP：接文档搜索或代码搜索服务器</span></div>
<div><b>读 PDF、跑固定流程</b><span>skill：SKILL.md 写清步骤和脚本路径</span></div>
<div><b>调内部接口</b><span>tool：在 extension 里注册一个 query_order</span></div>
<div><b>拦危险命令、加审计</b><span>extension 事件：tool_call 里用 ctx.ui.confirm 问用户</span></div>
</div>

<a class="back-link" href="#/11" @click.stop="$slidev.nav.go(11)">← 回到第 11 页</a>

<!--
**本页用途｜可选，约 1–2 分钟**

有人问“extension 到底是什么”“MCP 和 skill 怎么被选中”时使用。第 11 页右下角有跳转链接。

**按表格讲**

- tool：“模型看 system prompt 里的名称和描述，自己决定要不要调。”
- MCP：“外部服务器的 tool 被注册成 mcp__服务器__tool。默认 exposure 是 codemode，不直接声明给模型，模型写脚本去调；deferred 要先被 tool_search 找到；direct 才像内置 tool 一样声明。”
- skill：“它不是 tool，不会被调用。启动时只把名称、描述和路径放进 prompt，模型觉得相关就自己 read 那个 SKILL.md。”
- extension：“进程内的模块，可以注册 tool、命令和事件处理，它不进 prompt，由你写的代码在固定环节触发。”

**按例子讲**

“想搜资料或查文档，接 MCP；想给一套固定做法，写 skill；想多一个动作，注册 tool；想拦危险命令或加审计，用 extension 的事件。”

**边界**

extension 以宿主完整权限运行，只能装信任的来源。
-->

---
name: evidence
transition: none
clicks: 1
---

# 附录：修复前后的实际用例

<div class="evidence-stage">
<div>
<p class="muted small">按下一步，观察代码与结果一起变化</p>

````md magic-move {duration:600}
```js
export function parse(input) {
  return input.trim();
}
```
```js
export function parse(input) {
  return (input ?? '').trim();
}
```
````

</div>
<ParserChecks :fixed="$clicks > 0" />
</div>
<p class="diagram-caption">测试确认约定行为，diff 确认修改范围。</p>

<!--
**本页用途｜可选，约 1–2 分钟**

有人追问“修复前后究竟有什么不同”时使用。

**按画面讲**

- 初始：“右侧在浏览器实际计算四个输入。undefined、null 抛错，空字符串和普通字符串通过，所以是 2/4。”
- 点击 1：“先用 ?? 把空值变成空字符串，再 trim，四个输入均符合期望。”

“这四个断言只证明约定输入的行为，不能据此声称任何类型输入都已覆盖。”

**衔接**

验证问题回答完即可回到提问。
-->

---
name: products
transition: none
---

# 附录：四款产品的公开设计

<ProductLens />

<!--
**本页用途｜可选，约 1–2 分钟**

有人想进一步比较产品时使用。

**操作与讲法**

本页没有方向键分步动画。用鼠标点击页内的产品按钮切换，方向键会翻页。只切换听众问到的产品。

**边界**

不做能力排他性排名，不推断闭源实现。图中箭头表示职责关系，不表示精确时序。
-->

---
name: sources
transition: none
---

# 附录：来源与课后阅读

<div class="reading-grid">
<div>
<span class="reading-tag">只看实现</span>
<b>How Pi Works</b>
<b>agent-loop.ts</b>
<b>message-types.md</b>
<em>官方对 loop、context、session 与 extension 的概述，加上源码入口。</em>
</div>
<div>
<span class="reading-tag">想改能力</span>
<b>工具系统</b>
<b>事件驱动</b>
<b>定义工具</b>
<b>事件监听</b>
<em>tool 怎么被管住，能力挂在哪个环节。</em>
</div>
<div>
<span class="reading-tag">想落地</span>
<b>环境部署</b>
<b>模型配置</b>
<b>准备上线</b>
<em>先跑通，再判断内网模型能不能接，最后封装成服务。</em>
</div>
</div>

<ul class="source-list mt-6">
<li><a href="https://www.dgzhuya.com/">冬瓜的 Pi Agent 教程</a><span>17 章双轨：源码学习 + 实战上手</span></li>
<li><a href="https://github.com/earendil-works/pi">Pi 源码与官方文档</a><span>agent-loop.ts、message-types.md、sessions.md、security.md</span></li>
</ul>

<p class="muted small mt-6">教程基于 Pi v0.80.2 / v0.83.0，机制仍然成立；API、event 名与默认值以官方文档和源码为准。</p>

<!--
**本页用途｜可选，约 1 分钟**

作为会后阅读和问答查证入口，不逐条朗读链接。

**可以这样介绍**

“想看实现，直接读官方的 How Pi Works 和 agent-loop.ts。想改能力，看 tool 和 event。想落地，看环境、模型配置和上线。”

**操作**

只有听众追问某项依据时，才点击对应链接。
-->
